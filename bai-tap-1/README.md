# Bài Tập Về Nhà: Xây Dựng Ứng Dụng Android Với MIT App Inventor

- **Sinh viên thực hiện:** Phạm Thị Vân Anh  
- **MSSV:** `k235480106003`  
- **Tệp dự án MIT App Inventor:** [`GiaiToanHinhChuNhat.aia`](./GiaiToanHinhChuNhat.aia)  
- **Báo cáo Word đầy đủ:** [`Bao_Cao_MIT_App_Inventor_Pham_Thi_Van_Anh_k235480106003.docx`](./Bao_Cao_MIT_App_Inventor_Pham_Thi_Van_Anh_k235480106003.docx)

---

## 1. Hiểu biết về MIT App Inventor (Vì sao công cụ này rất dễ?)

**MIT App Inventor** ([https://ai2.appinventor.mit.edu/](https://ai2.appinventor.mit.edu/)) là nền tảng lập trình ứng dụng Android trực tuyến hoàn toàn miễn phí do **Google** khởi xướng và hiện được **Viện Công nghệ Massachusetts (MIT)** phát triển.

Điểm khiến MIT App Inventor cực kỳ **dễ tiếp cận (easy)** ngay cả với người chưa từng viết code Android (Java/Kotlin):
1. **Chạy 100% trên trình duyệt web:** Không cần cài Android Studio nặng hàng chục GB, chỉ cần trình duyệt Chrome/Edge và một tài khoản Google.
2. **Thiết kế giao diện kiểu Kéo – Thả (Designer):** Muốn có nút bấm, ô nhập số hay dòng chữ, chỉ cần kéo từ bảng bên trái thả vào màn hình điện thoại mô phỏng ở giữa.
3. **Lập trình bằng khối ghép màu sắc (Blocks):** Thay vì gõ code và lo lỗi cú pháp (thiếu dấu `;`, ngoặc `{}`), bạn chỉ việc ghép các mảnh khối logic (như trò chơi Lego) theo nguyên lý *"Khi bấm nút -> Thực hiện hành động"*.
4. **Chạy thử và đóng gói tức thì:** Chỉ cần bấm **Build** là máy chủ MIT tự biên dịch ra file cài đặt **`.apk`** và **mã QR** để cài ngay lên máy ảo hoặc điện thoại thật trong chưa đầy 1 phút.

---

## 2. Thiết kế ứng dụng 3 màn hình: Giải bài toán siêu dễ

### Đề bài toán lựa chọn
**Tính Chu vi và Diện tích Hình chữ nhật** khi người dùng nhập chiều dài $a$ và chiều rộng $b$ ($a > 0, b > 0$):
- **Chu vi:** $P = 2 \times (a + b)$
- **Diện tích:** $S = a \times b$

### Kiến trúc 3 màn hình đúng theo yêu cầu
| Màn hình | Vai trò | Thành phần giao diện chính | Logic xử lý |
| :--- | :--- | :--- | :--- |
| **`Screen1`** | Màn hình thông báo bài toán | Tiêu đề, nội dung đề bài & công thức, nút **`Vào giải toán`**, nút **`Xem thông tin tác giả`** | Bấm `Vào giải toán` $\rightarrow$ mở `Screen3`; bấm `Xem thông tin tác giả` $\rightarrow$ mở `Screen2` |
| **`Screen2`** | Màn hình thông tin tác giả | Tiêu đề, họ tên (`Phạm Thị Vân Anh`), MSSV (`k235480106003`), tên công cụ, nút **`Quay lại màn hình chính`** | Bấm nút quay lại $\rightarrow$ `close screen` trở về `Screen1` |
| **`Screen3`** | Màn hình nhập & giải toán | 2 ô nhập (`txtChieuDai`, `txtChieuRong` bật `NumbersOnly`), nút **`Giải toán`**, nhãn hiển thị kết quả (`lblKetQua`), nút **`Nhập lại`**, nút **`Quay lại màn hình chính`** | Kiểm tra dữ liệu là số và $> 0$: hợp lệ thì tính $P, S$ và in ra `lblKetQua`; sai/thiếu thì báo lỗi dễ hiểu |

---

## 3. Hướng dẫn từng bước thực hành (Dễ làm theo)

### Cách 1: Mở nhanh dự án có sẵn từ tệp `.aia`
1. Truy cập [https://ai2.appinventor.mit.edu/](https://ai2.appinventor.mit.edu/) và đăng nhập bằng tài khoản Google.
2. Trên thanh menu chọn **Projects $\rightarrow$ Import project (.aia) from my computer...**
3. Chọn tệp [`GiaiToanHinhChuNhat.aia`](./GiaiToanHinhChuNhat.aia) và bấm **OK**.
4. Giao diện Designer và toàn bộ khối lệnh Blocks của 3 màn hình (`Screen1`, `Screen2`, `Screen3`) sẽ tự động hiển thị sẵn.

### Cách 2: Tự tạo lại từ đầu trong 5 phút
1. Chọn **Projects $\rightarrow$ Start new project**, đặt tên `GiaiToanHinhChuNhat`.
2. Tại **`Screen1` (Designer)**: kéo `VerticalArrangement` (Width: *Fill parent*), thêm 2 `Label` (tiêu đề + đề bài) và 2 `Button` (`btnGiaiToan`, `btnTacGia`).
3. Bấm **Add Screen...** tạo **`Screen2`**, thêm `Label` chứa thông tin tác giả và `Button` (`btnQuayLai`).
4. Bấm **Add Screen...** tạo **`Screen3`**, thêm 2 `TextBox` (`txtChieuDai`, `txtChieuRong` – tích chọn `NumbersOnly`), `Button` (`btnGiai`), `Label` (`lblKetQua`), `Button` (`btnXoa`, `btnVeTrangChu`).
5. Chuyển sang tab **Blocks** ở góc trên bên phải để ghép các khối sự kiện `when ... Click do`, khối điều khiển `open another screen` / `close screen`, khối kiểm tra `if ... then ... else` và khối toán học `+`, `×`.

---

## 4. Kết quả Build: File APK và Mã QR dùng để làm gì?

Trên thanh menu chọn **Build $\rightarrow$ Android App (.apk)**. Sau khoảng 20–40 giây biên dịch, MIT App Inventor trả về **1 mã QR** và **nút Download .apk now**:

- **File `.apk` (Android Package Kit) — làm gì với nó?**
  - Là tệp gói cài đặt ứng dụng hoàn chỉnh cho hệ điều hành Android.
  - Dùng để lưu trữ lâu dài trên máy tính, chép sang điện thoại cài offline, cài vào **máy ảo giả lập Android** trên PC, hoặc đính kèm/lưu trữ trên GitHub, Google Drive để chia sẻ cho người khác cài đặt.
- **Mã QR — làm gì với nó?**
  - Chứa đường dẫn tải trực tiếp file `.apk` tạm thời từ máy chủ MIT App Inventor (thường có hiệu lực trong khoảng 2 giờ).
  - Dùng để **đưa camera điện thoại (hoặc ứng dụng MIT AI2 Companion) quét trực tiếp** là tải và cài được app ngay lên điện thoại Android thật mà không cần dây cáp USB hay truyền file thủ công.

---

## 5. Cài đặt lên Máy ảo giả lập APK và Điện thoại Android thật

### A. Cài APK vào máy ảo giả lập Android trên máy tính
Có thể dùng bất kỳ trình giả lập Android nào như **LDPlayer**, **BlueStacks**, **NoxPlayer** hoặc **Android Studio Emulator**:
1. Khởi động máy ảo Android trên máy tính.
2. **Cách nhanh nhất:** Kéo thả trực tiếp tệp `.apk` vừa tải từ máy tính vào cửa sổ màn hình máy ảo (hoặc bấm biểu tượng **Install APK / Cài đặt APK** ở thanh công cụ bên phải của giả lập và chọn tệp `.apk`).
3. Chờ vài giây để hệ thống báo cài đặt thành công, sau đó bấm vào icon **GiaiToanHinhChuNhat** trên màn hình chính máy ảo để chạy ứng dụng.
*(Nếu dùng Android Studio Emulator, có thể chạy lệnh `adb install GiaiToanHinhChuNhat.apk`).*

### B. Cài đặt trên điện thoại thật Android
1. Mở camera (hoặc ứng dụng quét QR / Zalo / MIT AI2 Companion) quét mã QR hiển thị sau khi Build, hoặc copy tệp `.apk` vào bộ nhớ điện thoại rồi mở bằng trình quản lý tệp.
2. Khi Android hỏi quyền bảo mật, chọn **Cài đặt (Settings) $\rightarrow$ Cho phép cài đặt ứng dụng từ nguồn không xác định (Install unknown apps)**.
3. Nhấn **Cài đặt (Install)** $\rightarrow$ chờ hoàn tất $\rightarrow$ nhấn **Mở (Open)** để sử dụng app.

---

## 6. Sử dụng thành quả & Đánh giá kết quả

### Kịch bản tương tác & kiểm thử giao diện
| STT | Thao tác người dùng | Kết quả mong đợi | Đánh giá |
| :---: | :--- | :--- | :---: |
| 1 | Mở app tại `Screen1` $\rightarrow$ bấm **`Xem thông tin tác giả`** | Chuyển sang `Screen2`, hiển thị đúng tên `Phạm Thị Vân Anh` và MSSV `k235480106003` | Đạt |
| 2 | Tại `Screen2` $\rightarrow$ bấm **`Quay lại màn hình chính`** | Đóng `Screen2`, trở về `Screen1` mượt mà | Đạt |
| 3 | Tại `Screen1` $\rightarrow$ bấm **`Vào giải toán`** | Chuyển sang `Screen3` với 2 ô nhập và nút `Giải toán` | Đạt |
| 4 | Nhập `a = 5`, `b = 3` $\rightarrow$ bấm **`Giải toán`** | Output hiển thị: `Chu vi P = 16` và `Diện tích S = 15` | Đạt |
| 5 | Nhập `a = 4.5`, `b = 2` $\rightarrow$ bấm **`Giải toán`** | Output hiển thị: `Chu vi P = 13` và `Diện tích S = 9` | Đạt |
| 6 | Bỏ trống ô nhập hoặc nhập `0` / số âm $\rightarrow$ bấm **`Giải toán`** | Hiển thị thông báo cảnh báo thân thiện, không bị văng app (crash) | Đạt |

### Đánh giá chung
- **Ưu điểm:** Giao diện 3 màn hình phân chia rõ ràng, màu sắc dễ nhìn, thao tác chạm/chuyển trang tự nhiên, có kiểm tra dữ liệu đầu vào nên app chạy ổn định trên cả máy ảo và điện thoại thật.
- **Nhược điểm & hướng mở rộng:** Bài toán hiện tại mới giải một dạng hình cơ bản; có thể mở rộng thêm màn hình lựa chọn nhiều bài toán khác (Hình tròn, Phương trình bậc nhất/bậc hai) hoặc lưu lịch sử kết quả bằng thành phần `TinyDB`.

---

## 7. Đưa dự án lên GitHub bằng công cụ Commit & Push

Sau khi hoàn thiện mã nguồn `.aia`, tệp `.apk`, báo cáo Word và ảnh chụp kết quả trong thư mục dự án, bạn đưa lên GitHub theo 1 trong 2 cách sau:

### Cách A: Dùng Git CLI (dòng lệnh)
```bash
git status
git add bai_tap_mit_app_inventor/
git commit -m "Bai tap MIT App Inventor - Pham Thi Van Anh k235480106003"
git push origin main
```
*(Nếu thư mục làm việc chưa khởi tạo Git, chạy trước `git init`, `git branch -M main`, `git remote add origin <URL_REPO_GITHUB>` rồi mới `add / commit / push`.)*

### Cách B: Dùng công cụ giao diện (VS Code Source Control / GitHub Desktop)
1. Mở **GitHub Desktop** (hoặc tab **Source Control** `Ctrl+Shift+G` trong VS Code).
2. Kiểm tra danh sách tệp thay đổi (`GiaiToanHinhChuNhat.aia`, `README.md`, file báo cáo `.docx`, ảnh chụp màn hình).
3. Nhập nội dung commit ở ô **Summary / Message** rồi bấm **Commit to main**.
4. Bấm **Push origin** (hoặc **Sync Changes**) để đẩy toàn bộ dự án lên kho lưu trữ GitHub.
