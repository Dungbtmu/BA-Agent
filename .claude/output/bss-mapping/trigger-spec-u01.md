# Đặc tả Trigger U01 — Nạp tiền thành công lần >= 2

> Phiên bản: v1.1 — 16/12/2026 (giữ nguyên phạm vi trigger theo Sheet; bỏ phạm vi rút gọn của v1)
> Trạng thái: **DRAFT — trigger được chọn để thử nghiệm tích hợp Kafka OCS → CVM đầu tiên**
> Nguồn dữ liệu: bản tin OCS `CDR_Recharge` qua Kafka của Cloud-CNTT — theo file `Mo ta cac truong event Kafka va CDR 2026 (update).xlsx` (CNTT gửi, 16/12/2026)
> Đối chiếu với: Google Sheet `Trigger-CVM` — sheet "Data Contract Template CVM" mục 2.1 (U01), sheet "Điều kiện con (Trigger)" mã U01, sheet "Tổng hợp" dòng U01
> Tài liệu liên quan: `trigger-spec-e01.md` (cùng cách đọc bản tin theo vị trí), URD/SRS CVM `urd-srs-v4.md` Mục II.6 (pipeline chặn gửi chung)

---

## 1. Thông tin chung

| Mục | Nội dung |
|---|---|
| Mã trigger | `U01` |
| Tên | Nạp tiền thành công lần >= 2 |
| Nhóm | Sử dụng / Viễn thông |
| Mục đích nghiệp vụ | Tận dụng lúc khách vừa có số dư để xác nhận giao dịch và gợi ý đăng ký gói, khi khách còn đang trên màn hình nạp |
| Loại xử lý | Near Realtime — xử lý từng bản tin ngay khi nhận |
| Nguồn | OCS, bản tin `CDR_Recharge`, topic Kafka `t-mvno-ocs-topup`. CVM là bên nhận (consumer) |
| Thời gian gửi mục tiêu | Trong vòng **3 phút** sau khi nạp thành công (theo sheet "Tổng hợp") |
| Kênh | USSD (theo sheet "Data Contract Template CVM") |
| Sự kiện | `TOPUP_SUCCESS` |

### 1.1 Vì sao chọn U01 để thử nghiệm tích hợp

- **Tự tạo được dữ liệu thử bất cứ lúc nào:** team chỉ cần nạp tiền vào số test. E01 thì mỗi lần thử phải có một SIM mới.
- **Một bản tin là một lần nạp:** không phải phân biệt kích hoạt lần đầu/kích hoạt lại như E01, không cần danh sách thuê bao nền mới chạy được.
- **Đủ dữ liệu:** 6/6 trường bắt buộc của Data Contract lấy được hoặc tự tính được từ một bản tin (Mục 3).
- **Trả lời luôn các câu hỏi còn mở:** đơn vị tiền, ý nghĩa `PAYMENT_COUNT`, mã kênh nạp — đối chiếu bản tin với lần nạp thật (Mục 10).
- Phần đọc Kafka, đọc bản tin theo vị trí, chống trùng và gửi tin làm ở đây được **dùng lại** cho E01 và các trigger sau.

### 1.2 Điều riêng cho thời gian thử nghiệm

Logic trigger, điều kiện lọc và tham số tin nhắn **giữ nguyên theo Sheet**. Chỉ thêm **một chốt chặn an toàn**: trong thời gian thử, chỉ gửi tin cho số thuộc danh sách test (BR-U01-08) — vì đơn vị tiền chưa được CNTT xác nhận, nếu sai thì khách thật sẽ thấy số tiền sai trong tin nhắn. Bỏ chốt chặn khi đợt thử đạt (Mục 10.3).

---

## 2. Nguồn dữ liệu — bản tin `CDR_Recharge`

### 2.1 Cách bản tin được gửi

