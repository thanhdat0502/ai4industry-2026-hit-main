# AI4Industry 2026 · HIT

Mã nguồn trợ lý tra cứu trắc nghiệm Mạng truyền thông công nghiệp của đội HIT. Xem [thông tin mô hình và giấy phép](ai4industry-2026-hit-main/LICENSES.md).

## Xem thử trên máy local

Từ thư mục gốc của repo, chạy các lệnh sau rồi mở `http://127.0.0.1:8767`.

```powershell
cd ai4industry-2026-hit-main
python thi/app/server.py --preview --port 8767
```

Preview kiểm tra giao diện và nhận dạng cấu trúc đề.

## Chạy suy luận

Dữ liệu OCR và dữ liệu đánh giá được lưu riêng. Để chạy bản suy luận từ mã nguồn, cần đặt kho OCR tại `ocr/book_ghep.jsonl` và thẻ cấu trúc tại `ocr/structured_cards.jsonl`, chuẩn bị trọng số bằng `python thi/scripts/prepare_assets.py`, rồi dùng `llama-server` hỗ trợ CUDA. Cấu hình build nằm trong [`thi/Dockerfile`](ai4industry-2026-hit-main/thi/Dockerfile).

Trên Kaggle, đặt tài nguyên trong Notebook dùng GPU rồi chạy `python thi/app/server.py --kaggle-worker --llama <đường-dẫn-llama-server>`. Trên máy local, cài `websockets` bằng `python -m pip install websockets`, rồi chạy `python thi/app/server.py --kaggle --port 8768` và nhập URL proxy của phiên Notebook.
