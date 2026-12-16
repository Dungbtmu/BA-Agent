# Đặc tả Trigger U01 (bản thử nghiệm) — Nạp tiền thành công

> Phiên bản: v1 — 16/12/2026
> Trạng thái: **DRAFT — dùng cho đợt thử nghiệm tích hợp Kafka OCS → CVM**
> Nguồn dữ liệu: bản tin OCS `CDR_Recharge` qua Kafka của Cloud-CNTT — theo file `Mo ta cac truong event Kafka va CDR 2026 (update).xlsx` (CNTT gửi, 16/12/2026)
> Đối chiếu với: Google Sheet `Trigger-CVM` — sheet "Data Contract Template CVM" mục 2.1 (U01), sheet "Điều kiện con (Trigger)" mã U01, sheet "Tổng hợp" dòng U01
> Tài liệu liên quan: `trigger-spec-e01.md` (cùng cách đọc bản tin theo vị trí), URD/SRS CVM `urd-srs-v4.md` Mục II.6 (pipeline chặn gửi chung)

---

## 1. Thông tin chung

| Mục | Nội dung |
|---|---|
| Mã trigger | `U01` — bản thử nghiệm |
| Tên | Nạp tiền thành công |
| Mục tiêu đợt thử | Kiểm tra toàn bộ đường đi dữ liệu: OCS đẩy bản tin lên Kafka → CVM đọc được → đọc đúng giá trị theo vị trí → phát sự kiện → campaign gửi tin tới máy khách. **Không** nhằm đánh giá hiệu quả kinh doanh của U01 |
| Loại xử lý | Near Realtime — xử lý từng bản tin ngay khi nhận |
| Nguồn | OCS, bản tin `CDR_Recharge`, topic Kafka `t-mvno-ocs-topup`. CVM là bên nhận (consumer) |
| Thời gian gửi mục tiêu | Trong vòng **3 phút** sau thời điểm nạp (theo sheet "Tổng hợp") |
| Đối tượng nhận tin | **Chỉ các số thuê bao trong danh sách test** của team (BR-U01P-07) |

### 1.1 Vì sao chọn U01 để thử

- **Tự tạo được dữ liệu thử bất cứ lúc nào:** team chỉ cần nạp tiền vào số test. E01 thì mỗi lần thử phải có một SIM mới.
- **Logic đơn giản:** mỗi bản tin là một lần nạp, không phải phân biệt lần đầu/lần sau như E01.
- **Không chờ CNTT trước khi làm:** không cần danh sách thuê bao nền.
- **Trả lời luôn được các câu hỏi còn mở:** đơn vị tiền (có nhân 10.000 không), ý nghĩa `PAYMENT_COUNT`, mã kênh nạp — chỉ cần đối chiếu bản tin với lần nạp thật (Mục 10.2).
- Phần đọc Kafka, đọc bản tin theo vị trí, chống trùng và gửi tin làm ở đây được **dùng lại** cho E01 và các trigger sau.

### 1.2 Phạm vi bản thử so với bản đầy đủ

| Nội dung | Bản đầy đủ (theo Sheet) | Bản thử nghiệm |
|---|---|---|
| Điều kiện phát | Nạp thành công **và** số lần nạp >= 2 | **Mọi lần nạp thành công** — bỏ điều kiện số lần nạp |
| Số lần nạp (`topup_count`) | Bắt buộc | Có tính và ghi lại để kiểm tra, **không** dùng làm điều kiện, **không** đưa vào tin nhắn |
| Số tiền nạp, số dư sau nạp trong tin nhắn | Bắt buộc | **Không đưa vào tin nhắn** cho tới khi xác nhận đơn vị tiền; chỉ ghi lại để đối chiếu |
| Người nhận | Mọi thuê bao thỏa điều kiện | Chỉ số trong danh sách test |
| Kênh | USSD (theo Sheet) | Khuyến nghị **SMS** — [A6] |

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

Cột "CVM dùng": **Dùng** = dùng cho xử lý; **Ghi lại** = lưu để đối chiếu trong đợt thử; **Không lưu** = không lưu, không ghi log.

