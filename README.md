# Vay & Tài sản

Web app tĩnh (chỉ cần `index.html`) để theo dõi khoản vay, tài sản và tính lãi vay.
Dữ liệu lưu trong trình duyệt (localStorage), không gửi đi đâu.

## Đưa lên GitHub Pages
1. Up `index.html` và `README.md` lên repo `laivayvataisan`.
2. Vào Settings > Pages, chọn nhánh `main`, thư mục `/ (root)`, bấm Save.
3. Sau ít phút web chạy tại https://soluapick.github.io/laivayvataisan/

## Sao lưu
Bấm nút Sao lưu ở góc trên bên phải: tải JSON (chỉ số liệu) hoặc ZIP (số liệu và ảnh), và nhập lại từ file JSON hoặc ZIP.

## Logo
`logo.svg` là logo của app (cũng được nhúng sẵn trong `index.html`).

## Cài ra màn hình iPhone
Chỉ cài được sau khi web chạy trên GitHub Pages (địa chỉ https).
1. Mở https://soluapick.github.io/laivayvataisan/ bằng Chrome (hoặc Safari) trên iPhone.
2. Bấm nút Chia sẻ, chọn "Thêm vào Màn hình chính" (Add to Home Screen), rồi bấm Thêm.
3. Mở app từ biểu tượng mới ở màn hình chính, app chạy toàn màn hình và dùng được cả khi mất mạng.

Các file cần up cùng nhau: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `logo.svg`.
Khi sửa `index.html`, tăng số phiên bản trong `sw.js` (hiện là `V='lvts-v23'`, đổi thành `lvts-v24`, rồi v25...) để máy nhận bản mới.
