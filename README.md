# Cổng nộp bài dự thi — Trường TH&THCS Rạch Chèo (GitHub + Vercel)

## Cấu trúc thư mục
```
index.html            -> trang nộp bài (public): khung thời gian + đồng hồ đếm ngược, nộp bài,
                         xem kết quả, âm thanh chào mừng (nút 🔔), âm thanh + pháo giấy khi nộp xong
admin.html            -> trang quản trị (/admin): đăng nhập, tạo/sửa cuộc thi, xem/xoá bài nộp,
                         tải CSV, tải Excel theo mẫu (A4), đổi mật khẩu quản trị
Code.gs               -> backend Google Apps Script (KHÔNG chạy trên Vercel, chỉ dán vào
                         script.google.com). Xem mục "Bảo mật" bên dưới
cam-on-dong-chi.mp3   -> âm thanh phát khi nộp bài thành công (phải để cùng thư mục index.html)
og-image.jpg          -> ảnh xem trước khi chia sẻ link (Zalo, Facebook...)
vercel.json           -> cấu hình: /admin hiển thị đẹp, chặn tải Code.gs và README qua web
robots.txt            -> chặn công cụ tìm kiếm index trang /admin
```

## Tính năng chính
- **Nộp bài dự thi**: nhập họ tên + chọn file, server kiểm tra thời gian mở/đóng cuộc thi.
- **Chặn nộp trùng**: trùng họ tên trong cùng cuộc thi thì báo lỗi, không cho nộp lại
  (không phân biệt hoa/thường, bỏ khoảng trắng thừa).
- **Đa cuộc thi chạy song song**: mỗi cuộc thi có 1 tab Google Sheet + 1 thư mục Drive riêng.
  Có từ 2 cuộc thi đang mở trở lên thì trang nộp bài hiện ô chọn cuộc thi.
- **Khung thời gian + đếm ngược**: giờ mở/kết thúc, đồng hồ ngày-giờ-phút-giây chạy từng giây,
  thanh tiến độ. Còn dưới 24 giờ chuyển màu cam cảnh báo; còn dưới 1 giờ nhấp nháy; hết giờ chuyển xám.
- **Âm thanh**: (1) tiếng chuông chào mừng khi vào trang — trình duyệt không cho tự phát ngay nên
  sẽ phát ở lần chạm/bấm đầu tiên, có nút 🔔 để tắt/bật; (2) âm thanh + pháo giấy khi nộp bài thành công.
- **Trang quản trị có đăng nhập**: mọi chức năng chỉ hiện sau khi nhập đúng mật khẩu.
- **Tải danh sách**: nút TẢI CSV và TẢI EXCEL (A4).
- **Đổi mật khẩu quản trị** ngay trong trang /admin.
- **Giao diện** hiện đại kiểu giáo dục (xanh – chàm – vàng), dùng tốt trên điện thoại.

## Xuất Excel theo mẫu (A4)
Nút **TẢI EXCEL (A4)** (trang `/admin`, sau khi chọn 1 cuộc thi) tạo file `.xlsx` theo mẫu
`DANH_SÁCH_TỔNG_HỢP_CÁC_CUỘC_THI.xlsx`: khổ A4 dọc, Times New Roman 14, quốc hiệu + 2 đường gạch,
tiêu đề kèm tên cuộc thi, bảng STT / Họ và tên / LINK THAM GIA / Ghi chú, khối chữ ký.
Sheet đặt tên theo cuộc thi. Muốn đổi đơn vị hoặc người lập, sửa `XLSX_TEMPLATE` trong `admin.html`
(tìm chữ "XUẤT EXCEL THEO FILE MẪU"). File được tạo ngay trên trình duyệt (thư viện ExcelJS tải từ CDN
khi bấm nút lần đầu), không cần sửa `Code.gs`.

## Âm thanh chào mừng khi vào trang
- Mặc định là tiếng chuông "ding-dong" tự tạo, không cần file.
- Muốn dùng file riêng: chép file (ví dụ `chao-mung.mp3`) vào cùng thư mục, rồi trong `index.html`
  sửa dòng `const WELCOME_SOUND_URL = '';` thành `const WELCOME_SOUND_URL = 'chao-mung.mp3';`.
