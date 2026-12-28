# Sổ Trọ — landing công khai và hướng dẫn dùng thử

**Landing public:** https://sotro.mesflow.net/ (dự phòng https://hungtranbkit.github.io/so-tro-landing/)  
**Ứng dụng web demo mới:** https://sotro-moi.mesflow.net/  
**Liên hệ tư vấn và yêu cầu bổ sung tính năng:** Zalo **0942 591 888**, https://zalo.me/0942591888  
**Quyền riêng tư:** https://sotro.mesflow.net/quyen-rieng-tu.html

## Cập nhật 30/10/2026

Trang giới thiệu tĩnh responsive dành cho chủ trọ nhỏ, gồm:
- Tính năng và quy trình: phòng và người ở, điện nước, hóa đơn/phụ phí, VietQR/công nợ, Zalo thủ công, hợp đồng và lưu bản ký có mã hóa.
- **Clip hướng dẫn hoạt họa 60 giây** với 6 bước, điều khiển phát/tạm dừng, chuyển chương và phụ đề Việt. Đây là hoạt họa minh họa bằng dữ liệu mẫu, **chưa phải video quay màn hình thực tế**.
- Bộ tính phí minh họa tính ngay trên trình duyệt, không gửi dữ liệu lên server.
- Hỏi đáp về giá, Gemini, Zalo, hợp đồng, dữ liệu thật và yêu cầu phát triển riêng.
- Liên hệ Zalo/tel 0942591888. Form yêu cầu chỉ soạn thông điệp và **chỉ sao chép vào clipboard khi người dùng bấm**, không có API, không thu thập nội dung hay email.

## Giới hạn

Landing và bản web demo mới **không** phải bản thương mại được duyệt để lưu dữ liệu người thuê thật hoặc ảnh CCCD. Bản demo mới dùng dữ liệu hư cấu; đăng ký công khai đang khóa. Tính năng Gemini live tắt, Android beta5 đã QA trên máy thật và mở dùng thử có giám sát giới hạn (chưa thương mại/store). Zalo hiện là chia sẻ thủ công, không có Zalo OA tự nhắn hoặc xác nhận ngân hàng. Liên hệ admin có thể trao đổi về chi phí/phạm vi phát triển theo yêu cầu, không cam kết triển khai miễn phí.

Trang không sử dụng tracker/analytics cookie. Thông báo quyền riêng tư nêu rõ Zalo là dịch vụ bên ngoài.

## Xuất bản và đồng bộ nguồn

GitHub Pages dùng `main` của repo public này với custom domain `sotro.mesflow.net`. Nguồn được mirror từ `landing/` trong repo sản phẩm private `hungtranbkit/so-tro`. Không đưa database, API key, ảnh người thuê hay mã nguồn ứng dụng riêng tư vào landing public.

Các file: `index.html`, `styles.css`, `main.js` (calculator + menu), `guide.js` (clip minh họa và form soạn yêu cầu), `quyen-rieng-tu.html`, `CNAME`, favicon/OG images.

QA cần thiết khi thay đổi: HTML/CSS/JS không lỗi, phát/tạm dừng/chọn bước, clipboard fallback, liên kết Zalo, menu mobile, 320/390/430/1366 px, HTTPS/canonical, privacy page, và kiểm tra demo URL.

## Cập nhật 06/11/2026

Bổ sung mục bản hiện tại, hướng dẫn nút “Mở bản dùng thử”, phân biệt web demo/Android và nhận diện MESFlow. Giữ link demo gốc vì /dung-thu chưa có trên runtime. Giá thương mại chưa công bố. Thông tin quảng bá phải dựa trên tính năng thực tế, chia sẻ Zalo và xác nhận ngân hàng vẫn thủ công.

## Cập nhật 28/12/2026

Đưa Android beta5 `1.0.0-beta.5` (versionCode 6) lên landing cho 1–2 chủ trọ dùng thử có giám sát: nút tải `downloads/so-tro-offline-v1-beta5-vc6-debug.apk` (SHA256 `a4f078c931fff885a69b90d36f4f4458aad411ae13e76916287bc5c8825bf356`) và hướng dẫn `downloads/huong-dan-dung-thu-beta5.pdf`. Ghi rõ chạy song song sổ giấy tháng đầu, sao lưu mỗi tuần, quên PIN/mật khẩu sao lưu không khôi phục được, chưa thương mại/Google Play, chưa quyết toán cọc/VietQR-Zalo tự động, liên hệ Zalo 0942 591 888 trước khi cài. Web demo giữ nguyên.
