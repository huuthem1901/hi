# Học HyperFrames cho video talking head — mỗi ngày một bài

Thư mục này là "bộ nhớ" của việc học hằng ngày. Mỗi phiên chạy theo lịch (23h, giờ Việt Nam)
đọc các file ở đây trước, học thêm một bài, rồi ghi lại.

## Phong cách mục tiêu
Kênh Instagram nikhilmotion.vlc (motion designer): khổ dọc 9:16, nền đỏ thẫm / xanh phát sáng,
chữ Anton dày đập vào màn hình kèm rung máy + chớp sáng, chữ serif nghiêng ánh kim, người tách
nền ngồi giữa khung, ngôi sao lấp lánh, nhãn pill, CTA "Comment ...". Video mẫu đầu tiên:
`reel-premium/` (đã có font + GSAP cục bộ trong `reel-premium/assets/`).

## Giáo trình (xoay vòng, mỗi ngày một chủ đề con)
1. **Phụ đề động**: chữ nảy theo từng từ, tô màu từ khoá, `hyperframes transcribe` lấy mốc thời gian từng từ.
2. **Tách nền người nói**: `hyperframes remove-background`, chữ to đặt SAU người (kiểu nikhilmotion).
3. **B-roll & đồ hoạ chèn tự động** theo nội dung câu nói (registry blocks, overlays).
4. **Nhịp dựng**: punch-in zoom theo câu, cắt khoảng lặng, SFX whoosh/boom, nhạc nền.
5. **Bộ mẫu tái sử dụng**: đưa 1 video quay mặt vào là ra bản edit hoàn chỉnh.

## File
- `so-tay.md` — kiến thức đã học: mẹo, đoạn code, lỗi hay gặp + cách sửa. Ngắn gọn, có cấu trúc.
- `nhat-ky.md` — mỗi ngày 1 mục: ngày, chủ đề, đã làm gì, link nguồn, việc cho ngày mai.
- `ngay-YYYY-MM-DD/` — dự án/hiệu ứng thử nghiệm của ngày đó (+ ảnh snapshot hoặc mp4 ngắn).

## Lưu ý môi trường (đã gặp)
- Môi trường "hi" đã mở `cdn.jsdelivr.net` và Hugging Face; GSAP cục bộ trong assets vẫn dùng được.
- `hyperframes transcribe` (Whisper) cần `NODE_USE_ENV_PROXY=1` trước lệnh để tải mô hình qua proxy. Tiếng Việt: `-l vi -m medium` hoặc `large-v3`.
- Quy trình làm video thật: xem `HUONG-DAN-VIDEO.md` ở gốc kho.
- Google Fonts: tải file woff2 về `assets/fonts/` (fonts.gstatic.com truy cập được).
- `hyperframes init` phải kèm `--skip-skills --non-interactive` (cài skill toàn cục bị chặn).
- Không tween `top`/`left`/`letterSpacing` (bị giật khi render) — dùng x/y/scale/opacity.
- `fromTo` lặp lại trên cùng phần tử: thêm `immediateRender: false` cho các lần sau.
- Trạng thái ẩn ban đầu đặt bằng CSS, không dùng `tl.set(..., 0)`.
