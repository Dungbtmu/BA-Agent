# ĐÁNH GIÁ YÊU CẦU NGHIỆP VỤ MỚI SO VỚI HIỆN TRẠNG HỆ THỐNG CVM

| Thông tin | Chi tiết |
|---|---|
| Tài liệu được đánh giá | Tài liệu yêu cầu nghiệp vụ hệ thống CVM Pottel — mã BRD-SRS-CVM-2026-02, phiên bản v2.0, ngày 23/12/2026 (Ban nghiệp vụ gửi) |
| Đối chiếu với | URD/SRS CVM V4 (phạm vi đã thống nhất), kết quả họp CVM 21/12/2026, dữ liệu CDR OCS mẫu 30/09/2026, kết quả chạy thử trigger U01 |
| Người lập | Jun (BA) |
| Ngày lập | 31/12/2026 |
| Người nhận | PM — để quyết định phạm vi giai đoạn tiếp theo |
| Phiên bản | v1 |

---

## 1. Kết luận nhanh

1. **Tài liệu v2.0 là bộ yêu cầu mới, không phải bản góp ý cho sản phẩm hiện tại.** Nó mô tả một hệ thống CVM đầy đủ theo chuẩn nhà mạng lớn, rộng hơn nhiều so với phạm vi đang triển khai.
2. **Có 3 thay đổi làm đổi logic gốc của sản phẩm:**
   - CVM **tự lọc tập khách hàng từ dữ liệu thô** (hiện tại: dùng phân khúc có sẵn).
   - CVM **gọi BSS để trao ưu đãi** kèm quản lý ngân sách (hiện tại: chỉ gửi tin).
   - **Duyệt nhiều cấp có Tài chính** (hiện tại: 1 cấp duyệt).
3. Các hạng mục còn lại phần lớn là **nâng cấp** trên nền hiện có, hoặc là **tính năng mới** phụ thuộc vào 3 thay đổi trên (nhóm đối chứng, ROI...).
4. **Rào cản lớn nhất là dữ liệu, không phải tính năng.** Tài liệu v2.0 giả định BSS đã làm sạch dữ liệu và có sẵn API trao ưu đãi. Thực tế hiện CVM chỉ nhận dữ liệu thô từ OCS, chưa nhận gì từ BSS, chưa có Customer 360 và chưa có API trao ưu đãi.
5. **Đề xuất:** giữ nguyên phạm vi giai đoạn hiện tại để đóng gói sản phẩm; đưa yêu cầu mới vào giai đoạn sau theo lộ trình chia nhỏ (Mục 7). Cần PM chốt các quyết định ở Mục 8.

---

## 2. Thực trạng hệ thống hiện tại

> **[A1]** Hiện trạng chức năng ở Mục 2.1 được mô tả theo **phạm vi đã thiết kế trong URD V4**, không phải theo tiến độ code thực tế của Dev. Tại thời điểm lập tài liệu, phần đã tích hợp thực tế là luồng chạy thử trigger U01. Nếu PM cần số liệu tiến độ Dev, cần bổ sung từ team Dev.

### 2.1. Phạm vi chức năng đã thống nhất (URD V4)

| # | Khối chức năng | Nội dung chính |
|---|---|---|
| 1 | Quản lý Chiến dịch | Tạo, sửa, gửi duyệt, duyệt/từ chối, dừng ngay, kích hoạt lại. Trạng thái: Nháp → Chờ duyệt → Đang chạy → Tạm dừng → Kết thúc |
| 2 | Quản lý Mẫu tin nhắn | Tạo, sửa, sao chép, bật/tắt mẫu theo kênh, có biến động và giá trị dự phòng |
| 3 | Quản lý Sự kiện kích hoạt (Trigger) | Danh mục trigger do Admin khai báo; tham số đầu ra; điều kiện lọc theo từng trigger; 3 kiểu chạy Realtime / Near Realtime / Offline |
| 4 | Quản lý Danh sách chặn | Blacklist riêng từng chiến dịch, từng kênh và toàn hệ thống; thêm tay hoặc tải file |
| 5 | Tra cứu Khách hàng | Danh sách KH, Customer 360 (hồ sơ, kênh, lịch sử nhận tin) — đọc trực tiếp từ BSS/OCS, CVM không lưu |
| 6 | Báo cáo & Phân tích | 6 tab: Hiệu quả gửi tin, Tương tác, So sánh chiến dịch, Phân khúc, Phễu chuyển đổi (cửa sổ 24h), Spam & Quá tải; xuất Excel |
| 7 | Bảng điều hành vận hành | 7 chỉ số tổng, sức khỏe hệ thống, giám sát chiến dịch, thống kê trigger |
| 8 | Cấu hình Độ ưu tiên | Gom chiến dịch trùng trigger thành nhóm, kéo-thả thứ tự; khi 1 KH khớp nhiều chiến dịch chỉ gửi chiến dịch ưu tiên cao nhất |

