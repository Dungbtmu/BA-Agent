# Tổng hợp khả năng trigger CVM theo CDR BSS mẫu và bản tin OCS qua Kafka (bản 3)

> Cập nhật 16/12/2026. Danh sách lấy từ sheet "Điều kiện con (Trigger)" của Google Sheet `Trigger-CVM`: 39 trigger. Chấm theo hai nguồn: bộ CDR BSS mẫu 30/09/2026 và file mô tả bản tin OCS qua Kafka `Mo ta cac truong event Kafka va CDR 2026 (update).xlsx` (CNTT gửi 16/12/2026). Bản Excel đi kèm (chi tiết từng field): `cdr-trigger-feasibility.xlsx` — sheet "Tổng hợp trigger" dùng để dán đè vào tab "Đánh giá trigger - CDR" trên Google Sheet.

## Tóm tắt

| Mức | Bản 2 | Bản 3 | Định nghĩa |
|---|---|---|---|
| A. Làm được | 6 | **11** | Mọi field bắt buộc có sẵn trong CDR/bản tin, hoặc chỉ cần tính toán thuần (đếm, cộng, trừ ngày) từ trường có nghĩa rõ ràng. |
| B. Làm được nhờ suy luận | 14 | **17** | Có ít nhất một field bắt buộc phải suy luận: dựa vào cách hiểu trường chưa được CNTT xác nhận, ghép nhiều nguồn, hoặc bỏ một điều kiện không có dữ liệu. |
| C. Chưa làm được | 11 | **3** | Có field bắt buộc không có nguồn trong cả CDR BSS lẫn bản tin OCS và không suy ra được. |
| D. Ngoài phạm vi CDR | 8 | **8** | Field bắt buộc thuộc SuperApp hoặc HLR. |
| Tổng | 39 | 39 | |

**Thay đổi chính so với bản 2:** bản tin OCS bổ sung thoại và SMS đầy đủ, data có giờ đến giây, nạp tiền, số dư từng tài khoản sau mỗi lần trừ, đổi trạng thái thuê bao, ảnh chụp thuê bao hằng ngày và gia hạn gói. Lên A: E05, E13, E_CHURN_RISK, U08, U01. Từ C lên B: E_VOICE_100_ONNET, E_VOICE_100_OFFNET, E_ZERO_BALANCE, U09, E_LOCK_2C, E_LOCK_1C, E_PRE_LOCK_2C. E01 giữ A nhưng đổi nguồn sang OCS (có giờ) — đặc tả cho Dev: `trigger-spec-e01.md`.

## Giả định và lưu ý

- Mẫu CDR BSS chỉ là 1 ngày, 78 thuê bao. Bản tin OCS mỗi loại chỉ có 1 dòng mẫu, số thử nghiệm. Chưa có ca dương tính cho hầu hết trigger.
- Kết nối thực tế qua Kafka của Cloud-CNTT, CVM là consumer. Bản tin OCS là chuỗi giá trị cách nhau bằng `|`, không có tên trường, đọc theo vị trí.
- Suy luận của BA, chưa được CNTT xác nhận: tiền trong bản tin OCS nhân 10.000 (bản tin nạp tiền mẫu ghi 500000000 kèm mô tả "topup with 50k"); cột FORMAT `-1` là đổi dấu; ý nghĩa các mã tài khoản 90xx/91xx/92xx ngoài vài mã có tên; ý nghĩa mã trạng thái; ý nghĩa các file Thuebao_* của BSS.
- Bộ ba mã tài khoản trong bản tin OCS: 90xx = lượng bị trừ lần này, 91xx = số dư trước, 92xx = số dư sau. Mã có tên: 01 tài khoản chính, 10 nội mạng, 11 phút ngoại mạng, 12 SMS nội mạng, 13 SMS trong nước, 26 MMS, 27 data thứ 2.
- Field "tự tính" nghĩa là CVM tính từ dữ liệu tích lũy trong CVM, không yêu cầu nguồn cấp thêm.

## Mô tả nguồn dữ liệu

### Nguồn 1 — CDR BSS mẫu 30/09/2026

| File | Số dòng | Nội dung và nhận xét |
|---|---|---|
| `Thuebao_PTM_VNPOST_20260930.csv` | 3 | Kích hoạt thuê bao mới (Idle sang Active). SUBSCRIBER_ID = MSISDN bỏ "84". Chỉ có ngày. Bản 3: E01 chuyển sang OCS CDR_ACTIVE (có giờ). |
| `Thuebao_DK_GOI_VNPOST_20260930.csv` | 3 | Đăng ký gói (PT_DL200_0K). Trùng hoàn toàn 3 thuê bao PTM. TYPE=1 chưa rõ nghĩa. |
| `Thuebao_GOI_MOI_VNPOST_20260930.csv` | 7 | Gói POTTEL_BIG_1MB, ACCUMULATED_USAGE 1024–1025, PERCENT_USAGE 100%. Cả 7 thuê bao có phát sinh data. |
| `Thuebao_HUY_GOI_VNPOST_20260930.csv` | 0 | Hủy gói. Chỉ có header, không có dữ liệu. Vẫn cần vì OCS không có bản tin hủy gói. |
| `Thuebao_HUY_VNPOST_20260930.csv` | 9 | Ngắt thuê bao (DISCONNECTIONCODE=3). Không có thuê bao nào phát sinh data trong ngày. |
| `THU_NGHIEM_VNPOST_DATA_20260930.csv` | 4516 | 4143 eG-CDR và 373 S-CDR, 78 thuê bao. 7 cột rỗng hoàn toàn (ID, CHANGE_TIME, REC_ENTITY_ID, ERR_ID, UPLOAD_TIME, CHARGING_ID, RECORD_SEQUENCE_NUMBER). Chỉ có ngày, không có giờ. 825 dòng có DURATION=3600. Bản 3: ưu tiên OCS CDR_Data (có giờ, BYTES rõ đơn vị). |
| `THU_NGHIEM_VNPOST_SMS_20260930.csv` | 16 | Toàn bộ SMS gửi tới đầu số 900 (REC_TYPE=SMT), 9 thuê bao. File BSS duy nhất có giờ-phút-giây. Bản 3: SMS dùng chính OCS CDR_Sms. |