- OCS phát **một bản tin cho mỗi giao dịch nạp tiền**. Topic này **chỉ chứa giao dịch nạp thành công** (BA xác nhận 16/12/2026) — CVM không cần lọc trạng thái.
- Bản tin là **một dòng chữ, các giá trị cách nhau bằng dấu `|`, không kèm tên trường**. Đọc theo vị trí, bắt đầu từ **vị trí 0**.
- Một bản tin `CDR_Recharge` đầy đủ có **23 vị trí** (0 đến 22).

### 2.2 Bản tin mẫu

```
VCVC123456789|11/16/2026 03:39:33 PM|C|C|200199|#13322|500000000|0|841100200004|-738506820000|-739006820000|01/15/2027 12:00:00 AM|01/15/2027 12:00:00 AM|2|||0|2026-10-14||Customer topup with 50k|0|0|1
```

### 2.3 Toàn bộ 23 vị trí

Cột "CVM dùng": **Dùng** = dùng cho xử lý; **Lưu** = lưu để đối chiếu, chưa dùng cho logic; **Không lưu** = không lưu, không ghi log.

| Vị trí | Tên trường | Giá trị mẫu | Ý nghĩa (theo file CNTT / suy luận) | CVM dùng |
|---|---|---|---|---|
| 0 | `VCTRADE_SN` | `VCVC123456789` | **Mã giao dịch nạp** | **Dùng** — khóa chống trùng, đếm số lần nạp |
| 1 | `TRADE_TIME` | `11/16/2026 03:39:33 PM` | **Thời điểm nạp** | **Dùng** — `event_timestamp` |
| 2 | `TRADE_METHOD` | `C` | Phương thức nạp — chưa có bảng mã | Lưu — nguồn dự kiến của `topup_channel` |
| 3 | `TRADE_TYPE` | `C` | Loại giao dịch — chưa có bảng mã | Lưu |
| 4 | `SUB_ID` | `200199` | Mã thuê bao trong OCS | **Dùng** — lưu kèm số thuê bao |
| 5 | `VCPIN` | `#13322` | Mã thẻ nạp | **Không lưu** — BR-U01-09 |
| 6 | `RECHARGE_AMOUNT` | `500000000` | **Số tiền nạp** | **Dùng** — `topup_amount` |
| 7 | `EXTEND_DAYS` | `0` | Số ngày được cộng thêm hạn sử dụng | Lưu |
| 8 | `MSISDN` | `841100200004` | **Số thuê bao được nạp** | **Dùng** — `msisdn` |
| 9 | `PRE_BALANCE` | `-738506820000` | Số dư tài khoản chính trước nạp (lưu số âm) | **Dùng** — kiểm tra chéo |
| 10 | `BAL` | `-739006820000` | **Số dư tài khoản chính sau nạp** (lưu số âm) | **Dùng** — `balance_after` |
| 11 | `PRE_EXPDATE` | `01/15/2027 12:00:00 AM` | Hạn sử dụng trước nạp | Lưu |
| 12 | `EXP_DATE` | `01/15/2027 12:00:00 AM` | Hạn sử dụng sau nạp | Lưu |
| 13 | `PRICE_PLAN_ID` | `2` | Mã gói cước nền | **Dùng** — `current_plan` (dạng mã) |
| 14 | `BENEFIT_RULE` | (trống) | Quy tắc khuyến mại | Lưu |
| 15 | `ZONE_CODE` | (trống) | Mã vùng | Lưu |
| 16 | `PAYMENT_COUNT` | `0` | Chưa rõ nghĩa — có thể là số lần nạp lũy kế | Lưu — để trả lời OQ-U01-2 |
| 17 | `ACTIVATE_TIME` | `2026-10-14` | Ngày kích hoạt thuê bao | Lưu |
| 18 | `PRESENT_INFO` | (trống) | Thông tin quà tặng | Lưu |
| 19 | `PARTY_CODE` | `Customer topup with 50k` | Mô tả giao dịch | Lưu |
| 20 | `MM_BALANCE_BEFORE` | `0` | Số dư tài khoản phụ trước (lưu số âm) | Lưu |
| 21 | `MM_BALANCE` | `0` | Số dư tài khoản phụ sau (lưu số âm) | Lưu |
| 22 | `BAL_TYPE_ID` | `1` | Mã loại tài khoản được nạp | Lưu |