**Các cơ chế kiểm soát đã có trong thiết kế:** giới hạn số tin theo ngày/tuần/tháng và theo từng kênh; giờ giới nghiêm (hủy hoặc hoãn); kiểm tra DNC trước khi gửi; chống xử lý trùng sự kiện; thác đổ kênh (fallback) và gửi lại khi cổng lỗi; nhắc lại khi KH chưa xử lý; biến thể nội dung theo phân khúc.

**Phân khúc khách hàng:** do bộ phận Dữ liệu/BSS định nghĩa sẵn; CVM chỉ chọn để dùng, không tạo mới. Điều kiện lọc thêm nối với nhau bằng AND.

**Vai trò:** 2 vai trò — Admin Hệ thống (duyệt, khai báo trigger) và Quản trị viên Marketing (vận hành chiến dịch).

### 2.2. Tình trạng tích hợp và dữ liệu

| Hạng mục | Tình trạng thực tế |
|---|---|
| Mô hình nhận dữ liệu | CVM nhận bản tin từ Kafka của Cloud-CNTT. OCS là nguồn đẩy |
| Dạng dữ liệu | Chuỗi ký tự ngăn bằng dấu gạch đứng, **không có tên trường**, phải đọc theo vị trí. Có 2 loại đang dùng: kích hoạt SIM (118 trường) và nạp tiền (23 trường) |
| Đặc điểm cần xử lý | Định dạng thời gian không thống nhất giữa các loại bản tin; số tiền lưu số âm và đang giả định nhân 10.000; topic nạp tiền chỉ có giao dịch thành công |
| Dữ liệu từ BSS | **Chưa nhận được** (họp 21/12) |
| Customer 360 phía CNTT | **Đang xây dựng, chưa có** |
| Thông tin thuê bao trong CDR | Đã đề nghị đối tác bổ sung để tính phân khúc; chưa có |
| DNC | Dùng bảng tạm; CNTT mặc định cho qua với các số trong bảng, không kiểm tra thêm |
| Chạy thử | Đang chạy thử trigger U01 — Nạp tiền thành công lần ≥ 2. Chưa có cổng gửi tin nên Dev giả lập gửi thành công và lưu lịch sử |
| Số test | MVNO có số test, liên hệ khi cần |

### 2.3. Tình trạng kênh gửi tin

| Kênh | Tình trạng |
|---|---|
| SMS | CNTT cung cấp được |
| USSD | CNTT cung cấp được |
| Email | Cần cấp thêm tài khoản |
| Zalo OA | Chưa có thông tin |
| Banner, Push trên App | Chưa có đầu mối liên hệ |

---

## 3. Đối chiếu từng phần yêu cầu mới với hiện trạng

**Cách đọc bảng:**
- **Hiện trạng:** Đã có / Có một phần / Chưa có — so với phạm vi URD V4.
- **Loại thay đổi:**
  - **Nâng cấp** — gắn thêm vào cái đang có, không đổi logic gốc.
  - **Cốt lõi** — đổi logic vận hành gốc của sản phẩm.
  - **Mới** — chức năng chưa từng có trong phạm vi.
- **Khả thi về dữ liệu:** Sẵn sàng / Phụ thuộc (cần nguồn chưa có).

### 3.1. Kiến trúc và dữ liệu (Mục 1–2 tài liệu v2.0)

