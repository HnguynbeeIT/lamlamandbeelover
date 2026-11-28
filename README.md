# lamlamandbeelover

Ứng dụng web cặp đôi tương tác thời gian thực (**love-web — Ngôi nhà số của 2 đứa mình**) phát triển trên nền tảng **Node.js**, **Express**, **Socket.IO**, **Multer** và **PostgreSQL**, hỗ trợ giao tiếp trực tuyến và quản lý nội dung tĩnh trong thư mục `Public/`.

## Tính năng nổi bật

- **Trò chuyện thời gian thực (Realtime Chat):** Giao tiếp tức thời qua **Socket.IO** không cần tải lại trang.
- **Tải lên & lưu trữ hình ảnh:** Hỗ trợ upload tệp ảnh kỷ niệm thông qua **Multer**.
- **Lưu trữ dữ liệu bền vững:** Quản lý dữ liệu hội thoại, hồ sơ và sự kiện trên **PostgreSQL (`pg`)**.

## Công nghệ sử dụng (Tech Stack)

- **Backend:** Node.js, Express (`^4.18.2`), `server.js`
- **Thời gian thực (Realtime):** Socket.IO (`^4.7.2`)
- **Lưu trữ & Cơ sở dữ liệu:** PostgreSQL (`pg ^8.22.0`), Multer (`^1.4.5-lts.1`)
- **Giao diện tĩnh:** Thư mục `Public/`

## Hướng dẫn cài đặt & khởi chạy

```bash
# 1. Clone repository
git clone https://github.com/HnguynbeeIT/lamlamandbeelover.git
cd lamlamandbeelover

# 2. Cài đặt các gói phụ thuộc
npm install

# 3. Khởi chạy máy chủ
npm start
```

---
## Hệ Sinh Thái HNG, Tác Giả & Bản Quyền (HNG Ecosystem & License)

**lamlamandbeelover** — Powered by HNT là sản phẩm thuộc hệ sinh thái [HNG — Hyper Next Generation Group](https://hng-hypernextgenerationgroup.vercel.app/):

- **Tập đoàn chủ quản:** [HNG — Hyper Next Generation Group](https://hng-hypernextgenerationgroup.vercel.app/)
- **Công nghệ & Hạ tầng (HNT):** [Hyper Next Technologies](https://hng-hypernextgenerationgroup.vercel.app/) — Kiến trúc hệ thống, phát triển phần mềm & giải pháp công nghệ
- **Âm nhạc & Nội dung (HNM):** [Hyper Next Media](https://hng-hypernextgenerationgroup.vercel.app/) — Sản xuất âm nhạc, truyền thông & nội dung số đa nền tảng
- **Tác giả:** Nguyễn Ngọc Hà Nguyên — `@_hnguynbee.hng_` ([HnguynbeeIT](https://github.com/HnguynbeeIT)) • [Portfolio](https://hanguynbeeit-portfolio.vercel.app/)
- **Hỗ trợ & Liên hệ kỹ thuật:** `hnguynbee.hng@gmail.com` • `hnbeestudio@gmail.com`
- **Giấy phép:** Phát hành dưới giấy phép MIT License © 2026 Nguyễn Ngọc Hà Nguyên — [HNG (Hyper Next Generation Group)](https://hng-hypernextgenerationgroup.vercel.app/).
