# Đặc tả Trigger E01 — SIM kích hoạt lần đầu

> Phiên bản: v1.1 — 16/12/2026 (đối chiếu lại với sheet "Data Contract Template CVM")
> Trạng thái: **DRAFT — sẵn sàng cho Dev bắt đầu, còn 9 câu hỏi mở cần CNTT/BSS/PO xác nhận (Mục 10)**
> Nguồn dữ liệu: bản tin OCS `CDR_ACTIVE` qua Kafka của Cloud-CNTT — theo file `Mo ta cac truong event Kafka va CDR 2026 (update).xlsx` (CNTT gửi, 16/12/2026)
> Đối chiếu với: Google Sheet `Trigger-CVM` — sheet **"Data Contract Template CVM"** mục 1.1 (trường dữ liệu, tham số tin nhắn, comment từ BSS) và sheet "Điều kiện con (Trigger)" mã E01 (điều kiện lọc)
> Tài liệu liên quan: `data-contract-template-lifecycle.md` (Mục 1.1), `trigger-sub-conditions.md` (E01), URD/SRS CVM `urd-srs-v4.md` Mục II.6 (pipeline chặn gửi chung)

---

## 1. Thông tin chung

| Mục | Nội dung |
|---|---|
| Mã trigger | `E01` |
| Tên | SIM kích hoạt lần đầu |
| Nhóm | Kích hoạt / Viễn thông |
| Mục đích nghiệp vụ | Chào mừng khách hàng ngay sau khi SIM được kích hoạt lần đầu, giới thiệu dịch vụ, gợi ý cài ứng dụng hoặc đăng ký gói. Đồng thời ghi nhận **mốc NGAY_0** — điểm gốc của toàn bộ hành trình khách hàng mới |
| Loại xử lý | Near Realtime — xử lý theo từng bản tin ngay khi nhận |
| Nguồn | OCS, bản tin `CDR_ACTIVE`, topic Kafka `t-mvno-ocs-active`. CVM là bên nhận (consumer), không có API hai chiều |
| Thời gian gửi mục tiêu | 30–60 phút sau thời điểm kích hoạt (theo sheet "Tổng hợp") |
| Kênh gợi ý | USSD (theo tài liệu tích hợp hiện có); kênh thực tế do campaign cấu hình |
| Trigger phụ thuộc vào E01 | E02 (chưa cài app sau 24h), E05 (chưa phát sinh cước sau 72h), E07 (mốc 7 ngày), E11 (tổng kết ngày 30), U09 (kỷ niệm ngày kích hoạt SIM) — tất cả tính thời gian từ NGAY_0 do E01 ghi nhận |

**Vì sao làm E01 trước:** chỉ cần một loại bản tin, mỗi bản tin tương ứng đúng một sự kiện kích hoạt, cả 3 điều kiện lọc bắt buộc và 4/8 trường bắt buộc của Data Contract đều lấy được từ bản tin hoặc tính trực tiếp, và không phụ thuộc danh mục nào chưa có.

---

## 2. Nguồn dữ liệu — bản tin `CDR_ACTIVE`

### 2.1 Cách bản tin được gửi

- OCS phát một bản tin mỗi khi thuê bao được kích hoạt. Theo mẫu, đó là lúc khách gọi tới đầu số **900** để kích hoạt SIM (`CALLED_NBR = 900`, `SESSION_ID` bắt đầu bằng `ACTIVATECDR`).
- OCS **cũng gửi lại bản tin này khi thuê bao được kích hoạt lại** (ví dụ mở lại sau khóa). Vì vậy CVM phải tự phân biệt "lần đầu" với "kích hoạt lại" — xem Mục 5.
- Bản tin là **một dòng chữ, các giá trị cách nhau bằng dấu `|`, không kèm tên trường**. Muốn biết giá trị nào là gì phải đếm theo vị trí, bắt đầu từ **vị trí 0**.
- Một bản tin `CDR_ACTIVE` đầy đủ có **118 vị trí** (0 đến 117).

### 2.2 Bản tin mẫu

```
0|452110100000001|84755000075|0|900|84755000075|null|0|1|0|0|0|2|0|1005|1|1|1|1|0|0|12345|101100699|2026-11-30 03:35:39 PM|2||ACTIVATECDR;2026/11/30 15:35:39|||N|900|0|0|6|0|||0|||…(các vị trí còn lại để trống)
```

### 2.3 Các vị trí CVM sử dụng

Chỉ đọc các vị trí dưới đây; các vị trí khác (chủ yếu là tiền và tài khoản bị trừ) không dùng cho E01.