| Yêu cầu mới | Hiện trạng | Loại | Khả thi dữ liệu | Nhận xét |
|---|---|---|---|---|
| Mô hình 3 tầng OCS → BSS → CVM; BSS làm sạch dữ liệu theo Data Contract | Có một phần — thực tế đang là OCS → Kafka CNTT → CVM, chưa có BSS | Cốt lõi | Phụ thuộc | Hiện đang chạy theo đúng "phương án dự phòng" của chính tài liệu v2.0: CVM tự xử lý dữ liệu thô (ví dụ U01 tự đếm số lần nạp) |
| CVM lưu kho dữ liệu khách hàng (Data Mart) 9 nhóm dữ liệu | Chưa có — URD quy định Customer 360 đọc trực tiếp BSS/OCS, CVM không lưu | Cốt lõi | Phụ thuộc | Đổi vai trò CVM từ "hệ thống vận hành chiến dịch" sang "kho dữ liệu khách hàng". Ảnh hưởng lớn đến hạ tầng và bảo mật dữ liệu cá nhân |
| Chuẩn tích hợp: file CSV qua SFTP, hoặc Kafka/API dạng JSON, thời gian YYYY-MM-DD HH:MM:SS | Chưa khớp — dữ liệu thật là chuỗi không tên trường, thời gian nhiều định dạng | — | — | Chuẩn trong tài liệu chưa phản ánh dữ liệu đang nhận. Cần chốt lại với OCS/CNTT |
| Kiểm tra chất lượng dữ liệu (trùng số, tỷ lệ rỗng, sụt >10% so với trung bình 7 ngày) | Chưa có | Nâng cấp | Sẵn sàng | Hợp lý, nên có sớm vì dữ liệu thô dễ lỗi |
| Báo cáo phân tích trước chiến dịch (phân bổ thuê bao theo ARPU, gói, địa bàn...) | Chưa có | Mới | Phụ thuộc | Cần kho dữ liệu khách hàng |

### 3.2. Bước 1 — Điều kiện và phân khúc

| Yêu cầu mới | Hiện trạng | Loại | Khả thi dữ liệu | Nhận xét |
|---|---|---|---|---|
| CVM tự lọc tập khách từ dữ liệu thô, không cần viết SQL | Chưa có — phân khúc do bộ phận Dữ liệu tạo sẵn | **Cốt lõi** | Phụ thuộc | Thay đổi lớn nhất. Đảo ngược quyết định phạm vi "CVM chỉ dùng phân khúc" |
| Điều kiện lồng AND/OR/NOT không giới hạn cấp, kéo-thả | Có một phần — AND/OR ở cấp trigger và phân khúc; điều kiện lọc thêm chỉ AND | Nâng cấp | Sẵn sàng | Làm lại phần giao diện điều kiện |
| Dropdown chọn 1 hoặc nhiều giá trị, có tìm kiếm | Có một phần — điều kiện kiểu danh mục đã có | Nâng cấp | Sẵn sàng | — |
| Bộ toán tử theo kiểu dữ liệu, ngày tương đối | Có một phần — đã có bảng toán tử theo kiểu dữ liệu | Nâng cấp | Sẵn sàng | Bổ sung ngày tương đối (trong N ngày qua, còn N ngày tới hạn) |
| Dán danh sách hàng loạt, tự làm sạch, đối chiếu danh mục | Chưa có (chỉ có tải file danh sách chặn/cho phép) | Nâng cấp | Sẵn sàng | — |
| Kiểm tra hợp lệ tức thì, phát hiện điều kiện mâu thuẫn | Có một phần | Nâng cấp | Sẵn sàng | — |
| Ước lượng số thuê bao thỏa điều kiện trong 5–10 giây | Chưa có — đã **chủ động bỏ** từ URD V4.5 vì điều kiện tách theo kênh nên không ra một con số chính xác | Cốt lõi | Phụ thuộc | Muốn đếm được phải có kho dữ liệu khách hàng trong CVM |
| Lưu bộ điều kiện thành phân khúc tái sử dụng | Chưa có | Cốt lõi | Phụ thuộc | Đi kèm thay đổi "CVM tự tạo phân khúc" |

### 3.3. Bước 2 — Kiểm soát, phân xử và phê duyệt