| Vị trí | Tên trường | Giá trị mẫu | Ý nghĩa (theo file CNTT / suy luận) | CVM dùng |
|---|---|---|---|---|
| 0 | `VCTRADE_SN` | `VCVC123456789` | **Mã giao dịch nạp** | **Dùng** — khóa chống trùng, đếm số lần nạp |
| 1 | `TRADE_TIME` | `11/16/2026 03:39:33 PM` | **Thời điểm nạp** | **Dùng** — `event_timestamp` |
| 2 | `TRADE_METHOD` | `C` | Phương thức nạp — chưa có bảng mã | Ghi lại |
| 3 | `TRADE_TYPE` | `C` | Loại giao dịch — chưa có bảng mã | Ghi lại |
| 4 | `SUB_ID` | `200199` | Mã thuê bao trong OCS | **Dùng** — lưu kèm số thuê bao |
| 5 | `VCPIN` | `#13322` | Mã thẻ nạp | **Không lưu** — BR-U01P-08 |
| 6 | `RECHARGE_AMOUNT` | `500000000` | **Số tiền nạp** (đơn vị cần xác nhận) | **Dùng** — `topup_amount` |
| 7 | `EXTEND_DAYS` | `0` | Số ngày được cộng thêm hạn sử dụng | Ghi lại |
| 8 | `MSISDN` | `841100200004` | **Số thuê bao được nạp** | **Dùng** — `msisdn` |
| 9 | `PRE_BALANCE` | `-738506820000` | Số dư tài khoản chính trước nạp (lưu số âm) | **Dùng** — kiểm tra chéo |
| 10 | `BAL` | `-739006820000` | **Số dư tài khoản chính sau nạp** (lưu số âm) | **Dùng** — `balance_after` |
| 11 | `PRE_EXPDATE` | `01/15/2027 12:00:00 AM` | Hạn sử dụng trước nạp | Ghi lại |
| 12 | `EXP_DATE` | `01/15/2027 12:00:00 AM` | Hạn sử dụng sau nạp | Ghi lại |
| 13 | `PRICE_PLAN_ID` | `2` | Mã gói cước nền | **Dùng** — `current_plan` (dạng mã) |
| 14 | `BENEFIT_RULE` | (trống) | Quy tắc khuyến mại | Ghi lại |
| 15 | `ZONE_CODE` | (trống) | Mã vùng | Ghi lại |
| 16 | `PAYMENT_COUNT` | `0` | Chưa rõ nghĩa — có thể là số lần nạp lũy kế | Ghi lại — để trả lời OQ-U01P-2 |
| 17 | `ACTIVATE_TIME` | `2026-10-14` | Ngày kích hoạt thuê bao | Ghi lại |
| 18 | `PRESENT_INFO` | (trống) | Thông tin quà tặng | Ghi lại |
| 19 | `PARTY_CODE` | `Customer topup with 50k` | Mô tả giao dịch | Ghi lại |
| 20 | `MM_BALANCE_BEFORE` | `0` | Số dư ví/tài khoản phụ trước (lưu số âm) | Ghi lại |
| 21 | `MM_BALANCE` | `0` | Số dư ví/tài khoản phụ sau (lưu số âm) | Ghi lại |
| 22 | `BAL_TYPE_ID` | `1` | Mã loại tài khoản được nạp | Ghi lại |

### 2.4 Cách đọc thời điểm

- `TRADE_TIME`, `PRE_EXPDATE`, `EXP_DATE` có định dạng **`MM/dd/yyyy hh:mm:ss AM/PM`** — **tháng đứng trước ngày**, đồng hồ 12 giờ. Ví dụ `11/16/2026 03:39:33 PM` = **15:39:33 ngày 16/11/2026**.
- Lưu ý: định dạng này **khác** `CDR_ACTIVE` (năm-tháng-ngày). Không dùng chung một cách đọc cho mọi bản tin.
- `12:xx:xx AM` = 00:xx:xx; `12:xx:xx PM` = 12:xx:xx.
- Giả định giờ Việt Nam (UTC+7) — [A3].

### 2.5 Cách đọc số tiền

Hai đặc điểm, cả hai **chưa được CNTT xác nhận** — đợt thử dùng để kiểm chứng (OQ-U01P-1):

