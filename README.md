# FitLife Hub – CSC12002 (2627.ADB.01) – Giai đoạn 2

Thiết kế vật lý và ứng dụng cho hệ thống quản lý chuỗi phòng tập FitLife Hub (SQL Server + Flask).

## Yêu cầu
- SQL Server 2016 SP1+ (mọi edition, kể cả Express, đều hỗ trợ partition; bản Standard/Express cũ hơn xem ghi chú trong `01_create_schema.sql`)
- ODBC Driver for SQL Server, Python 3.10+

```bash
pip install -r requirements.txt
```

## Thứ tự chạy
1. `01_create_schema.sql` – tạo database `FitLifeHub` (xóa database cũ nếu có), 22 bảng lõi + 6 bảng dẫn xuất, phân vùng CHECK_IN theo tháng.
2. `python 02_generate_data.py` – sinh dữ liệu mô phỏng (mặc định scale 1.0; `--scale 0.1` để thu nhỏ, `--dry-run` để thử không ghi DB).
3. `03_procedures_triggers.sql` – hàm, thủ tục, trigger.
4. `04_scenarios.sql` – 9 kịch bản S1–S9, đo trước/sau (bật Include Actual Execution Plan và `SET STATISTICS IO, TIME ON`).
5. `python 05_test_concurrency.py overbook --mode naive|safe` và `python 05_test_concurrency.py checkin --threads 50 --requests 10000` – kiểm chứng đồng thời (S1, S2).
6. `python app.py` – ứng dụng web tại http://127.0.0.1:5000 (`--server`, `--user`, `--password` nếu không dùng Windows Authentication). Biểu đồ dùng Chart.js qua CDN nên máy cần có mạng khi mở trang thống kê/chụp ảnh.

Các script Python nhận `--server`, `--database`, `--user`, `--password` (hoặc biến môi trường `FITLIFE_SERVER`, `FITLIFE_PWD`).

## Nội dung
| File | Mô tả |
|---|---|
| `01_create_schema.sql` | Lược đồ, ràng buộc, phân vùng, dữ liệu danh mục |
| `02_generate_data.py` | Sinh dữ liệu mô phỏng |
| `03_procedures_triggers.sql` | Hàm, thủ tục, trigger |
| `04_scenarios.sql` | 9 kịch bản tối ưu S1–S9 |
| `05_test_concurrency.py` | Kiểm chứng đồng thời |
| `app.py` | Ứng dụng web Flask |
| `Bao_cao_GD2_mau.md` | Khung báo cáo Giai đoạn 2 |
