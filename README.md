# AI4Industry 2026 · HIT

Trợ lý tra cứu trắc nghiệm Mạng truyền thông công nghiệp của đội HIT. Xem [tổng quan dự án](ai4industry-2026-hit-main/README.md) và [giấy phép](ai4industry-2026-hit-main/LICENSES.md).

## Xem thử trên máy local

Từ thư mục gốc của repo, chạy các lệnh sau rồi mở `http://127.0.0.1:8767`.

```powershell
cd ai4industry-2026-hit-main
python thi/app/server.py --preview --port 8767
```

Preview kiểm tra giao diện và nhận dạng cấu trúc đề.

## Chạy suy luận

Kho OCR và thẻ cấu trúc nằm trong `ocr/`. Trên máy có GPU NVIDIA, chạy `docker compose up -d` từ thư mục chứa `thi/` rồi mở `http://127.0.0.1:9002`. Nếu tự dựng image, tải trọng số bằng `python thi/scripts/prepare_assets.py` và dùng cấu hình build trong [`thi/Dockerfile`](ai4industry-2026-hit-main/thi/Dockerfile).

Trên Kaggle, đặt tài nguyên trong Notebook dùng GPU rồi chạy `python thi/app/server.py --kaggle-worker --llama <đường-dẫn-llama-server>`. Trên máy local, cài `websockets` bằng `python -m pip install websockets`, rồi chạy `python thi/app/server.py --kaggle --port 8768` và nhập URL proxy của phiên Notebook.