### 2.4 Cách đọc thời điểm

- `TRADE_TIME`, `PRE_EXPDATE`, `EXP_DATE` có định dạng **`MM/dd/yyyy hh:mm:ss AM/PM`** — **tháng đứng trước ngày**, đồng hồ 12 giờ. Ví dụ `11/16/2026 03:39:33 PM` = **15:39:33 ngày 16/11/2026**.
- Định dạng này **khác** `CDR_ACTIVE` (năm-tháng-ngày). Không dùng chung một cách đọc cho mọi bản tin.
- `12:xx:xx AM` = 00:xx:xx; `12:xx:xx PM` = 12:xx:xx.
- Giả định giờ Việt Nam (UTC+7) — [A3].

### 2.5 Cách đọc số tiền

Hai đặc điểm suy từ mẫu, **chưa được CNTT xác nhận** (OQ-U01-1):

1. **Tiền nhân 10.000:** mẫu ghi `RECHARGE_AMOUNT = 500000000` với mô tả "Customer topup with 50k" → 500.000.000 ÷ 10.000 = **50.000 đồng**.
2. **Số dư lưu dạng số âm** (cột FORMAT của file CNTT ghi `-1`): đổi dấu rồi chia 10.000.

| Giá trị | Bản tin | Quy đổi |
|---|---|---|
| Số tiền nạp | `500000000` | 50.000 đ |
| Số dư trước | `-738506820000` | 73.850.682 đ |
| Số dư sau | `-739006820000` | 73.900.682 đ |

Kiểm tra chéo với mẫu: 73.900.682 − 73.850.682 = **50.000 đ = số tiền nạp** → khớp, củng cố giả định.

Hệ số quy đổi (10.000) và quy tắc đổi dấu là **tham số cấu hình**, sửa được không cần sửa logic nếu CNTT trả lời khác.

### 2.6 Chuẩn hóa số thuê bao

Dùng chung quy tắc với E01: chuẩn hóa về dạng **`84` + phần số còn lại**, bỏ số `0` đầu nếu có. **Không** chặn theo độ dài cố định — mẫu có số `841100200004` (12 chữ số). Chỉ loại khi trống hoặc chứa ký tự không phải chữ số.

---

## 3. Đối chiếu với Data Contract Template CVM (U01)

| # | Trường | Bắt buộc (Sheet) | Nguồn trong bản tin | Cách lấy / tính | Đáp ứng | Đề xuất sửa Data Contract |
|---|---|---|---|---|---|---|
| 1 | `event_type` | ✅ | Không cần | CVM tự gắn `TOPUP_SUCCESS` | ✅ | Giữ nguyên |
| 2 | `msisdn` | ✅ | Vị trí 8 | Lấy thẳng, chuẩn hóa (Mục 2.6) | ✅ | Giữ. Sửa ví dụ thành dạng có `84` |
| 3 | `event_timestamp` | ✅ | Vị trí 1 | Đọc theo Mục 2.4 | ✅ | Giữ. Ghi rõ định dạng gốc `MM/dd/yyyy hh:mm:ss AM/PM` |
| 4 | `topup_amount` | ✅ | Vị trí 6 | Chia 10.000 (Mục 2.5) | ✅ (chờ xác nhận đơn vị) | Giữ. Ghi chú quy đổi đơn vị |
| 5 | `balance_after` | ✅ | Vị trí 10 | Đổi dấu, chia 10.000 | ✅ (chờ xác nhận đơn vị) | Giữ. Ghi chú quy đổi |
| 6 | `topup_count` | ✅ | Không có sẵn | **CVM tự đếm** (BR-U01-04) | ⚠️ chỉ đếm từ ngày CVM bắt đầu nhận | Sửa nguồn thành "CVM tự tính" |
| 7 | `current_plan` | ❌ | Vị trí 13 (`PRICE_PLAN_ID`) | Lấy thẳng — dạng **mã số** | ⚠️ mã | Sửa mô tả thành "Mã gói cước nền" |
| — | `transaction_id` | (chưa có) | Vị trí 0 | Lấy thẳng | ✅ | **Thêm mới**, bắt buộc — khóa chống trùng |
| — | `sub_id` | (chưa có) | Vị trí 4 | Lấy thẳng | ✅ | **Thêm mới**, tùy chọn — thống nhất với E01 |

