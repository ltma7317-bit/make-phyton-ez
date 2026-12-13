# PyLab – Học Python (Tin học 10)

Website tĩnh một file (`index.html`), không cần build.
Python chạy bằng Skulpt 1.2.0 (MIT) được nhúng sẵn trong trang, không cần CDN.
Điều hướng dùng `#hash` (vd. `/#ide`) nên tải lại trang luôn hoạt động.

## Triển khai lên Vercel
1. Đưa thư mục này lên một repo GitHub.
2. Vercel → Add New → Project → chọn repo.
3. Framework Preset: **Other**. Build Command: để trống. Output Directory: để trống (thư mục gốc).
4. Deploy.

## Chạy thử trên máy
`python3 -m http.server 8000` rồi mở http://localhost:8000

## Giới hạn
- Skulpt không phải CPython: thiếu một số thư viện.
- Chấm bài chạy trên trình duyệt nên test ẩn không được bảo mật tuyệt đối.
- Dữ liệu học tập lưu trong localStorage của từng trình duyệt.