| Vị trí | Tên trường | Giá trị mẫu | Ý nghĩa | CVM dùng để |
|---|---|---|---|---|
| 0 | `CDR_ERROR_NO` | `0` | Mã lỗi bản ghi; `0` = bản ghi bình thường | Lọc bản tin hợp lệ (BR-E01-03) |
| 1 | `BILLING_IMSI` | `452110100000001` | Mã định danh SIM | Lưu tham khảo; không dùng cho điều kiện |
| 2 | `BILLING_NBR` | `84755000075` | **Số thuê bao** được kích hoạt | Định danh khách hàng (`msisdn`) |
| 4 | `CALLED_NBR` | `900` | Số được gọi khi kích hoạt | Lưu lại để đối chiếu (BR-E01-03) |
| 5 | `CALLING_NBR` | `84755000075` | Số gọi đi | Dự phòng khi vị trí 2 trống |
| 14 | `EVENT_TYPE` | `1005` | Loại sự kiện | Lưu tham khảo |
| 21 | `EVENT_SEQ` | `12345` | Số thứ tự sự kiện | Dự phòng cho khóa chống trùng |
| 22 | `SUB_ID` | `101100699` | **Mã thuê bao trong OCS** | Phân biệt chủ thuê bao cũ / mới trên cùng một số (BR-E01-06) |
| 23 | `EVENT_BEGIN_TIME` | `2026-11-30 03:35:39 PM` | **Thời điểm kích hoạt**, đến giây | Mốc NGAY_0, `activation_date` |
| 24 | `PRICE_PLAN_ID` | `2` | Mã gói cước nền | Điều kiện lọc `package_code` |
| 26 | `SESSION_ID` | `ACTIVATECDR;2026/11/30 15:35:39` | Mã phiên kích hoạt, chứa thời điểm dạng 24 giờ | Khóa chống trùng; nguồn giờ dự phòng |

### 2.4 Cách đọc thời điểm kích hoạt

- `EVENT_BEGIN_TIME` có định dạng **`yyyy-MM-dd hh:mm:ss AM/PM`** (đồng hồ 12 giờ). Ví dụ `2026-11-30 03:35:39 PM` = **15:35:39 ngày 30/11/2026**.
- Lưu ý `12:xx:xx AM` = 00:xx:xx và `12:xx:xx PM` = 12:xx:xx.
- Phần sau dấu `;` của `SESSION_ID` ghi cùng thời điểm theo định dạng **`yyyy/MM/dd HH:mm:ss`** (24 giờ). Dùng làm nguồn dự phòng khi `EVENT_BEGIN_TIME` đọc lỗi, và để đối chiếu.
- Giả định thời điểm theo giờ Việt Nam (UTC+7) — xem [A4].

### 2.5 Chuẩn hóa số thuê bao

Các loại bản tin OCS ghi số không thống nhất (`CDR_ACTIVE` có đầu `84`, `CDR_Daily_sub` không có). CVM chuẩn hóa mọi số về **một dạng duy nhất `84xxxxxxxxx`** trước khi lưu và so sánh:

| Số nhận được | Sau chuẩn hóa |
|---|---|
| `84755000075` | `84755000075` |
| `0755000075` | `84755000075` |
| `755000075` | `84755000075` |

---

## 3. Đối chiếu với Data Contract Template CVM

Nguồn đối chiếu: Google Sheet `Trigger-CVM`, sheet **"Data Contract Template CVM"**, mục **1.1 Event: SIM_KÍCH_HOẠT (E01)** — 15 trường dữ liệu và 7 tham số tin nhắn, kèm cột "Comment từ BSS".

### 3.1 Khác biệt lớn về cách nhận dữ liệu

| Nội dung | Data Contract trên Sheet | Thực tế theo file mô tả Kafka (16/12/2026) |
|---|---|---|
| Ai gửi | BSS gọi API sang CVM | OCS phát bản tin `CDR_ACTIVE` lên Kafka, CVM tự đọc |
| Khi nào gửi | Khi SIM chuyển trạng thái ACTIVE **lần đầu** | Mỗi lần kích hoạt, **kể cả kích hoạt lại** — CVM phải tự lọc lần đầu (BR-E01-06) |
| Hình thức | Bản tin có tên trường (`msisdn`, `iccid`…) | Một dòng chữ, các giá trị cách nhau bằng dấu gạch đứng, đọc theo vị trí |
| Nguồn NGAY_0 | Bảng lịch sử trạng thái số của BSS (`resource.msisdn_status_history`, lần ACTIVATED đầu tiên) | `EVENT_BEGIN_TIME` (vị trí 23) của bản tin được CVM kết luận là lần đầu |
| Thông tin khách hàng (tên, mã KH, ngày sinh…) | BSS gửi kèm | Bản tin OCS **không có**. Phải bổ sung bằng nguồn khác ở giai đoạn sau |

Hệ quả: Data Contract trên Sheet cần sửa lại theo Mục 3.2 và 3.3 — xem đề xuất ở cột cuối.

### 3.2 Đối chiếu 15 trường dữ liệu

Ký hiệu cột "Giai đoạn 1": ✅ có ngay · ⚠️ có nhưng dạng hạn chế · ❌ chưa có.