### Nguồn 2 — Bản tin OCS qua Kafka (mô tả CNTT 16/12/2026)

| Bản tin | Topic Kafka | Nội dung chính |
|---|---|---|
| `CDR_Voice` | `t-mvno-ocs-voice` | Mỗi cuộc gọi: số gọi, số nhận, giờ bắt đầu, thời lượng, gọi đi/đến, IMEI, trạm, gói, số dư các tài khoản trước/sau |
| `CDR_Data` | `t-mvno-ocs-data` | Mỗi phiên data: giờ, BYTES (byte), IMEI, trạm, gói, số dư các tài khoản trước/sau |
| `CDR_Sms` | `t-mvno-ocs-sms` | Mỗi tin nhắn: như CDR_Voice |
| `CDR_ACTIVE` | `t-mvno-ocs-active` | Kích hoạt thuê bao (mẫu: gọi 900), có giờ đến giây; gửi lại khi kích hoạt lại |
| `CDR_Change_State` | `t-mvno-ocs-changestat` | Đổi trạng thái thuê bao: trạng thái trước, sau, thời điểm |
| `CDR_Daily_sub` | `t-mvno-ocs-scanhub` | Ảnh chụp hằng ngày từng thuê bao: ngày kích hoạt, gói, trạng thái, số dư và hạn từng tài khoản, hạn thuê bao |
| `CDR_Recharge` | `t-mvno-ocs-topup` | Nạp tiền: số tiền, số dư và hạn trước/sau, phương thức, mã giao dịch |
| `CDR_HIS_BAL` | `t-mvno-ocs-hisbal` | Thay đổi tài khoản do thao tác hệ thống (cấp, cộng) |
| `CDR_PCRF` | `t-mvno-ocs-pcrf` | Phiên data theo chính sách: lượng dùng, loại mạng, chuyển vùng |
| `CDR_recurring_success` | `t-mvno-ocs-recurring` | Gia hạn gói thành công: gói, chu kỳ bắt đầu/kết thúc, giờ gia hạn, tiền trừ, nguồn thanh toán |
| `CDR_recurring_fail, CDR_Pool, CDR_POOL_WS` | `Chưa có topic` | Có danh sách trường nhưng không có trong danh sách topic |

Chưa thấy trong bản tin OCS: đăng ký / hủy gói, đổi gói (ChangeBrand), cảnh báo số dư thấp (Lowbalance), tra cứu số dư.

## A. Làm được

