# HumanTyper

HumanTyper nhận file `.txt`, chuyển nội dung về dạng Google Docs có thể nhập ổn định rồi gõ bằng sự kiện bàn phím. Công cụ có bản macOS và Windows.

## Chạy trên macOS

Cài Xcode Command Line Tools, sau đó build:

```sh
xcode-select --install
chmod +x build.sh run.sh
./build.sh
```

Đặt file UTF-8 vào `input/` rồi chạy:

```sh
./run.sh ten-file
```

Có thể bỏ đuôi `.txt`. Nếu không truyền tên file, `input/` phải có đúng một file `.txt`. Mở Google Docs, đặt con trỏ, chạy lệnh và chuyển sang Google Docs trong countdown. Lần đầu chạy cần cấp quyền Accessibility cho Terminal tại **System Settings → Privacy & Security → Accessibility**.

## Kiểm tra trước khi gõ

```sh
./run.sh ten-file --dry-run
```

Dry-run chỉ đọc và thống kê file, không gửi phím. Kết quả gồm số ký tự, thời gian ước tính, số lần lưu, directive và bảng.

## Tùy chọn dòng lệnh

```text
--wpm N          tốc độ gõ, từ 5 đến 1000
--error-rate N   tỷ lệ lỗi từ 0 đến 30 phần trăm
--countdown N    countdown từ 0 đến 60 giây
--seed N         dùng lại cùng chuỗi ngẫu nhiên
--no-errors      tắt lỗi tự động
--no-history     tắt lưu lịch sử định kỳ
--dry-run        chỉ thống kê, không gửi phím
```

Dừng khẩn cấp bằng phím backtick dưới Escape, `Control + Option + Command + Escape`, hoặc đưa chuột vào góc trên-trái màn hình.

## Cấu hình

Sửa trực tiếp [settings.json](settings.json). Các khóa dùng tiếng Việt camelCase.

| Khóa | Tác dụng |
| --- | --- |
| `tocDoTuMoiPhut` | Tốc độ gõ WPM. |
| `demNguocGiay` | Thời gian chuyển sang Google Docs. |
| `batLoiCoY` / `tyLeLoiPhanTram` | Bật lỗi tự động và tỷ lệ lỗi. |
| `batLuuLichSu` | Bật lưu lịch sử định kỳ. |
| `soKyTuLuuToiThieu` / `soKyTuLuuToiDa` | Khoảng ký tự giữa các lần lưu. |
| `choTruocLuuGiay` / `xemLuuLichSuGiay` / `choSauLuuGiay` | Ba khoảng chờ của một lần lưu. |
| `khoangKyTuLoiToiThieu` / `khoangKyTuLoiToiDa` | Khoảng ký tự giữa các cụm lỗi. |
| `soLoiMoiDotToiThieu` / `soLoiMoiDotToiDa` | Số lỗi trong một đợt. |
| `soTuCumSaiToiThieu` / `soTuCumSaiToiDa` | Số từ trong một cụm lỗi. |
| `xacSuatLoiTelex` | Xác suất dùng lỗi Telex. |
| `xacSuatLuuTruocKhiSua` | Xác suất lưu trước khi sửa lỗi. |
| `batNhipTuNhien` | Bật khựng tự nhiên và nghỉ dấu câu. |
| `hienBangTienDo` | `true` để hiện bảng tiến độ native ở góc trên-phải khi chạy thật; `false` để ẩn. |

## Cú pháp file input

### Văn bản thường

Gõ nội dung trực tiếp, giữ xuống dòng và tab nếu cần. Công cụ không tự hiểu Markdown; các dấu `#`, `*`, `-` sẽ được gõ như văn bản.

### Sửa thủ công

```text
Xây dựng `[tap, tập]` từ vựng.
`[helllo yoou, hello you]`
```

Công cụ gõ phần sai, chạy luồng lưu/sửa, xóa phần sai rồi gõ phần đúng. Backtick là tùy chọn. Không dùng dấu `]`, dấu phẩy phân cách hoặc xuống dòng bên trong directive.

### Lưu tại vị trí chỉ định

```text
Xây dựng tập từ vựng `{save}` theo thứ tự.
```

`{save}` không được gõ ra tài liệu; công cụ mở lịch sử tại vị trí đó theo `settings.json`.

### Bảng

```text
[[TABLE 3x2]]
Tên | Tuổi
An | 20
Bình | 22
[[ENDTABLE]]
```

Kích thước phải khớp dữ liệu, dùng `|` để ngăn cách ô. Ước tính cộng 1 giây cho mỗi hàng và 1 giây cho mỗi cột. Trong nội dung ô (ví dụ công thức `P(a|b)`), không dùng dấu `|` ASCII vì sẽ bị tách thành cột mới; dùng `∣` thay thế.

