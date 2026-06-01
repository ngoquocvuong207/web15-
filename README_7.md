# Editor 1: Sơ đồ Request-Response bằng HTML

Bài tập tạo trang HTML minh họa 4 bước hoạt động của web: **Client Request → Server xử lý → Server Response → Browser hiển thị**.

---

## Yêu cầu bài tập

- Tạo file `index.html` mô tả luồng request-response gồm đúng 4 bước
- Dùng `ol/li` hoặc card/flex để trình bày luồng theo chiều ngang
- Không dán code vào editor chính — tự gõ, sau đó test trên editor online
- Đẩy lên GitHub, bật GitHub Pages, nộp 2 link (repo + Pages)

---

## Cấu trúc file

```
project/
├── index.html      # File chính (bắt buộc)
└── style.css       # CSS tách riêng (tuỳ chọn)
```

---

## Mã HTML mẫu

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Sơ đồ Request-Response</title>
  <style>
    body {
      font-family: sans-serif;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 2rem;
      background: #f5f5f5;
    }

    h1 { margin-bottom: 2rem; }

    .flow {
      display: flex;
      align-items: center;
      gap: 0.5rem;
      flex-wrap: wrap;
      justify-content: center;
    }

    .step {
      background: white;
      border: 2px solid #378ADD;
      border-radius: 8px;
      padding: 1rem 1.25rem;
      text-align: center;
      min-width: 140px;
    }

    .step .icon { font-size: 2rem; }
    .step .num  { font-size: 11px; color: #888; margin-bottom: 4px; }
    .step .name { font-weight: 600; font-size: 14px; }
    .step .desc { font-size: 12px; color: #555; margin-top: 4px; }

    .arrow { font-size: 1.5rem; color: #999; }
  </style>
</head>
<body>
  <h1>Sơ đồ Request-Response</h1>

  <div class="flow">

    <div class="step">
      <div class="icon">💻</div>
      <div class="num">Bước 1</div>
      <div class="name">Client Request</div>
      <div class="desc">Trình duyệt gửi HTTP request đến server</div>
    </div>

    <span class="arrow">→</span>

    <div class="step">
      <div class="icon">🖥️</div>
      <div class="num">Bước 2</div>
      <div class="name">Server xử lý</div>
      <div class="desc">Server nhận và xử lý yêu cầu, truy vấn dữ liệu</div>
    </div>

    <span class="arrow">→</span>

    <div class="step">
      <div class="icon">📄</div>
      <div class="num">Bước 3</div>
      <div class="name">Server Response</div>
      <div class="desc">Server trả về HTML/JSON kèm HTTP status</div>
    </div>

    <span class="arrow">→</span>

    <div class="step">
      <div class="icon">🌐</div>
      <div class="num">Bước 4</div>
      <div class="name">Browser hiển thị</div>
      <div class="desc">Trình duyệt render HTML, CSS, JS thành trang</div>
    </div>

  </div>
</body>
</html>
```

---

## Giải thích 4 bước

| Bước | Tên | Mô tả |
|------|-----|-------|
| 1 | **Client Request** | Người dùng nhập URL hoặc click link → trình duyệt gửi HTTP GET/POST đến server |
| 2 | **Server xử lý** | Server nhận request, chạy logic backend, truy vấn database nếu cần |
| 3 | **Server Response** | Server trả về file HTML (hoặc JSON) kèm HTTP status code (200, 404…) |
| 4 | **Browser hiển thị** | Trình duyệt parse HTML → xây DOM → áp CSS → chạy JS → render trang |

---

## Cách nộp bài

1. Tạo repo mới trên [github.com](https://github.com)
2. Upload `index.html` (và `style.css` nếu có)
3. Vào **Settings → Pages → Branch: main → Save**
4. Chờ ~1 phút rồi lấy link Pages (dạng `https://username.github.io/repo-name`)
5. Nộp 2 link:
   - Link repo GitHub: `https://github.com/username/repo-name`
   - Link GitHub Pages: `https://username.github.io/repo-name`

---

## Checklist kiểm tra trước khi nộp

- [ ] File tên đúng là `index.html`
- [ ] Có đủ 4 bước, đúng thứ tự
- [ ] Trang hiển thị đúng trên editor online (CodePen / VSCode Live)
- [ ] GitHub Pages đã bật và truy cập được
- [ ] Đã nộp đủ cả 2 link