| Mã | Tên | Kết luận | Field bắt buộc | Rủi ro và giới hạn | Thay đổi so với bản 2 |
|---|---|---|---|---|---|
| E01 | SIM kích hoạt lần đầu | Đủ dữ liệu từ bản tin OCS CDR_ACTIVE (có giờ đến giây). Đặc tả cho Dev: trigger-spec-e01.md. | lifecycle_number (Tự tính — sổ kích hoạt của CVM theo số thuê bao + SUB_ID); activation_date (Có sẵn — CDR_ACTIVE vị trí 23 EVENT_BEGIN_TIME); hours_since_activation (Tự tính) | Không nạp danh sách nền thì thuê bao cũ kích hoạt lại sẽ bị coi là khách mới. Chưa xác nhận SUB_ID có đổi khi số bị thu hồi rồi cấp cho chủ mới. Loại SIM, phân khúc, quốc tịch chưa có trong bản tin. | Nguồn đổi từ Thuebao_PTM của BSS (chỉ có ngày) sang CDR_ACTIVE của OCS (có giờ). Giải quyết được SLA 30–60 phút. |
| E_CANCEL_PLAN | Hủy gói cước | Cấu trúc file đủ cho hai field bắt buộc (SERVICE_CODE, TYPE). File mẫu rỗng nên chưa kiểm chứng được. | action_type (Có sẵn); package_code (Có sẵn) | Chưa có dòng dữ liệu nào, và ý nghĩa giá trị TYPE chưa rõ. File mô tả bản tin OCS qua Kafka (16/12) không có bản tin hủy gói, nên trigger này phụ thuộc việc BSS đẩy HUY_GOI lên Kafka. | Mức giữ nguyên. Ghi rõ OCS không có bản tin hủy gói, chỉ trông vào BSS. |
| U10 | Ngày lễ / sự kiện quốc gia | Đủ: lịch ngày lễ là cấu hình trong CVM, tập nhận là thuê bao đang hoạt động lấy từ ảnh chụp hằng ngày CDR_Daily_sub của OCS (cột STATE). | holiday_code (Cấu hình CVM); event_date (Cấu hình CVM) | Không có phân khúc nên gửi chung, không cá thể hóa. | Bổ sung nguồn danh sách thuê bao đang hoạt động (CDR_Daily_sub). |
| E_USAGE_NEED_ANALYSIS | Phân tích nhu cầu gói theo mức sử dụng | Đủ cho mức sử dụng trung bình của cả data, thoại và SMS (OCS CDR_Data, CDR_Voice, CDR_Sms). | analysis_metric (Cấu hình CVM); avg_usage_30d (Tự tính — cộng BYTES của CDR_Data, DURATION của CDR_Voice, đếm CDR_Sms theo ngày) | Cần 30 ngày lịch sử. Tỷ lệ dùng trên quota và gói đề xuất cần danh mục gói, đây là cấu hình ngoài CDR. | Bổ sung thoại và SMS đầy đủ từ OCS (bản 2 chỉ có data). |
| E07 | Milestone 7 ngày / khảo sát ngắn | Đủ cho nhánh theo ngày (field bắt buộc chỉ là days_since_activation). | days_since_activation (Tự tính — từ NGAY_0 do E01 ghi) | Nhánh "hoàn thành nhiệm vụ" và điểm gắn kết thuộc SuperApp, không làm được từ CDR. | NGAY_0 lấy từ E01 (OCS CDR_ACTIVE) thay cho Thuebao_PTM. |
| E11 | Tổng kết ngày 30 | Đủ cho field bắt buộc (days_since_activation). Tổng data, thoại, SMS 30 ngày, số ngày hoạt động, doanh thu (tiền bị trừ trong CDR) và số lần nạp (CDR_Recharge) đều tự tính được từ OCS. | days_since_activation (Tự tính — từ NGAY_0 do E01 ghi) | Điểm gắn kết và nhóm đích thuộc SuperApp. Đơn vị tiền trong CDR cần xác nhận (mẫu cho thấy tiền nhân 10.000). | Doanh thu và số lần nạp chuyển từ "không có" sang tính được. |
| E05 | Chưa phát sinh cước sau 72h | Đủ: thoại, SMS, data đều có trong CDR OCS; mốc kích hoạt lấy từ E01. | hours_since_activation (Tự tính — từ NGAY_0 của E01); data_usage_mb (Tự tính — tổng BYTES của CDR_Data); voice_usage_sec (Tự tính — tổng DURATION của CDR_Voice); sms_count (Tự tính — đếm CDR_Sms) | Cuộc gọi đến và tin nhắn đến có thể không sinh CDR tính cước, nên trigger chỉ đo phát sinh do khách chủ động. Đơn vị DURATION giả định là giây. | B lên A: có CDR thoại và SMS đầy đủ, BYTES ghi rõ đơn vị byte. |
| E13 | Tăng đột biến lưu lượng bất thường | Làm được theo giờ: CDR_Data của OCS có giờ đến giây và BYTES ghi rõ là byte. | metric_type (Tự tính); current_usage (Tự tính); baseline_avg_30d (Tự tính); traffic_spike_mb (Tự tính — lưu lượng trong giờ đột biến); spike_ratio (Tự tính) | Cần 30 ngày lịch sử, hoặc rút baseline còn 7 ngày để chạy sớm. Cần khóa chống trùng bản tin. | B lên A: có giờ, không còn phải gộp theo ngày; đơn vị đã rõ. |
| E_CHURN_RISK | Thuê bao có nguy cơ rời mạng | Làm được tiêu chí cốt lõi "không phát sinh lưu lượng liên tiếp" trên cả thoại, SMS, data; danh sách thuê bao nền lấy từ CDR_Daily_sub. | no_usage_days (Tự tính) | Tiêu chí doanh thu giảm 80% tính được từ tiền bị trừ trong CDR nhưng cần xác nhận đơn vị tiền. Tiêu chí bật/tắt sóng vẫn không có. | B lên A: có CDR thoại và danh sách thuê bao nền. |
| U08 | Gia hạn gói liên tiếp / vinh danh trung thành | Làm được từ bản tin gia hạn thành công CDR_recurring_success. | renewal_status (Có sẵn — CDR_recurring_success); consecutive_renewal_count (Tự tính) | Bản tin gia hạn thất bại (CDR_recurring_fail) chưa có topic Kafka và không có thời điểm. Gia hạn thủ công không qua tự gia hạn có thể không vào topic này. Cần tích lũy ít nhất 3 chu kỳ. | B lên A: có bản tin gia hạn chính xác thay cho suy từ DK_GOI. |
| U01 | Nạp tiền thành công lần >= 2 | Đủ từ bản tin nạp tiền CDR_Recharge của OCS. | topup_status (Có sẵn — có bản tin CDR_Recharge là nạp thành công, BA xác nhận 16/12); topup_count (Tự tính — đếm theo mã giao dịch VCTRADE_SN) | Các lần nạp trước ngày chạy chính thức không được đếm, trừ khi PAYMENT_COUNT là số lần nạp lũy kế. Kênh nạp chưa có bảng mã. | C lên A: OCS có bản tin nạp tiền. |

## B. Làm được nhờ suy luận

### E08 — Data ngày sắp hết