### Công thức

Hỗ trợ một số lệnh LaTeX đơn giản trong `\(...\)` hoặc `\[...\]`, gồm `\frac`, `\boxed`, `\leq`, `\geq`, `\in`, `\to` và chỉ số dưới. Công thức phức tạp như `align`, `matrix`, `cases` không được đảm bảo.

## Preview trên trình duyệt

```sh
npm run web
```

Mở `http://localhost:4173`. Preview đọc trực tiếp `settings.json`, mô phỏng nội dung sau chuyển đổi và tính thời gian ước tính. Có thể nạp `testText.txt`, chọn file `.txt` hoặc dán nội dung rồi bấm **Cập nhật preview**. Preview không gửi phím và không thay đổi Google Docs. Nếu sửa `settings.json`, tải lại trang.

## Bảng tiến độ macOS

Khi chạy thật và `hienBangTienDo` là `true`, panel nền tối ở góc trên-phải hiển thị trạng thái, thời gian còn lại ước tính, thời gian thực đã chạy, số ký tự, phần trăm và thanh tiến độ. Đặt `hienBangTienDo: false` để ẩn panel. Đồng hồ thực bắt đầu từ `00:00` sau countdown, tăng theo thời gian thật và hiện tổng thời gian trong 4 giây sau khi hoàn tất rồi tự đóng.

## Windows

Bản Windows nằm trong [windows/](windows/) và yêu cầu .NET 8 SDK:

```powershell
dotnet run --project windows -- ten-file
dotnet run --project windows -- ten-file --dry-run
```

Bản Windows dùng cùng `settings.json` và cú pháp input với macOS, gồm Unicode/emoji, lỗi rồi sửa, lịch sử, directive, LaTeX, bảng, dry-run và panel tiến độ không lấy focus. Windows dùng `Ctrl`, `Alt`, `Shift` thay cho phím macOS. Tạo bảng hiện yêu cầu giao diện Google Docs tiếng Việt. Cách chạy và đóng gói `win-x64`/`win-arm64` xem tại [windows/README.md](windows/README.md).

Các yêu cầu môi trường Windows/cloud (SDK hoặc bản self-contained, desktop tương tác, quyền ứng dụng, Version history, trình duyệt và mạng) nằm tại [windows/REQUIREMENTS.md](windows/REQUIREMENTS.md).

Lệnh cài nhanh trên máy Windows mới hoặc cloud, tự kiểm tra Git và .NET trước khi cài, nằm tại [windows/CAI-DAT-MAY-MOI.md](windows/CAI-DAT-MAY-MOI.md).

### Cách chạy nhanh sau khi cài (`run.cmd`)

Sau khi chạy script cài ở [windows/CAI-DAT-MAY-MOI.md](windows/CAI-DAT-MAY-MOI.md), bản build nằm tại:

```text
%LOCALAPPDATA%\HumanTyper\releases\<thư-mục-bản-mới-nhất>
```

Ví dụ máy hiện tại:

```text
C:\Users\Duong\AppData\Local\HumanTyper\releases\20261211-101653-a498b61f
```

1. Đặt / sửa file UTF-8 `.txt` trong thư mục `input` **của bản release đó** (không sửa nhầm `input/` ở repo khác nếu đang chạy bằng `run.cmd`).
2. Mở PowerShell:

```powershell
cd "$env:LOCALAPPDATA\HumanTyper\releases\20261211-101653-a498b61f"
.\run.cmd ten-file --dry-run
.\run.cmd ten-file
```

3. Trong countdown: mở Google Docs (tiếng Việt nếu có bảng), đặt con trỏ, Alt+Tab sang Docs, để chuột yên. Không đưa chuột vào góc trên-trái (dừng khẩn cấp).
4. Dừng khẩn cấp: chuột góc trên-trái, `Pause/Break`, hoặc `Ctrl + Alt + Shift + Escape`.
5. Tool **không tự tiếp tục** khi dừng giữa chừng. Xóa phần đã gõ trong file `.txt` ở `input` của bản release, đặt con trỏ Docs ngay sau phần đã có, rồi chạy lại `.\run.cmd ten-file`.
6. Trình duyệt và HumanTyper phải cùng mức quyền (cùng thường hoặc cùng Admin).

Hướng dẫn ngắn cùng nội dung cũng nằm tại [windows/CACH-CHAY.txt](windows/CACH-CHAY.txt).

Khi thay đổi cú pháp hoặc hành vi, cập nhật đồng thời README này và [chuyen-doi-text.md](chuyen-doi-text.md).