**Khác biệt cách nhận dữ liệu:** Sheet ghi "OCS gọi API CVM"; thực tế OCS đẩy bản tin lên Kafka, CVM đọc. Cần sửa dòng "Trigger bởi" của mục 2.1 trên Sheet.

---

## 4. Điều kiện lọc của campaign

6 điều kiện của U01 trên sheet "Điều kiện con (Trigger)":

| Điều kiện | Kiểu | Toán tử | Mức độ | Nguồn | Đáp ứng |
|---|---|---|---|---|---|
| `topup_status` | enum | = `SUCCESS` | **Bắt buộc** | Có bản tin `CDR_Recharge` = nạp thành công | ✅ luôn là `SUCCESS` |
| `topup_count` | integer | =, >, >= (mặc định >= 2) | **Bắt buộc** | CVM tự đếm (BR-U01-04) | ✅ (xem giới hạn BR-U01-04) |
| `topup_amount` | decimal | >, >=, =, BETWEEN | Tùy chọn | Vị trí 6, đã quy đổi | ✅ |
| `topup_channel` | enum | =, IN, NOT IN | Tùy chọn | Dự kiến từ vị trí 2 `TRADE_METHOD` — **chưa có bảng mã** (OQ-U01-3) | ❌ — ẩn trên Campaign Builder đến khi có bảng mã |
| `balance_after` | decimal | >, >=, BETWEEN | Tùy chọn | Vị trí 10, đã quy đổi | ✅ |
| `package_code` | string | IN, NOT IN | Tùy chọn | Vị trí 13 | ✅ dạng mã (`2`), chưa có tên gói |

**Kết luận:** 2/2 điều kiện bắt buộc và 4/5 điều kiện tùy chọn đáp ứng được.

---

## 5. Tham số tin nhắn

| Tham số | Bắt buộc | Nguồn | Định dạng hiển thị | Giá trị thay thế | Ví dụ (bản tin mẫu) |
|---|---|---|---|---|---|
| `{{so_dien_thoai}}` | ✅ | Vị trí 8, đã chuẩn hóa | Văn bản | — | `841100200004` |
| `{{so_tien_nap}}` | ✅ | `topup_amount` | Tiền, có dấu chấm ngăn cách, kèm "VNĐ" | — | `50.000 VNĐ` |
| `{{so_du_sau_nap}}` | ✅ | `balance_after` | Như trên | — | `73.900.682 VNĐ` |
| `{{lan_nap_thu_may}}` | ✅ | `topup_count` | Số | — | `2` |
| `{{ten_goi}}` | ❌ | Vị trí 13, tra danh mục gói ra tên | Văn bản | `"gói hiện tại"` | Chưa có danh mục → luôn hiện "gói hiện tại" |

**Lưu ý:** `{{lan_nap_thu_may}}` là số lần nạp **kể từ ngày CVM bắt đầu nhận bản tin**, không phải từ khi khách dùng SIM (BR-U01-04). QTV nên tránh câu chữ khẳng định tuyệt đối như "Đây là lần nạp thứ 2 của Quý khách tại mạng" cho đến khi có số lần nạp lũy kế (OQ-U01-2).

---

## 6. Quy tắc nghiệp vụ

### BR-U01-01 — Chống xử lý trùng

- Khóa chống trùng: **`VCTRADE_SN`** (vị trí 0). Nếu trống: dùng tổ hợp *số thuê bao + `TRADE_TIME` + `RECHARGE_AMOUNT`*.
- Bản tin trùng khóa đã xử lý → bỏ qua, ghi log "trùng", không gửi tin, không tăng số lần nạp.
- Giữ khóa tối thiểu 7 ngày.