- **Kết luận:** Làm được nếu xác định được tài khoản data ngày trong CDR OCS, hoặc nếu Thuebao_GOI_MOI phát mức dùng giữa chừng.
- **Field bắt buộc:** quota_type (Suy luận — từ mã tài khoản); used_percent (Suy luận — số dư tài khoản data chia hạn mức); addon_purchased_today (Tự tính)
- **Suy luận như thế nào:** Cách 1 (OCS): mỗi bản tin CDR_Data ghi số dư trước và sau của từng tài khoản (cặp mã 91xx/92xx). Lấy số dư sau của tài khoản data ngày, chia cho hạn mức gói (lấy từ bản tin HIS_BAL lúc cấp gói hoặc danh mục gói) ra used_percent; fire khi đạt ngưỡng (ví dụ 90%). Cách 2 (BSS): PERCENT_USAGE của Thuebao_GOI_MOI, nếu file phát các mức giữa. addon_purchased_today = có giao dịch đăng ký gói trong ngày.
- **Rủi ro:** File mô tả chỉ đặt tên vài mã tài khoản, chưa biết mã nào là data ngày. Hạn mức gói cần danh mục. Mẫu GOI_MOI chỉ có mức 100%.
- **Cần xác nhận:** Bảng tên các mã tài khoản 90xx/91xx/92xx và đơn vị của tài khoản data; danh mục gói.
- **Thay đổi so với bản 2:** Thêm cách tính từ số dư tài khoản trong CDR OCS, không còn chỉ trông vào GOI_MOI.

### E_DATA_100 — Hết 100% data

- **Kết luận:** Làm được: số dư sau của tài khoản data trong CDR_Data về 0, hoặc Thuebao_GOI_MOI báo 100%.
- **Field bắt buộc:** quota_type (Suy luận — từ mã tài khoản); remaining_data_mb (Suy luận — số dư sau 92xx của tài khoản data)
- **Suy luận như thế nào:** 1) Theo dõi số dư sau (92xx) của tài khoản data trong mỗi bản tin CDR_Data. 2) Về 0 thì fire, remaining_data_mb = 0. 3) Dự phòng: dòng Thuebao_GOI_MOI có PERCENT_USAGE=100%.
- **Rủi ro:** Chưa biết mã tài khoản nào là data và đơn vị của tài khoản. Khách có nhiều gói data cùng lúc thì phải biết tài khoản nào hết.
- **Cần xác nhận:** Bảng tên mã tài khoản và đơn vị; ACCUMULATED_USAGE của GOI_MOI có đơn vị gì.
- **Thay đổi so với bản 2:** Thêm nguồn OCS (số dư tài khoản sau mỗi phiên data).

### U02 — Đăng ký/gia hạn gói thành công lần >= 2

- **Kết luận:** Phần gia hạn làm được chính xác từ CDR_recurring_success (OCS); phần đăng ký mới vẫn suy luận từ Thuebao_DK_GOI (BSS).
- **Field bắt buộc:** transaction_type (Có sẵn với gia hạn — CDR_recurring_success; Suy luận với đăng ký — DK_GOI); transaction_status (Có sẵn với gia hạn; Suy luận với đăng ký); success_count (Tự tính)
- **Suy luận như thế nào:** 1) Mỗi bản tin CDR_recurring_success là 1 lần gia hạn thành công (RECURRING_TIME, SUB_PRICE_PLAN_ID). 2) Mỗi dòng Thuebao_DK_GOI (TYPE=1) là 1 lần đăng ký, coi là thành công vì file không có cột trạng thái. 3) success_count = đếm cả hai nguồn trong khoảng lọc.
- **Rủi ro:** TYPE của DK_GOI chưa rõ nghĩa. Có thể đếm trùng nếu DK_GOI cũng ghi cả gia hạn.
- **Cần xác nhận:** TYPE nghĩa là gì; DK_GOI có ghi gia hạn không.
- **Thay đổi so với bản 2:** Phần gia hạn có nguồn chính xác (CDR_recurring_success).

### U05-A — Hết data tháng sớm 2 tháng liên tiếp

- **Kết luận:** Làm được sau khi E_DATA_100 chạy và tích lũy 2 chu kỳ tháng.
- **Field bắt buộc:** package_cycle (Có sẵn với gói tự gia hạn — CYCLE_BEGIN_DATE/CYCLE_END_DATE của CDR_recurring_success; Suy luận với gói khác); early_depletion_count (Tự tính); depletion_day (Tự tính); quota_type (Suy luận)
- **Suy luận như thế nào:** 1) Mỗi lần hết data tháng xác định như E_DATA_100. 2) Chu kỳ gói lấy từ CYCLE_BEGIN_DATE/CYCLE_END_DATE của bản tin gia hạn. 3) depletion_day = ngày hết data tính từ đầu chu kỳ. 4) early_depletion_count = số chu kỳ liên tiếp hết trước ngày cut-off (mặc định 25).
- **Rủi ro:** Kế thừa giả định của E_DATA_100. Gói không tự gia hạn thì chưa có chu kỳ chính xác. Cần ít nhất 2 tháng dữ liệu.
- **Cần xác nhận:** Như E_DATA_100.
- **Thay đổi so với bản 2:** Chu kỳ gói lấy được từ CDR_recurring_success, không cần danh mục với gói tự gia hạn.

### U05-B — Pattern hết quota data ngày thường xuyên

