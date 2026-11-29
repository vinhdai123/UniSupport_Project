# Business Rules – UniSupport

## 1. Tổng quan (Overview)

Tài liệu mô tả các quy tắc nghiệp vụ áp dụng cho quá trình tạo, xử lý, theo dõi và quản lý Ticket trong hệ thống UniSupport.

Các quy tắc nhằm đảm bảo:

- Ticket được định danh và quản lý nhất quán.
- Tệp đính kèm tuân thủ các giới hạn cho phép.
- Thời hạn xử lý được xác định theo mức độ ưu tiên.
- Ticket sắp quá hạn hoặc quá hạn được nhận diện.
- Việc mở lại Ticket tuân thủ thời gian quy định.

Các thông số nghiệp vụ cụ thể trong tài liệu cần được Aurora University xác nhận trước khi đưa vào Requirement Baseline.

## 2. Danh sách quy tắc nghiệp vụ (Business Rules)

### BR-01 – Định danh Ticket (Ticket Identification)

**Mô tả**

Mỗi Ticket được tạo thành công phải có một mã định danh duy nhất để phục vụ việc tra cứu, theo dõi và quản lý.

**Quy tắc**

- Mỗi Ticket chỉ có một Ticket ID.
- Ticket ID không được trùng lặp trong toàn hệ thống.
- Ticket ID được cấp khi Ticket được tạo thành công.
- Ticket ID không thay đổi trong suốt vòng đời Ticket.

**Định dạng đề xuất**

`AU-YYYY-XXXX`

Trong đó:

- `AU`: Mã định danh Aurora University.
- `YYYY`: Năm tạo Ticket.
- `XXXX`: Số thứ tự tăng dần, bắt đầu từ `0001` cho mỗi năm.

**Ví dụ:** `AU-2026-0001`

**Lưu ý:** Nếu số lượng Ticket trong năm vượt quá 9.999, phần số thứ tự cần được mở rộng để duy trì tính duy nhất.

**Trạng thái:** Định dạng và quy tắc đánh số cần được xác nhận.

---

### BR-02 – Quy định tệp đính kèm (Attachment Rules)

**Mô tả**

Sinh viên có thể đính kèm tài liệu hoặc hình ảnh khi tạo Ticket hoặc bổ sung thông tin.

**Quy tắc**

| Thuộc tính | Giá trị đề xuất |
|---|---|
| Số lượng tối đa | 03 tệp mỗi lần gửi hoặc bổ sung |
| Dung lượng tối đa | 5 MB/tệp |
| Định dạng cho phép | `.pdf`, `.jpg`, `.jpeg`, `.png` |

**Điều kiện nghiệp vụ**

- Không chấp nhận tệp vượt quá dung lượng quy định.
- Không chấp nhận định dạng nằm ngoài danh sách cho phép.
- Không cho phép tải lên tệp thực thi hoặc tệp có nội dung nguy hiểm.
- Người dùng chỉ được truy cập tệp đính kèm thuộc Ticket mà họ có quyền truy cập.
- Khi tệp không hợp lệ, người dùng phải được thông báo lý do từ chối.

**Trạng thái:** Giới hạn số lượng, dung lượng và định dạng cần được xác nhận.

---

### BR-03 – Ma trận thời hạn xử lý (SLA Matrix)

**Mô tả**

Mỗi Ticket được xác định thời hạn xử lý dựa trên mức độ ưu tiên (Priority).

**Ma trận SLA đề xuất**

| Priority | Mức độ | Thời hạn xử lý |
|---|---|---|
| Urgent | Khẩn cấp | 04 giờ làm việc |
| High | Cao | 12 giờ làm việc |
| Medium | Trung bình | 24 giờ làm việc |
| Low | Thấp | 48 giờ làm việc |

**Quy tắc**

- Ticket mới được gán mức ưu tiên mặc định là `Medium`.
- Thời hạn xử lý được xác định theo mức độ ưu tiên hiện hành và chính sách SLA.
- Thời gian SLA được tính theo giờ làm việc của Aurora University.
- Mỗi Ticket phải có thời hạn xử lý để phục vụ theo dõi và cảnh báo.
- Chỉ người dùng có quyền phù hợp mới được thay đổi mức độ ưu tiên.

**Các điều kiện cần xác nhận**