| # | Trường | Bắt buộc (Sheet) | Comment từ BSS | Nguồn trong bản tin OCS | Cách lấy / tính | Giai đoạn 1 | Đề xuất sửa Data Contract |
|---|---|---|---|---|---|---|---|
| 1 | `event_type` | ✅ | — | Không cần | CVM tự gắn giá trị `SIM_KICH_HOAT` | ✅ | Giữ nguyên |
| 2 | `msisdn` | ✅ | — | `CDR_ACTIVE` vị trí 2 (`BILLING_NBR`), dự phòng vị trí 5 | Lấy thẳng, chuẩn hóa về `84xxxxxxxxx` (Mục 2.5) | ✅ | Giữ bắt buộc. Sửa ví dụ `901234567` thành `84901234567` cho đúng dạng chuẩn hóa |
| 3 | `iccid` | ✅ | — | **Không có.** Bản tin chỉ có `BILLING_IMSI` (vị trí 1) — mã IMSI, khác ICCID | — | ❌ | Chuyển sang **tùy chọn**. E01 không dùng ICCID cho điều kiện lọc hay nội dung tin |
| 4 | `sim_type` | ✅ | — | **Không có** | — | ❌ | Chuyển sang **tùy chọn**, giai đoạn sau (cần BSS/eSIM Portal). Kéo theo `{{loai_sim}}` thành tùy chọn (Mục 4) |
| 5 | `activation_date` | ✅ | — | `CDR_ACTIVE` vị trí 23 (`EVENT_BEGIN_TIME`), dự phòng phần giờ trong vị trí 26 | Lấy thẳng, đọc theo Mục 2.4. Là NGAY_0 khi bản tin là lần đầu | ✅ | Giữ bắt buộc. Sửa "Nguồn tham chiếu" từ `resource.msisdn_status_history.change_date` thành `CDR_ACTIVE` vị trí 23; bỏ dòng "Lưu ý nguồn NGAY_0" cũ |
| 6 | `lifecycle_number` | ✅ | **"Check lại"** | Không có sẵn | **CVM tự đếm** trong sổ kích hoạt theo cặp số thuê bao + `SUB_ID` (BR-E01-04 đến 06) | ✅ | Giữ bắt buộc, sửa nguồn thành "CVM tự tính". **Trả lời comment BSS:** BSS không cần đếm, vì OCS gửi `CDR_ACTIVE` cả khi kích hoạt lại; CVM tự đếm. Điều CVM cần từ BSS/CNTT chỉ là danh sách nền một lần (OQ-E01-3) |
| 7 | `customer_id` | ✅ | — | **Không có.** Thay bằng `SUB_ID` (vị trí 22) — mã thuê bao trong OCS | Lấy thẳng `SUB_ID` | ⚠️ (dùng `SUB_ID` thay) | Chuyển `customer_id` sang **tùy chọn**; **thêm trường mới `sub_id` bắt buộc** — cần để phân biệt chủ thuê bao cũ/mới trên cùng một số |
| 8 | `full_name` | ✅ | — | **Không có** | — | ❌ | Chuyển sang **tùy chọn**, giai đoạn sau (BSS/CRM). `{{ten_kh}}` dùng giá trị thay thế "Quý khách" |
| 9 | `current_plan` | ❌ | — | `CDR_ACTIVE` vị trí 24 (`PRICE_PLAN_ID`) | Lấy thẳng — nhưng là **mã số** (ví dụ `2`), không phải tên gói | ⚠️ (mã) | Giữ tùy chọn. Sửa mô tả: "Mã gói cước nền (`PRICE_PLAN_ID`)"; tên gói chỉ có khi có danh mục gói (OQ-E01-5) |
| 10 | `device_name` | ❌ | — | **Không có** (bản tin không có IMEI/thiết bị) | — | ❌ | Giữ tùy chọn. Nguồn SuperApp, giai đoạn sau |
| 11 | `device_type` | ❌ | — | **Không có** | — | ❌ | Như `device_name` |
| 12 | `segment_age` | ❌ | **"Truyền Ngày sinh => CVM tự phân loại"** | **Không có** | Khi BSS truyền ngày sinh: CVM tính tuổi tại ngày kích hoạt rồi xếp nhóm | ❌ | Đổi trường thành **`date_of_birth`** (BSS truyền), `segment_age` do CVM tự tính. Ngưỡng các nhóm tuổi do BA/PO chốt (OQ-E01-8). Giai đoạn sau |
| 13 | `segment_job` | ❌ | **"Không có"** | **Không có** | — | ❌ | **Bỏ khỏi Data Contract** vì BSS xác nhận không có nguồn. Đồng thời bỏ điều kiện lọc `segment_job` khỏi danh sách điều kiện của E01 |
| 14 | `nationality` | ❌ | **"Dựa theo CCCD => 50/50"** | **Không có** | Suy từ loại giấy tờ: CCCD = VN, hộ chiếu = nước ngoài | ❌ | Giữ tùy chọn, giai đoạn sau. Ghi rõ độ tin cậy thấp (BSS đánh giá 50/50); **không nên dùng làm căn cứ duy nhất để chọn ngôn ngữ** — ưu tiên `accept_language` (OQ-E01-9) |
| 15 | `accept_language` | ❌ | **"App truyền"** | **Không có** | SuperApp truyền | ❌ | Giữ tùy chọn, nguồn SuperApp. Lưu ý: tại thời điểm kích hoạt khách thường **chưa cài app** nên trường này hầu như trống với E01 |

**Kết luận:**

- Trong 8 trường đang bắt buộc trên Sheet, **4 trường lấy được ngay** (`event_type`, `msisdn`, `activation_date`, `lifecycle_number`) và **4 trường không có** trong bản tin OCS (`iccid`, `sim_type`, `customer_id`, `full_name`). 4 trường không có cần chuyển sang tùy chọn — nếu giữ bắt buộc, E01 không triển khai được.
- Cần **thêm 1 trường bắt buộc mới: `sub_id`**.
- Trong 7 trường tùy chọn, chỉ `current_plan` có ngay (dạng mã). `segment_job` đề xuất bỏ. Các trường còn lại để giai đoạn sau.
- Ngoài 15 trường trên, CVM lưu thêm `called_number` (vị trí 4) và `source_event_id` (vị trí 26) để đối chiếu và chống trùng — xem Mục 7.

### 3.3 Điều kiện lọc của campaign

Đối chiếu nhanh với 9 điều kiện lọc của E01 trên sheet "Điều kiện con (Trigger)" — điều kiện lọc dùng chính các trường ở Mục 3.2:

