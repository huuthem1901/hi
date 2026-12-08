# Quy trình: video talking head → chữ HyperFrames

Chủ kho bỏ video quay mặt (talking head) vào `video-goc/` (hoặc gửi trực tiếp trong chat).
Claude làm theo các bước sau.

1. **Nghe kỹ**: tách tiếng và chép lời từng từ có mốc thời gian:
   `NODE_USE_ENV_PROXY=1 npx hyperframes transcribe video-goc/<file> -m large-v3 -l vi`
   (thử `medium` nếu chậm quá). Sửa lỗi chính tả tiếng Việt trong transcript bằng tay, đọc lại toàn bộ cho đúng ý.
2. **Hiểu nội dung**: tìm hook (3 giây đầu), ý chính, từ khoá, con số, câu chốt, CTA.
3. **Dựng dự án**: `npx hyperframes init <ten> --resolution portrait --non-interactive --skip-skills --video video-goc/<file> --skip-transcribe`
   rồi đưa transcript đã sửa vào.
4. **Ghép chữ** theo phong cách nikhilmotion (xem `reel-premium/` và `hoc-tap/so-tay.md`):
   phụ đề động theo từng từ, tô màu từ khoá; tiêu đề lớn đập vào ở hook; chữ đặt sau người
   (tách nền) cho câu quan trọng; nhãn pill cho con số; CTA cuối.
5. **Kiểm tra**: `npx hyperframes check`, `snapshot` và tự xem từng khoảnh khắc có chữ; giữ chữ trong vùng an toàn
   của Reels/TikTok; đủ thời gian đọc.
6. **Xuất & gửi**: `npx hyperframes render -o renders/<ten>.mp4`, gửi file cho chủ kho, commit + push.

## Môi trường
- Môi trường cloud "hi" đã mở huggingface.co + CDN của nó (tải mô hình Whisper) và cdn.jsdelivr.net.
- Lệnh Node tải mạng cần `NODE_USE_ENV_PROXY=1` để đi qua proxy.