- Khung giờ và ngày làm việc chính thức.
- Cách tính SLA khi Ticket được tạo ngoài giờ làm việc.
- Cách xử lý SLA khi thay đổi Priority.
- SLA có tạm dừng khi Ticket ở trạng thái `Cần bổ sung` hay không.

**Trạng thái:** Ma trận SLA và cách tính cần được xác nhận.

---

### BR-04 – Cảnh báo thời hạn xử lý (SLA Alerts)

**Mô tả**

Hệ thống nhận diện các Ticket sắp đến hạn hoặc đã quá hạn để hỗ trợ cán bộ và quản lý giám sát tiến độ.

**Quy tắc cảnh báo**

| Trạng thái | Điều kiện |
|---|---|
| Bình thường | Thời gian SLA còn lại trên 25% tổng thời gian SLA áp dụng |
| Cảnh báo vàng | Thời gian SLA còn lại từ 0% đến 25% tổng thời gian SLA áp dụng |
| Cảnh báo đỏ | Ticket đã vượt quá thời hạn xử lý |

**Điều kiện nghiệp vụ**

- Cảnh báo vàng được kích hoạt khi thời gian SLA còn lại không vượt quá 25%.
- Cảnh báo đỏ được kích hoạt khi Ticket quá hạn xử lý.
- Các cảnh báo áp dụng đối với Ticket chưa hoàn thành.
- Cán bộ và quản lý được theo dõi cảnh báo trong phạm vi quyền truy cập của mình.
- Ticket đã hoàn thành không tiếp tục phát sinh cảnh báo quá hạn mới cho cùng lần xử lý.

**Trạng thái:** Ngưỡng 25% và quy tắc cảnh báo cần được xác nhận.

---

### BR-05 – Quy tắc mở lại Ticket (Ticket Reopen Window)

**Mô tả**

Sinh viên được phép mở lại Ticket đã hoàn thành trong khoảng thời gian quy định nếu vấn đề chưa được giải quyết thỏa đáng.

**Quy tắc**

- Chỉ Ticket ở trạng thái `Hoàn thành` mới đủ điều kiện mở lại.
- Sinh viên có quyền truy cập Ticket được phép yêu cầu mở lại.
- Thời gian cho phép mở lại là 72 giờ kể từ thời điểm Ticket được chuyển sang `Hoàn thành`.
- Sau khi hết thời hạn, Ticket không còn được phép mở lại.
- Khi Ticket được mở lại, hệ thống phải ghi nhận sự kiện vào lịch sử xử lý.

**Quy tắc đóng Ticket**

- Sau 72 giờ kể từ thời điểm hoàn thành, Ticket được xem là đã kết thúc thời hạn mở lại.
- Ticket giữ trạng thái `Resolved` khi hết thời hạn mở lại. Sự kiện mở lại đưa Ticket về `In Progress` theo [vòng đời Ticket](state-transition.md).
- Hệ thống kiểm thời hạn ở API cho mọi yêu cầu mở lại.

**Điều kiện cần xác nhận**

- Xác nhận phương án 72 giờ liên tục đang dùng trong PRD, hoặc cập nhật đồng bộ nếu trường chọn cách tính khác.
- Xác nhận phương án `Resolved` → `In Progress` đang được dùng thống nhất trong kế hoạch.
- Chính sách SLA áp dụng sau khi mở lại.
- Xác nhận điều kiện hết hạn mở lại, Ticket tiếp tục giữ `Resolved`.

**Trạng thái:** Thời hạn 72 giờ và quy tắc đóng Ticket cần được xác nhận.

---

### BR-06 – Chính sách mật khẩu (Password Policy)

