# BÀI TẬP 01: Phân tích yêu cầu nghiệp vụ mở tài khoản ngân hàng trực tuyến (eKYC) bằng Prompt

## 1. Prompt

**User:**
Đóng vai là một Senior Business Analyst có 10 năm kinh nghiệm trong lĩnh vực FinTech và Ngân hàng số. Ngân hàng số ABC Bank đang muốn số hóa hoàn toàn quy trình mở thẻ với mục tiêu cốt lõi là "Zero manual operation" – giảm thiểu tối đa sự can thiệp của giao dịch viên. Thay vì ra quầy, khách hàng có thể mở tài khoản thông qua quy trình eKYC (Electronic Know Your Customer). 

Luồng cơ bản: Khách hàng tải app -> Đăng ký thông tin cơ bản -> Chụp ảnh 2 mặt CCCD -> Quét khuôn mặt (Liveness check) -> Hệ thống đối chiếu dữ liệu -> Cấp số tài khoản tự động nếu hợp lệ.

Dựa trên thông tin trên, hãy phân tích hệ thống và trả về các thành phần sau:
1. Actors (Các tác nhân tham gia hệ thống).
2. Business Flow (Luồng nghiệp vụ từng bước).
3. Functional Requirements (Yêu cầu chức năng).
4. Non-Functional Requirements (Yêu cầu phi chức năng: bảo mật, hiệu năng...).
5. Assumptions & Business Rules (Giả định và Quy tắc nghiệp vụ của ngân hàng).

Sau khi hoàn thành phần phân tích trên, hãy sinh ra:
6. Danh sách User Story (Theo chuẩn As a... I want to... So that...).
7. Danh sách Use Case.

---

## 2. Kết quả phân tích (AI Response)

**AI:**
Chào bạn, với kinh nghiệm 10 năm làm BA trong mảng FinTech và Ngân hàng số, tôi đã phân tích yêu cầu nghiệp vụ cho hệ thống eKYC của ABC Bank. Dưới đây là tài liệu phân tích chi tiết nhằm đáp ứng mục tiêu "Zero manual operation".

### 1. Actors (Các tác nhân tham gia hệ thống)
* **Khách hàng chưa có tài khoản (Guest/New User):** Người dùng tải app và thực hiện quy trình eKYC để mở tài khoản.
* **Hệ thống eKYC (eKYC System):** Hệ thống AI xử lý OCR, so khớp khuôn mặt và kiểm tra Liveness.
* **Hệ thống Core Banking (Core Banking System):** Hệ thống lõi của ngân hàng, chịu trách nhiệm lưu trữ thông tin, sinh số tài khoản và cấp phát tài khoản.
* **Hệ thống gửi thông báo (Notification System):** Gửi SMS OTP, Email thông báo kết quả.
* *(Tác nhân phụ) Admin/Giao dịch viên:* Chỉ tham gia khi hệ thống gặp lỗi hoặc rơi vào trường hợp nghi ngờ cần review thủ công (Exception handling), tuy nhiên mục tiêu là giảm thiểu tối đa vai trò này.

### 2. Business Flow (Luồng nghiệp vụ từng bước)
1. **Khởi tạo:** Khách hàng tải ứng dụng ABC Bank và chọn "Mở tài khoản trực tuyến".
2. **Xác thực số điện thoại:** Khách hàng nhập số điện thoại -> Hệ thống gửi OTP -> Khách hàng nhập OTP để xác thực.
3. **Thu thập thông tin giấy tờ (OCR):** Khách hàng chụp mặt trước và mặt sau của CCCD. Hệ thống eKYC trích xuất dữ liệu (Họ tên, Số CCCD, Ngày sinh, Quê quán...).
4. **Xác thực khuôn mặt (Liveness Check):** Khách hàng thực hiện quay video/chụp ảnh khuôn mặt theo yêu cầu (quay trái, phải, mỉm cười, chớp mắt).
5. **Đối chiếu dữ liệu (Face Matching & Validation):** Hệ thống eKYC so sánh khuôn mặt thực tế với ảnh trên CCCD. Kiểm tra độ tin cậy của giấy tờ (Fake ID check).
6. **Xác nhận thông tin:** Khách hàng kiểm tra lại thông tin được trích xuất từ OCR, bổ sung Email và các thông tin khác nếu cần, sau đó bấm Xác nhận.
7. **Xử lý nghiệp vụ & Mở tài khoản:** Hệ thống Core Banking kiểm tra CIC, kiểm tra xem khách hàng đã có tài khoản chưa (Duplicate check). Nếu hợp lệ, Core Banking tự động tạo số tài khoản.
8. **Hoàn tất:** Hệ thống Notification gửi SMS/Email thông báo số tài khoản và mật khẩu đăng nhập ứng dụng cho Khách hàng.