| Yêu cầu mới | Hiện trạng | Loại | Khả thi dữ liệu | Nhận xét |
|---|---|---|---|---|
| Giới hạn số tin theo kênh và tổng mọi kênh | **Đã có** | — | Sẵn sàng | Khớp |
| Tin giao dịch (cảnh báo khóa, xác nhận giao dịch) được vượt hạn mức quảng cáo | Chưa có — hạn mức chỉ áp cho tin marketing, chưa phân loại tin | Nâng cấp | Sẵn sàng | Nên bổ sung |
| Loại trừ DND theo Nghị định 91/2020 | Có một phần — CVM kiểm DNC của BSS; hiện dùng bảng tạm | Nâng cấp | Phụ thuộc | Cần nguồn DND chính thức. Tài liệu v2.0 đặt DND ở CVM/CRM, khác URD (DNC thuộc BSS) |
| Blacklist toàn hệ thống và riêng từng chiến dịch | **Đã có** | — | Sẵn sàng | Khớp |
| Phân xử khi 1 KH khớp nhiều chiến dịch; màn hình kéo-thả độ ưu tiên | **Đã có** | — | Sẵn sàng | Khớp. Tài liệu v2.0 thêm "đổi thứ tự phải qua phê duyệt" — cần xác nhận |
| Nhóm đối chứng 5–10% (theo chiến dịch hoặc toàn hệ thống) | Chưa có | Mới | Sẵn sàng | Ảnh hưởng báo cáo và phễu |
| A/B/n testing, tự chọn nhánh thắng | Chưa có | Mới | Sẵn sàng | — |
| Giờ cấm gửi, hàng đợi gửi sáng hôm sau | **Đã có** (hủy hoặc hoãn) | — | Sẵn sàng | Khớp; tài liệu v2.0 có lỗi khung giờ (xem Mục 6) |
| Giới hạn tốc độ gửi (TPS) | Có một phần | Nâng cấp | Phụ thuộc | Phụ thuộc năng lực cổng gửi tin |
| Quy trình duyệt: Nháp → Duyệt nội dung → Duyệt ngân sách → Chờ ngày chạy → Đang chạy → Tạm dừng → Kết thúc | Có một phần — Nháp → Chờ duyệt → Đang chạy → Tạm dừng → Kết thúc, 1 cấp | **Cốt lõi** | Sẵn sàng | Đổi luồng trạng thái, thêm vai trò Trưởng phòng và Tài chính |
| Khóa tham số khi đang chạy; sửa phải duyệt lại | **Đã có** | — | Sẵn sàng | Khớp |
| Trần ngân sách, số suất ưu đãi; cảnh báo 80%, tự dừng 100% | Chưa có | Mới | Phụ thuộc | Chỉ có ý nghĩa khi có Bước 4 (trao ưu đãi) |

### 3.4. Bước 3 — Truyền thông đa kênh và Trigger