| Điều kiện | Mức độ | Dựa trên trường | Giai đoạn 1 |
|---|---|---|---|
| `lifecycle_number` | **Bắt buộc** | #6 | ✅ |
| `activation_date` | **Bắt buộc** | #5 | ✅ |
| `hours_since_activation` | **Bắt buộc** | CVM tính = thời điểm xét trừ `activation_date`, làm tròn xuống theo giờ | ✅ |
| `package_code` | Tùy chọn | #9 (dạng mã) | ✅ (dạng mã) |
| `sim_type` | Tùy chọn | #4 | ❌ |
| `segment_age` | Tùy chọn | #12 | ❌ |
| `segment_job` | Tùy chọn | #13 — BSS không có nguồn | ❌ — đề xuất bỏ |
| `activation_source` | Tùy chọn | Không có trong Data Contract lẫn bản tin OCS | ❌ — cần bổ sung trường vào Data Contract nếu muốn giữ (OQ-E01-4) |
| `nationality` | Tùy chọn | #14 | ❌ |

**Kết luận:** 3/3 điều kiện bắt buộc đáp ứng được; 1/6 điều kiện tùy chọn có ngay.

**Hành vi khi campaign dùng điều kiện chưa có dữ liệu** — [A7]: điều kiện tùy chọn không có giá trị thì coi là **không thỏa** (khách không lọt vào phân khúc đó), riêng toán tử `IS NULL` là **thỏa**. Để tránh QTV cấu hình nhầm, giai đoạn 1 nên ẩn các điều kiện chưa có dữ liệu khỏi Campaign Builder.

**Phát hiện thêm:** `activation_source` có trong danh sách điều kiện lọc nhưng **không có trường tương ứng trong Data Contract** — hai sheet đang lệch nhau, cần BA/PO quyết định bổ sung trường hay bỏ điều kiện.

---

## 4. Tham số đưa vào nội dung tin nhắn

Đối chiếu với phần "Param template" của E01 trên sheet "Data Contract Template CVM":

| Tham số | Bắt buộc (Sheet) | Bắt buộc (đề xuất) | Nguồn trên Sheet | Nguồn giai đoạn 1 | Giá trị thay thế khi không có | Ví dụ |
|---|---|---|---|---|---|---|
| `{{so_dien_thoai}}` | ✅ | ✅ | `crm.subscribers.msisdn` | `CDR_ACTIVE` vị trí 2, đã chuẩn hóa | — (luôn có) | `84755000075` |
| `{{ten_kh}}` | ✅ | ❌ | `crm.customers.full_name` | Chưa có — giai đoạn sau từ BSS/CRM | `"Quý khách"` (Sheet đã có) | `Nguyễn Văn A` |
| `{{loai_sim}}` | ✅ | ❌ | `resource.sims.sim_type` | Chưa có — giai đoạn sau từ BSS/eSIM Portal | Bỏ câu đề cập loại SIM (**mới thêm**, Sheet đang để trống) | `ESIM` |
| `{{ten_goi}}` | ❌ | ❌ | OCS — `current_plan` | `CDR_ACTIVE` vị trí 24, tra danh mục gói ra tên | `"gói đang dùng"` | `GOI_DATA_70K` |
| `{{ten_thiet_bi}}` | ❌ | ❌ | SuperApp | Không có | Bỏ câu đề cập thiết bị | `Samsung Galaxy A55` |
| `{{phan_khuc_tuoi}}` | ❌ | ❌ | eKYC → `segment_age` | Không có — giai đoạn sau CVM tự tính từ ngày sinh BSS truyền | Không hiển thị nội dung theo phân khúc | `19-24` |
| `{{quoc_tich}}` | ❌ | ❌ | eKYC → `nationality` | Không có | `"VN"` (gửi tiếng Việt) | `VN` |

**Hai điểm cần sửa trên Sheet:**

1. `{{ten_kh}}` đang ghi **bắt buộc** nhưng lại có giá trị thay thế "Quý khách" — hai thông tin mâu thuẫn. Đề xuất ghi là tùy chọn, giữ giá trị thay thế.
2. `{{loai_sim}}` bắt buộc và không có giá trị thay thế → nếu giữ, mọi tin E01 giai đoạn 1 sẽ lỗi vì thiếu dữ liệu. Đề xuất chuyển tùy chọn, khi thiếu thì bỏ câu đề cập loại SIM.

**Lưu ý cho QTV soạn mẫu tin:** trong giai đoạn 1, mẫu tin E01 chỉ nên dùng `{{so_dien_thoai}}`, `{{ten_kh}}` (sẽ hiện "Quý khách") và `{{ten_goi}}` (sẽ hiện "gói đang dùng" nếu chưa có danh mục).

---

## 5. Quy tắc nghiệp vụ

### BR-E01-01 — Chống xử lý trùng

- Kafka có thể giao cùng một bản tin nhiều lần. Khóa chống trùng là **`SESSION_ID`** (vị trí 26). Nếu `SESSION_ID` trống thì dùng tổ hợp *số thuê bao + `EVENT_BEGIN_TIME`*.
- Bản tin trùng khóa đã xử lý → bỏ qua, ghi log "trùng", không tăng số lần kích hoạt, không gửi tin.
- Thời gian giữ khóa chống trùng: tối thiểu 7 ngày.

### BR-E01-02 — Kiểm tra định dạng bản tin