### BR-U01-02 — Kiểm tra định dạng

Bản tin bị loại (ghi log lỗi, không xử lý tiếp, **không làm dừng việc đọc các bản tin sau**):

| Trường hợp | Ghi log |
|---|---|
| Số vị trí khác 23 | "Sai cấu trúc bản tin" |
| Vị trí 8 trống hoặc không phải chữ số | "Thiếu số thuê bao" |
| Vị trí 1 không đọc được | "Không đọc được thời điểm nạp" |
| Vị trí 6 hoặc 10 không đọc được thành số | "Không đọc được số tiền" |

### BR-U01-03 — Phát sự kiện

Mọi bản tin hợp lệ, không trùng → tăng số lần nạp (BR-U01-04) rồi phát sự kiện `TOPUP_SUCCESS` kèm tham số Mục 8. Điều kiện `topup_count >= 2` do **campaign** xét, không phải trigger tự lọc — để QTV đổi được ngưỡng N (Sheet ghi toán tử =, >, >=).

Không lọc theo `TRADE_TYPE` hay `TRADE_METHOD` — [A2].

### BR-U01-04 — Đếm số lần nạp (`topup_count`)

- CVM đếm số `VCTRADE_SN` khác nhau của mỗi **cặp số thuê bao + `SUB_ID`**, kể từ ngày bắt đầu nhận topic; bản tin hiện tại được tính vào.
- Đếm theo cặp số + `SUB_ID` để chủ mới trên số cũ (số thu hồi rồi cấp lại) không thừa hưởng số lần nạp của chủ cũ — thống nhất với E01.
- **Giới hạn đã biết:** các lần nạp trước ngày chạy không được đếm. Khách đã nạp nhiều lần từ trước vẫn có `topup_count = 1` ở lần nạp đầu tiên sau ngày chạy và **không nhận tin** lần đó.
- **Cách khắc phục** (chọn khi có câu trả lời OQ-U01-2):
  - Nếu `PAYMENT_COUNT` là số lần nạp lũy kế → dùng thẳng giá trị này thay cho đếm.
  - Nếu không → CNTT cung cấp một lần số lần nạp lũy kế của từng thuê bao làm số khởi điểm.
  - Nếu cả hai không có → chấp nhận giới hạn; ảnh hưởng chỉ là khách cũ nhận tin chậm một lần nạp.

### BR-U01-05 — Quy đổi số tiền

- `topup_amount` = vị trí 6 ÷ 10.000; `balance_after` = vị trí 10 đổi dấu ÷ 10.000. Làm tròn xuống đến đồng.
- Hệ số và quy tắc đổi dấu là tham số cấu hình (Mục 2.5).

### BR-U01-06 — Kiểm tra chéo số dư

Với mỗi bản tin, CVM so *(số dư sau − số dư trước, sau quy đổi)* với `topup_amount`:
- Khớp → không làm gì.
- Không khớp → ghi cảnh báo "Lệch số dư", **vẫn xử lý bình thường** (có thể do khuyến mại hoặc trừ cước cùng lúc).

Tỷ lệ "Lệch số dư" được đưa vào báo cáo thử nghiệm (Mục 10.3).

### BR-U01-07 — Bản tin đến trễ

- Nếu thời điểm CVM nhận cách `TRADE_TIME` **quá 30 phút** → **không phát sự kiện** (mục đích "gợi ý khi khách còn trên màn hình nạp" không còn), vẫn tăng số lần nạp, ghi log "trễ" kèm độ trễ.
- Ngưỡng 30 phút là tham số cấu hình — [A4].

### BR-U01-08 — Chốt chặn danh sách test (chỉ trong thời gian thử nghiệm)

