<div align="center">

<img src="icon.png" width="96" alt="Biểu tượng UniZone">

# UniZone

**Xếp cửa sổ vào đúng chỗ bằng một phím tắt, hoặc ngay từ nút phóng to.**<br>
**Viết bằng Rust: siêu nhẹ, siêu nhanh.** Miễn phí, không cần cài đặt.

![Phiên bản](https://img.shields.io/badge/phi%C3%AAn_b%E1%BA%A3n-0.1.1-1E88E5)
![Language: Rust](https://img.shields.io/badge/Language-Rust-CE412B?logo=rust)
[![License: Freeware](https://img.shields.io/badge/License-Freeware-2E7D32)](LICENSE)
![Windows](https://img.shields.io/badge/Windows-10_%7C_11-0078D4)
![macOS](https://img.shields.io/badge/macOS-beta-555555)

[Tải về](#tải-về) · [Cách dùng](#cách-dùng) · [Phím tắt](#phím-tắt-có-sẵn) · [Hỏi đáp](#hỏi-đáp) · [English](#english)

<img src="gioi-thieu.png" alt="Đưa chuột vào nút phóng to, chọn một ô, cửa sổ vào đúng vùng">

</div>

## Siêu nhẹ, siêu nhanh nhờ Rust

UniZone viết hoàn toàn bằng **Rust**, chạy thẳng trên máy, không kèm trình duyệt hay bộ thư viện nặng nào. Không kết nối mạng, không thu thập dữ liệu.

| | |
|---|---|
| **Siêu nhẹ** | Bản Windows là một file **0,15 MB**, tải về chỉ khoảng 0,1 MB |
| **Siêu nhanh** | Nhấn phím tắt, cửa sổ vào chỗ sau khoảng **0,01 giây** |
| **Ít tốn máy** | Chạy ngầm chỉ giữ riêng khoảng **1,4 MB** RAM, gần như không dùng CPU khi bạn không chạm chuột |

<sub>Đo trên một máy Windows 10.</sub>

## Tải về

| Hệ điều hành | File tải | Dung lượng |
|---|---|---|
| **Windows** 10, 11 (64-bit) | [**UniZone.zip**](https://github.com/ntycle/UniZone/releases/latest/download/UniZone.zip) | 0,1 MB |
| **macOS** 11 trở lên, Apple Silicon và Intel *(beta)* | [**UniZone-macOS.dmg**](https://github.com/ntycle/UniZone/releases/latest/download/UniZone-macOS.dmg) | 0,6 MB |

Bản macOS đang thử nghiệm. Gặp lỗi, bạn báo giúp tại [Issues](https://github.com/ntycle/UniZone/issues).

## Cách dùng

1. **Mở ứng dụng.** Trên Windows, giải nén file tải về rồi mở `UniZone.exe`. Trên macOS, mở file `.dmg`, kéo `UniZone` sang **Applications**, rồi xem [cách mở lần đầu](#mở-lần-đầu-trên-macos).
2. **Xếp bằng phím.** Bấm vào một cửa sổ rồi nhấn `Alt+1` tới `Alt+6` (macOS: `Ctrl+Option+1` tới `6`).
3. **Xếp bằng chuột.** Đưa chuột vào nút phóng to (macOS: nút xanh lá), bảng chọn hiện ra ngay. Rê vào một ô để xem trước, bấm để xếp.

### Phím tắt có sẵn

| Windows | macOS | Vị trí |
|---|---|---|
| `Alt+1` | `Ctrl+Option+1` | Nửa trái |
| `Alt+2` | `Ctrl+Option+2` | Nửa phải |
| `Alt+3` | `Ctrl+Option+3` | Góc trên bên phải |
| `Alt+4` | `Ctrl+Option+4` | Góc dưới bên phải |
| `Alt+5` | `Ctrl+Option+5` | Góc trên bên trái |
| `Alt+6` | `Ctrl+Option+6` | Góc dưới bên trái |

### Tự chia vùng

<img src="cai-dat.png" width="560" alt="Cửa sổ cài đặt của UniZone">

Mở cài đặt từ biểu tượng ở khay (macOS: trên thanh menu), chọn màn hình, rồi kéo các vùng theo ý bạn. Khung mờ trên màn hình cho thấy đúng vị trí và kích thước thật. Giữ `Shift` để chỉnh từng chút. Xong thì bấm **Save**; các mục còn lại trong cài đặt có tác dụng ngay.

### Mở lần đầu trên macOS

macOS chặn ứng dụng chưa đăng ký với Apple và yêu cầu cấp quyền dời cửa sổ. Bạn chỉ cần làm một lần:

1. Mở `UniZone` trong thư mục **Applications**. Khi macOS báo chặn, bấm **Done**.
2. Mở **System Settings > Privacy & Security**, kéo xuống dưới, bấm **Open Anyway**.
3. Trong cửa sổ UniZone, bấm **Open permission page…**, rồi bật UniZone trong danh sách **Accessibility**.

## Tính năng

- **Phím tắt toàn hệ thống** cho từng vùng, đổi theo ý bạn
- **Bảng chọn ngay ở nút phóng to**, ba cỡ, hoặc tắt hẳn
- **Nhiều màn hình:** nhấn phím là cửa sổ sang đúng màn hình đã vẽ vùng
- **Trình chia vùng trực quan:** kéo thả, tự bắt mép, xem trước trên màn hình thật
- **Chừa thanh tác vụ** hoặc dùng cả màn hình
- **Tắt phím tắt** khi chỉ muốn dùng chuột, phím trả lại cho ứng dụng khác
- **Khởi động cùng máy**, nằm gọn ở khay hệ thống hoặc thanh menu
- **Giao diện sáng, tối** theo hệ điều hành

Giao diện bằng tiếng Anh. Hướng dẫn đầy đủ nằm trong file `HUONG-DAN.txt` của mỗi bản tải về.

## Hỏi đáp

<details>
<summary><b>Windows hiện cảnh báo SmartScreen?</b></summary>
<br>

Ứng dụng chưa có chữ ký số nên Windows có thể cảnh báo ở lần mở đầu. Chỉ nên chạy file tải từ trang này.
</details>

<details>
<summary><b>Nhấn phím mà cửa sổ không dời?</b></summary>
<br>

- Cửa sổ chạy với quyền quản trị: mở UniZone với quyền đó.
- Phím bị ứng dụng khác dùng trước: đổi phím trong cài đặt.
- macOS: kiểm tra UniZone đã được bật trong **Accessibility**, và cửa sổ không ở chế độ toàn màn hình.
</details>

<details>
<summary><b>Alt+1 trong ứng dụng khác không dùng được nữa?</b></summary>
<br>

Phím đã đặt cho UniZone thì ứng dụng khác không nhận được. Đổi sang phím khác, hoặc tắt **Keyboard shortcuts** để chỉ dùng chuột.
</details>

<details>
<summary><b>Gỡ ứng dụng thế nào?</b></summary>
<br>

- **Windows:** tắt "Start with Windows" nếu đã bật, thoát ứng dụng rồi xoá thư mục của nó và `%APPDATA%\UniZone`.
- **macOS:** tắt "Start at login" nếu đã bật, thoát UniZone từ thanh menu rồi xoá ứng dụng và `~/Library/Application Support/UniZone`.
</details>

## Có gì mới

**0.1.1** (01/01/2027)

- Windows: bảng chọn hiện cả ở thanh Remote Desktop toàn màn hình, khi đưa chuột vào nút vuông ở giữa
- Windows: thanh tiêu đề hiện số phiên bản
- Bản Windows nhẹ hơn 26%: từ 200 KB còn 148 KB
- Windows: khung xem trước khi kéo vùng vẽ nhanh hơn khoảng 2 lần
- Bản macOS nhẹ hơn một chút

**0.1.0** (01/01/2027)

- Bản đầu tiên cho Windows, và bản thử nghiệm cho macOS

## Giấy phép

UniZone là phần mềm miễn phí (freeware), dùng được cho cá nhân và công ty. Bạn được chia sẻ nguyên bản, không được bán, sửa đổi hay đổi tên. Xem [LICENSE](LICENSE) và [thư viện của bên thứ ba](THIRD-PARTY.txt).

## English

UniZone is a free, ultra-light and ultra-fast window manager written in **Rust** (the Windows app is a single 0.15 MB file) for Windows 10/11, with a beta version for macOS. Press `Alt+1` to `Alt+6` (macOS: `Ctrl+Option+1` to `6`) to put the active window into a zone, or point at its Maximize button (macOS: the green button) and pick a zone from the small panel. Draw your own zones for every monitor in the settings window. On macOS, open **System Settings > Privacy & Security** and click **Open Anyway** the first time, then allow UniZone under **Accessibility**. No installation needed, no network access. Free for personal and commercial use, see [LICENSE](LICENSE).

---

<div align="center">

Tài trợ bởi [quanlytro.net](https://quanlytro.net) - Quản Lý Phòng Trọ Miễn Phí

</div>