| Yêu cầu mới | Hiện trạng | Loại | Khả thi dữ liệu | Nhận xét |
|---|---|---|---|---|
| Trigger 3 chế độ: tức thì (≤ 1–2 giây), gần tức thì, định kỳ | Có một phần — đã phân 3 kiểu chạy; chưa có phản hồi tức thì cho App | Nâng cấp | Phụ thuộc | Phản hồi ≤ 1–2 giây cho SuperApp cần API riêng từ phía App |
| Kết hợp nhiều trigger, chuỗi sự kiện trong khoảng thời gian | Có một phần — kết hợp AND/OR nhiều trigger; chưa có chuỗi theo thời gian | Nâng cấp | Sẵn sàng | — |
| Nhóm trigger Nạp thẻ (thành công, lần đầu, tích lũy, thất bại) | Có một phần — Nạp thành công đang chạy thử (U01) | Nâng cấp | Phụ thuộc | "Thất bại": topic chỉ có giao dịch thành công. "Lần đầu": CVM chỉ đếm từ lúc bắt đầu nhận dữ liệu |
| Nhóm Lưu lượng, Gói cước, Vòng đời SIM, Thời gian | Có một phần — có trong danh mục trigger, mức sẵn sàng dữ liệu khác nhau | — | Phụ thuộc | Đã đánh giá chi tiết trong bộ đánh giá trigger theo CDR |
| Trigger Vị trí (vào/ra vùng, Cell ID) | Chưa có | Mới | Phụ thuộc | Chính tài liệu v2.0 ghi là chưa chắc hạ tầng MVNO cung cấp được |
| Trigger đổi thiết bị (IMEI) | Chưa có | Mới | Phụ thuộc | CDR có mã SIM (IMSI), không có mã máy (IMEI) |
| Trigger hành vi SuperApp (mở App, xem gói chưa mua, đổi điểm) | Có một phần | Nâng cấp | Phụ thuộc | Banner/Push chưa có đầu mối |
| Kênh SMS (175 / Brandname / Flash), biến động, giá trị dự phòng, đếm ký tự | Có một phần — SMS, biến động, giá trị dự phòng đã có | Nâng cấp | Sẵn sàng | Bổ sung cảnh báo có dấu/không dấu và đếm số bản tin |
| Kênh Call Bot (ghi âm, đọc văn bản, bấm phím) | Chưa có | Mới | Phụ thuộc | Chưa có đối tác Call Bot |
| Kênh Zalo ZNS, Push, Banner, Email | Có trong thiết kế | — | Phụ thuộc | Zalo chưa có thông tin; Push/Banner chưa có đầu mối; Email cần tài khoản |
| Kênh Redirect Free Data | Chưa có | Mới | Phụ thuộc | — |
| **Kênh USSD** | **Đã có** — đang dùng cho U01 | — | Sẵn sàng | **Tài liệu v2.0 không nhắc đến USSD** — cần bổ sung |
| Thác đổ kênh theo chi phí (App → Zalo → SMS/Call Bot) | **Đã có** fallback kênh | — | Sẵn sàng | Khớp |
| Đo tỷ lệ mở, bấm | **Đã có** trong báo cáo Tương tác | — | Phụ thuộc | Phụ thuộc cổng gửi trả về trạng thái |
| Lịch gửi: ngay, hẹn giờ, ngày kết thúc hoặc vô hạn | **Đã có** | — | Sẵn sàng | Khớp |
| Lặp lại hàng ngày/tuần/tháng (ví dụ Thứ 3 tuần đầu tháng) | Chưa có — hiện gửi theo sự kiện | Nâng cấp | Sẵn sàng | Cần cho chiến dịch gửi theo danh sách định kỳ |
| Gửi nhắc lại sau X ngày nếu chưa chuyển đổi | **Đã có** (Nhắc lại) | — | Sẵn sàng | Khớp; hiện dừng khi KH không còn thỏa trigger, chưa theo mục tiêu chuyển đổi |

### 3.5. Bước 4 — Trao ưu đãi qua BSS/OCS

| Yêu cầu mới | Hiện trạng | Loại | Khả thi dữ liệu | Nhận xét |
|---|---|---|---|---|
| Cộng tiền khuyến mại | Chưa có | **Cốt lõi** | Phụ thuộc | Cần API BSS, mã giao dịch chống cộng trùng |
| Đăng ký / tặng gói cước | Chưa có | **Cốt lõi** | Phụ thuộc | Cần kiểm tra xung đột gói |
| Cộng hạn sử dụng | Chưa có | **Cốt lõi** | Phụ thuộc | — |
| Cấp voucher, điểm loyalty, quản lý kho mã | Chưa có | **Cốt lõi** | Phụ thuộc | Cần hệ thống voucher/loyalty |
| Giảm giá, hoàn tiền | Chưa có | **Cốt lõi** | Phụ thuộc | — |
| Gửi lại khi lỗi, cảnh báo khi lỗi > 5%, đối soát cuối ngày | Chưa có | **Cốt lõi** | Phụ thuộc | — |

**Đánh giá chung Bước 4:** toàn bộ bước này **chưa có trong phạm vi**. Nó biến CVM thành hệ thống phát sinh chi phí trực tiếp, kéo theo ngân sách, đối soát, duyệt Tài chính và rủi ro cộng nhầm. Bước này phụ thuộc hoàn toàn vào **danh mục API trao ưu đãi của BSS, hiện chưa có**.

### 3.6. Bước 5 — Phản hồi và đánh giá hiệu quả