1. **Tiền nhân 10.000:** mẫu ghi `RECHARGE_AMOUNT = 500000000` với mô tả "Customer topup with 50k" → 500.000.000 ÷ 10.000 = **50.000 đồng**.
2. **Số dư lưu dạng số âm** (cột FORMAT của file CNTT ghi `-1`): đổi dấu rồi chia 10.000.

| Giá trị | Bản tin | Quy đổi giả định |
|---|---|---|
| Số tiền nạp | `500000000` | 50.000 đ |
| Số dư trước | `-738506820000` | 73.850.682 đ |
| Số dư sau | `-739006820000` | 73.900.682 đ |

Kiểm tra chéo với mẫu: 73.900.682 − 73.850.682 = **50.000 đ = số tiền nạp** → khớp, củng cố giả định.

### 2.6 Chuẩn hóa số thuê bao

Dùng chung quy tắc với E01: chuẩn hóa về dạng **`84` + phần số còn lại**, bỏ số `0` đầu nếu có. **Không** chặn theo độ dài cố định — mẫu có số `841100200004` (12 chữ số), có thể là số test. Chỉ loại khi trống hoặc chứa ký tự không phải chữ số.

---

## 3. Đối chiếu với Data Contract Template CVM (U01)

| # | Trường | Bắt buộc (Sheet) | Nguồn trong bản tin | Cách lấy / tính | Bản thử | Đề xuất sửa Data Contract |
|---|---|---|---|---|---|---|
| 1 | `event_type` | ✅ | Không cần | CVM tự gắn `TOPUP_SUCCESS` | ✅ | Giữ nguyên |
| 2 | `msisdn` | ✅ | Vị trí 8 | Lấy thẳng, chuẩn hóa (Mục 2.6) | ✅ | Giữ. Sửa ví dụ thành dạng có `84` |
| 3 | `event_timestamp` | ✅ | Vị trí 1 | Đọc theo Mục 2.4 | ✅ | Giữ. Ghi rõ định dạng gốc `MM/dd/yyyy hh:mm:ss AM/PM` |
| 4 | `topup_amount` | ✅ | Vị trí 6 | Chia 10.000 (giả định, Mục 2.5) | ⚠️ ghi lại, chưa đưa vào tin | Giữ. Ghi chú quy đổi đơn vị sau khi xác nhận |
| 5 | `balance_after` | ✅ | Vị trí 10 | Đổi dấu, chia 10.000 (giả định) | ⚠️ ghi lại, chưa đưa vào tin | Giữ. Ghi chú quy đổi |
| 6 | `topup_count` | ✅ | Không có sẵn | **CVM tự đếm** số `VCTRADE_SN` khác nhau của thuê bao, kể từ ngày bắt đầu nhận | ⚠️ đếm và ghi lại, không dùng | Sửa nguồn thành "CVM tự tính". Ghi rõ: không gồm các lần nạp trước ngày CVM bắt đầu nhận, trừ khi `PAYMENT_COUNT` là số lũy kế |
| 7 | `current_plan` | ❌ | Vị trí 13 (`PRICE_PLAN_ID`) | Lấy thẳng — dạng **mã số** | ⚠️ mã | Sửa mô tả thành "Mã gói cước nền" |
| — | `sub_id` | (chưa có) | Vị trí 4 | Lấy thẳng | ✅ | **Thêm mới**, tùy chọn — thống nhất với E01 |
| — | `transaction_id` | (chưa có) | Vị trí 0 | Lấy thẳng | ✅ | **Thêm mới**, bắt buộc — khóa chống trùng |

**Kết luận:** 6/6 trường bắt buộc lấy được hoặc tự tính được từ một bản tin. Riêng 2 trường tiền phụ thuộc xác nhận đơn vị, `topup_count` thiếu lịch sử trước ngày chạy — cả ba không ảnh hưởng bản thử vì bản thử không dùng chúng để lọc hay hiển thị.

**Khác biệt cách nhận dữ liệu:** Sheet ghi "OCS gọi API CVM"; thực tế OCS đẩy bản tin lên Kafka, CVM đọc. Cần sửa dòng "Trigger bởi" của mục 2.1 trên Sheet.

