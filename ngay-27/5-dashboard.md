# Keeply · Họp tuần

- Sản phẩm: Keeply
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Quay lại tuần 2 · XÁM. W1 đợt 3 đạt 49% trên cohort W0, chưa có mẫu số toàn bộ đăng ký.

[Khối 2](../docs/08-khoi-2-so-thang-dau.md) · Đợt 3 giảm từ 49% ở W1 xuống 13% ở W6 (−36 điểm %). Đợt 2 giảm từ 55% xuống 32% (−23 điểm %). Chênh lệch giữa hai đợt tăng từ 6 lên 19 điểm %. Ưu tiên tìm lý do người dùng ngừng ghi sau tuần đầu.

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Quay lại tuần 2 | W1 tham khảo 49% | chưa có mốc | TỰ ĐO | O3 | XÁM |
| BÁO SỚM | L2 | Kích hoạt 7 ngày | Ngày 1 = 4.080/12.000 = 34% | chưa có mốc | TỰ ĐO | O3 | XÁM |
| VẬN HÀNH | O1 | AI nhóm nặng | 610 × 10% = 61 người cuối kỳ, thiếu phí | ≤85.000đ / ≤95.000đ / >95.000đ | TỰ TÍNH | G2 | XÁM |
| VẬN HÀNH | O2 | AI mỗi khách trả phí | Thiếu phí thực | ≤28.000đ / ≤29.000đ / >29.000đ | TỰ TÍNH | G2 | XÁM |
| VẬN HÀNH | O3 | CAC quảng cáo | Thiếu chi theo kênh | ≤420.000đ / ≤426.000đ / >426.000đ | TỰ TÍNH | G2 | XÁM |
| KẾT QUẢ | G1 | Rời gói tháng | Thiếu đầu kỳ | ≤5,63% / ≤16,90% / >16,90% | TỰ TÍNH | — | XÁM |
| KẾT QUẢ | G2 | Hoàn vốn đơn giản | Thiếu O2, O3 | ≤5,92 tháng / ≤6 tháng / >6 tháng | TỰ TÍNH | — | XÁM |

Mức vàng nằm trên trần xanh đến hết trần vàng. [Kịch bản Khối 1](3-thresholds.md) cho hoàn vốn 5,92 tháng trước phí miễn phí. Riêng 9.000 người miễn phí có thể tốn 9.000 × 2.500 = 22,5 triệu đồng/tháng nếu dùng đủ tháng. Phân bổ khoản này cho 610 khách, đóng góp còn 71.000 − 22.500.000/610 ≈ 34.115đ/khách. Khi đó hoàn vốn khoảng 12,31 tháng, gấp đôi mục tiêu. Đây là ước tính theo số cuối kỳ.

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU G2 > 6 tháng TRONG 1 tháng VÀ đủ hóa đơn AI, ≥30 khách mới từ quảng cáo THÌ dừng tăng chi 7 ngày, tách W1 theo kênh KHÔNG THÌ cấm mua thêm lượt cài.
2. ⏹ NẾU O1 > 95.000đ TRONG 2 tuần liền VÀ ≥10 khách nặng/tuần THÌ dừng tạo lại KHÔNG THÌ cấm cắt phút toàn bộ.
3. NẾU O2 > 29.000đ TRONG 2 tuần liền VÀ ≥100 khách trả phí/tuần THÌ thử mô hình rẻ trên 10% cuộc ngắn KHÔNG THÌ cấm hạ chất lượng đại trà.
4. ⏹ NẾU O3 > 426.000đ TRONG tháng VÀ ≥30 khách quảng cáo mới trả phí THÌ dừng nhóm đắt nhất KHÔNG THÌ cấm giảm giá.
5. NẾU L1 dưới mốc gộp TRONG 2 đợt sau khi khóa mốc VÀ ≥100 đăng ký đủ 14 ngày/đợt THÌ thử nhắc lịch lần hai trên 50% người đồng ý KHÔNG THÌ cấm nhắc hằng ngày.

- GUARDRAIL: Khi tăng L1, giữ O2 ≤ 29.000đ/người/tháng. Vượt trần thì hoàn tác thử nghiệm, thiếu số thì chưa mở rộng.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1 được kiểm trước nhưng chưa kích hoạt vì thiếu G2 thực tế và số khách mới từ quảng cáo. Giữ nguyên ngân sách theo guardrail khi W1 giảm 58% → 55% → 49% và O2 chưa rõ.

## Cổng 90 ngày

Ngày 0 là 14/12/2026. Dùng đợt 3 làm sàn học và đợt 2 làm mốc phục hồi. Lưu báo cáo cùng cấu trúc [bảng giữ chân](../docs/08-khoi-2-so-thang-dau.md) cho đợt mới nhất đủ tuổi tại mỗi cổng.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | W1 | ≥49% | Bảng W1 theo nguồn kèm ID ẩn danh | FIX thử nhắc lịch họp thứ hai |
| Ngày 60 | W4 | ≥34% | Báo cáo W4 từ log tạo biên bản | PIVOT sang người có lịch họp định kỳ |
| Ngày 90 | W6 | ≥32% | Báo cáo W6 đối soát với cohort W0 | KILL chiến dịch thu hút đại trà |

- KILL CRITERIA: Ngày 14/03/2027, nếu W6 của đợt mới nhất đủ tuổi dưới 32% thì dừng chiến dịch thu hút đại trà.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L1 | Ghép ID đăng ký với hai tuần ghi thật | 11/01/2027 |
| L2 | Log đủ 168 giờ từ đăng ký | 04/01/2027 |
| O1 | Xếp hạng phí AI theo ID trả phí | 01/01/2027 |
| O2 | Hóa đơn AI và danh sách gói trong tháng | 01/01/2027 |
| O3 | Chi quảng cáo và lượt mua đầu theo kênh | 01/01/2027 |
| G1 | So ID trả phí đầu và cuối tháng | 01/02/2027 |
| G2 | Đóng góp và CAC tháng 12 | 01/01/2027 |
