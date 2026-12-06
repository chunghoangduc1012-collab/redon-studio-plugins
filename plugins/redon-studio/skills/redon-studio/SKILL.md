---
name: redon-studio
description: Tạo ảnh, video, giọng nói AI (Seedance, Veo, Grok Imagine, Nano Banana, Omni, Kling…) qua Red-On Studio bằng ví VND của người dùng. Dùng khi người dùng muốn tạo/sửa ảnh, làm video, lồng tiếng, giữ nhân vật qua ảnh tham chiếu, hoặc hỏi giá model trên Red-On.
---

# Red-On Studio

Red-On Studio (redonstudio.vn) bán model tạo ảnh, video, giọng nói với giá VND, trừ vào ví của người dùng. Công cụ MCP: `redon_*` (máy chủ `redon-studio`).

## Quy trình chuẩn

1. **Chọn model**: `redon_list_models` với `type` (`image` | `video` | `audio`) và `query` (vd "seedance", "veo", "nano banana"). Chỉ lấy model `status: active`.
   - Cần giữ nhân vật / sản phẩm: chọn model có `max_reference_images` ≥ số ảnh định gửi.
   - Cần nhanh: so `eta_seconds` và `queue`. Cần rẻ: so `price_vnd`.
2. **Xem tham số** khi cần (tỉ lệ, thời lượng, độ phân giải): `redon_get_model`.
3. **Báo giá**: `redon_estimate` với đúng các trường sẽ gửi. Báo cho người dùng tên model + giá VND; chờ họ đồng ý nếu họ chưa đặt trước mức giá chấp nhận.
4. **Tạo**: `redon_create` với `max_cost` = giá vừa báo và một `idempotency_key` mới (dùng lại đúng khoá đó nếu phải thử lại sau lỗi mạng, để không tạo trùng).
5. **Lấy kết quả**: `redon_get_generation` với `wait_seconds: 45`, gọi lại tới khi `status` là `succeeded` hoặc `failed`. Video thường 1–10 phút, ảnh 10–60 giây.
6. Đưa link `output.urls` cho người dùng (file lưu 24 giờ, nhắc họ tải về).

## Ảnh tham chiếu

- Truyền vào `images` theo đúng thứ tự: nhân vật chính trước, rồi nhân vật phụ, bối cảnh, đạo cụ. Trong prompt gọi "image 1", "image 2"… đúng thứ tự đó.
- Nhận link https công khai hoặc data URL base64. File trên máy: đọc thành base64 rồi gọi `redon_upload_image` lấy link.
- Model chỉ nhận 1 ảnh thường hiểu ảnh đó là khung hình đầu.

## Viết prompt

- Video: mô tả chủ thể, hành động theo thứ tự thời gian, máy quay (cận, trung, toàn; đẩy, lia), ánh sáng, không khí. Lời thoại để trong ngoặc kép, ghi rõ ai nói.
- Ảnh: chủ thể, bố cục, phong cách, ánh sáng, tỉ lệ khung (`aspect_ratio`).
- Tiếng Anh thường cho kết quả ổn định hơn; lời thoại tiếng Việt giữ nguyên tiếng Việt.

## Lỗi thường gặp

- **Vượt hạn mức** mỗi ngày của kết nối: báo người dùng vào https://redonstudio.vn/#mcp để nâng. Không thử lại.
- **Số dư không đủ**: gửi link nạp tiền https://redonstudio.vn/#topup.
- **Bảo trì / máy chủ bận**: chọn máy chủ khác của cùng model (mã khác đuôi `-svNN`) hoặc thử lại sau.
- Đơn lỗi được hoàn tiền tự động; `refunded: true` nghĩa là tiền đã về ví.