---

## 4. Điều kiện lọc của campaign

Đối chiếu 6 điều kiện của U01 trên sheet "Điều kiện con (Trigger)":

| Điều kiện | Mức độ (Sheet) | Nguồn | Bản thử |
|---|---|---|---|
| `topup_status = SUCCESS` | Bắt buộc | Có bản tin `CDR_Recharge` = nạp thành công | ✅ luôn thỏa |
| `topup_count >= 2` | Bắt buộc | CVM tự đếm | ❌ **không dùng** trong bản thử |
| `topup_amount` | Tùy chọn | Vị trí 6 | ❌ không dùng (chờ đơn vị tiền) |
| `topup_channel` | Tùy chọn | Có thể từ vị trí 2 `TRADE_METHOD` — chưa có bảng mã | ❌ không dùng |
| `balance_after` | Tùy chọn | Vị trí 10 | ❌ không dùng |
| `package_code` | Tùy chọn | Vị trí 13, dạng mã | ❌ không dùng |

Campaign thử nghiệm **chỉ cấu hình trigger U01, không thêm điều kiện lọc nào**, nhận tin chỉ là danh sách test (BR-U01P-07).

---

## 5. Tham số tin nhắn

| Tham số | Bắt buộc (Sheet) | Bản thử | Nguồn | Ghi chú |
|---|---|---|---|---|
| `{{so_dien_thoai}}` | ✅ | ✅ dùng | Vị trí 8, đã chuẩn hóa | — |
| `{{so_tien_nap}}` | ✅ | ❌ chưa dùng | Vị trí 6 | Dùng lại khi xác nhận đơn vị tiền |
| `{{so_du_sau_nap}}` | ✅ | ❌ chưa dùng | Vị trí 10 | Như trên |
| `{{lan_nap_thu_may}}` | ✅ | ❌ chưa dùng | CVM tự đếm | Sẽ sai với thuê bao đã nạp trước ngày chạy |
| `{{ten_goi}}` | ❌ | ❌ chưa dùng | Vị trí 13 | Cần danh mục gói |

**Mẫu tin gợi ý cho bản thử** (QTV có thể sửa câu chữ):

> `[CVM TEST] Thue bao {{so_dien_thoai}} vua nap tien thanh cong. Ma kiem tra: {{ma_giao_dich}}`

`{{ma_giao_dich}}` = `VCTRADE_SN` (vị trí 0) — **tham số riêng của bản thử**, giúp tester đối chiếu tin nhận được với đúng lần nạp. Không đưa vào Data Contract chính thức.

---

## 6. Quy tắc nghiệp vụ

### BR-U01P-01 — Chống xử lý trùng

- Khóa chống trùng: **`VCTRADE_SN`** (vị trí 0). Nếu trống: dùng tổ hợp *số thuê bao + `TRADE_TIME` + `RECHARGE_AMOUNT`*.
- Bản tin trùng khóa đã xử lý → bỏ qua, ghi log "trùng", không gửi tin, không tăng số lần nạp.
- Giữ khóa tối thiểu 7 ngày.

### BR-U01P-02 — Kiểm tra định dạng

Bản tin bị loại (ghi log lỗi, không xử lý tiếp, **không làm dừng việc đọc các bản tin sau**):

| Trường hợp | Ghi log |
|---|---|
| Số vị trí khác 23 | "Sai cấu trúc bản tin" |
| Vị trí 8 trống hoặc không phải chữ số | "Thiếu số thuê bao" |
| Vị trí 1 không đọc được | "Không đọc được thời điểm nạp" |

Vị trí 6, 9, 10 không đọc được thành số → **không loại bản tin** (bản thử không cần), chỉ ghi cảnh báo "Không đọc được số tiền".

### BR-U01P-03 — Phát sự kiện

Mọi bản tin hợp lệ, không trùng → phát sự kiện `TOPUP_SUCCESS` kèm tham số ở Mục 8. **Không** lọc theo `TRADE_TYPE` hay `TRADE_METHOD` trong bản thử — [A2].

### BR-U01P-04 — Đếm số lần nạp