- Bật chốt chặn: **chỉ gửi tin cho số thuộc danh sách test**. Bản tin của số khác vẫn được đọc, đếm số lần nạp và ghi log (để đo lưu lượng thật và tích lũy `topup_count`), nhưng **không gửi tin, dù campaign cấu hình thế nào**.
- Danh sách test do team thử nghiệm cung cấp; QTV cập nhật được không cần sửa hệ thống.
- Tắt chốt chặn khi đợt thử đạt tiêu chí Mục 10.3 và đã chốt OQ-U01-1.

### BR-U01-09 — Không lưu mã thẻ nạp

`VCPIN` (vị trí 5) là thông tin nhạy cảm. CVM **không lưu, không ghi log** vị trí này. Nếu cần ghi lại nguyên bản tin để gỡ lỗi, phải xóa trắng vị trí 5 trước khi ghi.

### BR-U01-10 — Các bước chặn gửi chung

Sau khi sự kiện phát, việc gửi đi qua pipeline chung của CVM (URD/SRS Mục II.6): trạng thái SIM → DNC → danh sách chặn → whitelist → giờ cấm gửi → giới hạn tần suất → chọn kênh, gửi dự phòng, gửi lại. Tài liệu này không đặc tả lại.

---

## 7. Luồng xử lý

```
OCS phát bản tin CDR_Recharge lên Kafka (topic t-mvno-ocs-topup)
        │
        ▼
[1] CVM nhận bản tin ──► Đã xử lý VCTRADE_SN này? ──Có──► Bỏ qua, log "trùng"
        │ Chưa
        ▼
[2] Kiểm tra định dạng ──Lỗi──► Log lỗi, sang bản tin kế tiếp
        │ OK
        ▼
[3] Đọc giá trị: chuẩn hóa số, đọc giờ, quy đổi tiền, bỏ VCPIN
        │
        ▼
[4] Tăng topup_count của cặp số + SUB_ID; kiểm tra chéo số dư
        │
        ▼
[5] Trễ quá 30 phút so với TRADE_TIME? ──Có──► Log "trễ", dừng
        │ Không
        ▼
[6] Phát sự kiện TOPUP_SUCCESS (tham số Mục 8)
        │
        ▼
[7] Engine campaign: chọn campaign Active dùng U01 → xét điều kiện lọc (topup_count >= 2, …)
        │
        ▼
[8] (Thời gian thử) Số thuộc danh sách test? ──Không──► Log "ngoài danh sách test", không gửi
        │ Có
        ▼
[9] Pipeline chặn gửi chung → gửi USSD trong vòng 3 phút
```

---

## 8. Tham số đầu ra của sự kiện

| Tham số | Kiểu | Lấy từ | Ví dụ (từ bản tin mẫu) |
|---|---|---|---|
| `event_type` | string | CVM gắn | `TOPUP_SUCCESS` |
| `msisdn` | string | Vị trí 8, đã chuẩn hóa | `841100200004` |
| `sub_id` | string | Vị trí 4 | `200199` |
| `transaction_id` | string | Vị trí 0 | `VCVC123456789` |
| `event_timestamp` | datetime | Vị trí 1 | `2026-11-16 15:39:33` |
| `topup_status` | enum | Cố định | `SUCCESS` |
| `topup_amount` | integer (đồng) | Vị trí 6 ÷ 10.000 | `50000` |
| `balance_after` | integer (đồng) | Vị trí 10, đổi dấu, ÷ 10.000 | `73900682` |
| `topup_count` | integer | CVM tự đếm | `1` |
| `current_plan` | string | Vị trí 13 | `2` |

---

## 9. Các trường hợp đặc biệt