Bản tin bị loại (ghi log lỗi, không xử lý tiếp) khi rơi vào một trong các trường hợp:

| Trường hợp | Ghi log |
|---|---|
| Số vị trí khác 118 | "Sai cấu trúc bản tin" |
| Vị trí 2 và vị trí 5 đều trống | "Thiếu số thuê bao" |
| Vị trí 23 và phần giờ trong vị trí 26 đều không đọc được | "Không đọc được thời điểm kích hoạt" |

### BR-E01-03 — Bản tin hợp lệ để xét

- Chỉ xét bản tin có `CDR_ERROR_NO` (vị trí 0) = `0` — [A5].
- **Không** bắt buộc `CALLED_NBR = 900`. Mọi bản tin `CDR_ACTIVE` đều được coi là một lần kích hoạt; `CALLED_NBR` chỉ lưu lại để đối chiếu. Lý do: tránh bỏ sót khách nếu OCS có cách kích hoạt khác ngoài gọi 900 (OQ-E01-4).

### BR-E01-04 — Sổ kích hoạt

CVM giữ một sổ kích hoạt, mỗi dòng gồm:

| Thông tin | Mô tả |
|---|---|
| Số thuê bao | Đã chuẩn hóa |
| `SUB_ID` | Mã thuê bao OCS; có thể **chưa biết** với dòng nạp từ danh sách nền |
| NGAY_0 | Thời điểm kích hoạt lần đầu của cặp số + `SUB_ID` |
| Lần kích hoạt gần nhất | Thời điểm của bản tin `CDR_ACTIVE` mới nhất |
| Số lần kích hoạt | `lifecycle_number` của cặp số + `SUB_ID` |
| Nguồn | `BASELINE` (nạp trước ngày chạy chính thức) hoặc `CDR` (ghi từ bản tin) |

### BR-E01-05 — Danh sách nền trước ngày chạy chính thức

- Trước khi bật E01 chính thức, CVM nạp **một lần** toàn bộ thuê bao đang tồn tại vào sổ kích hoạt, với nguồn = `BASELINE`.
- Nguồn ưu tiên: danh sách CNTT xuất (số thuê bao, `SUB_ID`, ngày kích hoạt). Nếu CNTT chưa xuất được: dùng bản tin `CDR_Daily_sub` của ngày gần nhất (có số thuê bao và `ACTIVE_DATE`, không có `SUB_ID`) — OQ-E01-3.
- **Lý do bắt buộc:** nếu không có danh sách nền, mọi thuê bao cũ kích hoạt lại sau ngày chạy sẽ bị coi là khách mới và nhận nhầm tin chào mừng.
- **Bổ sung hằng ngày** (khuyến nghị): khi nhận `CDR_Daily_sub`, thuê bao nào chưa có trong sổ và có `ACTIVE_DATE` trước ngày hiện tại thì thêm vào sổ với nguồn `BASELINE`. Bước này bù cho thuê bao bị sót khỏi danh sách nền.

### BR-E01-06 — Xác định lần đầu hay kích hoạt lại

Khi nhận một bản tin hợp lệ, CVM tra sổ kích hoạt theo số thuê bao:

| # | Tình huống trong sổ | Kết luận | `lifecycle_number` | Phát trigger E01? | Ghi NGAY_0? |
|---|---|---|---|---|---|
| 1 | Chưa có dòng nào cho số này | **Lần đầu** | 1 | ✅ Có | ✅ Ghi mới |
| 2 | Có dòng cùng số, **cùng `SUB_ID`** | **Kích hoạt lại** | Tăng thêm 1 | ❌ Không | ❌ Giữ nguyên NGAY_0 cũ |
| 3 | Có dòng cùng số, **khác `SUB_ID`** (`SUB_ID` cũ đã biết) | **Chủ thuê bao mới** trên số cũ (số bị thu hồi rồi cấp lại) — [A3] | 1 (cho cặp mới) | ✅ Có | ✅ Ghi NGAY_0 mới cho cặp mới |
| 4 | Có dòng `BASELINE` cùng số, `SUB_ID` **chưa biết** | **Kích hoạt lại** của thuê bao cũ | 2 | ❌ Không | ❌ Giữ ngày kích hoạt từ danh sách nền; cập nhật `SUB_ID` vào dòng đó |

- `lifecycle_number` truyền vào điều kiện lọc là số lần kích hoạt **của cặp số + `SUB_ID`**.
- Campaign E01 thông thường lọc `lifecycle_number = 1`. Trigger vẫn phát cho kích hoạt lại khi campaign chủ động cấu hình `lifecycle_number > 1`? → **Không.** Theo định nghĩa trigger "lần đầu", trường hợp 2 và 4 không phát E01. Nếu sau này cần chăm sóc khách kích hoạt lại, tạo trigger riêng (ngoài phạm vi tài liệu này).
- **Giới hạn đã biết của trường hợp 4:** nếu số trong danh sách nền đã bị thu hồi và cấp cho chủ mới **trước** khi CVM biết `SUB_ID` cũ, chủ mới sẽ bị coi là kích hoạt lại và không nhận tin chào mừng. Rủi ro này mất đi nếu danh sách nền có `SUB_ID`.

### BR-E01-07 — Mốc NGAY_0