- Trên iPhone, nếu bật chế độ im lặng thì sẽ không nghe được tiếng.

## Đổi mật khẩu quản trị
Trong `/admin` (sau khi đăng nhập), kéo xuống cuối trang, mở mục **Đổi mật khẩu quản trị**, nhập mật khẩu
hiện tại và mật khẩu mới 2 lần. Mật khẩu mới được lưu **mã hoá** trong *Script Properties* của Google Apps
Script (không nằm trong code hay trên GitHub) và thay thế hoàn toàn `ADMIN_PASSWORD` ghi trong `Code.gs`.
- **Phải cập nhật `Code.gs`**: dán `Code.gs` mới vào script.google.com, rồi
  *Deploy → Manage deployments → ✏️ → Version: New version → Deploy* (giữ nguyên URL `/exec`).
- **Quên mật khẩu**: vào script.google.com, chọn hàm `resetAdminPassword` ở thanh công cụ, bấm *Run*.
  Mật khẩu quay về giá trị `ADMIN_PASSWORD` trong `Code.gs`.

## Bảo mật: file Code.gs
`Code.gs` có ghi `ADMIN_PASSWORD`, `SHEET_ID`, `FOLDER_ID`. Vì Vercel phục vụ mọi file trong thư mục, nên:
1. `vercel.json` đã chặn tải `/Code.gs` và `/README.md` (kiểm tra sau khi deploy: mở
   `https://<tên-miền>/Code.gs` phải tự quay về trang chủ, không hiện code).
2. **Hãy đổi mật khẩu ngay trong trang /admin** sau lần đầu cập nhật `Code.gs`. Khi đã đổi, mật khẩu ghi trong
   `Code.gs` không còn dùng được.
3. Tốt nhất: để repo GitHub ở chế độ **Private**, hoặc xoá `Code.gs` khỏi repo sau khi đã dán vào Apps Script.

## Trước khi đẩy lên GitHub/Vercel
1. Deploy `Code.gs` trên script.google.com trước (xem hướng dẫn trong chính file đó),
   lấy URL dạng `.../exec`.
2. Dán URL đó vào biến `SCRIPT_URL` trong **cả `index.html` và `admin.html`**.
3. Trong `Code.gs`, đặt:
   - `SHEET_ID`: ID Google Sheet dùng làm nơi lưu dữ liệu (chứa các tab cuộc thi).
   - `FOLDER_ID`: ID thư mục Drive dùng làm **thư mục CHA** — mỗi cuộc thi
     tạo mới sẽ có 1 thư mục con nằm bên trong thư mục cha này.
   - `ADMIN_PASSWORD`: mật khẩu quản trị của bạn.
4. ⚠️ Nếu Google Sheet của bạn **đã từng dùng bản cũ** (chỉ hỗ trợ 1 cuộc thi
   active), hãy xoá tab `CaiDat` cũ đi (chuột phải vào tab → Delete) trước
   khi deploy — hệ thống sẽ tự tạo lại tab `CaiDat` theo cấu trúc mới (hỗ
   trợ nhiều cuộc thi). Các tab dữ liệu bài nộp cũ và Drive không bị ảnh hưởng.
5. Vì `index.html`/`admin.html` sẽ public trên GitHub nên **không** để lộ
   thông tin nhạy cảm nào khác trong 2 file này (mật khẩu, SHEET_ID, FOLDER_ID
   chỉ nằm trong `Code.gs`, không nằm trong 2 file HTML).

## Đẩy lên GitHub
```bash
git init
git add .
git commit -m "Contest submission site"
git branch -M main
git remote add origin https://github.com/<username>/<repo>.git
git push -u origin main
```

## Deploy lên Vercel
1. Vào vercel.com -> New Project -> Import repo GitHub vừa tạo.
2. Framework Preset: chọn **Other** (đây là static site, không cần build).
3. Build Command: để trống. Output Directory: để trống hoặc `.`
4. Bấm Deploy.
5. Sau khi xong: trang chính ở `https://<project>.vercel.app`,
   trang quản trị ở `https://<project>.vercel.app/admin`.

## Vì sao không lỗi CORS?
`index.html`/`admin.html` gọi sang Google Apps Script bằng `fetch` với
`Content-Type: text/plain` để tránh preflight request — cách này hoạt động
ổn định dù chạy ở domain nào (localhost, GitHub Pages, Vercel...). Không cần
cấu hình CORS thêm ở Vercel.