- CVM đếm số `VCTRADE_SN` khác nhau của mỗi số thuê bao kể từ ngày bắt đầu nhận topic, ghi vào `topup_count`.
- Bản thử chỉ ghi lại giá trị này để đối chiếu với `PAYMENT_COUNT` (OQ-U01P-2), không dùng làm điều kiện.

### BR-U01P-05 — Kiểm tra chéo số tiền

Với mỗi bản tin, CVM tính: *(số dư sau − số dư trước, sau khi đổi dấu)* so với `RECHARGE_AMOUNT`.
- Khớp → ghi "khớp".
- Không khớp → ghi cảnh báo "Lệch số dư", **vẫn xử lý bình thường** (có thể do khuyến mại cộng vào tài khoản khác).
Kết quả dùng cho báo cáo đợt thử (Mục 10.3).

### BR-U01P-06 — Bản tin đến trễ

- Nếu thời điểm CVM nhận cách `TRADE_TIME` **quá 30 phút** → **không gửi tin** (tin "vừa nạp" gửi muộn không còn ý nghĩa), ghi log "trễ" kèm độ trễ.
- Ngưỡng 30 phút là tham số cấu hình — [A4].

### BR-U01P-07 — Chỉ gửi cho danh sách test

- Trong thời gian thử nghiệm, **chỉ gửi tin cho số thuê bao thuộc danh sách test**. Bản tin của mọi số khác vẫn được đọc, kiểm tra và ghi log (để đo lưu lượng thật), nhưng **không gửi tin, dù campaign cấu hình thế nào**.
- Danh sách test do team thử nghiệm cung cấp, QTV cập nhật được không cần sửa hệ thống.
- Đây là chốt chặn an toàn để khách thật không nhận tin thử.

### BR-U01P-08 — Không lưu mã thẻ nạp

`VCPIN` (vị trí 5) là thông tin nhạy cảm. CVM **không lưu, không ghi log** vị trí này. Nếu cần ghi lại nguyên bản tin để gỡ lỗi, phải xóa trắng vị trí 5 trước khi ghi.

### BR-U01P-09 — Các bước chặn gửi chung

Sau khi sự kiện phát, việc gửi đi qua pipeline chung của CVM (URD/SRS Mục II.6). Trong đợt thử, nên để nguyên pipeline để kiểm tra luôn các bước chặn.

---

## 7. Luồng xử lý

```
OCS phát bản tin CDR_Recharge lên Kafka (topic t-mvno-ocs-topup)
        │
        ▼
[1] CVM nhận bản tin ──► Đã xử lý VCTRADE_SN này? ──Có──► Bỏ qua, log "trùng"
        │ Chưa
        ▼
[2] Kiểm tra định dạng (23 vị trí, có số thuê bao, đọc được giờ) ──Lỗi──► Log lỗi, sang bản tin kế tiếp
        │ OK
        ▼
[3] Đọc giá trị: chuẩn hóa số, đọc giờ, quy đổi tiền, bỏ VCPIN
        │
        ▼
[4] Tăng topup_count, kiểm tra chéo số tiền (BR-U01P-05), ghi nhật ký đợt thử
        │
        ▼
[5] Trễ quá 30 phút so với TRADE_TIME? ──Có──► Log "trễ", không gửi
        │ Không
        ▼
[6] Số thuộc danh sách test? ──Không──► Log "ngoài danh sách test", không gửi
        │ Có
        ▼
[7] Phát sự kiện TOPUP_SUCCESS → campaign thử nghiệm → pipeline chặn gửi chung → gửi tin
```

---

## 8. Tham số đầu ra của sự kiện

| Tham số | Kiểu | Lấy từ | Ví dụ (từ bản tin mẫu) |
|---|---|---|---|
| `msisdn` | string | Vị trí 8, đã chuẩn hóa | `841100200004` |
| `sub_id` | string | Vị trí 4 | `200199` |
| `transaction_id` | string | Vị trí 0 | `VCVC123456789` |
| `event_timestamp` | datetime | Vị trí 1 | `2026-11-16 15:39:33` |
| `topup_amount` | integer (đồng) | Vị trí 6 ÷ 10.000 | `50000` |
| `balance_after` | integer (đồng) | Vị trí 10, đổi dấu, ÷ 10.000 | `73900682` |
| `topup_count` | integer | CVM tự đếm | `1` |
| `current_plan` | string | Vị trí 13 | `2` |