- **Kết luận:** Làm được sau khi E_DATA_100 chạy và tích lũy lịch sử ngày.
- **Field bắt buộc:** package_cycle (Có sẵn với gói tự gia hạn — CDR_recurring_success; Suy luận với gói khác); depletion_days_count (Tự tính); observation_days (Cấu hình CVM); quota_type (Suy luận)
- **Suy luận như thế nào:** 1) Mỗi ngày tài khoản data ngày về 0 (như E_DATA_100) là một ngày hết quota. 2) depletion_days_count = số ngày trong kỳ quan sát có sự kiện. 3) observation_days là tham số CVM. 4) avg_depletion_hour lấy được từ giờ của bản tin CDR_Data.
- **Rủi ro:** Kế thừa giả định của E_DATA_100.
- **Cần xác nhận:** Như E_DATA_100.
- **Thay đổi so với bản 2:** Có giờ hết quota (avg_depletion_hour) và chu kỳ gói từ OCS.

### U06 — Chuyển đổi loại gói thành công

- **Kết luận:** Làm được gần đúng bằng hai cách: ghép hủy gói và đăng ký gói cùng ngày (BSS), hoặc so mã gói cước nền giữa hai ngày trong CDR_Daily_sub (OCS).
- **Field bắt buộc:** change_status (Suy luận);  old_package_code (Suy luận);  new_package_code (Suy luận)
- **Suy luận như thế nào:** Cách 1 (BSS): lấy dòng HUY_GOI (gói A) và DK_GOI (gói B) của cùng thuê bao trong cùng ngày; A khác B thì coi là chuyển gói. Cách 2 (OCS): PRICE_PLAN_ID trong CDR_Daily_sub của hôm nay khác hôm qua thì coi là đổi gói cước nền; old_package_code và new_package_code là hai giá trị đó.
- **Rủi ro:** File mô tả Kafka không có bản tin ChangeBrand như đánh giá OCS trước đây. Cách 2 chỉ bắt đổi gói cước nền và chậm 1 ngày. Cách 1 nhầm trường hợp hủy rồi đăng ký gói không liên quan; HUY_GOI mẫu rỗng.
- **Cần xác nhận:** OCS có đẩy CDR ChangeBrand lên Kafka không? Khi đổi gói, BSS có ghi HUY_GOI và DK_GOI cùng lúc không?
- **Thay đổi so với bản 2:** Thêm cách 2 từ CDR_Daily_sub; ghi nhận Kafka chưa có ChangeBrand.

### U07 — Chuyển đổi SIM nội mạng

- **Kết luận:** Phát hiện được việc đổi SIM, không phân loại được loại SIM.
- **Field bắt buộc:** sim_change_status (Suy luận);  old_sim_type (Không có);  new_sim_type (Không có)
- **Suy luận như thế nào:** 1) Lưu IMSI gần nhất của từng thuê bao từ CDR_Voice, CDR_Sms, CDR_Data (OCS, có giờ) và DATA của BSS. 2) Cùng số xuất hiện IMSI khác thì coi là đã đổi SIM, is_same_msisdn = đúng. 3) old_sim_type và new_sim_type không có nên không phân nhánh được theo loại SIM.
- **Rủi ro:** Chỉ phát hiện khi khách có phát sinh cước sau khi đổi SIM. Mẫu chưa có ca đổi SIM.
- **Cần xác nhận:** Có nguồn sim_swap từ BSS để biết loại SIM không?
- **Thay đổi so với bản 2:** Mở rộng nguồn IMSI sang thoại và SMS, phát hiện nhanh hơn.

### E_NO_PLAN_X_DAYS — ACTIVE nhưng không có gói x ngày

- **Kết luận:** Làm được cho mọi thuê bao, kể cả thuê bao cũ, nhờ ảnh chụp hằng ngày CDR_Daily_sub.
- **Field bắt buộc:** active_package_count (Suy luận — các tài khoản gói còn số dư hoặc còn hạn trong CDR_Daily_sub); days_without_plan (Tự tính); subscriber_status (Có sẵn — CDR_Daily_sub.STATE)
- **Suy luận như thế nào:** 1) Mỗi ngày CDR_Daily_sub cho số dư (M_BAL_xx) và hạn (M_EXPIRE_DATE_xx) của từng tài khoản. 2) Thuê bao không còn tài khoản gói nào có số dư hoặc còn hạn thì coi là không có gói. 3) days_without_plan = số ngày liên tiếp ở trạng thái đó. 4) subscriber_status lấy từ STATE.
- **Rủi ro:** Chưa biết mã tài khoản nào thuộc gói (phân biệt với tài khoản chính, khuyến mại). Chưa có bảng mã STATE.
- **Cần xác nhận:** Bảng tên mã tài khoản; bảng mã STATE.
- **Thay đổi so với bản 2:** Thuê bao cũ không còn bị thiếu dữ liệu gói; không cần cộng dồn sự kiện.

### U_PRE_EXPIRY — Trước khi gói hết hạn x ngày

- **Kết luận:** Làm được: hạn gói lấy từ CDR_recurring_success (gói tự gia hạn) hoặc từ hạn tài khoản trong CDR_Daily_sub.
- **Field bắt buộc:** days_to_expiry (Suy luận); package_code (Có sẵn)
- **Suy luận như thế nào:** 1) Gói tự gia hạn: hạn = CYCLE_END_DATE của lần gia hạn gần nhất. 2) Gói khác: hạn = M_EXPIRE_DATE_xx của tài khoản gói trong CDR_Daily_sub. 3) days_to_expiry = hạn trừ hôm nay.
- **Rủi ro:** Gói đăng ký lần đầu chưa có bản tin gia hạn, phải dựa vào CDR_Daily_sub và cần biết tài khoản nào ứng với gói nào.
- **Cần xác nhận:** Bảng ánh xạ mã tài khoản với gói.
- **Thay đổi so với bản 2:** Hết rủi ro nhắc nhầm gói tự gia hạn; có nguồn hạn gói thật thay cho cộng chu kỳ.