| # | Tình huống | Kết quả mong đợi |
|---|---|---|
| 1 | Kafka giao cùng một bản tin 2 lần | Lần 2 bỏ qua; số lần nạp không tăng; chỉ 1 tin |
| 2 | Lần nạp đầu tiên của thuê bao kể từ ngày chạy | `topup_count = 1` → không thỏa >= 2 → không gửi tin |
| 3 | Lần nạp thứ 2 | `topup_count = 2` → gửi tin, `{{lan_nap_thu_may}}` = 2 |
| 4 | Nạp 2 lần liên tiếp cách vài giây | 2 bản tin, `VCTRADE_SN` khác nhau → đếm 2 lần; lần 2 thỏa điều kiện. Có thể bị giới hạn tần suất ở pipeline chung |
| 5 | Số bị thu hồi, cấp cho chủ mới (`SUB_ID` mới) | Đếm lại từ 1 cho chủ mới |
| 6 | Bản tin đến sau 45 phút | Vẫn tăng số lần nạp; không phát sự kiện; log "trễ" |
| 7 | Thời điểm `12:10:00 AM` | Hiểu là 00:10:00 |
| 8 | Thời điểm `03/04/2027 ...` | Hiểu là **04/03/2027** (tháng 3, ngày 4) |
| 9 | Bản tin 22 vị trí | Loại, log "Sai cấu trúc bản tin"; các bản tin sau vẫn đọc bình thường |
| 10 | Số dư sau − số dư trước ≠ số tiền nạp | Log "Lệch số dư", vẫn gửi tin |
| 11 | Nạp đúng lúc giờ cấm gửi | Tin bị giữ hoặc bỏ theo pipeline chung |
| 12 | Thuê bao trong DNC | Sự kiện vẫn phát, `topup_count` vẫn tăng; tin bị chặn ở pipeline chung |

---

## 10. Kế hoạch thử nghiệm tích hợp

### 10.1 Chuẩn bị

- Danh sách 3–5 số test **chưa từng nạp tiền kể từ khi CVM bắt đầu nhận topic**; ghi số dư hiện tại của từng số.
- Các số test không nằm trong DNC / danh sách chặn, trừ số dùng cho TC-U01-09.
- Campaign thử nghiệm: trigger U01, điều kiện `topup_count >= 2`, mẫu tin dùng đủ 4 tham số bắt buộc, kênh USSD.
- Bật chốt chặn danh sách test (BR-U01-08). Thử ngoài giờ cấm gửi.
- Tester chụp màn hình tin USSD ngay khi nhận (USSD không lưu lại trên máy).

### 10.2 Kịch bản

| Mã | Thao tác | Kết quả mong đợi | Trả lời thêm câu hỏi nào |
|---|---|---|---|
| TC-U01-01 | Nạp 10.000 đ vào số test 1 (lần đầu) | **Không** có tin; log ghi `topup_count = 1` | — |
| TC-U01-02 | Nạp 50.000 đ vào số test 1 (lần 2) | Nhận tin trong 3 phút; tin hiện số tiền 50.000 VNĐ, lần nạp thứ 2 | OQ-U01-1 |
| TC-U01-03 | Sau TC-02, tra số dư thật của số test 1 | `{{so_du_sau_nap}}` trong tin = số dư thật | OQ-U01-1 |
| TC-U01-04 | Nạp 100.000 đ vào số test 1 (lần 3) | Nhận tin, lần nạp thứ 3, số tiền 100.000 VNĐ | — |
| TC-U01-05 | Ghi `PAYMENT_COUNT` qua TC-01, 02, 04 | Xem giá trị có tăng dần theo mỗi lần nạp không, có khớp số lần nạp thật của số test không | OQ-U01-2 |
| TC-U01-06 | Nạp bằng 2 cách khác nhau (thẻ cào, qua ứng dụng/ngân hàng) | Ghi `TRADE_METHOD`, `TRADE_TYPE` của từng cách | OQ-U01-3 |
| TC-U01-07 | Đối chiếu `event_timestamp` với giờ nạp thật | Lệch không quá 1 phút | OQ-U01-4 |
| TC-U01-08 | Nạp 2 lần vào một số **ngoài** danh sách test | Không có tin; log "ngoài danh sách test"; `topup_count` vẫn tăng | — |
| TC-U01-09 | Nạp lần 2 vào số test đã đưa vào DNC | Không có tin; log chặn tại bước DNC | — |
| TC-U01-10 | Dev gửi lại thủ công một bản tin đã xử lý lên topic thử | Không có tin thứ 2; `topup_count` không tăng; log "trùng" | — |
| TC-U01-11 | Dev gửi lên topic thử một bản tin 22 vị trí, ngay sau đó một bản tin đúng | Bản tin lỗi bị loại; bản tin đúng vẫn được xử lý | — |
| TC-U01-12 | Campaign thêm điều kiện `topup_amount >= 50000`; nạp lần 2 mệnh giá 20.000 đ vào số test 2 | Không có tin (không thỏa điều kiện số tiền) | — |

