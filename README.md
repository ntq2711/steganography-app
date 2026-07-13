# Steganography App 🔐

Ứng dụng **giấu tin trong ảnh** (Image Steganography) xây dựng bằng React TypeScript, sử dụng kỹ thuật LSB (Least Significant Bit).

## Tính năng

- 🖼️ Giấu văn bản vào ảnh (Encode)
- 🔍 Trích xuất văn bản từ ảnh (Decode)
- 🔒 Hỗ trợ mật khẩu bảo vệ
- 📱 Giao diện responsive với Tailwind CSS
- ⚡ Xử lý nhanh ngay trên trình duyệt (không cần server)

## Yêu cầu

- Node.js 18+
- pnpm / npm / yarn

## Cài đặt & Chạy

```bash
# Clone dự án
git clone https://github.com/ntq2711/steganography-app.git
cd steganography-app

# Cài thư viện
npm install

# Chạy development server
npm run dev
```

Truy cập: http://localhost:5173

## Build production

```bash
npm run build
```

## Cách sử dụng

### Giấu tin (Encode):
1. Tải ảnh gốc lên
2. Nhập văn bản cần giấu
3. (Tuỳ chọn) Nhập mật khẩu
4. Nhấn **Encode** để tải ảnh đã giấu tin

### Đọc tin (Decode):
1. Tải ảnh đã giấu tin lên
2. (Nếu có mật khẩu) Nhập mật khẩu
3. Nhấn **Decode** để xem văn bản ẩn

## Công nghệ sử dụng

- **React 18** + **TypeScript**
- **Vite** – Build tool
- **Tailwind CSS** – Styling
- **Canvas API** – Xử lý pixel ảnh

## Tác giả

[ntq2711](https://github.com/ntq2711)
