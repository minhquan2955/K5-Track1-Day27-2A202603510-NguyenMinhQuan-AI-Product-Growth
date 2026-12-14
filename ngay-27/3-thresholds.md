# Keeply · Ngưỡng trước tháng đầu

Nguồn chung [Khối 1 bài A](../docs/02-bon-de.md). Vàng bắt đầu ngay trên trần xanh. Mốc chi phí tính theo tháng. Mỗi phép thử thay một biến, giữ các biến khác ở mức gốc. L1 và L2 dùng hai cohort đăng ký tuần liên tiếp, chờ đủ tuổi rồi lấy tỷ lệ gộp làm mốc ban đầu.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Quay lại tuần 2 | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 11/01/2027 | Đo xem người dùng có lặp lại việc chính trước khi mua. |
| L2 | Kích hoạt 7 ngày | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 04/01/2027 | Cần biết tỷ lệ trải nghiệm giá trị lần đầu của chính Keeply. |
| O1 | AI nhóm nặng | ≤85.000đ | >85.000đ đến ≤95.000đ | >95.000đ | TỰ TÍNH: xem phép tính O1 | Giữ phần còn lại cố định thì nhóm này dùng hết dư địa hoàn vốn ở 95.000đ. |
| O2 | AI mỗi khách trả phí | ≤28.000đ | >28.000đ đến ≤29.000đ | >29.000đ | TỰ TÍNH: xem phép tính O2 | Vượt trần sẽ kéo hoàn vốn quá sáu tháng ở CAC gốc. |
| O3 | CAC quảng cáo | ≤420.000đ | >420.000đ đến ≤426.000đ | >426.000đ | TỰ TÍNH: xem phép tính O3 | Sáu tháng đóng góp chỉ tài trợ tối đa 426.000đ. |
| G1 | Rời gói tháng | ≤5,63% | >5,63% đến ≤16,90% | >16,90% | TỰ TÍNH: xem phép tính G1 | Hai mốc phân biệt đạt mục tiêu và chỉ đủ bù CAC. |
| G2 | Hoàn vốn đơn giản | ≤5,92 tháng | >5,92 tháng đến ≤6 tháng | >6 tháng | TỰ TÍNH: xem phép tính G2 | Mức cơ sở gần sát giới hạn công ty nên phần dư là vùng cảnh báo. |

## Phép tính TỰ TÍNH

### O2

Giá 99.000đ, AI gốc 28.000đ. Đóng góp tối thiểu = 420.000 ÷ 6 = 70.000đ. Trần AI = 99.000 − 70.000 = 29.000đ. Chưa phân bổ chi phí miễn phí 2.500đ/người vì thiếu tỷ lệ miễn phí trên trả phí ổn định.

### O1

Nhóm nặng đang tốn 85.000đ/người. Phần tăng cho phép = (29.000 − 28.000) ÷ 10% = 10.000đ. Trần = 85.000 + 10.000 = 95.000đ.

### O3

Đóng góp = 99.000 − 28.000 = 71.000đ. CAC gốc 420.000đ, tối đa = 6 × 71.000 = 426.000đ.

### G1

Giả sử xác suất rời gói mỗi tháng không đổi, LTV đóng góp = 71.000 ÷ tỷ lệ rời. Để LTV/CAC ≥ 3, tỷ lệ rời ≤ 71.000 ÷ (3 × 420.000) ≈ 5,63%. Để bù CAC, trần = 71.000 ÷ 420.000 ≈ 16,90%. Làm tròn xuống hai chữ số để thận trọng.

### G2

Hoàn vốn cơ sở = 420.000 ÷ 71.000 ≈ 5,92 tháng. Công ty cho phép 6 tháng. Khi cả O2 và O3 đổi, dùng giá trị thực cùng kỳ để kiểm tra lại.