- NGAY_0 = `activation_date` của lần kích hoạt được kết luận là **lần đầu** (trường hợp 1 và 3 của BR-E01-06).
- Kích hoạt lại **không** ghi đè NGAY_0. Nhờ vậy các trigger E02, E05, E07, E11 không bị chạy lại từ đầu cho khách cũ.
- NGAY_0 vẫn được ghi kể cả khi trigger không gửi tin (ví dụ bản tin đến trễ — BR-E01-09 — hoặc không có campaign E01 nào đang chạy).

### BR-E01-08 — Thời điểm gửi

- CVM phát sự kiện E01 ngay khi xử lý xong bản tin hợp lệ thuộc trường hợp 1 hoặc 3.
- `hours_since_activation` tính tại thời điểm xét campaign.
- Việc chờ để gửi trong khoảng 30–60 phút sau kích hoạt do **lịch gửi của campaign** quyết định (Campaign Builder, phần Kênh & Lịch gửi) — [A6].

### BR-E01-09 — Bản tin đến trễ

- Nếu thời điểm CVM nhận bản tin cách `activation_date` **quá 24 giờ** thì CVM **không phát trigger E01** (tin chào mừng gửi muộn sẽ gây khó hiểu cho khách), nhưng vẫn ghi sổ kích hoạt và NGAY_0.
- Ngưỡng 24 giờ là tham số cấu hình hệ thống — [A8].

### BR-E01-10 — Các bước chặn gửi chung

Sau khi trigger phát, việc gửi tuân theo pipeline chung của CVM (URD/SRS Mục II.6): trạng thái SIM → DNC → danh sách chặn toàn hệ thống → danh sách chặn theo campaign và kênh → whitelist → giờ cấm gửi → giới hạn tần suất → chọn kênh, gửi dự phòng và gửi lại. Tài liệu này không đặc tả lại các bước đó.

---

## 6. Luồng xử lý

```
OCS phát bản tin CDR_ACTIVE lên Kafka (topic t-mvno-ocs-active)
        │
        ▼
[1] CVM nhận bản tin ──► Đã xử lý SESSION_ID này? ──Có──► Bỏ qua, ghi log "trùng"
        │ Chưa
        ▼
[2] Kiểm tra định dạng (118 vị trí, có số thuê bao, đọc được giờ) ──Lỗi──► Ghi log lỗi, dừng
        │ OK
        ▼
[3] CDR_ERROR_NO = 0 ? ──Không──► Ghi log, dừng
        │ Có
        ▼
[4] Chuẩn hóa số thuê bao, đọc SUB_ID, activation_date, PRICE_PLAN_ID
        │
        ▼
[5] Tra sổ kích hoạt theo số thuê bao (BR-E01-06)
        ├── Trường hợp 2 hoặc 4 (kích hoạt lại) ──► Tăng lifecycle_number, cập nhật sổ, KHÔNG phát E01, dừng
        │
        └── Trường hợp 1 hoặc 3 (lần đầu / chủ mới)
                │
                ▼
[6] Ghi sổ kích hoạt: lifecycle_number = 1, NGAY_0 = activation_date
        │
        ▼
[7] Nhận trễ quá 24h so với activation_date? ──Có──► Không phát E01, dừng
        │ Không
        ▼
[8] Phát sự kiện E01 kèm tham số đầu ra (Mục 7)
        │
        ▼
[9] Engine campaign: chọn campaign Active dùng E01 → xét điều kiện lọc → Nhóm ưu tiên
    → pipeline chặn gửi chung → gửi theo lịch của campaign
```

---

## 7. Tham số đầu ra của sự kiện E01

Đây là các giá trị CVM gắn vào sự kiện E01 sau bước [8], dùng cho điều kiện lọc và nội dung tin nhắn.

| Tham số | Kiểu | Lấy từ | Ví dụ (từ bản tin mẫu) |
|---|---|---|---|
| `msisdn` | string | Vị trí 2 (dự phòng vị trí 5), đã chuẩn hóa | `84755000075` |
| `sub_id` | string | Vị trí 22 | `101100699` |
| `activation_date` | datetime | Vị trí 23 (dự phòng vị trí 26) | `2026-11-30 15:35:39` |
| `lifecycle_number` | integer | Sổ kích hoạt | `1` |
| `hours_since_activation` | integer | Tính tại thời điểm xét | `0` |
| `package_code` | string | Vị trí 24 | `2` |
| `called_number` | string | Vị trí 4 | `900` |
| `source_event_id` | string | Vị trí 26 | `ACTIVATECDR;2026/11/30 15:35:39` |

---

## 8. Các trường hợp đặc biệt