---

## 9. Các trường hợp đặc biệt

| # | Tình huống | Kết quả mong đợi |
|---|---|---|
| 1 | Kafka giao cùng một bản tin 2 lần | Lần 2 bỏ qua; chỉ 1 tin |
| 2 | Số test nạp 2 lần liên tiếp cách nhau vài giây | 2 bản tin, `VCTRADE_SN` khác nhau → 2 tin |
| 3 | Số ngoài danh sách test nạp tiền | Đọc, ghi log, không gửi tin |
| 4 | Bản tin đến sau 45 phút | Không gửi tin, log "trễ" |
| 5 | Thời điểm `12:10:00 AM` | Hiểu là 00:10:00 |
| 6 | Thời điểm `03/04/2027 ...` | Hiểu là **04/03/2027** (tháng 3, ngày 4) — không phải 3/4 |
| 7 | Bản tin 22 vị trí | Loại, log "Sai cấu trúc bản tin"; các bản tin sau vẫn được đọc bình thường |
| 8 | Số dư sau − số dư trước ≠ số tiền nạp | Log "Lệch số dư", vẫn gửi tin |
| 9 | Số test đang trong giờ cấm gửi | Tin bị giữ theo pipeline chung — tester lưu ý khi chọn giờ thử |
| 10 | Số test nằm trong DNC | Tin bị chặn ở pipeline chung — đây là kết quả đúng, không phải lỗi tích hợp |

---

## 10. Kế hoạch thử nghiệm

### 10.1 Chuẩn bị

- Danh sách 3–5 số test, ghi rõ số dư hiện tại của từng số trước khi thử.
- Các số test **không** nằm trong DNC / danh sách chặn, trừ số dùng cho kịch bản TC-U01P-08.
- Campaign thử nghiệm: trigger U01, không điều kiện lọc, mẫu tin Mục 5, kênh SMS.
- Thử ngoài giờ cấm gửi.

### 10.2 Kịch bản

| Mã | Thao tác | Kết quả mong đợi | Trả lời thêm câu hỏi nào |
|---|---|---|---|
| TC-U01P-01 | Nạp 10.000 đ vào số test 1 | Nhận 1 tin trong 3 phút; mã kiểm tra trong tin = `VCTRADE_SN` của bản tin | — |
| TC-U01P-02 | Nạp 50.000 đ và 100.000 đ vào số test 1 | Nhận 2 tin. `RECHARGE_AMOUNT` ÷ 10.000 lần lượt = 50.000 và 100.000 | OQ-U01P-1 (đơn vị tiền) |
| TC-U01P-03 | Sau mỗi lần nạp, tra số dư thật của số test | Số dư thật = `BAL` đổi dấu ÷ 10.000 | OQ-U01P-1 |
| TC-U01P-04 | Ghi `PAYMENT_COUNT` qua các lần nạp TC-01, TC-02 | Xem giá trị có tăng dần mỗi lần nạp không | OQ-U01P-2 |
| TC-U01P-05 | Nạp bằng 2 cách khác nhau (thẻ cào, qua ứng dụng/ngân hàng) | Ghi `TRADE_METHOD`, `TRADE_TYPE` của từng cách | OQ-U01P-3 (bảng mã kênh nạp) |
| TC-U01P-06 | Đối chiếu giờ trên tin nhận được với giờ nạp thật | `event_timestamp` lệch giờ nạp thật không quá 1 phút | OQ-U01P-4 (múi giờ) |
| TC-U01P-07 | Nạp tiền vào một số **ngoài** danh sách test | Không có tin; log "ngoài danh sách test" | — |
| TC-U01P-08 | Nạp vào số test đã đưa vào DNC | Không có tin; log chặn tại bước DNC | — |
| TC-U01P-09 | Dev gửi lại thủ công một bản tin đã xử lý lên topic thử | Không có tin thứ 2; log "trùng" | — |
| TC-U01P-10 | Dev gửi lên topic thử một bản tin 22 vị trí, ngay sau đó một bản tin đúng | Bản tin lỗi bị loại; bản tin đúng vẫn được xử lý và gửi tin | — |