| Yêu cầu mới | Hiện trạng | Loại | Khả thi dữ liệu | Nhận xét |
|---|---|---|---|---|
| Ghi nhận trạng thái gửi (gửi, đến máy, lỗi, mở, bấm) | **Đã có** | — | Phụ thuộc | Hiện giả lập vì chưa có cổng gửi |
| Phản hồi 2 chiều: SMS nhắn lại, bấm phím Call Bot, bấm nút trên App | Chưa có | Mới | Phụ thuộc | Cần đầu số nhận tin và Call Bot |
| Dừng nhắc khi KH đạt mục tiêu hoặc từ chối | Có một phần | Nâng cấp | Phụ thuộc | Cần định nghĩa "mục tiêu" cho từng chiến dịch |
| Phễu đầy đủ đến chuyển đổi | **Đã có** (tab Phễu chuyển đổi) | — | Phụ thuộc | — |
| Cửa sổ chuyển đổi 24h / 72h / 7 ngày | Có một phần — cố định 24h | Nâng cấp | Sẵn sàng | — |
| Đối chiếu dữ liệu OCS/BSS để xác nhận nạp tiền, mua/gia hạn gói thực tế | Có một phần | Nâng cấp | Phụ thuộc | Nạp tiền có từ OCS; dữ liệu mua/gia hạn gói cần xác nhận nguồn |
| So sánh nhóm nhận tin và nhóm đối chứng; doanh thu tăng thêm; ROI | Chưa có | Mới | Phụ thuộc | Cần nhóm đối chứng (Bước 2) và chi phí ưu đãi (Bước 4) |
| Tỷ lệ giữ chân sau 30/60 ngày | Chưa có | Mới | Phụ thuộc | Cần dữ liệu rời mạng |
| Tự gửi báo cáo tuần/tháng cho lãnh đạo | Chưa có | Nâng cấp | Sẵn sàng | — |
| Ghi ngược lịch sử tiếp cận vào kho dữ liệu | Có một phần — đã ghi lịch sử nhận tin theo KH | Nâng cấp | Sẵn sàng | — |

### 3.7. Nền tảng dùng chung và yêu cầu phi chức năng

| Yêu cầu mới | Hiện trạng | Loại | Khả thi dữ liệu | Nhận xét |
|---|---|---|---|---|
| Danh mục gói cước, ưu đãi, địa phương, biến động, mẫu tin | Có một phần — có thư viện mẫu tin và biến động | Nâng cấp | Phụ thuộc | Cần nguồn danh mục gói từ BSS |
| Phân quyền 5 vai trò (Chuyên viên, Trưởng phòng, Tài chính, Admin kỹ thuật, Xem báo cáo) | Có một phần — 2 vai trò | Cốt lõi | Sẵn sàng | Đi kèm duyệt nhiều cấp |
| Nhật ký thao tác, lưu tối thiểu 24 tháng | Có một phần — chưa quy định thời gian lưu | Nâng cấp | Sẵn sàng | Nên bổ sung |
| Che SĐT/CCCD khi hiển thị và xuất file theo phân quyền | Chưa chốt — đang là câu hỏi mở OQ-11, chặn Dev phần Customer 360 | Nâng cấp | Sẵn sàng | **Tài liệu v2.0 cho hướng giải OQ-11** |
| Hiệu năng: hàng triệu thuê bao, 500–2.000 tin/giây, mở rộng ngang, sẵn sàng cao | Có một phần | — | — | Thuộc phạm vi SA, cần SA đánh giá |
| Tuân thủ Nghị định 13/2023 (dữ liệu cá nhân), 91/2020 (chống tin rác) | Có một phần | Nâng cấp | — | Nếu CVM lưu kho dữ liệu khách hàng (Mục 3.1) thì nghĩa vụ tuân thủ tăng đáng kể |

---

## 4. Tổng hợp mức độ thay đổi

### 4.1. Phân loại

| Loại | Nội dung | Ảnh hưởng đến sản phẩm hiện tại |
|---|---|---|
| **Đã có, khớp** | Giới hạn số tin, Blacklist, phân xử độ ưu tiên, giờ cấm, khóa tham số khi chạy, fallback kênh, lịch gửi cơ bản, nhắc lại, phễu, trạng thái gửi | Không ảnh hưởng |
| **Nâng cấp** | Điều kiện lồng nhiều cấp, dán danh sách, ngày tương đối, tin giao dịch vượt hạn mức, lặp tuần/tháng, cửa sổ chuyển đổi, đếm ký tự SMS, nhật ký 24 tháng, che thông tin, kiểm tra chất lượng dữ liệu, báo cáo tự gửi | Gắn thêm, không đổi logic gốc |
| **Cốt lõi** | (1) CVM tự lọc tập khách và lưu kho dữ liệu khách hàng; (2) trao ưu đãi qua BSS kèm ngân sách; (3) duyệt nhiều cấp và 5 vai trò | **Đổi logic gốc** — phải thiết kế lại các khối Chiến dịch, Phân khúc, Phân quyền và Báo cáo |
| **Mới** | Nhóm đối chứng, A/B test, ROI/doanh thu tăng thêm, giữ chân, phản hồi 2 chiều, Call Bot, Redirect, trigger vị trí và đổi máy, báo cáo trước chiến dịch | Thêm phân hệ mới; phần lớn phụ thuộc nhóm Cốt lõi |