| # | Tình huống | Kết quả mong đợi |
|---|---|---|
| 1 | Cùng một bản tin đến 2 lần | Lần 2 bị bỏ qua (BR-E01-01); khách chỉ nhận 1 tin |
| 2 | Thuê bao bị khóa 2 chiều rồi mở lại, OCS gửi lại `CDR_ACTIVE` | Trường hợp 2 — kích hoạt lại, không gửi tin, NGAY_0 giữ nguyên |
| 3 | Số cũ bị thu hồi, cấp cho người mới (`SUB_ID` mới) | Trường hợp 3 — người mới nhận tin chào mừng, có NGAY_0 riêng |
| 4 | Thuê bao có từ trước ngày chạy chính thức, kích hoạt lại sau ngày chạy | Trường hợp 4 (có trong danh sách nền) — không gửi tin |
| 5 | Thuê bao cũ bị sót khỏi danh sách nền, kích hoạt lại | Bị coi là lần đầu và nhận tin nhầm. Giảm rủi ro bằng bước bổ sung hằng ngày ở BR-E01-05 |
| 6 | Kích hoạt lúc 23:50, rơi vào giờ cấm gửi | Tin gửi sau khi hết giờ cấm, theo pipeline chung |
| 7 | Hệ thống Kafka chậm, bản tin đến sau 30 giờ | Không gửi tin (BR-E01-09); vẫn ghi NGAY_0 |
| 8 | Thời điểm kích hoạt ghi `12:05:10 AM` | Hiểu là 00:05:10 |
| 9 | `EVENT_BEGIN_TIME` sai định dạng nhưng `SESSION_ID` đọc được | Dùng giờ trong `SESSION_ID` |
| 10 | Thuê bao nằm trong DNC hoặc danh sách chặn | Trigger vẫn phát và NGAY_0 vẫn ghi; tin bị chặn ở pipeline chung |
| 11 | Không có campaign E01 nào đang Active | Trigger phát nhưng không có tin; NGAY_0 vẫn ghi (để E02, E05… dùng sau) |
| 12 | Campaign E01 đang Tạm dừng lúc kích hoạt, sau đó bật lại | Không gửi bù cho khách kích hoạt trong lúc tạm dừng — [A9] |
| 13 | Bản tin có `CDR_ERROR_NO` khác 0 | Bỏ qua, ghi log (BR-E01-03) |

---

## 9. Kịch bản kiểm thử

Dùng số thuê bao giả định `84755000075`, `SUB_ID` `101100699`, trừ khi ghi khác.

| Mã | Điều kiện ban đầu | Bản tin đầu vào | Kết quả mong đợi |
|---|---|---|---|
| TC-E01-01 | Sổ kích hoạt chưa có số này; có campaign E01 Active lọc `lifecycle_number = 1` | Bản tin mẫu Mục 2.2 | Sổ có dòng mới: `lifecycle_number = 1`, NGAY_0 = 2026-11-30 15:35:39. Sự kiện E01 phát với tham số đúng Mục 7. Tin được gửi theo lịch campaign |
| TC-E01-02 | Như TC-01, đã xử lý xong | Gửi lại đúng bản tin TC-01 | Bỏ qua, log "trùng". Không tin thứ 2 |
| TC-E01-03 | Sổ đã có số này, cùng `SUB_ID`, NGAY_0 = 2026-11-30 | Bản tin mới, `SESSION_ID` khác, thời điểm 2027-01-10 09:00:00 AM | `lifecycle_number = 2`. Không phát E01. NGAY_0 vẫn là 2026-11-30 |
| TC-E01-04 | Sổ đã có số này với `SUB_ID` = `101100699` | Bản tin với `SUB_ID` = `202200111` | Dòng mới cho cặp số + `202200111`: `lifecycle_number = 1`, NGAY_0 mới. Phát E01 |
| TC-E01-05 | Sổ có dòng `BASELINE` cho số này, `SUB_ID` chưa biết | Bản tin bất kỳ của số này | Không phát E01. `lifecycle_number = 2`. Dòng được cập nhật `SUB_ID` |
| TC-E01-06 | Sổ chưa có số này | Bản tin có thời điểm kích hoạt cách lúc CVM nhận 25 giờ | Ghi sổ và NGAY_0. Không phát E01 |
| TC-E01-07 | Sổ chưa có số này | Bản tin thời điểm `2026-12-01 12:05:10 AM` | `activation_date` = 2026-12-01 00:05:10 |
| TC-E01-08 | — | Bản tin chỉ có 100 vị trí | Loại, log "Sai cấu trúc bản tin" |
| TC-E01-09 | — | Bản tin vị trí 0 = `5` | Loại, log theo BR-E01-03 |
| TC-E01-10 | Sổ chưa có số này | Bản tin vị trí 2 ghi `0755000075` | `msisdn` lưu là `84755000075` |
| TC-E01-11 | Sổ chưa có số này; campaign E01 lọc thêm `package_code IN (2)` | Bản tin mẫu (vị trí 24 = `2`) | Khách thỏa điều kiện, nhận tin |
| TC-E01-12 | Sổ chưa có số này; không có campaign E01 Active | Bản tin mẫu | NGAY_0 vẫn được ghi; không có tin gửi đi |

---

## 10. Giả định và câu hỏi mở

### Giả định đang áp dụng

- **[A1]** Bản tin `CDR_ACTIVE` sinh ra khi thuê bao được kích hoạt (theo mẫu: gọi tới 900). Nếu sai, cần xác định lại nguồn của mốc NGAY_0.
- **[A2]** OCS gửi lại `CDR_ACTIVE` khi thuê bao kích hoạt lại (BA xác nhận 16/12/2026). Đây là lý do cần sổ kích hoạt và danh sách nền.
- **[A3]** `SUB_ID` thay đổi khi một số bị thu hồi rồi cấp cho chủ mới. Nếu sai (`SUB_ID` giữ nguyên), trường hợp 3 của BR-E01-06 không xảy ra và chủ mới trên số cũ sẽ bị coi là kích hoạt lại.
- **[A4]** `EVENT_BEGIN_TIME` theo giờ Việt Nam (UTC+7). Nếu là giờ UTC, phải cộng 7 giờ.
- **[A5]** `CDR_ERROR_NO = 0` là bản ghi bình thường. Nếu sai, bỏ bước lọc này.
- **[A6]** Độ trễ 30–60 phút trước khi gửi do lịch gửi của campaign quyết định, không cứng trong trigger.
- **[A7]** Điều kiện tùy chọn không có dữ liệu được coi là không thỏa (trừ `IS NULL`).
- **[A8]** Ngưỡng bỏ qua bản tin trễ là 24 giờ.
- **[A9]** Không gửi bù cho khách kích hoạt trong lúc campaign tạm dừng.