### 10.3 Tiêu chí đạt

Đợt thử **đạt** khi thỏa đủ:

1. **Nhận đủ:** 100% lần nạp vào số test đều có bản tin đến CVM.
2. **Đúng hạn:** tối thiểu 95% tin đến máy trong vòng 3 phút kể từ lúc nạp.
3. **Không trùng:** mỗi lần nạp chỉ một tin.
4. **Đọc đúng:** số thuê bao, thời điểm (lệch không quá 1 phút), mã giao dịch khớp thực tế ở 100% lần nạp.
5. **An toàn:** không có tin nào gửi tới số ngoài danh sách test.
6. **Ổn định:** bản tin lỗi không làm ngừng việc đọc các bản tin sau.

Kèm báo cáo: số bản tin nhận trong thời gian thử (cả số ngoài danh sách test), độ trễ trung bình và lớn nhất từ `TRADE_TIME` đến lúc CVM nhận, số bản tin lỗi cấu trúc, số lần "Lệch số dư", và câu trả lời cho OQ-U01P-1 đến 4.

---

## 11. Giả định và câu hỏi mở

### Giả định

- **[A1]** Topic `t-mvno-ocs-topup` chỉ chứa giao dịch nạp thành công (BA xác nhận 16/12/2026).
- **[A2]** Mọi `TRADE_TYPE` đều là nạp tiền của khách. Nếu topic có cả giao dịch điều chỉnh/hoàn tiền, bản đầy đủ phải lọc theo `TRADE_TYPE` (xác định qua TC-U01P-05 và OQ-U01P-3).
- **[A3]** `TRADE_TIME` theo giờ Việt Nam.
- **[A4]** Ngưỡng bỏ tin trễ là 30 phút.
- **[A5]** Tiền nhân 10.000, số dư lưu số âm — suy từ mẫu, kiểm chứng ở TC-U01P-02, 03.
- **[A6]** Dùng SMS thay USSD trong bản thử vì SMS còn lưu trên máy, tester đối chiếu lại được. Bản đầy đủ quay về kênh theo Sheet.

### Câu hỏi mở — trả lời được qua đợt thử hoặc hỏi CNTT

- [ ] OQ-U01P-1: Tiền trong bản tin có nhân 10.000 không? Số dư có luôn lưu số âm không?
- [ ] OQ-U01P-2: `PAYMENT_COUNT` là gì — số lần nạp lũy kế của thuê bao? Nếu đúng, dùng được cho `topup_count` thay vì CVM tự đếm, giải quyết luôn chuyện thiếu lịch sử trước ngày chạy.
- [ ] OQ-U01P-3: Bảng mã `TRADE_METHOD`, `TRADE_TYPE` (để làm điều kiện `topup_channel` và xác nhận [A2]).
- [ ] OQ-U01P-4: `TRADE_TIME` theo giờ Việt Nam hay UTC?

---

## 12. Sau đợt thử — nâng lên bản đầy đủ

| Việc | Điều kiện |
|---|---|
| Bật điều kiện `topup_count >= 2` | Đã chốt OQ-U01P-2, hoặc chấp nhận chỉ đếm từ ngày chạy |
| Đưa `{{so_tien_nap}}`, `{{so_du_sau_nap}}` vào tin | Đã chốt OQ-U01P-1 |
| Đưa `{{lan_nap_thu_may}}` vào tin | Đã chốt OQ-U01P-2 |
| Bật điều kiện `topup_channel` | Đã có bảng mã OQ-U01P-3 |
| Bỏ chốt chặn danh sách test (BR-U01P-07) | Đợt thử đạt đủ tiêu chí Mục 10.3 |
| Chuyển kênh sang USSD trong 3 phút | Theo yêu cầu gốc trên Sheet |
| Sửa Sheet "Data Contract Template CVM" mục 2.1 | Theo cột "Đề xuất sửa Data Contract" Mục 3 — BA cập nhật tay |
