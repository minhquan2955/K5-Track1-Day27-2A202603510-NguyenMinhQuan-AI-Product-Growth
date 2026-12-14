# Keeply · Họp tuần

- Sản phẩm: Keeply
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: R1 · Giữ chân sau D30 · hiện −3 điểm % (đợt 3 từ 16% xuống 13%) · ĐỎ.

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | R1 | Giữ chân sau D30 | 13 − 16 = −3 đpt | ≥0 đpt / <0 đpt một đợt / <0 đpt ≥2 đợt liên tiếp | TỰ ĐO | M1 | ĐỎ |
| BÁO SỚM | D1 | Kích hoạt ngày đầu | 4.080/12.000 = 34% | >30% / =30% / <30% | TỰ ĐO | T1 | XANH |
| BÁO SỚM | H1 | AI nhóm nặng / giá gói | Thiếu hóa đơn nhóm | <30% / 30–60% / >60% | TỰ TÍNH | G2 | XÁM |
| VẬN HÀNH | T1 | Thử sang trả phí | 5,1% theo đề | >8,5% / 5–8,5% / <5% | NGÀNH | G2 | VÀNG |
| VẬN HÀNH | M1 | Giữ gói tháng 12 | Chưa đủ 12 tháng | >30% / 21–30% / <21% | NGÀNH | V1 | XÁM |
| VẬN HÀNH | O2 | AI mỗi khách trả phí | Thiếu phí thực | ≤28.000đ / >28.000đ đến ≤29.000đ / >29.000đ | TỰ TÍNH | G2 | XÁM |
| KẾT QUẢ | V1 | LTV/CAC | Thiếu tỷ lệ rời và CAC | ≥3 lần / ≥1 đến <3 lần / <1 lần | TỰ TÍNH | — | XÁM |
| KẾT QUẢ | G2 | Hoàn vốn đơn giản | Thiếu O2 và CAC | ≤5,92 tháng / >5,92 đến ≤6 tháng / >6 tháng | TỰ TÍNH | — | XÁM |

[Khối 2](../docs/08-khoi-2-so-thang-dau.md) · Đợt 2 đã đi ngang ở W7, đợt 3 chưa có W7. R1 chỉ cảnh báo ở W6. Chưa thể kết luận về D60 hay nguyên nhân do quảng cáo.

**Rủi ro chi phí** · Theo định mức, H1 = 85.000/99.000 ≈ 85,86%, vượt 60%. Nếu 9.000 người miễn phí dùng đủ tháng, hoàn vốn sau phân bổ = 420.000 ÷ (71.000 − 9.000 × 2.500/610) ≈ 12,31 tháng. Hai ước tính này cần hóa đơn xác nhận.

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU R1 < 0 đpt TRONG 2 đợt liên tiếp VÀ cả hai có W5 và W6 cùng mẫu gốc W0 THÌ Dừng quảng cáo 3 tuần KHÔNG THÌ Không mua thêm lượt cài để bù người rời đi.
2. NẾU D1 < 30% TRONG 2 tuần liên tiếp VÀ ≥100 đăng ký mỗi tuần THÌ Rút gọn bước cấp quyền micro cho nửa số người mới và so D1 KHÔNG THÌ Không tính biên bản mẫu để nâng D1.
3. ⏹ NẾU H1 > 60% TRONG 1 tháng VÀ đủ hóa đơn của nhóm 10% nặng nhất THÌ Dừng tạo lại tự động và thử gói tính theo phút vượt hạn mức KHÔNG THÌ Không tăng giá đồng loạt.
4. NẾU T1 < 5% TRONG 1 tháng VÀ ≥100 lượt hết thử lần đầu THÌ Thử màn hình nâng cấp sau biên bản thứ ba trên 50% mẫu KHÔNG THÌ Không giảm giá đại trà.
5. NẾU O2 > 29.000đ TRONG 2 tuần dự phóng liên tiếp VÀ ≥100 khách trả phí mỗi tuần THÌ Thử mô hình rẻ hơn trên 10% cuộc họp dưới 15 phút và so lỗi thiếu đầu việc KHÔNG THÌ Không hạ chất lượng mọi cuộc họp.

- GUARDRAIL: Khi tăng D1, giữ O2 ≤ 29.000đ/tháng. Vượt thì hoàn tác, thiếu số thì chưa mở rộng.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1 ⏹ · Đợt 2 giảm 33% → 32%, đợt 3 giảm 16% → 13% ở cùng W5–W6. Dừng quảng cáo 3 tuần.

## Cổng 90 ngày

Tính từ 14/12/2026 theo trang 51. Mỗi cổng lưu báo cáo đợt mới nhất đủ tuổi.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | D1 | >30% | Log đăng ký ghép biên bản đầu theo ID | FIX rút gọn cấp quyền |
| Ngày 60 | Giữ chân D60 trừ D30 | ≥0 đpt | Bảng tỷ lệ ghi thật ngày 24–30 và 54–60 trên cùng đợt W0 | PIVOT sang nhóm họp định kỳ |
| Ngày 90 | T1 | >5% | Đối soát ID hết thử và giao dịch đầu | KILL gói thử hiện tại |

- KILL CRITERIA: Ngày 14/03/2027, dừng gói thử hiện tại nếu T1 tháng gần nhất đã chốt ≤5%.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| H1 | Xếp hạng hóa đơn AI theo ID trả phí | 01/01/2027 |
| M1 | Đối chiếu đợt mua 14/12/2026 sau 12 tháng | 14/12/2027 |
| O2 | Tổng phí AI trả tiền và ID gói | 01/01/2027 |
| V1 | Tỷ lệ rời, CAC và O2 tháng 1 | 01/02/2027 |
| G2 | CAC và O2 tháng 12 | 01/01/2027 |
