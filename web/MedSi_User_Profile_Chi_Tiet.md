# Giải Thích Chi Tiết Phân Hệ User Profile (Hồ Sơ Bệnh Nhân) — Dự Án MedSi

> **Phạm vi tài liệu:** Giải thích cặn kẽ toàn bộ kiến trúc, CSDL, API, phân quyền, nghiệp vụ E15/E17, bảo mật che dữ liệu, giao diện React và kiểm thử của phân hệ **Quản lý Hồ sơ Bệnh nhân (`patient_profiles` & `patient_consents`)**.  
> **Đối chiếu mã nguồn & Neo dòng code:** Toàn bộ liên kết GitHub trong tài liệu trỏ cố định về kho [`th4nhc0n999/Main-Project-IS207`](https://github.com/th4nhc0n999/Main-Project-IS207/tree/7d8a792) tại commit `7d8a792` (nhánh `main` ngày `06/12/2026`, đã hợp nhất đầy đủ Sprint 4, PR #55–#58 và Schema v1.2) để số dòng `#L...` luôn chính xác.  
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

Trong MedSi, một **tài khoản đăng nhập (`users`)** có thể tạo và quản lý tối đa **10 hồ sơ người đi khám (`patient_profiles`)** cho bản thân và người thân (cha, mẹ, con, vợ, chồng, khác). Khi đặt lịch khám bác sĩ hoặc bệnh viện, dữ liệu từ hồ sơ được **đóng băng thành bản sao đã che (`patient_snapshot`)** gắn trực tiếp vào đơn đặt lịch (`bookings`), giúp lịch sử khám bất biến dù sau này hồ sơ gốc bị sửa hay xóa.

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

| Tầng | Tệp tin & Vị trí dòng | Vai trò chính |
|---|---|---|
| **Database (v1.1)** | [`2026_11_03_000002_create_medsi_profile_catalog_slot_tables.php#L12-L44`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/database/migrations/2026_11_03_000002_create_medsi_profile_catalog_slot_tables.php#L12-L44) | Tạo bảng `patient_profiles` (16 cột nền) và `patient_consents`. |
| **Database (v1.2)** | [`2026_12_05_000001_add_patient_profile_contact_fields.php#L11-L19`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/database/migrations/2026_12_05_000001_add_patient_profile_contact_fields.php#L11-L19) | Bổ sung 7 cột liên hệ/địa chỉ tùy chọn (`province`..`email`). |
| **Database (Audit)** | [`2026_11_03_000003_create_medsi_booking_and_finance_tables.php#L121-L135`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/database/migrations/2026_11_03_000003_create_medsi_booking_and_finance_tables.php#L121-L135) | Tạo bảng `audit_logs` lưu vết kiểm toán bất biến. |
| **Model Profile** | [`PatientProfile.php#L12-L84`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Models/PatientProfile.php#L12-L84) | `$hidden` (11 trường), `SoftDeletes`, quan hệ `bookings`/`consents`, `makePatientSnapshot()`. |
| **Model Consent** | [`PatientConsent.php#L9-L47`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Models/PatientConsent.php#L9-L47) | Lưu bằng chứng đồng ý, quan hệ `profile()->withTrashed()`. |
| **Validation (Tạo)** | [`StorePatientProfileRequest.php#L10-L98`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Requests/Profile/StorePatientProfileRequest.php#L10-L98) | Validate tạo mới, kiểm tra tuổi `< 16` (giám hộ) và `consent_agreed`. |
| **Validation (Sửa)** | [`UpdatePatientProfileRequest.php#L9-L75`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Requests/Profile/UpdatePatientProfileRequest.php#L9-L75) | Validate cập nhật từng phần, giữ nguyên rule giám hộ và unique CCCD. |
| **Validation (Địa chỉ)** | [`ProfileContactFields.php#L8-L43`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Requests/Profile/ProfileContactFields.php#L8-L43) | Trait kiểm tra 7 trường liên hệ & phân cấp 3 cấp Tỉnh → Huyện → Xã. |
| **Address Catalog** | [`ProfileAddressCatalog.php#L5-L27`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Support/ProfileAddressCatalog.php#L5-L27) | Đọc offline [`vn-addresses-legacy.json`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/resources/data/vn-addresses-legacy.json) (63 tỉnh trước 07/2025). |
| **Policy (RBAC)** | [`PatientProfilePolicy.php#L10-L42`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Policies/PatientProfilePolicy.php#L10-L42) | Kiểm soát quyền `view`, `create`, `update`, `delete` theo role & `UserStatus::ACTIVE`. |
| **Controller** | [`PatientProfileController.php#L15-L119`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Controllers/Api/PatientProfileController.php#L15-L119) | Tiếp nhận 7 action CRUD/restore/revoke-consent, trả Resource hoặc JSON. |
| **Service** | [`PatientProfileService.php#L15-L217`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L15-L217) | Transaction, `lockForUpdate()`, logic 10 hồ sơ/mặc định, consent, xóa 3 kịch bản E17, restore, audit. |
| **Masking & Resource** | [`DataMasker.php#L5-L57`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Support/DataMasker.php#L5-L57) · [`PatientProfileResource.php#L9-L43`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Resources/PatientProfileResource.php#L9-L43) | Che SĐT, CCCD, BHYT theo `BR-AUTH-14`; chỉ mở bản gốc cho chính chủ khi `?mode=edit`. |
| **Exception (EX-PRF-06)** | [`ProfileDeletionBlockedException.php#L8-L34`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Exceptions/Profile/ProfileDeletionBlockedException.php#L8-L34) | Render HTTP `400` kèm `error_code: "EX-PRF-06"` khi chặn xóa hồ sơ có lịch chờ. |
| **Snapshot Adapter** | [`PatientSnapshotAdapter.php#L11-L57`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/Bkd/Adapters/PatientSnapshotAdapter.php#L11-L57) | Chuẩn hóa snapshot từ `makePatientSnapshot()` sang hợp đồng `PatientSnapshot` cho BKD. |
| **Frontend React** | [`profileApi.js`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/api/profileApi.js#L1-L14) · [`ProfileModal.jsx`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/components/ProfileModal.jsx#L1-L97) · [`MyBookingsPage.jsx`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/pages/MyBookingsPage.jsx#L151-L216) | Giao diện tạo/sửa/xóa hồ sơ, load danh mục địa chỉ, tự hiện khối giám hộ `< 16`, banner `[EX-PRF-06]`. |

---

## 2. Thiết Kế Cơ Sở Dữ Liệu (Schema v1.2)

### 2.1. Bảng `patient_profiles` (23 cột)

- Định nghĩa schema vật lý tại [`docs/medsi_schema_v1.2.sql#L38-L66`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/docs/medsi_schema_v1.2.sql#L38-L66).
- Khởi tạo 16 cột gốc trong [`2026_11_03_000002_create_medsi_profile_catalog_slot_tables.php#L12-L30`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/database/migrations/2026_11_03_000002_create_medsi_profile_catalog_slot_tables.php#L12-L30) và bổ sung 7 cột liên hệ ở [`2026_12_05_000001_add_patient_profile_contact_fields.php#L11-L19`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/database/migrations/2026_12_05_000001_add_patient_profile_contact_fields.php#L11-L19):

| Nhóm cột | Tên cột | Kiểu dữ liệu | Nguồn Migration / Ràng buộc |
|---|---|---|---|
| **Khóa & Chủ sở hữu** | `id`, `user_id` | `BIGINT UNSIGNED` | FK `user_id` → `users.id` (`restrictOnDelete`, [`L13-L14`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/database/migrations/2026_11_03_000002_create_medsi_profile_catalog_slot_tables.php#L13-L14)) |
| **Thông tin cốt lõi** | `full_name`, `dob`, `gender`, `relationship` | `VARCHAR(150)`, `DATE`, `ENUM('male','female','other')`, `VARCHAR(50)` | [`L15-L19`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/database/migrations/2026_11_03_000002_create_medsi_profile_catalog_slot_tables.php#L15-L19) |
| **Định danh & SĐT** | `phone`, `identity_card_number`, `health_insurance_code` | `VARCHAR(20) NULL` | Unique `(user_id, identity_card_number)` (`uq_profile_user_cccd`, [`L18-L28`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/database/migrations/2026_11_03_000002_create_medsi_profile_catalog_slot_tables.php#L18-L28)) |
| **Giám hộ (E15)** | `guardian_name`, `guardian_phone`, `guardian_relationship` | `VARCHAR(150/20/50) NULL` | Bắt buộc ở Request khi `< 16` tuổi ([`L22-L24`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/database/migrations/2026_11_03_000002_create_medsi_profile_catalog_slot_tables.php#L22-L24)) |
| **Liên hệ v1.2** | `province`, `district`, `ward`, `address`, `ethnicity`, `occupation`, `email` | `VARCHAR(150/500/100/254) NULL` | Toàn bộ đều nullable ([`2026_12_05_000001#L12-L18`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/database/migrations/2026_12_05_000001_add_patient_profile_contact_fields.php#L12-L18)) |
| **Mặc định & Xóa mềm** | `is_default`, `deleted_at`, `created_at`, `updated_at` | `BOOLEAN`, `TIMESTAMP NULL` | Index `(user_id, deleted_at)` (`ix_profile_user`, [`L25-L29`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/database/migrations/2026_11_03_000002_create_medsi_profile_catalog_slot_tables.php#L25-L29)) |

**Điểm thiết kế quan trọng:**
- **Nhiều trẻ em không có CCCD không bị đụng `UNIQUE`:** Chỉ mục [`uq_profile_user_cccd`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/database/migrations/2026_11_03_000002_create_medsi_profile_catalog_slot_tables.php#L28) trong MySQL InnoDB cho phép nhiều bản ghi cùng `user_id` có `identity_card_number = NULL`.
- **Truy vấn nhanh hồ sơ đang sống:** Index [`ix_profile_user`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/database/migrations/2026_11_03_000002_create_medsi_profile_catalog_slot_tables.php#L29) hỗ trợ trực tiếp câu query `$user->patientProfiles()->count()` trong [`PatientProfileService.php#L48`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L48).

### 2.2. Bảng `patient_consents` (Bằng chứng đồng ý xử lý dữ liệu)

- Migration: [`2026_11_03_000002_create_medsi_profile_catalog_slot_tables.php#L32-L44`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/database/migrations/2026_11_03_000002_create_medsi_profile_catalog_slot_tables.php#L32-L44) · Schema SQL: [`docs/medsi_schema_v1.2.sql#L69-L84`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/docs/medsi_schema_v1.2.sql#L69-L84).
- **Tại sao cố ý KHÔNG đặt Foreign Key cứng lên `patient_profile_id`?**  
  Nhìn dòng [`L35` và `L43`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/database/migrations/2026_11_03_000002_create_medsi_profile_catalog_slot_tables.php#L35-L43): cột `patient_profile_id` chỉ là `unsignedBigInteger` kèm `index('patient_profile_id', 'ix_consent_profile')` (không `->constrained()`). Trong Model [`PatientConsent.php#L43-L46`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Models/PatientConsent.php#L43-L46), quan hệ `profile()` dùng `->withTrashed()`. Lý do: khi hồ sơ chưa có lịch sử khám bị **xóa cứng** trong [`PatientProfileService.php#L151`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L151), dòng hồ sơ bị xóa nhưng bằng chứng đồng thuận (`is_agreed`, `agreed_at`, `ip_address`, `user_agent`, `revoked_at`) vẫn tồn tại vĩnh viễn để đối soát.

### 2.3. Bảng `audit_logs` (Nhật ký kiểm toán bất biến — Append-only)

- Migration: [`2026_11_03_000003_create_medsi_booking_and_finance_tables.php#L121-L135`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/database/migrations/2026_11_03_000003_create_medsi_booking_and_finance_tables.php#L121-L135) · Schema SQL: [`docs/medsi_schema_v1.2.sql#L336-L354`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/docs/medsi_schema_v1.2.sql#L336-L354).
- Chống sửa/xóa log ở cả **2 tầng**:
  - **Tầng Eloquent:** [`AuditLog.php#L40-L62`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Models/AuditLog.php#L40-L62) & [`AppendOnlyBuilder.php#L8-L44`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Models/Builders/AppendOnlyBuilder.php#L8-L44) ném `LogicException` nếu gọi `update`, `delete`, `upsert`, `truncate`.
  - **Tầng MySQL Trigger:** [`audit_append_only.sql#L7-L16`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/database/security/audit_append_only.sql#L7-L16) chặn `BEFORE UPDATE` và `BEFORE DELETE` trên bảng `audit_logs`.

---

## 3. Danh Sách API Endpoints & Ma Trận Phân Quyền (RBAC)

### 3.1. Bảng 8 Endpoints

Định nghĩa tại [`backend/routes/api.php#L39-L43`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/routes/api.php#L39-L43) và [`backend/routes/api.php#L71-L82`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/routes/api.php#L71-L82):

| Method & URI | Middleware / Controller | Chức năng | HTTP Status chính |
|---|---|---|---|
| `GET /api/profile-options` | `throttle:120,1` ([`api.php#L39-L43`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/routes/api.php#L39-L43)) | Trả `provinces`, `districts`, `wards` (lọc theo `?province=&district=`) & `guardian_age_threshold` (`16`). Không chứa PII. | `200`, `422` |
| `GET /api/patient-profiles` | `auth:sanctum`, `active` → [`index()` (`L24-L29`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Controllers/Api/PatientProfileController.php#L24-L29) | Danh sách hồ sơ chưa xóa của user (`is_default DESC, id DESC`), đã che trường nhạy cảm. | `200`, `401`, `403` |
| `POST /api/patient-profiles` | `auth:sanctum`, `active` → [`store()` (`L46-L58`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Controllers/Api/PatientProfileController.php#L46-L58) | Tạo hồ sơ mới + 1 dòng `patient_consents` + `AU-06`/`AU-09`. Hỗ trợ `?mode=edit` để trả ngay giá trị gốc về form. | `201`, `422`, `403` |
| `GET /api/patient-profiles/{patient_profile}` | `auth:sanctum`, `active` → [`show()` (`L34-L41`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Controllers/Api/PatientProfileController.php#L34-L41) | Xem chi tiết 1 hồ sơ. Che mặc định; chỉ hiện bản gốc + 7 field contact cho chính chủ khi `?mode=edit` / `for_edit`. | `200`, `403`, `404` |
| `PUT/PATCH /api/patient-profiles/{patient_profile}` | `auth:sanctum`, `active` → [`update()` (`L63-L68`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Controllers/Api/PatientProfileController.php#L63-L68) | Cập nhật hồ sơ (partial validation + địa chỉ + giám hộ nếu `< 16`), ghi `AU-07`. | `200`, `422`, `403`, `404` |
| `DELETE /api/patient-profiles/{patient_profile}` | `auth:sanctum`, `active` → [`destroy()` (`L73-L86`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Controllers/Api/PatientProfileController.php#L73-L86) | Xóa 3 kịch bản E17: chặn `EX-PRF-06` / xóa mềm / xóa cứng; ghi `AU-08` khi xóa thành công. | `200`, `400`, `403`, `404` |
| `POST /api/patient-profiles/{id}/restore` | `auth:sanctum`, `active` → [`restore()` (`L91-L100`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Controllers/Api/PatientProfileController.php#L91-L100) | Khôi phục hồ sơ đã xóa mềm của chính user (`onlyTrashed()->where('user_id', ...)`), ghi `AU-07` (`restore`). | `200`, `404`, `422` |
| `POST /api/patient-profiles/{patient_profile}/revoke-consent` | `auth:sanctum`, `active` → [`revokeConsent()` (`L105-L118`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Controllers/Api/PatientProfileController.php#L105-L118) | Ghi `revoked_at = now()` trên consent hiệu lực gần nhất (chỉ chính chủ), ghi `AU-09`. | `200`, `403`, `404` |

### 3.2. Cơ chế kiểm soát quyền (`EnsureUserActive` & `PatientProfilePolicy`)

1. **Middleware `active`** ([`EnsureUserActive.php#L17-L60`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Middleware/EnsureUserActive.php#L17-L60)): Chặn mọi user có trạng thái `pending` (`L28-L39`), `locked` (`L41-L49`) hoặc `disabled` (`L52-L57`) trước khi vào các route `patient-profiles` ([`api.php#L71`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/routes/api.php#L71)).
2. **Xem chi tiết (`view`)** ([`PatientProfilePolicy.php#L12-L26`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Policies/PatientProfilePolicy.php#L12-L26), gọi tại [`PatientProfileController.php#L36`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Controllers/Api/PatientProfileController.php#L36)):
   - `admin`: cho phép xem (`L17-L19`).
   - `patient`: chỉ cho phép nếu `$profile->user_id === $user->id` (`L20-L22`), user khác nhận HTTP `403`.
   - `doctor`: chỉ cho phép nếu có booking (`bookings JOIN doctors`) gắn `patient_profile_id = $profile->id` với `doctors.user_id = $user->id` (`L24-L25`); bác sĩ không có ca khám nhận `403`. Đặc biệt, ngay cả khi bác sĩ có ca khám và cố truyền `?mode=edit`, [`PatientProfileResource.php#L17-L18`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Resources/PatientProfileResource.php#L17-L18) vẫn trả bản **đã che** vì `$request->user()?->id === $this->user_id` là `false`.
   - `staff`: Policy trả `false` → HTTP `403`.
3. **Tạo (`create`), Sửa (`update`), Xóa (`delete`)** ([`PatientProfilePolicy.php#L28-L41`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Policies/PatientProfilePolicy.php#L28-L41)):
   - `create`: chỉ `patient` hoặc `admin` đang `active` (kiểm tra trong [`StorePatientProfileRequest.php#L24-L27`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Requests/Profile/StorePatientProfileRequest.php#L24-L27)).
   - `update` & `delete`: chỉ `admin` hoặc chính chủ (`$profile->user_id === $user->id`) (kiểm tra tại [`UpdatePatientProfileRequest.php#L13-L18`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Requests/Profile/UpdatePatientProfileRequest.php#L13-L18) và [`PatientProfileController.php#L75`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Controllers/Api/PatientProfileController.php#L75)).
4. **Khôi phục (`restore`) & Rút đồng ý (`revokeConsent`)**:
   - `restoreProfile()` lọc trực tiếp `where('user_id', $user->id)` tại [`PatientProfileService.php#L180`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L180) nên user khác gửi yêu cầu nhận `404` (không làm lộ sự tồn tại ID hồ sơ).
   - `revokeConsent()` kiểm tra sở hữu tại [`PatientProfileController.php#L107-L109`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Controllers/Api/PatientProfileController.php#L107-L109) → user khác nhận `403`.

---

## 4. Quy Tắc Nghiệp Vụ & Validation Chi Tiết

### 4.1. Luồng E15 — Hồ sơ trẻ em dưới 16 tuổi & Bằng chứng đồng thuận

1. **Tính ngưỡng `< 16` tuổi chính xác đến từng ngày:**
   - Ngưỡng cấu hình nằm ở [`backend/config/medsi.php#L20`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/config/medsi.php#L20) (`'guardian_age_threshold' => 16`).
   - Backend tính bằng `Carbon::parse($dob)->age < $threshold` ở [`StorePatientProfileRequest.php#L32-L41`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Requests/Profile/StorePatientProfileRequest.php#L32-L41): người sinh đúng 16 năm trước hôm nay có `age === 16` (không cần giám hộ), nhưng 15 tuổi 364 ngày có `age === 15` (vẫn bắt buộc giám hộ).
   - Khi cập nhật (`PUT`), [`UpdatePatientProfileRequest.php#L26-L34`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Requests/Profile/UpdatePatientProfileRequest.php#L26-L34) fallback lấy `$profile->dob` hiện tại nếu payload không gửi `dob`, chống lách rule giám hộ khi sửa hồ sơ trẻ em.
   - Frontend kiểm tra tương ứng theo giờ Việt Nam (`Asia/Ho_Chi_Minh`) tại [`ProfileModal.jsx#L9-L10` và `L28-L29`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/components/ProfileModal.jsx#L9-L29).
2. **3 trường bắt buộc khi `< 16` tuổi (`Rule::requiredIf($isChild)`):**
   - `guardian_name` (`max:150`), `guardian_phone` (regex VN `^(0[3|5|7|8|9])[0-9]{8}$`), `guardian_relationship` (`max:50`): [`StorePatientProfileRequest.php#L61-L79`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Requests/Profile/StorePatientProfileRequest.php#L61-L79) và thông báo lỗi tiếng Việt tại [`L86-L91`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Requests/Profile/StorePatientProfileRequest.php#L86-L91).
3. **Bắt buộc đồng ý (`consent_agreed`) & Rút đồng ý (`revokeConsent`):**
   - Khi tạo mới: `'consent_agreed' => ['required', 'accepted']` ([`StorePatientProfileRequest.php#L82`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Requests/Profile/StorePatientProfileRequest.php#L82)). Nếu gửi `false` hoặc thiếu → HTTP `422`.
   - Service tạo đúng 1 bản ghi `PatientConsent` kèm `policy_version`, `agreed_at`, `ip_address`, `user_agent` tại [`PatientProfileService.php#L80-L88`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L80-L88).
   - Khi rút đồng ý: [`PatientProfileService.php#L193-L208`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L193-L208) chỉ cập nhật `revoked_at = now()` (không xóa bản ghi) và ghi audit `AU-09`.

### 4.2. Giới hạn 10 hồ sơ, `is_default` & Chống Race Condition (`lockForUpdate`)

- **Giới hạn tối đa (`max_profiles_per_user = 10`):** cấu hình tại [`medsi.php#L18`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/config/medsi.php#L18); được kiểm tra trong cả [`createProfile()` (`L47-L54`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L47-L54) và [`restoreProfile()` (`L177-L179`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L177-L179) → ném `ValidationException` tại key `profile_limit`.
- **Quy tắc duy nhất 1 hồ sơ mặc định (`is_default`):**
  - Hồ sơ đầu tiên (`$currentCount === 0`) tự động thành mặc định, hoặc nếu user chọn `is_default = true` thì reset các hồ sơ khác về `false` tại [`PatientProfileService.php#L56-L62`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L56-L62) và [`L110-L114`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L110-L114).
  - Khi khôi phục (`restoreProfile`), nếu user chưa có hồ sơ active nào là mặc định thì tự đặt lại `is_default = true` tại [`L181`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L181).
- **Khóa dòng `users` chống Race Condition:** Cả [`createProfile()` (`L46`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L46), [`updateProfile()` (`L109`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L109) và [`restoreProfile()` (`L176`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L176) đều chạy trong `DB::transaction` và khóa bi quan `User::query()->whereKey(...)->lockForUpdate()->firstOrFail()`, ngăn 2 request song song cùng vượt giới hạn 10 hoặc tạo 2 mặc định.

### 4.3. Validation các trường chuẩn & Địa chỉ 3 cấp offline (`ProfileContactFields`)

- **Các trường cơ bản** ([`StorePatientProfileRequest.php#L14-L58`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Requests/Profile/StorePatientProfileRequest.php#L14-L58)):
  - `dob`: `date`, `before_or_equal:today` (`L46` — chặn ngày sinh tương lai).
  - `phone`: `nullable`, regex `^(0[3|5|7|8|9])[0-9]{8}$` (`L48`).
  - `relationship`: thuộc đúng 7 giá trị `ALLOWED_RELATIONSHIPS` (`L14-L22`, `L49`).
  - `identity_card_number`: `nullable`, `regex:/^[0-9]{9,12}$/`, unique theo `user_id` với `whereNull('deleted_at')` (`L50-L57`, hoặc ignore chính nó khi sửa tại [`UpdatePatientProfileRequest.php#L43-L52`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Requests/Profile/UpdatePatientProfileRequest.php#L43-L52)).
- **7 trường liên hệ v1.2 & Kiểm tra 3 cấp Tỉnh → Huyện → Xã** ([`ProfileContactFields.php#L10-L42`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Requests/Profile/ProfileContactFields.php#L10-L42)):
  - `contactRules()` (`L10-L21`) kiểm tra độ dài và `email:rfc`.
  - `withValidator()` (`L23-L42`) đọc danh mục offline từ [`ProfileAddressCatalog::options()` (`L14-L26`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Support/ProfileAddressCatalog.php#L14-L26) (nạp từ [`vn-addresses-legacy.json`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/resources/data/vn-addresses-legacy.json)). Khi `PUT` một phần, dòng `L30-L32` fallback lấy giá trị `province`/`district`/`ward` cũ trong DB nếu client không gửi lên; do đó nếu đổi tỉnh mà quên gửi `district: null, ward: null`, API sẽ báo 422 `Quận/huyện không thuộc tỉnh/thành đã chọn`.

---

## 5. Bảo Mật Dữ Liệu Nhạy Cảm, Data Masking, Snapshot & Audit Log

### Lớp 1: Ẩn mặc định tại Eloquent Model (`$hidden`)
[`PatientProfile.php#L18-L19`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Models/PatientProfile.php#L18-L19) ẩn trực tiếp 11 trường nhạy cảm/liên hệ (`identity_card_number`, `health_insurance_code`, `phone`, `guardian_phone`, `province`, `district`, `ward`, `address`, `ethnicity`, `occupation`, `email`) khỏi mọi phép serialize `toArray()`/`toJson()`.

### Lớp 2: Hàm Che Mờ `DataMasker` (chuẩn `BR-AUTH-14`)

| Trường | Hàm & Dòng code | Quy tắc | Ví dụ thực tế |
|---|---|---|---|
| **Số điện thoại** (`phone`, `guardian_phone`) | [`DataMasker::maskPhone()` (`L10-L18`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Support/DataMasker.php#L10-L18) | Giữ **3 số cuối**, che phần đầu bằng `*` (nếu dài `<= 3` thì che hết). | `0912345678` → `*******678` |
| **CCCD / CMND** (`identity_card_number`) | [`DataMasker::maskIdentityCard()` (`L23-L35`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Support/DataMasker.php#L23-L35) | Giữ **3 ký tự đầu + 3 ký tự cuối**, che phần giữa bằng `*` (nếu `<= 6` thì che hết). | `001099123456` → `001******456` |
| **Mã thẻ BHYT** (`health_insurance_code`) | [`DataMasker::maskHealthInsurance()` (`L41-L56`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Support/DataMasker.php#L41-L56) | Giữ tối đa **5 ký tự đầu + 2 ký tự cuối**, chèn `*****` ở giữa (nếu `<= 6` thì che hết). | `DN4010123456789` → `DN401*****89` |

### Lớp 3: Phân tách chế độ đọc thường vs `?mode=edit` trong `PatientProfileResource`
Tại [`PatientProfileResource.php#L17-L38`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Resources/PatientProfileResource.php#L17-L38):
- Cờ `$isOwnerForEdit` chỉ bật `true` khi thỏa mãn **đồng thời**: `$request->user()?->id === $this->user_id` **VÀ** (`mode === 'edit'` hoặc `for_edit` là truthy) (`L17-L18`).
- Khi `true`: trả SĐT/CCCD/BHYT/`guardian_phone` gốc (`L27-L31`) **và** bung thêm 7 trường `province`..`email` (`L34-L38`) để điền form sửa.
- Khi `false` (đọc danh sách, đọc chi tiết không `mode=edit`, hoặc bác sĩ/admin đọc hộ): toàn bộ 4 trường định danh/SĐT bị `DataMasker` che và 7 trường liên hệ hoàn toàn biến mất khỏi JSON trả về.

### Lớp 4: Đóng băng Snapshot khi Đặt lịch (`makePatientSnapshot` & `PatientSnapshotAdapter`)
- Phương thức [`PatientProfile::makePatientSnapshot()` (`L67-L83`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Models/PatientProfile.php#L67-L83) (được bọc qua [`PatientProfileService::makePatientSnapshot()` (`L213-L216`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L213-L216)) tạo mảng thông tin đã che của bệnh nhân.
- Luồng đặt lịch ([`DoctorBookingService.php#L59`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/Bkd/DoctorBookingService.php#L59) và [`BookingStateMachine.php#L236-L237`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/BookingStateMachine.php#L236-L237)) gọi qua hợp đồng [`PatientSnapshot`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Contracts/Bkd/PatientSnapshot.php#L5-L8) → cài đặt bởi [`PatientSnapshotAdapter::makePatientSnapshot()` (`L15-L51`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/Bkd/Adapters/PatientSnapshotAdapter.php#L15-L51):
  - `L21-L24`: dùng `array_intersect_key` chỉ giữ đúng 10 trường bệnh nhân (bỏ `profile_id`, `captured_at` và không đưa 7 trường contact vào `bookings.patient_snapshot`).
  - `L41-L47`: che chặt thêm qua `SensitiveData::isMaskedIdentifier` trước khi lưu JSON bất biến.

### Lớp 5: Nhật ký kiểm toán tối giản PII (`AU-06`–`AU-09`)

| Mã Audit & Nguồn Enum | Thao tác & Dòng Service gọi log | Dữ liệu ghi vào `audit_logs.changes` |
|---|---|---|
| **`AU-06`** ([`AuditEvent.php#L12`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Enums/AuditEvent.php#L12)) | Tạo hồ sơ — [`PatientProfileService.php#L90-L95`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L90-L95) | `profile_id`, `relationship`, `is_default`, `has_guardian` *(không ghi `full_name`, `dob`, SĐT, CCCD, BHYT)* |
| **`AU-07`** ([`AuditEvent.php#L13`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Enums/AuditEvent.php#L13)) | Cập nhật — [`PatientProfileService.php#L117-L120`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L117-L120) | `profile_id`, `updated_fields` (`array_keys($data)` — chỉ ghi tên trường, không ghi giá trị mới) |
| **`AU-07`** ([`AuditEvent.php#L13`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Enums/AuditEvent.php#L13)) | Khôi phục — [`PatientProfileService.php#L184`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L184) | `action_type: "restore"` |
| **`AU-08`** ([`AuditEvent.php#L14`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Enums/AuditEvent.php#L14)) | Xóa hồ sơ — [`PatientProfileService.php#L156-L159`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L156-L159) | `profile_id`, `action_type: "archive"` (xóa mềm) hoặc `"delete"` (xóa cứng) |
| **`AU-09`** ([`AuditEvent.php#L15`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Enums/AuditEvent.php#L15)) | Đồng ý / Rút đồng ý — [`L96-L97`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L96-L97) & [`L203-L204`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L203-L204) | `profile_id`, `policy_version`, `is_agreed: true` hoặc `false` |

Ngoài ra, [`AuditLogger::sanitizeData()` (`L105-L148`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/AuditLogger.php#L105-L148) và [`sanitizeText()` (`L150-L156`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/AuditLogger.php#L150-L156) quét đệ quy [`SENSITIVE_KEYS` (`L16-L35`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/AuditLogger.php#L16-L35) (`phone` tự khớp luôn `guardian_phone`) và che mọi chuỗi 12 số / JWT nếu chẳng may lọt vào log.

---

## 6. Chính Sách Xóa Hồ Sơ 3 Kịch Bản (E17) & Khôi Phục

Hàm [`PatientProfileService::deleteProfile()` (`L132-L168`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L132-L168) chạy trong `DB::transaction`, gọi `PatientProfile::query()->lockForUpdate()->findOrFail($profile->id)` ở [`L135`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L135) và rẽ nhánh:

```mermaid
flowchart TD
    Req(["DELETE /api/patient-profiles/{id}"]) --> Auth{"Policy delete & ton tai?"}
    Auth -->|"Khac user / khong active"| Err403["HTTP 403 Unauthorized"]
    Auth -->|"Da xoa truoc do"| Err404["HTTP 404 Not Found"]
    Auth -->|"Hop le (lockForUpdate L135)"| CheckActive{"Co booking thuoc BLOCKING_BOOKING_STATUSES (L22-27)?"}
    CheckActive -->|"pending_payment, pending_approval, confirmed, checked_in"| Block["HTTP 400: EX-PRF-06 (L142-147, khong ghi AU-08)"]
    CheckActive -->|"Khong"| CheckHist{"bookings()->exists() (L150)?"}
    CheckHist -->|"Co (completed, cancelled, expired, rejected, no_show)"| SoftDel["Soft Delete (L151): set deleted_at -> soft_deleted + AU-08 archive"]
    CheckHist -->|"Khong (0 bookings)"| HardDel["Force Delete (L151): xoa khoi patient_profiles -> hard_deleted + AU-08 delete (giu consent)"]
    SoftDel -->|"POST /restore"| Restore["restoreProfile (L173-188): deleted_at = NULL + AU-07 restore"]
```

### Bảng đối chiếu 3 kịch bản E17

| Kịch bản | Điều kiện & Dòng code kiểm tra | Hành động & Phản hồi | Dữ liệu bảo lưu / Audit |
|---|---|---|---|
| **1. Có lịch đang chờ** | Tồn tại booking thuộc [`BLOCKING_BOOKING_STATUSES` (`L22-L27`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L22-L27): `pending_payment`, `pending_approval`, `confirmed`, `checked_in` (kiểm tra ở [`L138-L147`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L138-L147)). | Ném [`ProfileDeletionBlockedException` (`L12-L33`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Exceptions/Profile/ProfileDeletionBlockedException.php#L12-L33) → HTTP `400`, `success: false`, `error_code: "EX-PRF-06"`. | Không xóa, không ghi `AU-08`. |
| **2. Đã từng có lịch sử** | Không còn lịch chờ, nhưng `$profile->bookings()->exists()` ở [`L150`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L150) là `true` (`completed`, `cancelled`, `expired`, ...). | Gọi `$profile->delete()` ([`L151`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L151)) → gán `deleted_at`; trả HTTP `200`, `action: "soft_deleted"`. Xóa lần 2 trả `404`. | Ghi `AU-08` (`action_type: "archive"` tại [`L156-L159`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L156-L159)). Khôi phục qua [`restoreProfile()` (`L173-L188`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L173-L188) → ghi `AU-07` `restore`. |
| **3. Chưa từng đặt lịch** | `0` booking gắn với `patient_profile_id` (`$archive === false` tại [`L150`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L150)). | Gọi `$profile->forceDelete()` ([`L151`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L151)) → xóa vĩnh viễn khỏi `patient_profiles`; trả HTTP `200`, `action: "hard_deleted"`. Xóa lần 2 trả `404`. | Ghi `AU-08` (`action_type: "delete"`). **Giữ nguyên** mọi dòng `patient_consents` và `audit_logs` để đối soát. |

---

## 7. Kiến Trúc & Luồng Frontend React

1. **API Client ([`profileApi.js#L1-L14`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/api/profileApi.js#L1-L14)):**
   - `fetchPatientProfiles` ([`L6`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/api/profileApi.js#L6)) gọi `GET /patient-profiles` (nhận bản đã che).
   - `createPatientProfile` ([`L7`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/api/profileApi.js#L7)) và `updatePatientProfile` ([`L8`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/api/profileApi.js#L8)) kèm `{params:{mode:'edit'}}` để state ngay sau khi lưu không bị ghi đè thành `***`.
   - `fetchEditableProfile` ([`L14`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/api/profileApi.js#L14)) gọi `GET /patient-profiles/${id}?mode=edit` trước khi mở form chỉnh sửa.
   - `deletePatientProfile` ([`L9`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/api/profileApi.js#L9)) gọi `DELETE /patient-profiles/${id}`.

2. **Modal Thống Nhất ([`ProfileModal.jsx#L1-L97`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/components/ProfileModal.jsx#L1-L97)):**
   - **Guard vai trò & trạng thái** ([`L12-L16`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/components/ProfileModal.jsx#L12-L16)): chỉ render khi `!loading && user?.status === 'active' && ['patient','admin'].includes(user.role)`.
   - **Dùng chung tại 4 điểm vào:**
     - [`MyBookingsPage.jsx#L964`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/pages/MyBookingsPage.jsx#L964) (Tab *Hồ Sơ Bệnh Nhân*)
     - [`AppointmentPreview.jsx#L505-L521`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/pages/AppointmentPreview.jsx#L505-L521) (đặt lịch bác sĩ)
     - [`HospitalBookingPage.jsx#L835-L850`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/pages/HospitalBookingPage.jsx#L835-L850) (đặt lịch bệnh viện)
     - [`ProfileCreator.jsx#L5-L12`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/components/ProfileCreator.jsx#L5-L12) (nhúng tại [`BookingConfirmPage.jsx#L129`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/pages/BookingConfirmPage.jsx#L129))
   - **Nạp danh mục địa chỉ động & reset cấp con** ([`L25-L34`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/components/ProfileModal.jsx#L25-L34)): đổi `province` tự xóa `district`/`ward`; đổi `district` tự xóa `ward`.
   - **Logic E15 trên UI** ([`L21`, `L28-L29`, `L49-L61`, `L85-L92`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/components/ProfileModal.jsx#L85-L92)): khi `child` là `true` (hoặc hồ sơ sẵn có đã nhập giám hộ), tự hiện khối `fieldset` **"Người giám hộ"** (`L85-L90`); khi tạo mới (`!isEdit`), checkbox `consent_agreed` khởi tạo `consent = false` (`L21`) và gắn `required` (`L91`), chuỗi rỗng chuẩn hóa thành `null` khi submit (`L49`).

3. **Trang Quản Lý Hồ Sơ ([`MyBookingsPage.jsx`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/pages/MyBookingsPage.jsx)):**
   - **Guard vai trò** tại [`L53`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/pages/MyBookingsPage.jsx#L53), [`L163`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/pages/MyBookingsPage.jsx#L163), [`L391`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/pages/MyBookingsPage.jsx#L391), [`L701`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/pages/MyBookingsPage.jsx#L701): `staff` và `doctor` không tải hoặc tạo hồ sơ. (Tương tự tại [`HospitalBookingPage.jsx#L79`, `L232`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/pages/HospitalBookingPage.jsx#L232) và [`BookingConfirmPage.jsx#L36`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/pages/BookingConfirmPage.jsx#L36)).
   - **Mở form sửa** [`handleOpenEditProfile()` (`L185-L191`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/pages/MyBookingsPage.jsx#L185-L191): gọi `fetchEditableProfile(item.id)` (`?mode=edit`) để nạp bản rõ vào `ProfileModal`.
   - **Hiển thị thẻ hồ sơ đã che** ([`L797-L831`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/pages/MyBookingsPage.jsx#L797-L831)): hiện Ngày sinh, Giới tính, SĐT, CCCD, BHYT và Người giám hộ ở dạng masked do backend trả về.
   - **Xử lý xóa & banner `[EX-PRF-06]`** ([`handleConfirmDeleteProfile()` (`L199-L215`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/pages/MyBookingsPage.jsx#L199-L215) và banner `role="alert"` ở [`L710-L724`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/pages/MyBookingsPage.jsx#L710-L724)): trích `err.raw?.response?.data?.error_code`, hiện `[EX-PRF-06] Hồ sơ đang có lịch khám chờ xử lý, không thể xóa.` ngay trên giao diện thay cho `alert()`.

---

## 8. Kiểm Thử Tự Động (PHPUnit) & Hướng Dẫn Test Tay E15 / E17

### 8.1. Các bộ test tự động liên quan

| File test & Dòng từng test case | Nội dung kiểm chứng | Số test |
|---|---|---|
| [`E15_ChildProfileAndConsentTest.php`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/tests/Feature/E2E/E15_ChildProfileAndConsentTest.php) | • [`test_e15_child_profile_requires_guardian_consent_and_returns_masked_data` (`L22`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/tests/Feature/E2E/E15_ChildProfileAndConsentTest.php#L22): thiếu giám hộ `422`, thiếu consent `422`, tạo `201` + 1 dòng consent + che SĐT/CCCD/BHYT/`guardian_phone` + `makePatientSnapshot`, kiểm tra `AU-06`/`AU-09` không rò PII.<br>• [`test_e15_edge_case_age_boundary_at_16_years` (`L150`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/tests/Feature/E2E/E15_ChildProfileAndConsentTest.php#L150): đúng 16 tuổi (`201`) vs 15 tuổi 364 ngày (`422`).<br>• [`test_e15_edge_cases_duplicate_cccd_invalid_inputs_and_profile_limit` (`L179`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/tests/Feature/E2E/E15_ChildProfileAndConsentTest.php#L179): DOB tương lai, SĐT sai, trùng CCCD, vượt 10 hồ sơ.<br>• [`test_e15_authorization_other_user_cannot_access_modify_or_unmask_profile` (`L235`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/tests/Feature/E2E/E15_ChildProfileAndConsentTest.php#L235): chủ sở hữu `mode=edit` mở rõ, user khác `403`, bác sĩ có booking + `?mode=edit` vẫn bị che, bác sĩ khác `403`. | 4 tests |
| [`E17_ProfileDeletionPolicyTest.php`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/tests/Feature/E2E/E17_ProfileDeletionPolicyTest.php) | • [`test_e17_profile_deletion_policy_three_scenarios_and_restore` (`L22`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/tests/Feature/E2E/E17_ProfileDeletionPolicyTest.php#L22): đủ 3 nhánh (`pending_approval` → `EX-PRF-06`; `completed` → xóa mềm + xóa lại `404` + restore + `AU-07`; chưa đặt lịch → xóa cứng giữ `patient_consents` + xóa lại `404` + 2 dòng `AU-08`).<br>• [`test_e17_confirmed_booking_blocks_deletion_and_cancelled_booking_soft_deletes` (`L142`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/tests/Feature/E2E/E17_ProfileDeletionPolicyTest.php#L142): nhánh `confirmed` & `cancelled`.<br>• [`test_e17_authorization_other_user_cannot_delete_or_restore_profile` (`L190`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/tests/Feature/E2E/E17_ProfileDeletionPolicyTest.php#L190): user khác xóa (`403`) / restore (`404`). | 3 tests |
| [`ProfileContactFieldsTest.php`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/tests/Feature/ProfileContactFieldsTest.php) | • [`test_optional_contact_fields_survive_reload_and_can_be_cleared_without_leaking` (`L24`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/tests/Feature/ProfileContactFieldsTest.php#L24): lưu/đọc/reload `?mode=edit` & xóa `null`, không rò khi đọc thường hay trong `AU-07`.<br>• [`test_address_hierarchy_and_email_are_checked_even_on_partial_update` (`L59`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/tests/Feature/ProfileContactFieldsTest.php#L59): validate 3 cấp địa chỉ & email khi `PUT` từng phần. | 2 tests |
| [`DataMaskerPrivacyTest.php`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/tests/Unit/DataMaskerPrivacyTest.php) | [`test_cf50_exposes_only_allowed_identity_digits` (`L10`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/tests/Unit/DataMaskerPrivacyTest.php#L10) & [`test_short_identifiers_are_never_returned_in_plain_text` (`L17`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/tests/Unit/DataMaskerPrivacyTest.php#L17). | 2 tests |
| [`AuditLoggerTest.php`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/tests/Unit/AuditLoggerTest.php) | [`test_sanitize_scrubs_sensitive_keys` (`L11`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/tests/Unit/AuditLoggerTest.php#L11) & [`test_all_20_audit_events_are_defined` (`L48`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/tests/Unit/AuditLoggerTest.php#L48). | 2 tests |
| [`PreparedPatientSnapshotTest.php`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/tests/Feature/Core/PreparedPatientSnapshotTest.php#L44-L75) & [`RealServiceIntegrationTest.php`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/tests/Feature/Bkd/RealServiceIntegrationTest.php#L88-L119) | Tích hợp `PatientSnapshotAdapter` vào quy trình đặt khám bác sĩ/bệnh viện (yêu cầu `RUN_BKD_MYSQL_TESTS=1`). | 14 tests |

**Lệnh chạy nhanh trong `backend/` (với MySQL test DB `medsi_test`):**
```bash
php vendor/bin/phpunit --do-not-cache-result --filter "E15_ChildProfileAndConsentTest|E17_ProfileDeletionPolicyTest|ProfileContactFieldsTest|DataMaskerPrivacyTest|AuditLoggerTest"
```

### 8.2. Trạng thái tài khoản & Hướng dẫn Test Thủ Công (E15 & E17)

- **Nếu chạy ở môi trường Local mới `db:seed`:**
  - [`DatabaseSeeder.php#L12-L22`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/database/seeders/DatabaseSeeder.php#L12-L22) không seed bảng profile/booking. [`UserSeeder.php#L71-L105`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/database/seeders/UserSeeder.php#L71-L105) chỉ tạo 3 tài khoản bệnh nhân trống (`patient1@medsi.vn`..`patient3@medsi.vn` / `Patient@123456`); [`PrepareBookingDemoCommand.php#L18-L72`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Console/Commands/PrepareBookingDemoCommand.php#L18-L72) chỉ tạo 1 hồ sơ mẫu + 1 booking `confirmed` cho `patient1@medsi.vn`. Do đó dùng `patient2@medsi.vn` hoặc `patient3@medsi.vn` để test **E15** ở local.
- **Trên môi trường đã Deploy live (`https://main-project-is-207.vercel.app/`):**  
  Đã tạo sẵn 2 tài khoản chuyên biệt để test ngay E15 & E17:
  1. **Tài khoản test E15:** `test.e15.hieu@medsi.vn` / `Password@123` *(0 hồ sơ, 0 booking)*:
     - Đăng nhập → vào tab **Hồ Sơ Bệnh Nhân** → bấm **Thêm Hồ Sơ Mới**.
     - Chọn ngày sinh `< 16` tuổi → khối **Người giám hộ** ([`ProfileModal.jsx#L85-L90`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/components/ProfileModal.jsx#L85-L90)) tự hiện.
     - Thử bỏ trống thông tin giám hộ hoặc bỏ tích checkbox đồng ý (`L91`) → form chặn submit và báo lỗi.
     - Nhập đủ họ tên, SĐT, CCCD (`12` số), BHYT, thông tin giám hộ và tích đồng ý → Lưu → trên card chỉ hiện SĐT/CCCD/BHYT/SĐT giám hộ dạng đã che (`DataMasker`), bấm **Sửa** (`?mode=edit`) để xác nhận chủ sở hữu thấy lại dữ liệu gốc.
  2. **Tài khoản test E17:** `test.e17.hieu@medsi.vn` / `Password@123` *(đủ sẵn 3 hồ sơ)*:
     - `E17 - 1. Hồ sơ còn lịch chờ` (gắn booking `confirmed` `BK261202A58UM3`) → bấm **Xóa** → bị chặn, hiện banner `[EX-PRF-06] Hồ sơ đang có lịch khám chờ xử lý, không thể xóa.` ([`MyBookingsPage.jsx#L210-L212`, `L710-L724`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/pages/MyBookingsPage.jsx#L210-L212)).
     - `E17 - 2. Hồ sơ đã từng có lịch` (gắn booking `cancelled` `BK261202EXQUGX`) → bấm **Xóa** → xóa mềm (`deleted_at` được gán, `AU-08` `archive`), khôi phục lại được qua `/restore`.
     - `E17 - 3. Hồ sơ chưa từng có lịch` (`0` booking, có consent) → bấm **Xóa** → xóa cứng hoàn toàn khỏi `patient_profiles` (`AU-08` `delete`), `patient_consents` và `audit_logs` vẫn giữ nguyên bản ghi đối soát.

---

## 9. Câu Hỏi Vấn Đáp / Phản Biện Thường Gặp Khi Bảo Vệ

1. **Tại sao bảng `patient_consents` có cột `patient_profile_id` mà không khai báo Foreign Key tới `patient_profiles`?**  
   Theo nghiệp vụ E17 kịch bản 3 ([`PatientProfileService.php#L149-L151`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L149-L151)), hồ sơ chưa từng đặt lịch phải bị **xóa cứng (`forceDelete`)**, nhưng bằng chứng đồng thuận (`patient_consents`) vẫn phải giữ lại để truy vết pháp lý. Vì vậy migration [`L35`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/database/migrations/2026_11_03_000002_create_medsi_profile_catalog_slot_tables.php#L35) bỏ FK cứng và chỉ đánh index, kết hợp `->withTrashed()` ở [`PatientConsent.php#L45`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Models/PatientConsent.php#L45).

2. **Chủ sở hữu bấm Sửa thấy được CCCD/BHYT/SĐT gốc qua `?mode=edit`, vậy nếu người dùng khác hoặc bác sĩ tự thêm `?mode=edit` vào URL thì có lộ dữ liệu gốc không?**  
   **Không.** Đầu tiên [`PatientProfilePolicy::view()` (`L12-L26`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Policies/PatientProfilePolicy.php#L12-L26) chặn người dùng khác bằng `403`. Ngay cả bác sĩ có ca khám với bệnh nhân đó (được Policy cho `200`), điều kiện `$isOwnerForEdit` tại [`PatientProfileResource.php#L17-L18`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Resources/PatientProfileResource.php#L17-L18) vẫn trả `false`, nên bác sĩ truyền `?mode=edit` vẫn chỉ nhận chuỗi đã che và không thấy 7 trường liên hệ.

3. **Làm sao đảm bảo không thể tạo vượt quá 10 hồ sơ khi user gửi 2 request song song (race condition)?**  
   [`PatientProfileService::createProfile()` (`L45-L54`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L45-L54) và [`restoreProfile()` (`L175-L179`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L175-L179) bọc toàn bộ logic trong `DB::transaction` và khóa bi quan dòng user bằng `User::query()->whereKey($user->id)->lockForUpdate()->firstOrFail()`, tuần tự hóa các request cùng một tài khoản.

4. **Khi hồ sơ bị sửa hoặc xóa, thông tin trên các lịch khám cũ có bị đổi theo không?**  
   **Không.** Mỗi booking lưu bản sao JSON bất biến `patient_snapshot` ngay tại thời điểm đặt qua [`PatientSnapshotAdapter.php#L15-L51`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/Bkd/Adapters/PatientSnapshotAdapter.php#L15-L51) → [`PatientProfile::makePatientSnapshot()` (`L67-L83`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Models/PatientProfile.php#L67-L83).

5. **Tại sao lại lưu danh mục tỉnh/huyện/xã (trước 07/2025) thành JSON offline thay vì gọi API bên thứ ba lúc tạo hồ sơ?**  
   Để form không phụ thuộc mạng ngoài hay gửi dữ liệu người dùng ra bên thứ ba, đồng thời [`ProfileContactFields::withValidator()` (`L23-L42`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Requests/Profile/ProfileContactFields.php#L23-L42) đối chiếu trực tiếp từ [`ProfileAddressCatalog.php#L11-L25`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Support/ProfileAddressCatalog.php#L11-L25) nhằm chặn địa chỉ sai cấp ngay tại backend.