### 3. Functional Requirements (Yêu cầu chức năng)
* **FR01 - Đăng ký bằng SĐT:** Hệ thống phải cho phép người dùng nhập SĐT và xác thực bằng mã OTP.
* **FR02 - Chụp ảnh giấy tờ:** Ứng dụng phải hỗ trợ camera để chụp ảnh 2 mặt CCCD, có khung lưới hướng dẫn (guideline).
* **FR03 - Trích xuất thông tin (OCR):** Hệ thống phải trích xuất tự động các trường thông tin: Số CCCD, Họ tên, Ngày sinh, Giới tính, Địa chỉ.
* **FR04 - Quét khuôn mặt (Liveness Check):** Ứng dụng phải yêu cầu khách hàng thực hiện các cử động ngẫu nhiên để xác định người thật.
* **FR05 - So khớp khuôn mặt (Face Matching):** Hệ thống phải so sánh và chấm điểm trùng khớp giữa ảnh selfie và ảnh trên CCCD.
* **FR06 - Cấp số tài khoản tự động:** Nếu các bài kiểm tra OCR và Liveness đạt ngưỡng an toàn, hệ thống phải tự động gọi API Core Banking để mở tài khoản.
* **FR07 - Gửi thông báo:** Hệ thống phải gửi thông báo kết quả (Thành công/Thất bại) qua SMS/Email.

### 4. Non-Functional Requirements (Yêu cầu phi chức năng)
* **NFR01 - Security (Bảo mật):** Dữ liệu CCCD và hình ảnh khuôn mặt phải được mã hóa đầu cuối (E2EE) và tuân thủ tiêu chuẩn bảo mật dữ liệu thẻ PCI-DSS và luật bảo vệ dữ liệu cá nhân (GDPR/NDCP).
* **NFR02 - Performance (Hiệu năng):** Thời gian phản hồi của API OCR và Face Matching không vượt quá 3 giây/request.
* **NFR03 - Availability (Tính sẵn sàng):** Hệ thống eKYC phải đạt Uptime 99.9%, hỗ trợ mở tài khoản 24/7.
* **NFR04 - Usability (Khả năng sử dụng):** Tỷ lệ nhận diện sai (False Rejection Rate) không được vượt quá 2%, giao diện phải thân thiện với cả người lớn tuổi.
* **NFR05 - Compliance (Tuân thủ):** Hệ thống phải lưu trữ log giao dịch eKYC tối thiểu 5 năm theo yêu cầu của Ngân hàng Nhà nước.

### 5. Assumptions & Business Rules (Giả định & Quy tắc nghiệp vụ)
**Quy tắc nghiệp vụ (Business Rules):**
* **BR01:** Khách hàng phải từ đủ 15 tuổi trở lên (dựa vào Ngày sinh trên CCCD) mới được mở tài khoản.
* **BR02:** Mỗi số điện thoại và mỗi số CCCD chỉ được phép liên kết với 1 tài khoản duy nhất (Unique Identity).
* **BR03:** Điểm so khớp khuôn mặt (Matching Score) phải đạt tối thiểu 85% mới được tự động duyệt. Từ 70%-84% sẽ chuyển sang luồng Manual Review, dưới 70% từ chối ngay lập tức.
* **BR04:** CCCD phải còn hạn sử dụng, không có dấu hiệu bị tẩy xóa, chỉnh sửa mờ lóa (Fraud Detection).

**Giả định (Assumptions):**
* Khách hàng sử dụng điện thoại thông minh có camera hoạt động tốt (độ phân giải tối thiểu 5MP).
* Có kết nối Internet ổn định trong suốt quá trình đăng ký.
* Khách hàng là công dân Việt Nam, sử dụng CCCD gắn chip hoặc CCCD mã vạch hợp lệ.

---

### 6. Danh sách User Story
1. **US01:** As a *New Customer*, I want to *register with my phone number and OTP*, so that *I can securely start the account opening process.*
2. **US02:** As a *New Customer*, I want to *capture both sides of my ID card using my phone's camera*, so that *I don't have to manually type in my personal information.*
3. **US03:** As a *New Customer*, I want to *verify my identity through a facial liveness check*, so that *the bank can ensure I am a real person and secure my account from identity theft.*
4. **US04:** As a *New Customer*, I want to *review and edit my extracted personal information (like email or current address)*, so that *my account details are accurate.*
5. **US05:** As a *Bank System*, I want to *automatically evaluate the eKYC score and create an account if rules are met*, so that *we can achieve the "Zero manual operation" goal and serve customers 24/7.*
6. **US06:** As a *New Customer*, I want to *receive an SMS/Email with my new account number immediately after successful verification*, so that *I can start using the banking services right away.*

### 7. Danh sách Use Case
1. **UC01:** Xác thực số điện thoại bằng OTP.
2. **UC02:** Chụp ảnh và trích xuất dữ liệu CCCD (OCR).
3. **UC03:** Kiểm tra thực thể sống và so khớp khuôn mặt (Liveness Check & Face Matching).
4. **UC04:** Xác nhận và cập nhật thông tin cá nhân.
5. **UC05:** Kiểm tra tính hợp lệ và cấp tài khoản tự động (Tương tác giữa System và Core Banking).
6. **UC06:** Xử lý ngoại lệ (Exception Handling - Chuyển giao dịch viên review nếu Matching Score nằm ở mức rủi ro trung bình).
7. **UC07:** Gửi thông báo kết quả đăng ký.

Nếu đội phát triển cần làm rõ thêm điều kiện tiên quyết (Pre-conditions) hay luồng thay thế (Alternative Flows) cho bất kỳ Use Case nào, tôi sẵn sàng hỗ trợ!