### 4.2. Vì sao 3 thay đổi cốt lõi làm đổi logic sản phẩm

1. **CVM tự lọc tập khách hàng.** Hiện tại CVM vận hành theo sự kiện: KH phát sinh sự kiện thì kiểm tra điều kiện rồi gửi. Yêu cầu mới thêm mô hình chọn tập khách trước từ kho dữ liệu, rồi mới gửi. Muốn vậy CVM phải lưu và cập nhật toàn bộ dữ liệu thuê bao. Điều này ngược với nguyên tắc hiện tại "CVM không lưu dữ liệu KH" và kéo theo nghĩa vụ bảo vệ dữ liệu cá nhân.
2. **Trao ưu đãi qua BSS.** CVM chuyển từ "kênh truyền thông" sang "hệ thống tác động trực tiếp vào tài khoản thuê bao". Mọi lỗi đều thành tổn thất tiền thật, nên cần chống cộng trùng, đối soát, trần ngân sách và duyệt Tài chính.
3. **Duyệt nhiều cấp.** Luồng trạng thái chiến dịch là xương sống của các khối Chiến dịch, Độ ưu tiên và Báo cáo. Thêm trạng thái và cấp duyệt ảnh hưởng đến gần như mọi màn hình chiến dịch đã thiết kế.

---

## 5. Rủi ro và phụ thuộc dữ liệu

| # | Phụ thuộc | Hiện trạng | Hạng mục bị chặn |
|---|---|---|---|
| D1 | Dữ liệu thuê bao từ BSS (hồ sơ, gói, phân khúc) | Chưa có | Tự lọc tập khách, Customer 360, báo cáo theo phân khúc |
| D2 | API trao ưu đãi của BSS | Chưa có | Toàn bộ Bước 4, ngân sách, ROI |
| D3 | Data Contract chốt | Đang làm; Ban nghiệp vụ cần mẫu dữ liệu OCS và ý nghĩa từng trường | Hầu hết hạng mục dữ liệu |
| D4 | Cổng gửi tin và trạng thái trả về | SMS/USSD có; các kênh khác chưa | Đo mở/bấm, phễu, phản hồi 2 chiều |
| D5 | Nguồn dữ liệu cho trigger: nạp thất bại, nạp lần đầu, sinh nhật, vị trí, đổi máy, giới tính/xưng hô, nghề nghiệp | Không có trong CDR hiện tại | Các trigger và biến nội dung tương ứng |
| D6 | Danh sách DND chính thức | Đang dùng bảng tạm | Tuân thủ Nghị định 91 |
| D7 | Đối tác Call Bot, đầu số nhận SMS | Chưa có | Kênh Call Bot, phản hồi 2 chiều |

---

## 6. Điểm chưa rõ và mâu thuẫn trong tài liệu v2.0

| # | Vấn đề | Đề nghị |
|---|---|---|
| M1 | Khung giờ cấm không khớp: giờ được gửi 08:00–20:30, nhưng giờ cấm 21:00–07:30 → hai khoảng 20:30–21:00 và 07:30–08:00 không thuộc bên nào | Ban nghiệp vụ chốt lại một khung |
| M2 | Thiếu kênh USSD, trong khi đây là kênh CNTT đã xác nhận và đang dùng chạy thử | Bổ sung USSD |
| M3 | Mục 2.2 mô tả chuẩn dữ liệu JSON/CSV, không khớp dữ liệu OCS thật | Cập nhật theo dữ liệu thật sau khi chốt Data Contract |
| M4 | Bước 1 lọc "trực tiếp từ dữ liệu thô", trong khi Mục 1.3 nói BSS làm sạch trước khi đẩy sang | Làm rõ lọc trên dữ liệu nào |
| M5 | Bước 2 "Kiểm soát" ghi là chạy trước khi chiến dịch chạy; với chiến dịch theo sự kiện thì hạn mức, DND, giờ cấm phải kiểm tại lúc mỗi sự kiện đến | Làm rõ thời điểm kiểm soát |
| M6 | Phễu đi từ "Đủ điều kiện" sang "Mục tiêu" nhưng chưa nói tách nhóm đối chứng ra trước — nếu không tách, số ROI sai | Bổ sung bước tách nhóm đối chứng |
| M7 | Phụ lục danh mục trường dữ liệu chưa có; 9 nhóm dữ liệu ở Mục 2.1 mới là ví dụ | Bổ sung phụ lục trước khi đánh giá chi tiết |
| M8 | Không phân giai đoạn hoặc mức ưu tiên cho các yêu cầu | Đề nghị Ban nghiệp vụ gắn mức ưu tiên |