### U_POST_EXPIRY — Sau khi gói hết hạn x ngày chưa gia hạn

- **Kết luận:** Như U_PRE_EXPIRY.
- **Field bắt buộc:** days_since_expiry (Suy luận); renewed_after_expiry (Tự tính — có CDR_recurring_success hoặc DK_GOI sau hạn); expired_package_code (Có sẵn)
- **Suy luận như thế nào:** 1) Hạn gói xác định như U_PRE_EXPIRY. 2) days_since_expiry = hôm nay trừ hạn. 3) renewed_after_expiry = có bản tin gia hạn hoặc dòng DK_GOI cùng gói sau ngày hạn.
- **Rủi ro:** Như U_PRE_EXPIRY.
- **Cần xác nhận:** Như U_PRE_EXPIRY.
- **Thay đổi so với bản 2:** Như U_PRE_EXPIRY.

### E_VOICE_100_ONNET — Hết phút thoại nội mạng

- **Kết luận:** Làm được từ số dư tài khoản nội mạng trong CDR_Voice.
- **Field bắt buộc:** quota_type (Suy luận — tài khoản mã 10); remaining_minutes (Suy luận — số dư sau 9210)
- **Suy luận như thế nào:** 1) Mỗi bản tin CDR_Voice ghi lượng trừ (9010), số dư trước (9110) và số dư sau (9210) của tài khoản nội mạng ("onnet"). 2) 9210 về 0 sau cuộc gọi thì coi là hết phút. 3) quota_type gán theo mã tài khoản.
- **Rủi ro:** Đơn vị của tài khoản (phút hay giây) chưa rõ. Có thể có nhiều tài khoản phút cùng loại thuộc các gói khác nhau.
- **Cần xác nhận:** Tài khoản mã 10 có đơn vị gì; còn mã tài khoản phút nào khác không.
- **Thay đổi so với bản 2:** C lên B: OCS có CDR thoại kèm số dư tài khoản.

### E_VOICE_100_OFFNET — Hết phút thoại ngoại mạng

- **Kết luận:** Làm được từ số dư tài khoản ngoại mạng trong CDR_Voice.
- **Field bắt buộc:** quota_type (Suy luận — tài khoản mã 11); remaining_minutes (Suy luận — số dư sau 9211)
- **Suy luận như thế nào:** 1) Mỗi bản tin CDR_Voice ghi lượng trừ (9011), số dư trước (9111) và số dư sau (9211) của tài khoản ngoại mạng ("Off-net Minute"). 2) 9211 về 0 sau cuộc gọi thì coi là hết phút. 3) quota_type gán theo mã tài khoản.
- **Rủi ro:** Đơn vị của tài khoản (phút hay giây) chưa rõ. Có thể có nhiều tài khoản phút cùng loại thuộc các gói khác nhau.
- **Cần xác nhận:** Tài khoản mã 11 có đơn vị gì; còn mã tài khoản phút nào khác không.
- **Thay đổi so với bản 2:** C lên B: OCS có CDR thoại kèm số dư tài khoản.

### E_ZERO_BALANCE — Số dư TKC về 0

- **Kết luận:** Làm được: số dư tài khoản chính có trong mọi bản tin có trừ tiền (thoại, SMS, data, gia hạn) và bản tin nạp tiền.
- **Field bắt buộc:** account_type (Có sẵn — tài khoản chính "TK Basic", mã 01); balance_after (Suy luận — 9201 trong CDR_Voice/Sms/Data/recurring, BAL trong CDR_Recharge)
- **Suy luận như thế nào:** 1) Theo dõi 9201 (tài khoản chính sau khi trừ) ở mọi bản tin có trừ tiền. 2) Quy đổi theo hệ số và dấu (mẫu nạp tiền cho thấy chia 10.000; cột FORMAT ghi -1 là đổi dấu). 3) Về 0 thì fire.
- **Rủi ro:** Hệ số và dấu là suy luận từ một bản tin mẫu. Phải nghe 4 loại bản tin.
- **Cần xác nhận:** Hệ số quy đổi tiền và ý nghĩa cột FORMAT (1 / -1).
- **Thay đổi so với bản 2:** C lên B: có số dư tài khoản chính trong CDR OCS.

### U09 — Sinh nhật / kỷ niệm KH hoặc SIM

- **Kết luận:** Nhánh kỷ niệm ngày kích hoạt SIM làm được ngay từ ACTIVE_DATE trong CDR_Daily_sub; nhánh sinh nhật khách hàng vẫn thiếu ngày sinh.
- **Field bắt buộc:** anniversary_type (Cấu hình CVM); days_to_anniversary (Tự tính với kỷ niệm SIM — từ CDR_Daily_sub.ACTIVE_DATE; Không có với sinh nhật)
- **Suy luận như thế nào:** 1) days_to_anniversary = ngày kỷ niệm tiếp theo của ACTIVE_DATE trừ hôm nay. 2) Nhánh sinh nhật bỏ qua vì không có ngày sinh.
- **Rủi ro:** ACTIVE_DATE trong CDR_Daily_sub có thể là ngày nhập hệ thống chứ không phải ngày khách bắt đầu dùng; nên đối chiếu với CDR_ACTIVE.
- **Cần xác nhận:** ACTIVE_DATE là ngày gì; có ngày sinh từ CRM không.
- **Thay đổi so với bản 2:** C lên B: không phải chờ 1 năm thu thập, có ngày kích hoạt của mọi thuê bao.

