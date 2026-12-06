# Kịch Bản Thuyết Trình & Demo Trực Tiếp — Feature User Profile (MedSi)

> **Thời lượng dự kiến:** ~5–6 phút (gồm 2 màn demo trực tiếp **E15** & **E17** + chốt kỹ thuật ngầm).  
> **Môi trường demo:** Frontend [`https://main-project-is-207.vercel.app/`](https://main-project-is-207.vercel.app/) · Backend API `https://medsi-backend.onrender.com/api`  
> **Tài liệu kỹ thuật chi tiết đi kèm:** [`MedSi_User_Profile_Chi_Tiet.md`](./MedSi_User_Profile_Chi_Tiet.md) · **Mã nguồn đối chiếu:** [`th4nhc0n999/Main-Project-IS207` (`7d8a792`)](https://github.com/th4nhc0n999/Main-Project-IS207/tree/7d8a792)

---

## Phần 0: Checklist Chuẩn Bị & Danh Sách Tài Khoản Testing

### 0.1. Checklist 2 phút trước khi lên trình bày
1. **Đánh thức backend Render trước 1–2 phút:** Mở sẵn [`https://medsi-backend.onrender.com/api/health`](https://medsi-backend.onrender.com/api/health) đến khi thấy `{"status":"ok"}` để lúc bấm đăng nhập không bị khựng vì cold-start.
2. **Mở sẵn 2 tab trình duyệt (hoặc 1 tab thường + 1 tab Ẩn danh):**
   - Tab 1: Đăng nhập sẵn hoặc chuẩn bị sẵn email `test.e15.hieu@medsi.vn` cho luồng **E15**.
   - Tab 2 (ẩn danh): Chuẩn bị sẵn `test.e17.hieu@medsi.vn` cho luồng **E17** (giảm thao tác đăng xuất/đăng nhập lại khi đang nói).
3. **Không xóa thử `E17 - 2` và `E17 - 3` trong lúc tập dượt:** Mỗi lần bấm **Xóa** thật trên `test.e17.hieu@medsi.vn`, `E17 - 2` sẽ chuyển sang `deleted_at` và `E17 - 3` bị xóa cứng khỏi DB (nếu tập thử trước, xem mục [Xử lý sự cố](#52-xử-lý-sự-cố-khi-demo)).
4. **Mở sẵn 1 tab code đối chiếu** (tùy chọn, nếu thầy/cô hỏi sâu vào backend): [`PatientProfileService.php`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L43-L168) và [`ProfileModal.jsx`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/components/ProfileModal.jsx#L1-L97).

### 0.2. Bảng Tài Khoản Testing (Đã kiểm chứng trên Server Deploy)

| Kịch bản demo | Email đăng nhập | Mật khẩu | Tình trạng dữ liệu & Mục đích sử dụng |
|---|---|---|---|
| **E15 (Tài khoản chính)** | `test.e15.hieu@medsi.vn` | `Password@123` | **User ID `11`** (`patient`, `active`), **0 hồ sơ, 0 booking** → Dùng tạo mới hồ sơ trẻ `< 16` tuổi, kiểm tra bắt buộc giám hộ + đồng ý điều khoản + che CCCD/BHYT/SĐT. |
| **E15 (Tài khoản dự phòng 1)** | `patient2@medsi.vn` | `Patient@123456` | **User ID `6`** (từ [`UserSeeder.php#L84`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/database/seeders/UserSeeder.php#L84)), **0 hồ sơ, 0 booking** → Dùng dự phòng nếu `test.e15.hieu@medsi.vn` đã tạo hồ sơ khi diễn tập. |
| **E15 (Tài khoản dự phòng 2)** | `patient3@medsi.vn` | `Patient@123456` | **User ID `7`** (từ [`UserSeeder.php#L96`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/database/seeders/UserSeeder.php#L96)), **0 hồ sơ, 0 booking** → Dự phòng thêm 1 lượt test E15 sạch hoàn toàn. |
| **E17 (Tài khoản chính)** | `test.e17.hieu@medsi.vn` | `Password@123` | **User ID `12`** (`patient`, `active`), có sẵn đúng **3 hồ sơ**:<br>• `E17 - 1. Hồ sơ còn lịch chờ` (Profile `2`, gắn booking `confirmed` `BK261202A58UM3`) → **Chặn xóa `[EX-PRF-06]`**<br>• `E17 - 2. Hồ sơ đã từng có lịch` (Profile `3`, gắn booking `cancelled` `BK261202EXQUGX`) → **Xóa mềm (`deleted_at`)**<br>• `E17 - 3. Hồ sơ chưa từng có lịch` (Profile `4`, `0` booking, có consent) → **Xóa cứng (`forceDelete`)** |
| **Kiểm tra phân quyền / Guard (tùy chọn)** | `doctor1@medsi.vn`<br>`staff.choray@medsi.vn` | `Doctor@123456`<br>`Staff@123456` | Tài khoản bác sĩ / nhân viên cơ sở (từ [`UserSeeder.php#L35, L109`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/database/seeders/UserSeeder.php#L35-L118)): UI ẩn tab/modal hồ sơ ([`ProfileModal.jsx#L14`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/components/ProfileModal.jsx#L14)), API chặn tạo/sửa/xóa bằng HTTP `403`. |

### 0.3. Dữ liệu mẫu Copy-Paste nhanh cho Demo E15

| Trường trong Modal | Giá trị mẫu (dữ liệu giả) | Ghi chú |
|---|---|---|
| **Họ và tên** | `Nguyễn Văn Bé` | Bắt buộc |
| **Số điện thoại (tùy chọn)** | `0912345678` | Khi lưu xong sẽ che thành `*******678` |
| **Ngày sinh** | `2018-05-12` *(8 tuổi, `< 16`)* | Hoặc lấy ngày hôm nay lùi 15 năm + cộng 1 ngày để demo biên 15 tuổi 364 ngày |
| **Giới tính** | `Nam` (`male`) | |
| **Quan hệ với chủ tài khoản** | `Con` | Thuộc 7 giá trị chuẩn `ALLOWED_RELATIONSHIPS` |
| **Số CMND/CCCD (tùy chọn)** | `001099123456` | Khi lưu xong sẽ che thành `001******456` |
| **Tỉnh / Huyện / Xã** | `Thành phố Hồ Chí Minh` → `Quận 1` → `Phường Bến Nghé` | Danh mục offline 63 tỉnh trước 07/2025 |
| **Mã thẻ BHYT (tùy chọn)** | `DN4010123456789` | Khi lưu xong sẽ che thành `DN401*****89` |
| **Họ tên người giám hộ** | `Nguyễn Văn Cha` | Bắt buộc vì `< 16` tuổi |
| **SĐT người giám hộ** | `0901234567` | Khi lưu xong sẽ che thành `*******567` |
| **Quan hệ với trẻ** | `Bố` | Bắt buộc vì `< 16` tuổi |

---

## Phần 1: Mở Đầu & Giới Thiệu Nghiệp Vụ Tổng Quan (~45 giây)

> **Thao tác màn hình:** Đứng ở trang chủ hoặc trang Đăng nhập [`https://main-project-is-207.vercel.app/`](https://main-project-is-207.vercel.app/).

**Lời thuyết trình gợi ý:**
> *"Chào thầy/cô và các bạn. Hôm nay mình xin trình bày và demo trực tiếp phân hệ **Quản lý Hồ sơ Bệnh nhân (User Profile)** trong dự án MedSi.*
>
> *Về mặt nghiệp vụ, tụi mình tách riêng **tài khoản đăng nhập (`users`)** với **hồ sơ người đi khám (`patient_profiles`)**: một tài khoản có thể tạo tối đa **10 hồ sơ** cho bản thân và người thân (bố, mẹ, con, vợ, chồng...), kèm quy tắc **duy nhất 1 hồ sơ mặc định** để điền nhanh lúc đặt khám.*
>
> *Ngoài CRUD cơ bản, phân hệ này giải quyết 3 bài toán cốt lõi:*
> *1. **Bảo vệ trẻ em & đồng thuận dữ liệu (E15):** Trẻ dưới 16 tuổi bắt buộc có người giám hộ; mọi hồ sơ tạo mới đều phải xác nhận đồng ý điều khoản và lưu bằng chứng pháp lý vào `patient_consents`.*
> *2. **Bảo mật thông tin định danh:** Dữ liệu nhạy cảm như SĐT, CCCD, BHYT bị che mờ khi đọc danh sách qua `DataMasker` — chỉ chủ hồ sơ mở màn sửa (`?mode=edit`) mới thấy bản gốc; khi đặt lịch thì hệ thống đóng băng thành `patient_snapshot` bất biến.*
> *3. **Chính sách xóa hồ sơ 3 kịch bản (E17):** Tùy vào việc hồ sơ đang có lịch chờ, đã từng có lịch sử, hay chưa từng đặt lịch mà hệ thống chặn xóa (`EX-PRF-06`), xóa mềm lưu trữ (`deleted_at`), hoặc xóa cứng nhưng vẫn giữ lại bằng chứng `patient_consents` & `audit_logs`."*

*(Điểm neo code nếu được hỏi tổng quan: [`PatientProfileService.php#L15-L217`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L15-L217), [`medsi.php#L18-L20`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/config/medsi.php#L18-L20).)*

---

## Phần 2: Demo Trực Tiếp Kịch Bản E15 — Trẻ `< 16` Tuổi, Đồng Thuận & Che Dữ Liệu (~2 phút)

| Bước | Thao tác trên màn hình | Lời thuyết trình gợi ý | Cài đặt thực tế & Link GitHub |
|---|---|---|---|
| **2.1** | Đăng nhập với tài khoản **`test.e15.hieu@medsi.vn`** / **`Password@123`** → Vào trang Quản lý tài khoản → Tab **Hồ Sơ Bệnh Nhân** (`/bookings?tab=profiles`). | *"Đầu tiên mình đăng nhập bằng tài khoản bệnh nhân mới `test.e15.hieu@medsi.vn`. Hiện tại tài khoản này chưa có hồ sơ nào."* | Tab hồ sơ chỉ tải khi là `patient`/`admin` active tại [`MyBookingsPage.jsx#L53, L162-L172`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/pages/MyBookingsPage.jsx#L162-L172). |
| **2.2** | Bấm **Thêm Hồ Sơ Mới** → Nhập Tên `Nguyễn Văn Bé`, SĐT `0912345678`, CCCD `001099123456`, BHYT `DN4010123456789`, Quan hệ `Con`. Chọn **Tỉnh** (`Thành phố Hồ Chí Minh`) → thấy **Quận/Huyện** & **Phường/Xã** mở dần theo cấp cha-con. | *"Trên modal tạo hồ sơ dùng chung ở cả trang quản lý lẫn luồng đặt lịch, danh mục địa chỉ 3 cấp được nạp từ bộ JSON offline trước 07/2025 để không phụ thuộc API ngoài; đổi tỉnh sẽ tự xóa huyện/xã cũ và backend cũng kiểm tra lại phân cấp cha-con."* | UI gọi [`/api/profile-options`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/routes/api.php#L39-L43), reset cấp con tại [`ProfileModal.jsx#L30-L34`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/components/ProfileModal.jsx#L30-L34), backend validate tại [`ProfileContactFields.php#L23-L42`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Requests/Profile/ProfileContactFields.php#L23-L42). |
| **2.3** | Chọn **Ngày sinh** `2018-05-12` (8 tuổi, `< 16`). Chỉ vào khung màu vàng vừa tự động xuất hiện: **Người giám hộ (bắt buộc dưới 16 tuổi)**. *(Chỉ lưu ý: không tích sẵn checkbox đồng ý ở dưới).* | *"Ngay khi mình chọn ngày sinh dưới ngưỡng 16 tuổi, giao diện tự bật khung thông tin người giám hộ bắt buộc gồm Họ tên, SĐT và Quan hệ với trẻ. Lưu ý thêm là ô checkbox đồng ý xử lý dữ liệu mặc định luôn bỏ trống, không tích sẵn để đảm bảo người dùng chủ động đồng thuận."* | Ngưỡng `< 16` tính theo giờ VN tại [`ProfileModal.jsx#L9-L10, L87-L92`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/53a990a/frontend/src/components/ProfileModal.jsx#L87-L92) & backend [`StorePatientProfileRequest.php#L32-L41, L61-L82`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Requests/Profile/StorePatientProfileRequest.php#L61-L82). |
| **2.4** | **(Negative test nhanh)** Bỏ trống tên/SĐT giám hộ → Bấm **Lưu hồ sơ** để thấy trình duyệt/form chặn gửi và báo lỗi ngay tại ô thiếu.<br>Sau đó điền đủ giám hộ (`Nguyễn Văn Cha`, `0901234567`, `Bố`), **vẫn chưa tích checkbox đồng ý** → Bấm **Lưu hồ sơ** để thấy bị chặn tiếp ở bước consent. | *"Nếu thiếu thông tin giám hộ hoặc chưa tích đồng ý điều khoản thì hệ thống chặn lưu hoàn toàn — cả ở tầng HTML/React lẫn tầng Laravel Validation trả về HTTP 422."* | `consent_agreed` bắt buộc `required\|accepted` ở [`StorePatientProfileRequest.php#L82`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Requests/Profile/StorePatientProfileRequest.php#L82); kiểm tra tuổi tròn `16` vs `15y 364d` trong [`E15_ChildProfileAndConsentTest.php#L150-L177`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/tests/Feature/E2E/E15_ChildProfileAndConsentTest.php#L150-L177). |
| **2.5** | Bấm vào link xanh **"Thỏa thuận sử dụng dịch vụ MedSi"** ngay cạnh checkbox để bật card Điều khoản sử dụng (10 mục) → Lướt nhanh rồi bấm **"Đồng ý"** (checkbox tự tích) → Bấm **Lưu hồ sơ**. Quan sát card hồ sơ vừa hiện ra. | *"Trước khi tích đồng ý, người dùng có thể bấm xem toàn văn **Thỏa thuận sử dụng dịch vụ MedSi** gồm 10 điều khoản theo chuẩn thỏa thuận sử dụng dịch vụ (Giới thiệu, Định nghĩa, Tài khoản & Hồ sơ, Hành vi vi phạm, Xử lý dữ liệu cá nhân & trẻ dưới 16 tuổi, Bảo vệ an toàn thông tin, Quyền & nghĩa vụ chủ thể dữ liệu, Miễn trừ & Luật áp dụng). Khi bấm Lưu (`201`), hệ thống tạo hồ sơ, ghi 1 bằng chứng vào `patient_consents` kèm IP/User-Agent và audit `AU-06`, `AU-09`. Trên thẻ hồ sơ, SĐT (`*******678`), CCCD (`001******456`), BHYT (`DN401*****89`) và SĐT giám hộ đều đã bị che."* | Card điều khoản tại [`ConsentTermsModal.jsx#L4-L351`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/53a990a/frontend/src/components/ConsentTermsModal.jsx#L4-L351) & gắn link ở [`ProfileModal.jsx#L93-L132`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/53a990a/frontend/src/components/ProfileModal.jsx#L93-L132); consent & audit tại [`PatientProfileService.php#L80-L97`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L80-L97); che mờ tại [`DataMasker.php#L10-L56`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Support/DataMasker.php#L10-L56). |
| **2.6** | Bấm nút **Sửa** trên card vừa tạo → Chỉ vào các ô đã nạp sẵn đầy đủ số gốc (`0912345678`, `001099123456`, địa chỉ 3 cấp...). Đóng modal. | *"Chỉ khi chính chủ bấm Sửa, frontend gọi endpoint kèm `?mode=edit` thì API mới trả bản rõ và 7 trường liên hệ để tránh việc bấm Lưu lại vô tình ghi đè dấu sao `*` vào DB. Còn người khác hay kể cả bác sĩ cố truyền `?mode=edit` vẫn chỉ thấy bản đã che."* | [`profileApi.js#L14`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/api/profileApi.js#L14), [`MyBookingsPage.jsx#L185-L191`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/pages/MyBookingsPage.jsx#L185-L191), và kiểm tra `$isOwnerForEdit` tại [`PatientProfileResource.php#L17-L38`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Resources/PatientProfileResource.php#L17-L38). |

---

## Phần 3: Demo Trực Tiếp Kịch Bản E17 — Chính Sách Xóa 3 Trường Hợp (~2 phút)

> **Thao tác chuyển màn hình:** Chuyển sang Tab 2 và đăng nhập tài khoản **`test.e17.hieu@medsi.vn`** / **`Password@123`** → Vào tab **Hồ Sơ Bệnh Nhân** (`/bookings?tab=profiles`).  
> *(Nếu muốn chứng minh dữ liệu đặt lịch trước khi xóa, có thể lướt nhanh tab **Lịch Khám Của Tôi** để chỉ 2 booking `BK261202A58UM3` `confirmed` và `BK261202EXQUGX` `cancelled` rồi quay lại tab **Hồ Sơ Bệnh Nhân**.)*

**Lời dẫn chuyển ý:**
> *"Tiếp theo mình demo kịch bản **E17 — Chính sách xóa hồ sơ theo 3 trạng thái**. Tài khoản `test.e17.hieu@medsi.vn` đã chuẩn bị sẵn 3 hồ sơ đại diện đúng 3 tình huống thực tế:"*

| Trường hợp | Thao tác trên màn hình | Lời thuyết trình gợi ý | Cài đặt thực tế & Link GitHub |
|---|---|---|---|
| **Case 1: Có lịch đang chờ** | Trên card **`E17 - 1. Hồ sơ còn lịch chờ`** (đang gắn lịch khám `confirmed` `BK261202A58UM3`), bấm **Xóa** → Bấm **Xác nhận xóa**. Chỉ vào banner báo lỗi màu đỏ hiện ra. | *"Hồ sơ số 1 đang có lịch khám đã xác nhận chờ tới ngày khám. Khi mình bấm Xóa, backend kiểm tra trạng thái nằm trong `BLOCKING_BOOKING_STATUSES` nên chặn ngay và trả HTTP 400 kèm mã lỗi **`[EX-PRF-06]`**, hồ sơ vẫn giữ nguyên và không ghi audit xóa `AU-08`."* | Danh sách trạng thái chặn tại [`PatientProfileService.php#L22-L27`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L22-L27), ném exception ở [`L138-L147`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L138-L147), exception render HTTP 400 ở [`ProfileDeletionBlockedException.php#L26-L33`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Exceptions/Profile/ProfileDeletionBlockedException.php#L26-L33), banner UI ở [`MyBookingsPage.jsx#L199-L215, L710-L724`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/pages/MyBookingsPage.jsx#L199-L215). |
| **Case 2: Đã từng có lịch sử** | Trên card **`E17 - 2. Hồ sơ đã từng có lịch`** (chỉ có lịch cũ `cancelled` `BK261202EXQUGX`, không còn lịch chờ), bấm **Xóa** → Bấm **Xác nhận xóa**. Chỉ vào thông báo xanh hiện ra. | *"Hồ sơ số 2 không còn lịch chờ nhưng từng phát sinh lịch sử khám cũ. Hệ thống thực hiện **xóa mềm (`Soft Delete`)** bằng cách gán `deleted_at`: hồ sơ biến mất khỏi danh sách hiện tại nhưng dữ liệu lịch sử y tế và `patient_snapshot` của các ca cũ vẫn toàn vẹn, ghi audit `AU-08` loại `archive` và có thể khôi phục lại qua API `/restore`."* | Nhánh `$archive === true` gọi `$profile->delete()` tại [`PatientProfileService.php#L150-L159`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L150-L159); hàm khôi phục [`restoreProfile()` (`L173-L188`)](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L173-L188) ghi `AU-07` `restore`. |
| **Case 3: Chưa từng đặt lịch** | Trên card **`E17 - 3. Hồ sơ chưa từng có lịch`** (`0` booking, có 1 bản ghi đồng thuận), bấm **Xóa** → Bấm **Xác nhận xóa**. Chỉ vào danh sách lúc này chỉ còn duy nhất `E17 - 1`. | *"Hồ sơ số 3 chưa từng đặt lịch nào. Để sạch dữ liệu, hệ thống **xóa cứng (`forceDelete`)** vĩnh viễn khỏi bảng `patient_profiles` và ghi `AU-08` loại `delete`. Tuy nhiên, bảng `patient_consents` cố ý không đặt khóa ngoại cứng tới `patient_profile_id` nên bằng chứng đồng thuận và `audit_logs` vẫn được bảo lưu nguyên vẹn để đối soát pháp lý."* | `$profile->forceDelete()` tại [`PatientProfileService.php#L150-L159`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L150-L159); cột không FK cứng tại [`2026_11_03_000002#L35, L43`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/database/migrations/2026_11_03_000002_create_medsi_profile_catalog_slot_tables.php#L35-L43). |

---

## Phần 4: Chốt Kỹ Thuật Ngầm & Kết Quả Kiểm Thử Tự Động (~45 giây)

**Lời thuyết trình gợi ý:**
> *"Ngoài phần giao diện vừa demo, bên dưới backend tụi mình đã xử lý chặt các kịch bản biên và bảo mật:*
> - ***Chống race condition:** Khi tạo, sửa hoặc khôi phục hồ sơ, service khóa dòng user trong transaction bằng `lockForUpdate()` để 2 request song song không thể vượt giới hạn 10 hồ sơ hay tạo 2 hồ sơ mặc định.*
> - ***Bảo mật đa lớp:** Model ẩn 11 trường nhạy cảm qua `$hidden`, API Resource chỉ mở cho chính chủ `?mode=edit`, khi đặt lịch truyền qua `PatientSnapshotAdapter` để đóng băng `patient_snapshot`, và toàn bộ `AU-06`..`AU-09` đều tối giản không ghi dữ liệu định danh thô vào `audit_logs` (chống sửa/xóa log ở cả Eloquent và MySQL Trigger).*
> - ***Kiểm thử tự động:** Toàn bộ các ca từ biên 16 tuổi, trùng CCCD, giới hạn 10 hồ sơ, phân quyền user khác / bác sĩ cho đến 3 nhánh xóa E17 đều đã được viết thành PHPUnit test và pass 100%."*

**Link nhanh chứng minh khi thầy/cô yêu cầu mở code / test:**
- Concurrency & Limit 10: [`PatientProfileService.php#L45-L62, L175-L185`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L45-L62)
- Model `$hidden` + `makePatientSnapshot`: [`PatientProfile.php#L18-L19, L67-L83`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Models/PatientProfile.php#L18-L83) & [`PatientSnapshotAdapter.php#L15-L51`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/Bkd/Adapters/PatientSnapshotAdapter.php#L15-L51)
- Policy RBAC: [`PatientProfilePolicy.php#L12-L41`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Policies/PatientProfilePolicy.php#L12-L41)
- Audit log bất biến & tối giản PII: [`PatientProfileService.php#L90-L120`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L90-L120), [`AuditLog.php#L42-L62`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Models/AuditLog.php#L42-L62), [`audit_append_only.sql#L7-L16`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/database/security/audit_append_only.sql#L7-L16)
- Suite PHPUnit:
  - [`E15_ChildProfileAndConsentTest.php`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/tests/Feature/E2E/E15_ChildProfileAndConsentTest.php) (`4 tests`: `L22`, `L150`, `L179`, `L235`)
  - [`E17_ProfileDeletionPolicyTest.php`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/tests/Feature/E2E/E17_ProfileDeletionPolicyTest.php) (`3 tests`: `L22`, `L142`, `L190`)
  - [`ProfileContactFieldsTest.php`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/tests/Feature/ProfileContactFieldsTest.php) (`2 tests`: `L24`, `L59`)
  - [`DataMaskerPrivacyTest.php`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/tests/Unit/DataMaskerPrivacyTest.php) (`2 tests`) & [`AuditLoggerTest.php`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/tests/Unit/AuditLoggerTest.php) (`2 tests`)

---

## Phần 5: Ứng Phó Nhanh Q&A & Xử Lý Sự Cố Demo

### 5.1. Câu trả lời nhanh 10 giây khi bị hỏi xoáy

| Câu hỏi thường gặp | Câu trả lời nói miệng ngắn gọn | Link code chứng minh |
|---|---|---|
| *"Xóa cứng hồ sơ 3 rồi thì lấy gì chứng minh trước đây user từng đồng ý điều khoản?"* | *"Bảng `patient_consents` cố ý không đặt FK cứng lên `patient_profile_id` nên dù xóa cứng dòng hồ sơ, bản ghi đồng thuận kèm IP, User-Agent và thời điểm vẫn còn nguyên trong DB để đối soát."* | [`2026_11_03_000002#L35, L43`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/database/migrations/2026_11_03_000002_create_medsi_profile_catalog_slot_tables.php#L35-L43) |
| *"Bác sĩ hoặc người lạ tự gõ `?mode=edit` vào URL API thì có xem được CCCD/SĐT thật không?"* | *"Không ạ. Người lạ bị `PatientProfilePolicy` chặn HTTP 403 từ đầu; còn bác sĩ dù được xem hồ sơ ca khám nhưng trong `PatientProfileResource` cờ `$isOwnerForEdit` kiểm tra `user->id === $this->user_id`, nên bác sĩ truyền `?mode=edit` vẫn nhận chuỗi đã che."* | [`PatientProfilePolicy.php#L12-L26`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Policies/PatientProfilePolicy.php#L12-L26) · [`PatientProfileResource.php#L17-L18`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Resources/PatientProfileResource.php#L17-L18) |
| *"Sửa hay xóa mềm hồ sơ xong thì phiếu khám cũ của bệnh nhân có bị đổi tên/SĐT không?"* | *"Không, vì lúc tạo lịch khám `PatientSnapshotAdapter` đã đóng băng thông tin bệnh nhân đã che thành JSON `bookings.patient_snapshot` riêng biệt, bất biến với thay đổi về sau trên `patient_profiles`."* | [`PatientSnapshotAdapter.php#L15-L51`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/Bkd/Adapters/PatientSnapshotAdapter.php#L15-L51) |
| *"Nếu user mở 2 tab gửi tạo hồ sơ thứ 10 cùng một mili-giây thì có bị lố 11 hồ sơ không?"* | *"Không, vì đầu transaction tạo và khôi phục tụi mình đặt `lockForUpdate()` trên dòng `users` tương ứng, hai request sẽ phải xếp hàng tuần tự trước khi đếm `count()`."* | [`PatientProfileService.php#L46-L54, L176-L179`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Services/PatientProfileService.php#L46-L54) |
| *"Vì sao địa chỉ lấy từ danh mục cũ trước 07/2025 mà không gọi API tỉnh/thành online?"* | *"Tụi mình nạp JSON `vn-addresses-legacy.json` offline để hệ thống tự chủ khi demo, không rò dữ liệu ra dịch vụ thứ ba và backend kiểm tra được đúng phân cấp tỉnh–huyện–xã ngay trong validator."* | [`ProfileAddressCatalog.php#L11-L25`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Support/ProfileAddressCatalog.php#L11-L25) · [`ProfileContactFields.php#L23-L42`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Requests/Profile/ProfileContactFields.php#L23-L42) |
| *"Tại sao CCCD và BHYT là tùy chọn mà không bắt buộc?"* | *"Trẻ em dưới 14 tuổi chưa có CCCD và nhiều người khám dịch vụ không dùng BHYT. Hệ thống chỉ kiểm tra định dạng & chống trùng CCCD khi người dùng có nhập, còn đối chiếu bản chính diễn ra ở quầy tiếp nhận."* | [`StorePatientProfileRequest.php#L50-L58`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Requests/Profile/StorePatientProfileRequest.php#L50-L58) · [`PRF_DD.md#L12-L13, L25`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/docs/PRF_DD.md#L12-L13) |
| *"Tại sao người giám hộ chỉ nhập Họ tên, SĐT, Quan hệ mà không thu CCCD hay BHYT?"* | *"BHYT gắn với chính người đi khám (đứa trẻ). Còn người giám hộ ở bước đặt lịch online chỉ cần tối thiểu 3 trường để liên hệ xác nhận, hạn chế thu thêm CCCD bên thứ ba; cơ sở y tế sẽ kiểm tra giấy tờ nhân thân khi check-in."* | [`StorePatientProfileRequest.php#L61-L79`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Http/Requests/Profile/StorePatientProfileRequest.php#L61-L79) · [`PRF_DD.md#L14, L31`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/docs/PRF_DD.md#L14) |
| *"Bác sĩ không có quyền vào lịch của bệnh nhân — vậy ai xét duyệt và ai tiếp nhận lịch khám?"* | *"Tách bạch vai trò: chính **Bác sĩ** xét duyệt (`approve`/`reject`) ở `/doctor/appointments` và đánh dấu hoàn tất khám; còn khâu **Tiếp nhận / Check-in QR** tại quầy do **Staff** đúng bệnh viện (`/check-in`) hoặc **Admin** thực hiện."* | [`BookingPolicy.php#L44-L55, L102-L113`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/app/Policies/BookingPolicy.php#L44-L55) · [`DoctorAppointments.jsx#L8-L36`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/frontend/src/pages/DoctorAppointments.jsx#L8-L36) |

### 5.2. Xử lý sự cố khi demo
- **Nếu `test.e15.hieu@medsi.vn` lỡ tạo hồ sơ lúc tập thử trước giờ lên bảng:**
  - Chuyển sang 1 trong 2 tài khoản trống dự phòng có sẵn: **`patient2@medsi.vn`** hoặc **`patient3@medsi.vn`** (mật khẩu chung **`Patient@123456`**) — thao tác giống hệt 100%.
- **Nếu `test.e17.hieu@medsi.vn` lỡ bấm Xóa mất `E17 - 2` hoặc `E17 - 3` trong lúc tập thử:**
  - Với `E17 - 2` (xóa mềm): gọi lại `POST /api/patient-profiles/3/restore` với Bearer token của `test.e17.hieu@medsi.vn` là hồ sơ hiện lại ngay như ban đầu.
  - Với `E17 - 3` (xóa cứng): bấm **Thêm Hồ Sơ Mới** trực tiếp trên giao diện `test.e17.hieu@medsi.vn` tạo lại 1 hồ sơ người lớn bình thường (không cần đặt lịch) để làm đối tượng chưa có lịch trước giờ demo.
- **Nếu mạng phòng học / Render timeout khi bấm nút:**
  - Chờ 5–10 giây bấm lại (vì Render free tier chỉ lâu ở request đầu tiên lúc wake-up), hoặc chạy ngay bộ test tự động minh chứng [`E15_ChildProfileAndConsentTest.php`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/tests/Feature/E2E/E15_ChildProfileAndConsentTest.php) & [`E17_ProfileDeletionPolicyTest.php`](https://github.com/th4nhc0n999/Main-Project-IS207/blob/7d8a792/backend/tests/Feature/E2E/E17_ProfileDeletionPolicyTest.php) ở local.