### 10.3 Tiêu chí đạt

Đợt thử **đạt** khi thỏa đủ:

1. **Nhận đủ:** 100% lần nạp vào số test đều có bản tin đến CVM.
2. **Đúng hạn:** tối thiểu 95% tin đến máy trong vòng 3 phút kể từ lúc nạp.
3. **Không trùng:** mỗi lần nạp tối đa một tin; số lần nạp không bị đếm thừa.
4. **Đọc đúng:** số thuê bao, thời điểm (lệch không quá 1 phút), số tiền nạp, số dư sau nạp, số lần nạp khớp thực tế ở 100% lần nạp.
5. **Đúng điều kiện:** lần nạp đầu không có tin; từ lần 2 có tin.
6. **An toàn:** không có tin nào gửi tới số ngoài danh sách test.
7. **Ổn định:** bản tin lỗi không làm ngừng việc đọc các bản tin sau.

Kèm báo cáo: số bản tin nhận trong thời gian thử (cả số ngoài danh sách test), độ trễ trung bình và lớn nhất từ `TRADE_TIME` đến lúc CVM nhận, số bản tin lỗi cấu trúc, tỷ lệ "Lệch số dư", và câu trả lời cho OQ-U01-1 đến 4.

---

## 11. Giả định và câu hỏi mở

### Giả định

- **[A1]** Topic `t-mvno-ocs-topup` chỉ chứa giao dịch nạp thành công (BA xác nhận 16/12/2026).
- **[A2]** Mọi `TRADE_TYPE` đều là nạp tiền của khách. Nếu topic có cả giao dịch điều chỉnh/hoàn tiền, phải lọc theo `TRADE_TYPE` (xác định qua TC-U01-06 và OQ-U01-3).
- **[A3]** `TRADE_TIME` theo giờ Việt Nam.
- **[A4]** Ngưỡng bỏ bản tin trễ là 30 phút.
- **[A5]** Tiền nhân 10.000, số dư lưu số âm — suy từ mẫu, kiểm chứng ở TC-U01-02, 03.

### Câu hỏi mở — trả lời được qua đợt thử hoặc hỏi CNTT

- [ ] OQ-U01-1: Tiền trong bản tin có nhân 10.000 không? Số dư có luôn lưu số âm không?
- [ ] OQ-U01-2: `PAYMENT_COUNT` là gì — số lần nạp lũy kế của thuê bao? Nếu đúng, dùng thay cho CVM tự đếm và hết giới hạn ở BR-U01-04.
- [ ] OQ-U01-3: Bảng mã `TRADE_METHOD`, `TRADE_TYPE` (để làm điều kiện `topup_channel` và xác nhận [A2]).
- [ ] OQ-U01-4: `TRADE_TIME` theo giờ Việt Nam hay UTC?

---

## 12. Việc cần làm sau đợt thử

| Việc | Điều kiện |
|---|---|
| Tắt chốt chặn danh sách test (BR-U01-08) | Đợt thử đạt Mục 10.3 và đã chốt OQ-U01-1 |
| Chọn cách khắc phục giới hạn đếm số lần nạp | Có câu trả lời OQ-U01-2 |
| Mở điều kiện `topup_channel` trên Campaign Builder | Có bảng mã OQ-U01-3 |
| Hiện tên gói trong `{{ten_goi}}` | Có danh mục gói |
| Sửa Sheet "Data Contract Template CVM" mục 2.1 | Theo cột "Đề xuất sửa Data Contract" Mục 3 — BA cập nhật tay |
