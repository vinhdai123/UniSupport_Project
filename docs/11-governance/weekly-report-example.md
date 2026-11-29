# Báo cáo tuần minh họa UniSupport

**Báo cáo tuần 1 (05/10–09/10/2026)** — Mô phỏng. Lập ngày 09/10/2026 theo mẫu tại [Reporting](reporting.md#3-mẫu-báo-cáo-tuần-tóm-tắt-weekly-report-template). Người lập là PM kiêm BA. Người nhận là ban quản lý dự án và đại diện Aurora University. Baseline áp dụng là Master Plan 3.0, khởi động 05/10/2026, MS-08 ngày 12/03/2027.

**Trạng thái chung: Vàng.** Công việc tuần 1 đúng lịch, nhưng còn các quyết định nghiệp vụ phải chốt trước MS-01 (06/11/2026) theo [câu hỏi mở](../08-project/open-questions.md).

## Kết quả trong tuần

| WBS | Công việc theo baseline | Đầu ra dự kiến trong tuần | Trạng thái |
| --- | --- | --- | --- |
| 1.1 | Khởi động dự án, phân công, thống nhất Team Charter | Biên bản họp khởi động, danh sách đầu mối hai bên | Theo lịch |
| 1.2 | Khảo sát quy trình hỗ trợ sinh viên (05/10–16/10) | Lịch phỏng vấn các phòng ban, danh sách tài liệu nhà trường cần cung cấp | Đang làm, hoàn thành tuần 2 |
| 3.1 | Chuẩn bị môi trường Staging (bắt đầu 19/10) | Chưa đến kỳ | Chưa bắt đầu |

## Theo dõi tiến độ và giờ công

Số liệu thực hiện lấy theo [Monitoring](monitoring.md). Báo cáo minh họa chưa có dữ liệu thực thi nên giờ công thực tế, PV, EV, AC và SPI/CPI ghi **N/A — chưa có dữ liệu thực thi**. Khi có dữ liệu, PM cộng giờ từ comment trên parent task, đối chiếu dòng tuần 1 trong sheet Resources, và không cộng trùng giờ giữa parent task và việc con.

## Rủi ro và quyết định cần chốt

| Nội dung | Người theo dõi | Ảnh hưởng | Hạn và bước tiếp theo |
| --- | --- | --- | --- |
| Luồng đăng nhập ưu tiên và tài khoản thử cho MS-01 (A-02, R-13) | PM/BA | Nếu chưa chốt cuối tuần 2, WBS 3.3 và 3.6 bị dời, MS-01 có nguy cơ trễ | Đại diện trường xác nhận trước 16/10/2026 |
| SLA, lịch làm việc, ma trận quyền (OQ-05) | PM/BA | Chặn AC của FR-STF-07, FR-ADM-06, FR-AUTH-04 khi khóa PRD tại MS-01 | Chốt trước 06/11/2026 (MS-01) theo hạn tại câu hỏi mở |
| Thời hạn mở lại và giới hạn tệp (OQ-03, OQ-04) | PM/BA | Chặn AC và test của FR-STU-01, FR-STU-04 | Chốt trước 06/11/2026 (MS-01) theo hạn tại câu hỏi mở |

## Kế hoạch tuần tiếp theo

Hoàn tất khảo sát WBS 1.2, bắt đầu 1.3–1.5 (bài toán, phạm vi đăng nhập ưu tiên, quy trình Ticket bốn trạng thái). PM gửi danh sách câu hỏi mở cho đầu mối nhà trường kèm hạn chốt. Đề nghị đổi phạm vi từ khách (nếu có) được ghi theo [quy trình thay đổi](change-control.md).

---

**Báo cáo tuần 8 (23/11–27/11/2026)** — Mô phỏng. Lập ngày 27/11/2026 theo cùng mẫu. Người lập là PM kiêm BA, người nhận là ban quản lý dự án và đại diện Aurora University. Baseline áp dụng là Master Plan 3.2. Trạng thái mốc lấy từ [Trạng thái mốc](../08-project/master-plan.md#trạng-thái-mốc-mô-phỏng).

**Trạng thái chung: Vàng.** MS-02 được xác nhận đúng hạn ngày 27/11/2026, nhưng OQ-03 đến OQ-06 quá hạn chốt từ 06/11/2026. Một số mục đến hạn muộn nhất ngày 27/11/2026, trước khi WBS 4.1 bắt đầu ngày 30/11/2026.

## Kết quả trong tuần 8

| WBS | Công việc theo baseline | Đầu ra | Trạng thái |
| --- | --- | --- | --- |
| 3.4 | Đặt lại mật khẩu và quyền chức năng | Đặt lại mật khẩu theo BR-06, BR-07 (chốt 25/11/2026), màn hình S02 ([#56](https://github.com/vinhdai123/UniSupport_Project/issues/56)) | Hoàn thành — Mô phỏng |
| 3.7 | Quản trị tài khoản, gán vai trò | Màn hình S03 và API tài khoản ([#80](https://github.com/vinhdai123/UniSupport_Project/issues/80)) | Hoàn thành — Mô phỏng |
| 3.5 | Tích hợp, sửa lỗi và hồi quy quyền trước MS-02 | Kết quả kiểm theo bốn vai trò ([#88](https://github.com/vinhdai123/UniSupport_Project/issues/88), [#11](https://github.com/vinhdai123/UniSupport_Project/issues/11)) | Hoàn thành — Mô phỏng |
| 3.8 | Chuẩn bị model/API và UI dùng chung cho MS-03 | Thành phần và dữ liệu giả lập cho WBS 4.1 | Hoàn thành — Mô phỏng |
| MS-02 | Khách dùng thử và xác nhận | Email xác nhận của đại diện nghiệp vụ Aurora University | Xác nhận 27/11/2026 — Mô phỏng |

## Theo dõi tiến độ và giờ công tuần 8

- Tiến độ task theo [Monitoring](monitoring.md): MS-01 21/21 và MS-02 9/9 issue đã đóng theo xác nhận mốc. MS-03 0/7, bắt đầu từ 30/11/2026.
- Giờ kế hoạch tuần 8 theo sheet Resources: 178 giờ cơ sở và 1 giờ dự phòng CR.01.
- Giờ công thực tế, PV, EV, AC và SPI/CPI: **Chưa đo**, chưa có dữ liệu thực thi.

## Rủi ro và quyết định cần chốt

| Nội dung | Người theo dõi | Ảnh hưởng | Hạn và bước tiếp theo |
| --- | --- | --- | --- |
| Tệp đính kèm (OQ-04), quyền Ticket/tệp (OQ-05), FR-STU-01/AC-04 và FR-STU-02/AC-03 (OQ-09) | PM/BA | Chặn WBS 4.1–4.2 ([#60](https://github.com/vinhdai123/UniSupport_Project/issues/60), [#61](https://github.com/vinhdai123/UniSupport_Project/issues/61), [#68](https://github.com/vinhdai123/UniSupport_Project/issues/68)) bắt đầu 30/11 | Hạn muộn nhất 27/11/2026. PM báo đại diện trường bằng văn bản theo mục Escalate của [câu hỏi mở](../08-project/open-questions.md). Chưa chốt khi WBS 4.1 bắt đầu thì task phụ thuộc gắn nhãn `blocked` và PM đánh giá đổi lịch theo Change Control. |
| Hạn xử lý lỗi và coverage (OQ-06) | QA, Tech Lead, PM | Chưa dùng làm điều kiện nghiệm thu MS-02; cần cho cổng MS-03 | Đề nghị trường chốt cùng đợt escalate. Chưa chốt thì cổng MS-03 kiểm theo giá trị đề xuất và ghi trạng thái chờ theo [kế hoạch chất lượng](../09-quality/quality-plan.md#xác-nhận-ngưỡng-chất-lượng-oq-06). |
| Cửa sổ mở lại 72 giờ (OQ-03) | PM/BA | Chặn WBS 4.5 | Hạn muộn nhất 25/12/2026. |
| R-07 (16) và R-10 (16) | PM | Thông số chưa chốt và phản hồi chậm có thể làm trễ MS-03, MS-04 | Theo dõi hằng tuần theo [sổ rủi ro](../08-project/risk-register.md). |
| Đã chốt trong tuần | PM | OQ-08 giữ baseline 3.2; OQ-02: Team Charter 2.4 được thông qua; BR-06, BR-07 được xác nhận | Cập nhật tại câu hỏi mở và Master Plan. |

## Kế hoạch tuần 9 (30/11–04/12/2026)

Bắt đầu WBS 4.1 và 4.2 của MS-03 ([#12](https://github.com/vinhdai123/UniSupport_Project/issues/12), [#14](https://github.com/vinhdai123/UniSupport_Project/issues/14), [#60](https://github.com/vinhdai123/UniSupport_Project/issues/60), [#61](https://github.com/vinhdai123/UniSupport_Project/issues/61), [#62](https://github.com/vinhdai123/UniSupport_Project/issues/62), [#68](https://github.com/vinhdai123/UniSupport_Project/issues/68), [#93](https://github.com/vinhdai123/UniSupport_Project/issues/93)). Giờ kế hoạch theo Resources là 84 giờ: Junior Backend 40, Junior Frontend 40, PM/BA 4.

**Cần Aurora University phản hồi:** OQ-04, phần quyền Ticket/tệp của OQ-05, phần hạn lỗi và coverage của OQ-06, FR-STU-01/AC-04 và FR-STU-02/AC-03 của OQ-09, trước khi WBS 4.1 bắt đầu ngày 30/11/2026.