## Về bảo mật trang /admin
`robots.txt` chỉ ngăn công cụ tìm kiếm index trang này, KHÔNG phải bảo mật
thật sự — ai biết URL `/admin` vẫn mở được giao diện đăng nhập, nhưng
**không xem được nội dung admin** (thiết lập, danh sách bài nộp...) nếu
không nhập đúng `ADMIN_PASSWORD` — server (`Code.gs`) kiểm tra mật khẩu ở
mọi thao tác lưu/xem danh sách/xoá/tạo cuộc thi, màn hình đăng nhập chỉ là
lớp giao diện, không phải lớp bảo mật duy nhất. Nếu muốn chặt hơn nữa, có
thể bật "Vercel Password Protection" hoặc "Deployment Protection" trong
phần Settings của project trên Vercel (tính năng trả phí ở một số gói).

## Cách hoạt động của tính năng "Đa cuộc thi (chạy song song)"
- Tab `CaiDat` trong Google Sheet lưu **danh sách tất cả cuộc thi** (mỗi dòng
  là 1 cuộc thi): ID, tên cuộc thi, ngày mở/đóng, tên tab dữ liệu, ID thư mục
  Drive riêng của cuộc thi đó.
- Khi admin bấm **"TẠO CUỘC THI MỚI"**: hệ thống tạo 1 tab mới (tên theo tên
  cuộc thi, tự thêm hậu tố nếu trùng tên tab) + 1 thư mục Drive mới (nằm
  trong `FOLDER_ID`), rồi **thêm 1 dòng mới** vào `CaiDat` — không đụng đến
  các cuộc thi khác đang có, nên có thể chạy song song bao nhiêu cuộc thi
  cũng được.
- Khi admin bấm **"Sửa"** ở 1 cuộc thi trong danh sách: chỉ sửa tên/ngày của
  đúng cuộc thi đó, không ảnh hưởng các cuộc thi khác.
- Trang nộp bài (`index.html`): nếu chỉ có **1 cuộc thi đang mở**, vào thẳng
  form nộp bài của cuộc thi đó. Nếu có **từ 2 cuộc thi đang mở trở lên**,
  hiện thêm ô chọn để người nộp bài chọn đúng cuộc thi họ muốn tham gia.
  Nếu không có cuộc thi nào đang mở (chỉ có cuộc thi sắp mở hoặc đã đóng),
  hiện thông báo phù hợp (sắp mở lúc nào, hoặc đã kết thúc hết).
- Trang quản trị (`admin.html`): admin bấm **"Bài nộp"** ở 1 cuộc thi cụ thể
  trong danh sách để xem/xoá bài nộp của đúng cuộc thi đó.

## Mỗi lần cần cập nhật code
1. Sửa file cần thiết (`index.html`, `admin.html`, hoặc `Code.gs`).
2. Nếu sửa `Code.gs`: dán lại vào script.google.com -> Deploy -> Manage
   deployments -> New version (URL không đổi nếu dùng "New version").
3. `git add . && git commit -m "..." && git push` -> Vercel tự động deploy
   lại bản mới trong vài giây, không cần thao tác gì thêm trên Vercel.

## Sau khi deploy, luôn kiểm tra
- Mở `/admin`, đăng nhập bằng mật khẩu quản trị -> vào được trang thiết lập.
- Nhập tên cuộc thi + ngày mở/đóng -> "LƯU THIẾT LẬP" -> lưu thành công.
- Thử bấm "TẠO CUỘC THI MỚI" với 1 tên khác -> kiểm tra Google Sheet có tab
  mới, Drive có thư mục mới đúng tên.
- Bấm "XEM DANH SÁCH" để kiểm tra tải được danh sách bài nộp của cuộc thi
  đang active.
- Mở trang chính, kiểm tra tên cuộc thi hiển thị đúng và form nộp bài hoạt động.
- Thử nộp 1 bài test, kiểm tra Google Sheet có dòng mới và file có trong Drive.
- Thử nộp lại bài với ĐÚNG tên vừa nộp -> phải bị chặn, hiện toast báo đã nộp rồi.