### Câu hỏi mở — cần CNTT xác nhận

- [ ] OQ-E01-1: Trong bản tin `CDR_Change_State`, mã trạng thái `G`, `A` (và các mã khác) nghĩa là gì? Nếu `G` = "chưa từng kích hoạt" thì chuyển `G` sang `A` có thể dùng làm dấu hiệu lần đầu, kiểm tra chéo với BR-E01-06.
- [ ] OQ-E01-2: `SUB_ID` có đổi khi số bị thu hồi rồi cấp cho chủ mới không? (kiểm chứng [A3])
- [ ] OQ-E01-3: CNTT có xuất được một lần danh sách thuê bao đang tồn tại (số thuê bao, `SUB_ID`, ngày kích hoạt) để làm danh sách nền không?
- [ ] OQ-E01-4: `CDR_ACTIVE` có luôn gắn với cuộc gọi 900 không, hay còn cách kích hoạt khác (eSIM, kích hoạt tại cửa hàng)? Nếu có, CVM cần biết nguồn kích hoạt để làm điều kiện `activation_source` — trường này hiện chưa có trong Data Contract.
- [ ] OQ-E01-5: Danh mục `PRICE_PLAN_ID` (mã ra tên gói) lấy ở đâu?
- [ ] OQ-E01-6: `EVENT_BEGIN_TIME` theo giờ Việt Nam hay UTC? (kiểm chứng [A4])
- [ ] OQ-E01-7: Ý nghĩa giá trị `CDR_ERROR_NO`; có trường hợp OCS gửi bản tin kích hoạt bị lỗi lên topic không? (kiểm chứng [A5])

### Câu hỏi mở — cần BSS / PO xác nhận

- [ ] OQ-E01-8: (BSS, PO) BSS xác nhận sẽ truyền ngày sinh để CVM tự phân loại tuổi. Truyền qua kênh nào (bản tin Kafka riêng hay danh sách định kỳ), và ngưỡng các nhóm tuổi (ví dụ `19-24`) do ai chốt?
- [ ] OQ-E01-9: (PO) BSS đánh giá suy quốc tịch từ CCCD chỉ đúng khoảng 50/50. Có giữ `nationality` làm căn cứ chọn ngôn ngữ tin chào mừng không, hay chỉ dùng `accept_language` từ SuperApp (thường trống lúc mới kích hoạt) và mặc định tiếng Việt?

---

## 11. Thay đổi so với tài liệu tích hợp cũ

| Nội dung | Trước (tài liệu tích hợp BSS → CVM) | Nay |
|---|---|---|
| Nguồn | BSS gọi API sang CVM khi SIM chuyển ACTIVE lần đầu | OCS phát bản tin `CDR_ACTIVE` lên Kafka, CVM nhận |
| Mốc NGAY_0 | Bảng lịch sử trạng thái số của BSS | `EVENT_BEGIN_TIME` của `CDR_ACTIVE` |
| Xác định lần đầu | BSS đếm trước rồi mới gọi CVM | CVM tự xác định bằng sổ kích hoạt + danh sách nền (BR-E01-04 đến 06) |
| Trường bắt buộc trong dữ liệu nhận | Gồm `iccid`, `sim_type`, `customer_id`, `full_name` | Chỉ còn số thuê bao, `SUB_ID`, thời điểm kích hoạt; 4 trường kia chuyển sang tùy chọn, giai đoạn sau |
| Tham số `{{loai_sim}}` | Bắt buộc, không có giá trị thay thế | Tùy chọn, bỏ câu đề cập loại SIM khi thiếu |
| Trường `sub_id` | Không có | **Thêm mới, bắt buộc** — phân biệt chủ thuê bao cũ/mới trên cùng số |
| `lifecycle_number` (BSS comment "Check lại") | BSS đếm số lần ACTIVATED | CVM tự đếm, BSS không cần làm |
| `segment_age` (BSS comment "Truyền Ngày sinh => CVM tự phân loại") | BSS gửi nhóm tuổi | BSS gửi ngày sinh, CVM tự xếp nhóm — giai đoạn sau |
| `segment_job` (BSS comment "Không có") | Trường tùy chọn | Đề xuất bỏ khỏi Data Contract và khỏi điều kiện lọc |
| `nationality` (BSS comment "Dựa theo CCCD => 50/50") | Trường tùy chọn | Giữ tùy chọn, ghi rõ độ tin cậy thấp (OQ-E01-9) |
| Tham số `{{ten_kh}}` | Bắt buộc nhưng có giá trị thay thế (mâu thuẫn) | Tùy chọn, giá trị thay thế "Quý khách" |

**Sheet "Data Contract Template CVM" mục 1.1 chưa được sửa** (công cụ không ghi trực tiếp được vào Google Sheet) — BA cập nhật theo cột "Đề xuất sửa Data Contract" ở Mục 3.2 và hai điểm ở Mục 4.

Các file đã cập nhật đồng bộ ngày 16/12/2026: `data-contract-template-lifecycle.md`, `data-contract-template.md`, `trigger-data-mapping.md`, `trigger-integration-summary.md`, `trigger-sub-conditions.md`, `cvm-data-requirements.md` (phần E01).
