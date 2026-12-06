# Giải Thích Chi Tiết Phân Hệ User Profile (Hồ Sơ Bệnh Nhân) — Dự Án MedSi

> **Phạm vi tài liệu:** Giải thích toàn bộ kiến trúc, CSDL, API, phân quyền, nghiệp vụ E15/E17, bảo mật che dữ liệu, giao diện React và kiểm thử của phân hệ **Quản lý Hồ sơ Bệnh nhân (`patient_profiles` & `patient_consents`)**.  
> **Đối chiếu mã nguồn:** Kho `th4nhc0n999/Main-Project-IS207`, nhánh `main` (commit `7d8a792`, đã hợp nhất đầy đủ Sprint 4, PR #55–#58 và Schema v1.2 ngày `05/12/2026`).  
> **Mã công việc liên quan:** `S4-03`, `S4-20`–`S4-25` · **Kịch bản nghiệm thu trọng tâm:** `E15`, `E17`.

---

## Mục Lục

1. [Tổng Quan & Sơ Đồ Kiến Trúc](#1-tổng-quan--sơ-đồ-kiến-trúc)
2. [Thiết Kế Cơ Sở Dữ Liệu (Schema v1.2)](#2-thiết-kế-cơ-sở-dữ-liệu-schema-v12)
3. [Danh Sách API Endpoints & Ma Trận Phân Quyền (RBAC)](#3-danh-sách-api-endpoints--ma-trận-phân-quyền-rbac)
4. [Quy Tắc Nghiệp Vụ & Validation Chi Tiết](#4-quy-tắc-nghiệp-vụ--validation-chi-tiết)
5. [Bảo Mật Dữ Liệu Nhạy Cảm, Data Masking, Snapshot & Audit Log](#5-bảo-mật-dữ-liệu-nhạy-cảm-data-masking-snapshot--audit-log)
6. [Chính Sách Xóa Hồ Sơ 3 Kịch Bản (E17) & Khôi Phục](#6-chính-sách-xóa-hồ-sơ-3-kịch-bản-e17--khôi-phục)
7. [Kiến Trúc & Luồng Frontend React](#7-kiến-trúc--luồng-frontend-react)
8. [Kiểm Thử Tự Động (PHPUnit) & Hướng Dẫn Test Tay E15 / E17](#8-kiểm-thử-tự-động-phpunit--hướng-dẫn-test-tay-e15--e17)
9. [Câu Hỏi Vấn Đáp / Phản Biện Thường Gặp Khi Bảo Vệ](#9-câu-hỏi-vấn-đáp--phản-biện-thường-gặp-khi-bảo-vệ)

---

## 1. Tổng Quan & Sơ Đồ Kiến Trúc

Trong MedSi, một **tài khoản đăng nhập (`users`)** không chỉ đặt lịch cho chính chủ mà có thể tạo và quản lý tối đa **10 hồ sơ người đi khám (`patient_profiles`)** cho bản thân và người thân (cha, mẹ, con, vợ, chồng, khác). Khi đặt lịch khám bác sĩ hoặc bệnh viện, dữ liệu từ hồ sơ được **đóng băng thành bản sao đã che (`patient_snapshot`)** gắn trực tiếp vào đơn đặt lịch (`bookings`), giúp lịch sử khám không bị biến dạng dù sau này hồ sơ bị sửa hay xóa.

### Luồng xử lý End-to-End từ Frontend tới Database

```mermaid
flowchart TD
    UI["React UI (MyBookingsPage, AppointmentPreview, HospitalBookingPage, BookingConfirmPage)"] --> Modal["ProfileModal.jsx & profileApi.js"]
    Modal -->|"GET /api/profile-options (Public, throttle 120/phut)"| Catalog["ProfileAddressCatalog (vn-addresses-legacy.json)"]
    Modal -->|"CRUD + mode=edit / restore / revoke-consent"| Auth["Middleware: auth:sanctum + active (UserStatus::ACTIVE)"]
    Auth --> Req["FormRequest (Store / Update + ProfileContactFields) & PatientProfilePolicy"]
    Req --> Ctrl["PatientProfileController"]
    Ctrl -->|"DB::transaction + lockForUpdate"| Svc["PatientProfileService"]
    Svc --> DB_Prof[("patient_profiles (23 cot, SoftDeletes)")]
    Svc --> DB_Cons[("patient_consents (khong FK cung toi profile)")]
    Svc --> Aud["AuditLogger -> audit_logs (AU-06..AU-09, append-only)"]
    Ctrl --> Res["PatientProfileResource + DataMasker (che tru khi chu so huu ?mode=edit)"]

    Booking["Dat lich (DoctorBookingService / BookingStateMachine)"] --> Adapt["PatientSnapshotAdapter (BKD Contract)"]
    Adapt -->|"makePatientSnapshot + loc 10 field + SensitiveData"| DB_Book[("bookings.patient_snapshot (JSON bat bien)")]
```

### Bản đồ các tệp mã nguồn cốt lõi

| Tầng | Tệp tin | Vai trò chính |
|---|---|---|
| **Database** | `backend/database/migrations/2026_11_03_000002_create_medsi_profile_catalog_slot_tables.php` | Tạo bảng `patient_profiles` (16 cột nền) và `patient_consents`. |
| **Database** | `backend/database/migrations/2026_12_05_000001_add_patient_profile_contact_fields.php` | Nâng cấp Schema v1.2: bổ sung 7 cột liên hệ/địa chỉ tùy chọn (nullable). |
| **Model** | `backend/app/Models/PatientProfile.php` | `$hidden` (11 trường), `SoftDeletes`, quan hệ `bookings`/`consents`, `makePatientSnapshot()`. |
| **Model** | `backend/app/Models/PatientConsent.php` | Quan hệ `profile()->withTrashed()` để truy ngược cả hồ sơ đã xóa mềm. |
| **Validation** | `backend/app/Http/Requests/Profile/StorePatientProfileRequest.php` | Validate tạo mới, kiểm tra tuổi `< 16` (giám hộ) và `consent_agreed`. |
| **Validation** | `backend/app/Http/Requests/Profile/UpdatePatientProfileRequest.php` | Validate cập nhật từng phần, giữ nguyên rule giám hộ và unique CCCD. |
| **Validation** | `backend/app/Http/Requests/Profile/ProfileContactFields.php` | Trait kiểm tra 7 trường liên hệ & tính hợp lệ 3 cấp Tỉnh → Huyện → Xã. |
| **Catalog** | `backend/app/Support/ProfileAddressCatalog.php` | Đọc offline `backend/resources/data/vn-addresses-legacy.json` (63 tỉnh trước 07/2025). |
| **Policy** | `backend/app/Policies/PatientProfilePolicy.php` | Kiểm soát quyền `view`, `create`, `update`, `delete` theo role & status `active`. |
| **Controller** | `backend/app/Http/Controllers/Api/PatientProfileController.php` | Tiếp nhận request, kiểm tra Policy/ownership, trả Resource hoặc JSON. |
| **Service** | `backend/app/Services/PatientProfileService.php` | Transaction, `lockForUpdate()`, logic 10 hồ sơ/mặc định, consent, xóa 3 kịch bản E17, restore, audit. |
| **Masking** | `backend/app/Support/DataMasker.php`, `backend/app/Http/Resources/PatientProfileResource.php` | Che SĐT, CCCD, BHYT theo `BR-AUTH-14`; chỉ mở bản gốc cho chính chủ khi `?mode=edit`. |
| **Exception** | `backend/app/Exceptions/Profile/ProfileDeletionBlockedException.php` | Render HTTP `400` kèm `error_code: "EX-PRF-06"` khi chặn xóa hồ sơ có lịch chờ. |
| **Snapshot** | `backend/app/Services/Bkd/Adapters/PatientSnapshotAdapter.php` | Chuẩn hóa snapshot từ `makePatientSnapshot()` sang hợp đồng `PatientSnapshot` cho module đặt lịch. |
| **Frontend** | `frontend/src/api/profileApi.js`, `ProfileModal.jsx`, `ProfileCreator.jsx`, `MyBookingsPage.jsx` | Giao diện tạo/sửa/xóa hồ sơ, load danh mục địa chỉ, tự hiện khối giám hộ `< 16`, hiển thị `[EX-PRF-06]`. |

---

## 2. Thiết Kế Cơ Sở Dữ Liệu (Schema v1.2)

### 2.1. Bảng `patient_profiles` (23 cột)

Khởi tạo với 16 cột từ v1.1 và mở rộng thêm 7 cột ở v1.2 (`2026_12_05_000001`):

| Nhóm cột | Tên cột | Kiểu dữ liệu | Ràng buộc & Ý nghĩa |
|---|---|---|---|
| **Khóa & Chủ sở hữu** | `id` | `BIGINT UNSIGNED` | Khóa chính tự tăng. |
| | `user_id` | `BIGINT UNSIGNED` | FK → `users.id` (`ON DELETE RESTRICT`), xác định quyền sở hữu hồ sơ. |
| **Thông tin cốt lõi** | `full_name` | `VARCHAR(150)` | Bắt buộc. Họ tên người được khám. |
| | `dob` | `DATE` | Bắt buộc (`before_or_equal:today`). Căn cứ tính ngưỡng giám hộ `< 16`. |
| | `gender` | `ENUM('male','female','other')` | Bắt buộc. |
| | `relationship` | `VARCHAR(50)` | Bắt buộc, thuộc 7 giá trị chuẩn (`Bản thân`, `Cha`, `Mẹ`, `Con`, `Vợ`, `Chồng`, `Khác`). |
| **Định danh & SĐT** | `phone` | `VARCHAR(20) NULL` | Tùy chọn. Bị che ở API đọc thường và ẩn trong `$hidden`. |
| | `identity_card_number` | `VARCHAR(20) NULL` | Tùy chọn. Unique theo cặp `(user_id, identity_card_number)` (`uq_profile_user_cccd`). |
| | `health_insurance_code` | `VARCHAR(20) NULL` | Tùy chọn. Bị che ở API đọc thường. |
| **Giám hộ (E15)** | `guardian_name` | `VARCHAR(150) NULL` | Bắt buộc khi tuổi `< guardian_age_threshold` (16). |
| | `guardian_phone` | `VARCHAR(20) NULL` | Bắt buộc khi `< 16`; bị che giống `phone`. |
| | `guardian_relationship` | `VARCHAR(50) NULL` | Bắt buộc khi `< 16` (vd: `Bố`, `Mẹ`, `Giám hộ`). |
| **Liên hệ v1.2 (tùy chọn)** | `province`, `district`, `ward` | `VARCHAR(150) NULL` | Địa chỉ hành chính 3 cấp trước 07/2025, kiểm tra phân cấp cha-con. |
| | `address` | `VARCHAR(500) NULL` | Số nhà, tên đường cụ thể. |
| | `ethnicity`, `occupation` | `VARCHAR(100/150) NULL` | Dân tộc, nghề nghiệp. |
| | `email` | `VARCHAR(254) NULL` | Email liên hệ riêng của hồ sơ (khác email đăng nhập của user). |
| **Trạng thái & Thời gian** | `is_default` | `BOOLEAN` (default `0`) | Đánh dấu hồ sơ mặc định trong danh sách đang hoạt động. |
| | `deleted_at` | `TIMESTAMP NULL` | Phục vụ `SoftDeletes` (lưu trữ hồ sơ đã có lịch sử khám). |
| | `created_at`, `updated_at` | `TIMESTAMP NULL` | Dấu thời gian Eloquent chuẩn. |

**Điểm thiết kế cần lưu ý:**
1. **Nhiều trẻ em chưa có CCCD không bị đụng `UNIQUE`:** Trong MySQL InnoDB, chỉ mục `UNIQUE (user_id, identity_card_number)` cho phép nhiều dòng có `identity_card_number = NULL` thuộc cùng một `user_id`. Nếu có nhập CCCD thì ở tầng Request còn lọc thêm `->whereNull('deleted_at')` để hồ sơ đã xóa mềm không chặn tạo lại; tuy nhiên lưu ý ở tầng DB index `uq_profile_user_cccd` là trên cả bảng (nếu muốn giữ hoàn toàn nhất quán khi khôi phục hồ sơ trùng CCCD với hồ sơ đang sống thì không được phép trùng).
2. **Chỉ mục `ix_profile_user (user_id, deleted_at)`:** Tối ưu truy vấn lấy danh sách hồ sơ đang hoạt động (`WHERE user_id = ? AND deleted_at IS NULL`) cho màn hình người dùng và kiểm tra giới hạn 10 hồ sơ.

### 2.2. Bảng `patient_consents` (Bằng chứng đồng ý xử lý dữ liệu)

- Các cột: `id`, `user_id` (`FK -> users.id ON DELETE RESTRICT`), `patient_profile_id` (`BIGINT UNSIGNED`, chỉ đánh `INDEX ix_consent_profile`), `policy_version` (`VARCHAR(20)`, mặc định `'v1.0'`), `is_agreed` (`BOOLEAN`), `agreed_at` (`DATETIME`), `ip_address` (`VARCHAR(45)`), `user_agent` (`TEXT NULL`), `revoked_at` (`DATETIME NULL`), `created_at`, `updated_at`.
- **Tại sao cố ý KHÔNG đặt Foreign Key cứng lên `patient_profile_id`?**  
  Theo quy tắc **E17** (kịch bản 3) và `PRF_DD` (`CF-05`), khi một hồ sơ *chưa từng đặt lịch* bị **xóa cứng (`forceDelete`)**, dòng tương ứng trong `patient_profiles` biến mất, nhưng **bằng chứng pháp lý về việc người dùng từng đồng ý điều khoản (`patient_consents`) vẫn phải được bảo lưu nguyên vẹn để đối soát**. Nếu đặt `ON DELETE CASCADE`, bằng chứng đồng ý sẽ mất; còn nếu đặt `ON DELETE RESTRICT`, MySQL sẽ chặn không cho xóa cứng hồ sơ. Vì vậy bỏ FK cứng và dùng `INDEX` là quyết định kiến trúc có chủ đích.

### 2.3. Bảng `audit_logs` (Nhật ký kiểm toán bất biến)

- Các cột liên quan: `actor_id` (`FK -> users.id RESTRICT`), `actor_type` (`user | system | gateway`), `action` (`AU-06`..`AU-09`), `entity_type` (`patient_profile` hoặc `patient_consent`), `entity_id`, `reason` (`VARCHAR(255)`), `changes` (`JSON`), `ip_address`, `occurred_at`.
- Theo `database/security/audit_append_only.sql` và `AppendOnlyBuilder`, bảng `audit_logs` chỉ cho phép `INSERT`, chặn mọi thao tác `UPDATE`/`DELETE` ở cả tầng Eloquent Query Builder (ném `LogicException`) lẫn trigger MySQL production (`SIGNAL SQLSTATE '45000'`).

---

## 3. Danh Sách API Endpoints & Ma Trận Phân Quyền (RBAC)

### 3.1. Endpoints

| Method & URI | Middleware | Chức năng | HTTP Status chính |
|---|---|---|---|
| `GET /api/profile-options?province=...&district=...` | `throttle:120,1` (Public) | Trả danh sách `provinces` (63 tỉnh), `districts` theo tỉnh, `wards` theo huyện (`vn-legacy-before-2025-07`) và `guardian_age_threshold` (`16`). Không chứa PII. | `200`, `422` |
| `GET /api/patient-profiles` | `auth:sanctum`, `active` | Danh sách hồ sơ chưa xóa của user đăng nhập (`is_default DESC, id DESC`), các trường nhạy cảm được che. | `200`, `401`, `403` |
| `POST /api/patient-profiles` | `auth:sanctum`, `active` | Tạo hồ sơ mới kèm tạo 1 dòng `patient_consents` + audit `AU-06`, `AU-09`. Hỗ trợ `?mode=edit` để trả ngay giá trị vừa nhập cho màn hình sửa/form. | `201`, `422`, `403` |
| `GET /api/patient-profiles/{patient_profile}` | `auth:sanctum`, `active` | Xem chi tiết 1 hồ sơ. Mặc định trả dữ liệu đã che; nếu là chủ sở hữu và truyền `?mode=edit` (hoặc `for_edit=1`) mới trả bản gốc + 7 trường liên hệ. | `200`, `403`, `404` |
| `PUT/PATCH /api/patient-profiles/{patient_profile}` | `auth:sanctum`, `active` | Cập nhật thông tin hồ sơ (validate partial + địa chỉ + giám hộ nếu `< 16`), ghi audit `AU-07`. | `200`, `422`, `403`, `404` |
| `DELETE /api/patient-profiles/{patient_profile}` | `auth:sanctum`, `active` | Xử lý xóa 3 kịch bản E17: chặn `EX-PRF-06` / xóa mềm `soft_deleted` / xóa cứng `hard_deleted`. Ghi `AU-08` khi xóa thành công. | `200`, `400`, `403`, `404` |
| `POST /api/patient-profiles/{id}/restore` | `auth:sanctum`, `active` | Khôi phục hồ sơ đã xóa mềm của chính user (`onlyTrashed()->where('user_id', $user->id)`), ghi `AU-07` (`action_type: restore`). | `200`, `404`, `422` |
| `POST /api/patient-profiles/{patient_profile}/revoke-consent` | `auth:sanctum`, `active` | Đánh dấu `revoked_at = now()` trên consent đang hiệu lực mới nhất (chỉ chính chủ `user_id`), ghi `AU-09`. | `200`, `403`, `404` |

### 3.2. Ma trận phân quyền (`PatientProfilePolicy` & Controller)

- **Điều kiện nền:** Mọi API `patient-profiles` đều đi qua middleware `auth:sanctum` và `active` (`EnsureUserActive` — chặn các user `pending`, `locked`, `disabled`).
- **Quy tắc trong `PatientProfilePolicy`:**
  - `view($user, $profile)`: yêu cầu `$user->status === UserStatus::ACTIVE`, và:
    - `admin`: xem được mọi hồ sơ.
    - `patient`: chỉ khi `$profile->user_id === $user->id`.
    - `doctor`: chỉ khi tồn tại booking (`bookings JOIN doctors`) gắn `patient_profile_id = $profile->id` với `doctors.user_id = $user->id`. **Lưu ý bảo mật:** kể cả khi bác sĩ truyền `?mode=edit`, `PatientProfileResource` vẫn che toàn bộ SĐT/CCCD/BHYT/`guardian_phone` và lược bỏ 7 trường liên hệ vì `$request->user()?->id === $this->user_id` là `false`.
    - `staff`: Policy trả `false` → HTTP `403` (trừ xem thông tin hiển thị trong màn check-in qua `patient_snapshot` của booking).
  - `create($user)`: chỉ `patient` và `admin` đang `active`.
  - `update($user, $profile)` & `delete($user, $profile)`: chỉ `admin` hoặc chính chủ (`$profile->user_id === $user->id`) đang `active`.
  - `restore($id)`: trong `PatientProfileService::restoreProfile()` lọc `PatientProfile::onlyTrashed()->where('user_id', $user->id)->findOrFail($id)` nên user khác gửi yêu cầu khôi phục sẽ nhận HTTP `404` (không làm lộ sự tồn tại của ID hồ sơ).
  - `revokeConsent`: Controller kiểm tra trực tiếp `$patientProfile->user_id !== $request->user()?->id` → HTTP `403`.

---

## 4. Quy Tắc Nghiệp Vụ & Validation Chi Tiết

### 4.1. Luồng E15 — Hồ sơ trẻ em dưới 16 tuổi & Đồng ý điều khoản

1. **Cách tính tuổi:**
   - Backend (`StorePatientProfileRequest` / `UpdatePatientProfileRequest`):
     ```php
     $threshold = (int) config('medsi.guardian_age_threshold', 16);
     $isChild = Carbon::parse($dob)->age < $threshold;
     ```
     Trong đó `Carbon::parse($dob)->age` tính tuổi tròn chính xác theo ngày/tháng hiện tại (ví dụ: người sinh đúng ngày này 16 năm trước có `age === 16` → **không** bắt buộc người giám hộ; người sinh sau đó 1 ngày tức 15 tuổi 364 ngày có `age === 15` → **bắt buộc** người giám hộ).
   - Frontend (`ProfileModal.jsx`): dùng `Intl.DateTimeFormat('en-CA', { timeZone: 'Asia/Ho_Chi_Minh', ... })` để lấy ngày hôm nay theo giờ Việt Nam và so sánh chuỗi `YYYY-MM-DD`:
     `today() < String(Number(dob.slice(0,4)) + age) + dob.slice(4)`, khớp chính xác với ngày sinh nhật thứ 16 trên backend.
2. **Các trường bắt buộc khi `< 16` tuổi (`Rule::requiredIf($isChild)`):**
   - `guardian_name`: chuỗi tối đa `150` ký tự.
   - `guardian_phone`: chuỗi, khớp regex SĐT Việt Nam `^(0[3|5|7|8|9])[0-9]{8}$` (10 chữ số, bắt đầu bằng `03`, `05`, `07`, `08`, `09`).
   - `guardian_relationship`: chuỗi tối đa `50` ký tự.
   - *Lưu ý:* Khi cập nhật hồ sơ (`UpdatePatientProfileRequest`), nếu request không gửi `dob` mới, hệ thống tự fallback lấy `$profile->dob->format('Y-m-d')` hiện tại để kiểm tra xem hồ sơ có đang `< 16` tuổi hay không, tránh lách luật bằng cách sửa bỏ trắng thông tin giám hộ mà không gửi lại `dob`.
3. **Bắt buộc đồng ý điều khoản (`consent_agreed`):**
   - Khi tạo mới (`POST`): `'consent_agreed' => ['required', 'accepted']` (chỉ nhận `true`, `1`, `"on"`, `"yes"`). Nếu bỏ trống hoặc gửi `false`, Laravel trả HTTP `422` kèm validation error `consent_agreed`.
   - Khi lưu thành công, `PatientProfileService::createProfile()` luôn tạo bản ghi `PatientConsent` với `policy_version = config('medsi.policy_version', 'v1.0')`, `is_agreed = true`, `agreed_at = now()`, `ip_address`, `user_agent`.
   - Khi người dùng rút đồng ý (`POST /api/patient-profiles/{id}/revoke-consent`): tìm bản consent gần nhất có `revoked_at IS NULL`, cập nhật `revoked_at = now()` trong transaction (giữ nguyên dòng cũ, không `DELETE`).

### 4.2. Giới hạn 10 hồ sơ, Hồ sơ mặc định (`is_default`) & Chống Race Condition

- **Giới hạn số lượng (`max_profiles_per_user = 10`):**  
  Trong cả `createProfile()` và `restoreProfile()`, hệ thống đếm số hồ sơ **chưa xóa mềm** (`$user->patientProfiles()->count()`). Nếu đã đạt `>= 10`, ném `ValidationException` (HTTP `422`) tại key `profile_limit`.
- **Quy tắc `is_default`:**
  - Nếu là hồ sơ đầu tiên của user (`$currentCount === 0`) hoặc người dùng tick `is_default = true`, hồ sơ mới sẽ thành mặc định và các hồ sơ cũ của user đó được `update(['is_default' => false])`.
  - Khi khôi phục một hồ sơ đã xóa mềm (`restoreProfile()`), nếu user hiện không có hồ sơ active nào đang là mặc định (`! $user->patientProfiles()->where('is_default', true)->exists()`), hồ sơ khôi phục tự động nhận `is_default = true`.
- **Khóa đồng thời (`lockForUpdate()`):**  
  Cả `createProfile()`, `updateProfile()`, `restoreProfile()` đều bọc trong `DB::transaction(...)` và gọi `User::query()->whereKey($userId)->lockForUpdate()->firstOrFail()` ở đầu transaction. Nhờ khóa bi quan (pessimistic lock) trên dòng `users` tương ứng, hai request song song từ cùng một tài khoản sẽ được tuần tự hóa: không thể vượt ngưỡng 10 hồ sơ, và không thể tạo ra 2 hồ sơ cùng `is_default = true`.

### 4.3. Validation các trường khác & Địa chỉ 3 cấp offline (`ProfileContactFields`)

- `full_name`: bắt buộc, chuỗi `<= 150`.
- `dob`: bắt buộc, định dạng ngày hợp lệ, `before_or_equal:today` (không cho phép ngày sinh ở tương lai).
- `gender`: bắt buộc, thuộc `['male', 'female', 'other']`.
- `phone`: tùy chọn (`nullable`), nếu nhập phải khớp `^(0[3|5|7|8|9])[0-9]{8}$`.
- `relationship`: bắt buộc, thuộc đúng 7 giá trị `ALLOWED_RELATIONSHIPS`: `['Bản thân', 'Cha', 'Mẹ', 'Con', 'Vợ', 'Chồng', 'Khác']`.
- `identity_card_number`: tùy chọn (`nullable`), `^[0-9]{9,12}$` (9–12 chữ số CMND/CCCD), unique per `(user_id, deleted_at IS NULL)`.
- `health_insurance_code`: tùy chọn (`nullable`), chuỗi `<= 20`.
- **7 trường liên hệ v1.2 (`ProfileContactFields` trait):**
  - Tất cả đều `nullable` (`province`, `district`, `ward` `<= 150`; `address` `<= 500`; `ethnicity` `<= 100`; `occupation` `<= 150`; `email` `email:rfc`, `<= 254`).
  - **Kiểm tra phân cấp địa chỉ 3 cấp (`withValidator`):** đối chiếu với `ProfileAddressCatalog` (đọc từ `backend/resources/data/vn-addresses-legacy.json` — danh mục 63 tỉnh/thành trước 07/2025, hoàn toàn offline, không gọi API ngoài):
    - Nếu có `province` → phải nằm trong `provinces`.
    - Nếu có `district` → phải thuộc `districts` của `province` hiện tại (hoặc `$profile->province` nếu request `PUT` không gửi `province`).
    - Nếu có `ward` → phải thuộc `wards` của `district` hiện tại.
    - *Hệ quả quan trọng khi API partial update:* nếu cập nhật đổi `province` (vd từ Đồng Nai sang Hà Nội) mà **không** gửi kèm `district: null, ward: null`, backend sẽ kết hợp `province` mới với `district` cũ trong DB và báo lỗi 422 `Quận/huyện không thuộc tỉnh/thành đã chọn`. Frontend `ProfileModal.jsx` tự động reset `district = ''`, `ward = ''` (và convert thành `null` khi submit) để tránh lỗi này.

---

## 5. Bảo Mật Dữ Liệu Nhạy Cảm, Data Masking, Snapshot & Audit Log

Hệ thống áp dụng cơ chế **phòng thủ nhiều lớp (Defense in Depth)** để dữ liệu định danh y tế không bao giờ lộ nguyên bản ra ngoài ngoài ý muốn:

### Lớp 1: Ẩn mặc định ngay tại Eloquent Model (`PatientProfile::$hidden`)
`PatientProfile` khai báo:
```php
protected $hidden = [
    'identity_card_number', 'health_insurance_code', 'phone', 'guardian_phone',
    'province', 'district', 'ward', 'address', 'ethnicity', 'occupation', 'email',
];
```
Do đó nếu một controller khác (như booking hay admin) vô tình trả về hoặc serialize model lồng `booking->patientProfile`, cả 11 trường nhạy cảm/liên hệ này đều bị loại khỏi JSON.

### Lớp 2: Quy tắc Che Mờ (`DataMasker` — chuẩn `BR-AUTH-14`)

| Trường dữ liệu | Hàm trong `DataMasker` | Quy tắc che | Ví dụ đầu vào | Kết quả trả về |
|---|---|---|---|---|
| **Số điện thoại** (`phone`, `guardian_phone`) | `maskPhone()` | Chỉ giữ **3 số cuối**, toàn bộ phần đầu thay bằng `*` (nếu dài `<= 3` thì che hết). | `0912345678` | `*******678` |
| **Số CCCD / CMND** (`identity_card_number`) | `maskIdentityCard()` | Giữ **3 ký tự đầu** và **3 ký tự cuối**, phần giữa thay bằng `*` (nếu `<= 6` thì che hết). | `001099123456` | `001******456` |
| **Mã thẻ BHYT** (`health_insurance_code`) | `maskHealthInsurance()` | Giữ tối đa **5 ký tự đầu** và **2 ký tự cuối**, chèn `*****` ở giữa (nếu `<= 6` thì che hết). | `DN4010123456789` | `DN401*****89` |

### Lớp 3: Ngữ cảnh hiển thị trong `PatientProfileResource`
```php
$isOwnerForEdit = ($request->user()?->id === $this->user_id) &&
    ($request->query('mode') === 'edit' || $request->boolean('for_edit'));
```
- **Chủ sở hữu gọi `GET /api/patient-profiles/{id}?mode=edit`** (từ nút "Sửa"): `$isOwnerForEdit === true` → trả nguyên văn SĐT, CCCD, BHYT, SĐT giám hộ và mở thêm 7 trường (`province`, `district`, `ward`, `address`, `ethnicity`, `occupation`, `email`) để điền vào form.
- **Mọi trường hợp khác** (`GET /api/patient-profiles`, `GET /api/patient-profiles/{id}` không có `mode=edit`, hoặc bác sĩ/admin dù truyền `?mode=edit`): `$isOwnerForEdit === false` → toàn bộ SĐT/CCCD/BHYT/`guardian_phone` đều đi qua `DataMasker`, và 7 trường liên hệ hoàn toàn **không xuất hiện** trong JSON.

### Lớp 4: Đóng băng Snapshot khi Đặt lịch (`makePatientSnapshot` & `PatientSnapshotAdapter`)
- Khi đặt lịch khám (luồng bác sĩ hoặc bệnh viện), `BookingStateMachine` / `DoctorBookingService` gọi qua hợp đồng `App\Contracts\Bkd\PatientSnapshot` (cài đặt bởi `PatientSnapshotAdapter`, bọc `PatientProfileService::makePatientSnapshot()`).
- `PatientProfile::makePatientSnapshot()` trả mảng đã che gồm `profile_id`, `full_name`, `dob`, `gender`, `relationship`, `phone`, `identity_card_number`, `health_insurance_code`, `guardian_name`, `guardian_phone`, `guardian_relationship`, `captured_at`.
- `PatientSnapshotAdapter` tiếp tục lọc qua `array_intersect_key` để chỉ giữ **đúng 10 trường bệnh nhân** (loại bỏ `profile_id`, `captured_at` và không đưa 7 trường contact vào snapshot), đồng thời chạy thêm bước kiểm tra `SensitiveData::isMaskedIdentifier` đảm bảo phần lớn ký tự định danh được che (`*`), nếu sai format sẽ ném `BkdException` HTTP `503` (`BKD_INTEGRATION_UNAVAILABLE`) và rollback transaction đặt lịch.

### Lớp 5: Nhật ký kiểm toán tối giản PII (`AU-06`–`AU-09` & `AuditLogger`)

| Mã Audit | Thao tác | `entity_type` | Nội dung `changes` được ghi (Tối giản PII) |
|---|---|---|---|
| **`AU-06`** | Tạo hồ sơ mới | `patient_profile` | `profile_id`, `relationship`, `is_default`, `has_guardian` *(không ghi `full_name`, `dob`, SĐT, CCCD, BHYT)* |
| **`AU-07`** | Cập nhật hồ sơ | `patient_profile` | `profile_id`, `updated_fields` *(chỉ ghi danh sách tên trường thay đổi qua `array_keys($data)`, không ghi giá trị)* |
| **`AU-07`** | Khôi phục hồ sơ | `patient_profile` | `action_type: "restore"` |
| **`AU-08`** | Xóa mềm (có lịch sử) | `patient_profile` | `profile_id`, `action_type: "archive"` |
| **`AU-08`** | Xóa cứng (chưa có lịch) | `patient_profile` | `profile_id`, `action_type: "delete"` |
| **`AU-09`** | Đồng ý / Rút đồng ý | `patient_consent` | `profile_id`, `policy_version`, `is_agreed: true | false` |

Ngoài ra, bản thân `AuditLogger::sanitizeData()` luôn tự động thay thế mọi key nhạy cảm (`password`, `identity_card_number`, `cccd`, `health_insurance_code`, `phone`, `guardian_phone`, `token`, ...) bằng `***MASKED***` và `sanitizeText()` che các chuỗi 12 chữ số / JWT trong trường `reason` hoặc giá trị chuỗi bất kỳ.

---

## 6. Chính Sách Xóa Hồ Sơ 3 Kịch Bản (E17) & Khôi Phục

Khi nhận `DELETE /api/patient-profiles/{patient_profile}`, `PatientProfileService::deleteProfile()` chạy trong `DB::transaction`, khóa bi quan dòng hồ sơ (`PatientProfile::query()->lockForUpdate()->findOrFail($profile->id)`) và xử lý theo đúng 3 nhánh:

```mermaid
flowchart TD
    Req(["DELETE /api/patient-profiles/{id}"]) --> Auth{"Policy delete & ton tai?"}
    Auth -->|"Khac user / khong active"| Err403["HTTP 403 Unauthorized"]
    Auth -->|"Da xoa truoc do"| Err404["HTTP 404 Not Found"]
    Auth -->|"Hop le (lockForUpdate)"| CheckActive{"Co booking thuoc nhom dang cho?"}
    CheckActive -->|"pending_payment, pending_approval, confirmed, checked_in"| Block["HTTP 400: EX-PRF-06 (Khong xoa, khong ghi AU-08)"]
    CheckActive -->|"Khong"| CheckHist{"Co tung phat sinh booking nao khong?"}
    CheckHist -->|"Co (completed, cancelled, expired, rejected, no_show)"| SoftDel["Soft Delete: set deleted_at -> action = soft_deleted + Audit AU-08 archive"]
    CheckHist -->|"Khong (0 bookings)"| HardDel["Force Delete: xoa khoi patient_profiles (giu patient_consents & audit_logs) -> action = hard_deleted + Audit AU-08 delete"]
    SoftDel -->|"POST /restore"| Restore["Khoi phuc: deleted_at = NULL (kiem tra limit 10 & is_default) + Audit AU-07 restore"]
```

### Bảng đối chiếu 3 kịch bản E17

| Kịch bản | Điều kiện lịch sử khám | Hành động DB | Phản hồi API | Dữ liệu bảo lưu / Audit |
|---|---|---|---|---|
| **1. Có lịch đang chờ** | Tồn tại ít nhất 1 booking ở trạng thái thuộc `BLOCKING_BOOKING_STATUSES`: `pending_payment`, `pending_approval`, `confirmed`, `checked_in`. | Không thay đổi (`deleted_at = NULL`). | HTTP `400`, `success: false`, `error_code: "EX-PRF-06"`, message: *"Hồ sơ đang có lịch khám chờ xử lý, không thể xóa."* | Không ghi `AU-08`. |
| **2. Đã từng có lịch sử** | Không còn lịch chờ, nhưng `bookings()->exists()` là `true` (ví dụ `completed`, `cancelled`, `expired`, `rejected`, `no_show`). | **Xóa mềm (`delete()`):** gán `deleted_at = now()`. Hồ sơ ẩn khỏi danh sách active. | HTTP `200`, `action: "soft_deleted"`. Gọi `DELETE` lần 2 trả HTTP `404`. | Ghi `AU-08` với `action_type: "archive"`. Có thể khôi phục qua `POST /api/patient-profiles/{id}/restore` (ghi `AU-07` `action_type: "restore"`). |
| **3. Chưa từng đặt lịch** | Không có booking nào gắn với `patient_profile_id` (`0` bookings). | **Xóa cứng (`forceDelete()`):** xóa vĩnh viễn dòng khỏi `patient_profiles`. | HTTP `200`, `action: "hard_deleted"`. Gọi `DELETE` lần 2 trả HTTP `404`. | Ghi `AU-08` với `action_type: "delete"`. **Giữ nguyên** mọi dòng `patient_consents` và `audit_logs` của hồ sơ đó để đối soát pháp lý. |

---

## 7. Kiến Trúc & Luồng Frontend React

1. **API Client ([`frontend/src/api/profileApi.js`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/main/frontend/src/api/profileApi.js)):**
   - Cung cấp `fetchPatientProfiles`, `createPatientProfile`, `updatePatientProfile`, `deletePatientProfile`, và đặc biệt **`fetchEditableProfile(id)`** gọi `GET /api/patient-profiles/${id}?mode=edit` trước khi mở form chỉnh sửa để người dùng thấy lại dữ liệu gốc (không ghi đè chuỗi dấu `*` lên CCCD/SĐT thật khi lưu).

2. **Modal Thống Nhất (`ProfileModal.jsx`):**
   - Được dùng thống nhất tại **cả 4 điểm vào** trên giao diện:
     - `MyBookingsPage.jsx` (Tab *Hồ Sơ Bệnh Nhân* — tạo mới & chỉnh sửa).
     - `AppointmentPreview.jsx` (đặt lịch bác sĩ bước 2).
     - `HospitalBookingPage.jsx` (đặt lịch bệnh viện).
     - `ProfileCreator.jsx` (wrapper nút *"Tạo hồ sơ mới"* nhúng trong `BookingConfirmPage.jsx`).
   - **Guard vai trò & trạng thái:** chỉ render khi `!loading && user?.status === 'active' && ['patient', 'admin'].includes(user.role)` (tài khoản `doctor`, `staff`, hoặc chưa `active` không phát request tải/tạo hồ sơ).
   - **Tải danh mục động:** gọi `GET /api/profile-options?province=...&district=...`; khi đổi tỉnh tự động reset `district` & `ward` về rỗng; các ô select con bị disable khi chưa chọn cấp cha.
   - **Trẻ em `< 16` & Consent (E15):**
     - Khi nhập `dob` dưới ngưỡng `threshold` (16 tuổi theo `Asia/Ho_Chi_Minh`), khối `fieldset` **"Người giám hộ (bắt buộc dưới 16 tuổi)"** tự động hiển thị với 3 trường `required`.
     - Khi tạo mới (`!isEdit`), checkbox `consent_agreed` mặc định **`false`** (không tích sẵn) và gắn `required`, buộc người dùng chủ động tích xác nhận.
     - Mọi chuỗi trống khi gửi lên API đều chuẩn hóa thành `null` để xóa được giá trị tùy chọn cũ khi chỉnh sửa.

3. **Trang Quản Lý Hồ Sơ (`MyBookingsPage.jsx`):**
   - Trong `Tab "Hồ Sơ Bệnh Nhân"`, chỉ gọi `loadProfiles()` khi `canManageProfiles && activeMainTab === "profiles"`.
   - Hiển thị danh sách thẻ hồ sơ với nhãn `Chính chủ` (nếu `relationship` là *Bản thân*/*self*), Ngày sinh, Giới tính, SĐT, CCCD, BHYT (nếu có) và Người giám hộ (nếu có) ở dạng **đã che** do backend trả về.
   - Bấm **Sửa**: gọi `fetchEditableProfile(p.id)` để lấy bản rõ qua `?mode=edit` rồi mở `ProfileModal`.
   - Bấm **Xóa**: mở modal xác nhận → gọi `deletePatientProfile(p.id)`. Nếu bị chặn với `EX-PRF-06`, hiển thị thông báo nổi inline `role="alert"` có kèm mã lỗi `[EX-PRF-06] ...` thay cho `alert()` chặn trình duyệt.

---

## 8. Kiểm Thử Tự Động (PHPUnit) & Hướng Dẫn Test Tay E15 / E17

### 8.1. Các bộ test tự động liên quan

| File test | Nội dung kiểm chứng | Số test case |
|---|---|---|
| `backend/tests/Feature/E2E/E15_ChildProfileAndConsentTest.php` | Chặn thiếu giám hộ (422), chặn thiếu consent (422), tạo thành công (201) + 1 dòng consent + che SĐT/CCCD/BHYT/`guardian_phone` + `makePatientSnapshot`, `AU-06`/`AU-09` không rò PII; biên đúng 16 tuổi vs 15 tuổi 364 ngày; DOB tương lai, SĐT sai, trùng CCCD, vượt 10 hồ sơ; phân quyền user khác (`403`) & bác sĩ có/không có ca khám (`?mode=edit` bác sĩ vẫn chỉ thấy bản che). | 4 tests |
| `backend/tests/Feature/E2E/E17_ProfileDeletionPolicyTest.php` | Đủ 3 kịch bản E17 (`pending_approval` → `400 EX-PRF-06`; `completed` → `soft_deleted` + `404` khi xóa lại + `restore` + `AU-07 restore`; chưa có lịch → `hard_deleted` giữ nguyên `patient_consents` + `404` khi xóa lại + 2 dòng `AU-08` `archive`/`delete`); `confirmed` chặn xóa & `cancelled` xóa mềm; user khác xóa (`403`) / restore (`404`). | 3 tests |
| `backend/tests/Feature/ProfileContactFieldsTest.php` | Lưu/đọc/reload qua `?mode=edit` & xóa về `null` cho 7 trường liên hệ; kiểm tra 7 trường không rò khi đọc thường hoặc `toArray()`; không ghi giá trị thô vào `AU-07`; kiểm tra phân cấp địa chỉ 3 cấp khi `PUT` một phần. | 2 tests |
| `backend/tests/Unit/DataMaskerPrivacyTest.php` | Kiểm tra quy tắc che `BR-AUTH-14` (`001099123456` → `001******456`, `0912345678` → `*******678`) và chuỗi ngắn không lộ plain text. | 2 tests |
| `backend/tests/Unit/AuditLoggerTest.php` | Kiểm tra scrub key nhạy cảm đệ quy & đủ 20 mã sự kiện `AU-01`..`AU-20`. | 2 tests |
| `backend/tests/Feature/Core/PreparedPatientSnapshotTest.php`, `backend/tests/Feature/Bkd/RealServiceIntegrationTest.php` | Tích hợp `PatientSnapshotAdapter` vào quy trình đặt khám bác sĩ/bệnh viện (yêu cầu `RUN_BKD_MYSQL_TESTS=1`). | 14 tests |

**Lệnh chạy nhanh bộ kiểm thử Profile (trong `backend/` với MySQL test DB `medsi_test`):**
```bash
php vendor/bin/phpunit --do-not-cache-result --filter "E15_ChildProfileAndConsentTest|E17_ProfileDeletionPolicyTest|ProfileContactFieldsTest|DataMaskerPrivacyTest|AuditLoggerTest"
```

### 8.2. Hướng dẫn & Tài khoản Test Thủ Công (E15 & E17)

- **Nếu chạy ở môi trường Local mới `db:seed`:**
  - `UserSeeder` tạo sẵn 3 tài khoản bệnh nhân trống (`patient1@medsi.vn`, `patient2@medsi.vn`, `patient3@medsi.vn` / mật khẩu `Patient@123456`), **không** có sẵn 3 hồ sơ cho E17 (`DatabaseSeeder` không chứa seeder profile/booking; lệnh `php artisan medsi:prepare-booking-demo` chỉ tạo 1 hồ sơ mẫu đặt lịch trên `patient1@medsi.vn`).
  - Có thể dùng `patient2@medsi.vn` hoặc `patient3@medsi.vn` (đều chưa có hồ sơ) để test trực tiếp **E15**.

- **Trên môi trường đã Deploy live (`https://main-project-is-207.vercel.app/`):**  
  Đã chuẩn bị sẵn 2 tài khoản riêng để test trực tiếp E15 & E17:
  1. **Tài khoản test E15:** `test.e15.hieu@medsi.vn` / `Password@123` *(0 hồ sơ, 0 booking)*:
     - Đăng nhập → vào **Tài khoản / Hồ Sơ Bệnh Nhân** → bấm **Thêm Hồ Sơ Mới**.
     - Chọn ngày sinh sao cho `< 16` tuổi → quan sát khối **Người giám hộ (bắt buộc dưới 16 tuổi)** tự xuất hiện.
     - Thử bỏ trống thông tin người giám hộ hoặc bỏ tích checkbox đồng ý → form chặn submit và báo lỗi.
     - Nhập đủ họ tên, SĐT, CCCD (`12` số), BHYT (`DN401...`), thông tin giám hộ và tích đồng ý → bấm Lưu → quan sát trên card hồ sơ SĐT/CCCD/BHYT/SĐT giám hộ đều hiển thị ở dạng đã che; bấm **Sửa** (`?mode=edit`) để xác nhận chủ sở hữu thấy lại đủ thông tin gốc.
  2. **Tài khoản test E17:** `test.e17.hieu@medsi.vn` / `Password@123` *(đủ sẵn 3 hồ sơ)*:
     - `E17 - 1. Hồ sơ còn lịch chờ` (gắn booking `confirmed` `BK261202A58UM3`) → bấm **Xóa** → bị chặn, hiện banner `[EX-PRF-06] Hồ sơ đang có lịch khám chờ xử lý, không thể xóa.`
     - `E17 - 2. Hồ sơ đã từng có lịch` (gắn booking `cancelled` `BK261202EXQUGX`) → bấm **Xóa** → thông báo lưu trữ bảo mật thành công (`soft_deleted`, `deleted_at` được gán, có thể gọi `/restore`).
     - `E17 - 3. Hồ sơ chưa từng có lịch` (`0` booking, có consent) → bấm **Xóa** → xóa cứng hoàn toàn khỏi `patient_profiles` (`hard_deleted`), bảng `patient_consents` và `audit_logs` vẫn giữ nguyên bản ghi đối soát.

---

## 9. Câu Hỏi Vấn Đáp / Phản Biện Thường Gặp Khi Bảo Vệ

1. **Tại sao bảng `patient_consents` lại có cột `patient_profile_id` mà không khai báo Foreign Key tới `patient_profiles`?**  
   Vì theo nghiệp vụ E17 kịch bản 3, hồ sơ chưa từng đặt lịch phải được **xóa cứng (`forceDelete`)**, nhưng đồng thời bằng chứng đồng ý điều khoản (`patient_consents`) vẫn phải giữ lại để truy vết pháp lý. Nếu dùng `ON DELETE CASCADE` thì bằng chứng bị mất; còn `ON DELETE RESTRICT` lại khiến câu lệnh xóa cứng lỗi khóa ngoại.

2. **Chủ sở hữu bấm Sửa thấy được CCCD/BHYT/SĐT gốc qua `?mode=edit`, vậy nếu người dùng khác hoặc bác sĩ tự thêm `?mode=edit` vào URL thì có lộ dữ liệu gốc không?**  
   **Không.** Đầu tiên `PatientProfilePolicy::view()` chặn người dùng khác bằng HTTP `403`. Thứ hai, ngay cả bác sĩ có lịch khám với bệnh nhân đó (được Policy cho phép `200`), trong `PatientProfileResource` biến `$isOwnerForEdit` kiểm tra nghiêm ngặt `$request->user()?->id === $this->user_id`, nên bác sĩ truyền `?mode=edit` vẫn chỉ nhận chuỗi đã che và không có 7 trường liên hệ.

3. **Làm sao đảm bảo không thể tạo vượt quá 10 hồ sơ khi user bấm gửi 2 request song song (race condition)?**  
   `PatientProfileService` bọc thao tác tạo và khôi phục hồ sơ trong `DB::transaction`, khóa bi quan dòng chủ tài khoản bằng `User::query()->whereKey($user->id)->lockForUpdate()->firstOrFail()` trước khi đếm số lượng hồ sơ hiện có và xử lý `is_default`. Nhờ vậy hai request đồng thời trên cùng một user sẽ xếp hàng tuần tự tại DB.

4. **Khi hồ sơ bị sửa hoặc xóa, thông tin trên các lịch khám cũ của bệnh nhân có bị đổi theo không?**  
   **Không.** Mỗi lịch khám đều lưu một bản sao JSON bất biến `bookings.patient_snapshot` được trích xuất ngay tại thời điểm đặt lịch thông qua `PatientSnapshotAdapter` → `makePatientSnapshot()` (chỉ giữ 10 trường cốt lõi đã che định danh).

5. **Tại sao lại lưu danh mục tỉnh/huyện/xã cũ (trước 07/2025) thành JSON offline trong `backend/resources/data/vn-addresses-legacy.json` mà không gọi API bên thứ ba lúc tạo hồ sơ?**  
   Để hệ thống tự chủ, không phụ thuộc mạng ngoài hay bị chậm/sập khi người dùng nhập form, không rò rỉ dữ liệu người dùng ra dịch vụ ngoài, và cho phép backend `ProfileContactFields` kiểm tra chặt tính hợp lệ cha-con (tỉnh → huyện → xã) đồng bộ với frontend.