### E_LOCK_2C — Khóa 2 chiều

- **Kết luận:** Làm được nếu có bảng mã trạng thái: CDR_Change_State cho trạng thái trước, sau và thời điểm đổi.
- **Field bắt buộc:** old_status (Có sẵn — CDR_Change_State.BEFORE_STATE); lock_direction (Suy luận — từ mã STATE); new_status (Có sẵn — CDR_Change_State.STATE); lock_time (Có sẵn — CHANGE_STATE_DATE)
- **Suy luận như thế nào:** 1) Mỗi bản tin CDR_Change_State là một lần đổi trạng thái. 2) STATE mang mã khóa 2 chiều thì fire (cần bảng mã). 3) lock_time = CHANGE_STATE_DATE (có giờ).
- **Rủi ro:** Chưa có bảng mã trạng thái (mẫu chỉ có G và A). CNTT từng nói Change_State chỉ ghi khóa do hết hạn.
- **Cần xác nhận:** Bảng mã trạng thái; Change_State có ghi mọi loại khóa không.
- **Thay đổi so với bản 2:** C lên B: OCS có bản tin đổi trạng thái qua Kafka.

### E_LOCK_1C — Khóa 1 chiều

- **Kết luận:** Như E_LOCK_2C, áp dụng cho mã khóa 1 chiều.
- **Field bắt buộc:** lock_direction (Suy luận — từ mã STATE của CDR_Change_State); lock_reason (Suy luận — mặc định "hết hạn" theo CNTT, có thể nằm trong NOW_STATE_SET)
- **Suy luận như thế nào:** 1) STATE mang mã khóa 1 chiều thì fire. 2) lock_reason gán "hết hạn" vì Change_State hiện chỉ ghi khóa do hết hạn; nếu NOW_STATE_SET mã hóa lý do thì đọc từ đó.
- **Rủi ro:** Như E_LOCK_2C. Lý do khóa khác "hết hạn" chưa có nguồn.
- **Cần xác nhận:** Như E_LOCK_2C; ý nghĩa BEFORE_STATE_SET / NOW_STATE_SET.
- **Thay đổi so với bản 2:** C lên B.

### E_PRE_LOCK_2C — Trước khi khóa 2 chiều

- **Kết luận:** Làm được khi chốt quy định số ngày từ khóa 1 chiều sang 2 chiều.
- **Field bắt buộc:** current_status (Có sẵn — STATE mới nhất từ CDR_Change_State hoặc CDR_Daily_sub); days_to_lock_2c (Suy luận); scheduled_lock_2c_date (Suy luận)
- **Suy luận như thế nào:** 1) Ngày khóa 1 chiều = CHANGE_STATE_DATE của bản tin sang khóa 1 chiều. 2) scheduled_lock_2c_date = ngày đó cộng số ngày quy định, hoặc suy từ hạn thuê bao EXP_DATE trong CDR_Daily_sub. 3) days_to_lock_2c = ngày dự kiến trừ hôm nay.
- **Rủi ro:** Quy định số ngày chưa chốt. Kế thừa rủi ro bảng mã trạng thái của E_LOCK_1C.
- **Cần xác nhận:** Chốt số ngày quy định với BCCS; EXP_DATE trong Daily_sub có phải mốc khóa không.
- **Thay đổi so với bản 2:** C lên B.

## C. Chưa làm được

| Mã | Tên | Lý do | Ghi chú |
|---|---|---|---|
| E06 | Cuộc gọi thất bại | Có CDR thoại (OCS CDR_Voice) nhưng chỉ ghi cuộc gọi đã tính cước, không có cuộc gọi lỗi. | OCS cũng báo chưa có loại CDR cuộc gọi lỗi. |
| U03 | Tra cứu số dư / gắn gợi ý inline | Không có tín hiệu tra cứu *101#. | OCS không có CDR loại này. |
| E_SEGMENT_UPDATE | Cập nhật phân khúc KH | Không có dữ liệu phân khúc. | Cần dữ liệu CRM hoặc quy tắc phân khúc. |

## D. Ngoài phạm vi CDR

| Mã | Tên | Ghi chú |
|---|---|---|
| E02 | Chưa cài app sau 24h kích hoạt SIM | Cần log cài app của SuperApp (app_installed bắt buộc). CDR chỉ cho mốc kích hoạt. Phụ thuộc SuperApp. |
| U04 | Nhận OTP từ app bên thứ 3 | Cần log tin nhắn đến (OTP) từ HLR hoặc SMS log. File SMS mẫu chỉ có tin gửi đi tới 900. Nguồn là HLR export. |
| E03 | Đăng nhập app lần đầu | Thuộc SuperApp.  |
| E_CONTENT_FAIL | Mua dịch vụ nội dung thất bại | Thuộc SuperApp.  |
| E_APP_RATING | KH đánh giá app | Thuộc SuperApp.  |
| E04 | Cài app nhưng chưa mở sau 24h | Thuộc SuperApp.  |
| E09 | Xem màn hình đổi gói nhưng chưa đăng ký | Thuộc SuperApp.  |
| E_APP_INACTIVE_X_DAYS | X ngày KH không truy cập app | Thuộc SuperApp.  |