Áp dụng cho đặt lại mật khẩu ([FR-AUTH-02](../03-modules/M01-auth-rbac/prd.md#fr-auth-02--đặt-lại-mật-khẩu)) và mật khẩu ban đầu do quản trị cấp.

| Thuộc tính | Giá trị đề xuất |
|---|---|
| Độ dài | 8 đến 64 ký tự |
| Thành phần bắt buộc | Ít nhất 1 chữ hoa, 1 chữ thường và 1 chữ số |
| Không được trùng | Định danh đăng nhập; mật khẩu đang dùng |

Khi mật khẩu không đạt, hệ thống nêu từng điều kiện còn thiếu.

**Trạng thái:** Đã chốt ngày 25/11/2026. Đại diện CNTT Aurora University xác nhận theo giá trị đề xuất tại [OQ-09](../08-project/open-questions.md) (Mô phỏng).

---

### BR-07 – Xác minh khi đặt lại mật khẩu (Reset Verification)

- Hệ thống gửi liên kết đặt lại một lần tới email đã đăng ký của tài khoản.
- Liên kết có hiệu lực **30 phút** kể từ khi tạo và chỉ dùng được một lần.
- Yêu cầu mới làm vô hiệu liên kết cũ chưa dùng của cùng tài khoản.
- Phản hồi trên màn hình giống nhau dù tài khoản có tồn tại hay không.

**Trạng thái:** Đã chốt ngày 25/11/2026. Đại diện CNTT Aurora University xác nhận theo giá trị đề xuất tại [OQ-09](../08-project/open-questions.md) (Mô phỏng).

---

### BR-08 – Thao tác phải ghi nhật ký (Audit Scope)

| Nhóm | Thao tác |
|---|---|
| Xác thực | Đăng nhập thành công, đăng nhập thất bại, đăng xuất, đặt lại mật khẩu |
| Tài khoản | Tạo, cập nhật, khóa, mở tài khoản; gán hoặc đổi vai trò |
| Ticket | Đổi trạng thái, đổi mức ưu tiên, phân công, phân công lại, chuyển phòng, chuyển cấp, mở lại |
| Cấu hình | Thay đổi danh mục, phòng ban, routing, SLA, lịch làm việc, mẫu phản hồi, FAQ |
| Dữ liệu | Xuất CSV; truy cập Ticket hoặc tệp bị từ chối |

Mỗi bản ghi gồm người thực hiện, vai trò, hành động, đối tượng, giá trị trước và sau (nếu có), thời điểm (UTC+7) và kết quả. Thời gian lưu đề xuất là 12 tháng.

**Trạng thái:** Đề xuất, chốt tại [OQ-09](../08-project/open-questions.md).

---

### BR-09 – Giới hạn ghi chú nội bộ (Internal Note Limit)

- Mỗi ghi chú nội bộ tối đa **2.000 ký tự**.
- Tệp đính kèm của ghi chú theo [BR-02](#br-02--quy-định-tệp-đính-kèm-attachment-rules).

**Trạng thái:** Đề xuất, chốt tại [OQ-09](../08-project/open-questions.md).

---

### BR-10 – Gửi lại Email thông báo (Email Retry)

- Khi gửi Email lỗi, hệ thống thử lại tối đa **3 lần**, sau 5 phút, 15 phút và 60 phút.
- Mỗi cặp sự kiện và người nhận chỉ có một Email thành công; xử lý lại cùng sự kiện không gửi trùng.
- Sau lần thử cuối vẫn lỗi, trạng thái gửi là `Thất bại` và lỗi được ghi cho vận hành. Thông báo trong hệ thống vẫn giữ nguyên.

**Trạng thái:** Đề xuất, chốt tại [OQ-09](../08-project/open-questions.md).

## 3. Nguyên tắc áp dụng (Rule Enforcement)

- Các Business Rules được áp dụng thống nhất cho những chức năng liên quan.
- Người dùng chỉ được thực hiện các thao tác phù hợp với quyền hạn đã được cấp.
- Các thay đổi quan trọng đối với Ticket phải được ghi nhận trong lịch sử xử lý.
- Các quy tắc cần được xác nhận trước khi trở thành tiêu chí nghiệm thu chính thức.
- Mọi thay đổi sau khi khóa phạm vi phải tuân theo quy trình Change Request nếu ảnh hưởng đến phạm vi, chi phí hoặc tiến độ.

## 4. Quan hệ với tài liệu khác (Related Documents)

- [Vòng đời và chuyển đổi trạng thái Ticket](state-transition.md).
- [Phân luồng, phân công và chuyển cấp Ticket](../03-modules/M03-staff-desk/prd.md).
- Ma trận SLA và cảnh báo tại BR-03, BR-04 trong tài liệu này.
- `../01-product/product-scope.md`: Phạm vi sản phẩm.
- `../03-modules/`: Yêu cầu chức năng của từng module.