---

## 7. Đề xuất hướng đi cho giai đoạn tiếp theo

### 7.1. Các phương án

| Phương án | Nội dung | Ưu điểm | Nhược điểm |
|---|---|---|---|
| **A. Hoàn thiện bản hiện tại, nhận nâng cấp nhỏ** | Đóng gói phạm vi URD V4; bổ sung các nâng cấp không phụ thuộc dữ liệu mới (che thông tin, nhật ký 24 tháng, tin giao dịch vượt hạn mức, kiểm tra chất lượng dữ liệu, USSD) | Có sản phẩm chạy thật sớm; rủi ro thấp; không phụ thuộc BSS | Chưa đáp ứng các mong muốn lớn của Ban nghiệp vụ |
| **B. A + đo lường ở mức gửi tin** | Như A, thêm nhóm đối chứng, A/B test nội dung, cửa sổ chuyển đổi linh hoạt, lặp lịch tuần/tháng | Bắt đầu đo được hiệu quả thật; vẫn chưa cần API ưu đãi | Cần thêm thời gian; đo doanh thu tăng thêm chỉ chính xác khi có dữ liệu nạp/gói đầy đủ |
| **C. Chuyển sang mô hình mới toàn bộ** | Làm cả 3 thay đổi cốt lõi và Bước 4 | Đáp ứng đầy đủ tài liệu v2.0 | Phải thiết kế lại phần lớn sản phẩm; bị chặn bởi D1, D2, D3; rủi ro trễ cao vì phụ thuộc bên ngoài |

### 7.2. Đề xuất

- **Giai đoạn hiện tại:** phương án **A**. Đóng gói sản phẩm theo phạm vi đã thống nhất. Giữ thay đổi ở mức nâng cấp nhỏ, không đụng logic gốc.
- **Giai đoạn kế tiếp:** phương án **B**, bắt đầu khi giai đoạn hiện tại đã nghiệm thu.
- **Giai đoạn sau nữa:** 3 thay đổi cốt lõi và Bước 4, **chỉ khởi động khi đủ 3 điều kiện**: đã chốt Data Contract (D3), đã có dữ liệu thuê bao từ BSS (D1), đã có danh mục API trao ưu đãi (D2). Trước khi làm cần một vòng phân tích riêng để thiết kế lại các khối bị ảnh hưởng.

Thời gian cụ thể cho từng giai đoạn cần team Dev và SA ước lượng sau khi PM chốt phương án.

---

## 8. Các quyết định cần PM chốt

- [ ] **Q1:** Tài liệu v2.0 là định hướng dài hạn hay phạm vi bắt buộc cho giai đoạn tiếp theo?
- [ ] **Q2:** Đồng ý giữ nguyên phạm vi giai đoạn hiện tại (phương án A) để đóng gói sản phẩm?
- [ ] **Q3:** Có nhận các nâng cấp nhỏ vào giai đoạn hiện tại không: che thông tin (giải OQ-11), nhật ký 24 tháng, tin giao dịch vượt hạn mức, kiểm tra chất lượng dữ liệu?
- [ ] **Q4:** Có chấp nhận về nguyên tắc việc CVM lưu kho dữ liệu khách hàng (đổi nguyên tắc "CVM không lưu dữ liệu KH") cho giai đoạn sau không?
- [ ] **Q5:** Ai chịu trách nhiệm thúc BSS cung cấp dữ liệu thuê bao và API trao ưu đãi, và mốc dự kiến?
- [ ] **Q6:** Có cần phản hồi Ban nghiệp vụ các điểm M1–M8 trước khi họ cập nhật tài liệu không?