## Câu hỏi cần CNTT xác nhận

| STT | Câu hỏi | Trigger bị ảnh hưởng | Trạng thái |
|---|---|---|---|
| 1 | GOI_MOI có phát các mức giữa (80%, 90%) hay chỉ phát khi hết 100%? ACCUMULATED_USAGE=1024 có đơn vị gì? | E_DATA_100, E08, U05-A, U05-B | Còn mở — đã có nguồn thay thế từ số dư tài khoản OCS |
| 2 | HUY_GOI có dữ liệu thật không? BSS có đẩy HUY_GOI lên Kafka không, tên topic là gì? | E_CANCEL_PLAN, U06 | Còn mở |
| 3 | Giá trị TYPE trong DK_GOI và HUY_GOI nghĩa là gì (đăng ký, gia hạn, tự gia hạn, hủy)? | U02, U06 | Còn mở |
| 4 | DISCONNECTIONCODE=3 trong Thuebao_HUY nghĩa là gì? | Danh sách loại trừ, rời mạng | Còn mở |
| 5 | Đơn vị DATA_VOLUME_UPLINK và DATA_VOLUME_DOWNLINK (CDR BSS) là byte hay KB? | Chỉ ảnh hưởng khi dùng CDR BSS | Đã có hướng — CDR_Data OCS ghi rõ BYTES là byte |
| 6 | Message Kafka có giờ-phút-giây không? | E01, E13 và mọi trigger Near Realtime | Đã trả lời — bản tin OCS đều có giờ đến giây |
| 7 | File SMS có chứa SMS thường (không chỉ tin tới 900) không? 900 là đầu số gì? | E05, E01 | Đã có hướng — CDR_Sms OCS ghi mọi tin tính cước; còn hỏi tin đến |
| 8 | Sẽ có thêm CDR thoại, nạp tiền, đổi gói, đổi trạng thái, Lowbalance từ OCS qua Kafka không? | U01, U06, E_ZERO_BALANCE, E_VOICE_100, E_LOCK_1C/2C | Đã trả lời một phần — có thoại, nạp tiền, đổi trạng thái; chưa thấy đổi gói (ChangeBrand) và Lowbalance |
| 9 | Danh mục gói (mã gói, tên, chu kỳ, quota, giá) lấy từ đâu cho CVM? | E_USAGE_NEED_ANALYSIS, U_PRE/POST_EXPIRY, E08 | Còn mở |
| 10 | Khóa chống trùng của từng loại bản tin là gì (CDR_Data, CDR_Voice, CDR_Sms)? | E13, E05, E11, E_CHURN_RISK | Còn mở |
| 11 | Bảng tên và đơn vị của các mã tài khoản 90xx / 91xx / 92xx (và M_BAL_xx trong Daily_sub)? | E08, E_DATA_100, E_VOICE_100, E_ZERO_BALANCE, E_NO_PLAN_X_DAYS, U_PRE/POST_EXPIRY | Mới |
| 12 | Tiền trong bản tin có nhân 10.000 không? Cột FORMAT 1 / -1 nghĩa là gì? | E_ZERO_BALANCE, U01, E11, E_CHURN_RISK | Mới |
| 13 | Bảng mã trạng thái thuê bao (STATE, BEFORE_STATE: G, A...) và ý nghĩa BEFORE_STATE_SET / NOW_STATE_SET? | E_LOCK_1C, E_LOCK_2C, E_PRE_LOCK_2C, E01, E_NO_PLAN_X_DAYS | Mới |
| 14 | CDR_recurring_fail, CDR_Pool, CDR_POOL_WS có được đẩy lên Kafka không, topic nào? | U08 | Mới |
| 15 | OCS có đẩy CDR ChangeBrand (đổi gói) lên Kafka không? | U06 | Mới |
| 16 | SUB_ID có đổi khi số bị thu hồi rồi cấp cho chủ mới không? Có xuất được danh sách thuê bao nền không? | E01 | Mới |
| 17 | Đơn vị DURATION trong CDR_Voice là giây? CDR_Sms có gồm tin nhắn đến không? | E05, E06 | Mới |
| 18 | PAYMENT_COUNT trong CDR_Recharge là gì? Bảng mã TRADE_METHOD, TRADE_TYPE? | U01 | Mới |

## Đối chiếu với đánh giá OCS trước đây của CNTT

- Sheet "Assessment OCS" và "Đánh giá trigger" từng nêu OCS có CDR_Recharge, ChangeBrand, Change_State, Lowbalance, vasoffer, PCRF, Voice. File mô tả Kafka 16/12 xác nhận Recharge, Change_State, PCRF, Voice và bổ sung Data, SMS, ACTIVE, Daily_sub, HIS_BAL, recurring; **chưa có ChangeBrand, Lowbalance, vasoffer**.
- Các trigger trước đây dựa vào Lowbalance (E_ZERO_BALANCE, E_VOICE_100) nay tính được từ số dư sau mỗi lần trừ trong CDR, không cần Lowbalance.
- CDR BSS (Thuebao_*) vẫn cần cho đăng ký / hủy gói (DK_GOI, HUY_GOI) vì OCS không có bản tin này.
