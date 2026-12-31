<div align="center">

<img src="images/logo.svg" width="104" alt="Logo Aime Assistant">

# Aime Assistant

**Trợ lý riêng, làm việc thay bạn ngay trên máy tính của bạn.**<br>
Nhắn từ điện thoại hay ngay tại bàn, như nhắn cho một người.

![Bản đầu](https://img.shields.io/badge/t%C3%ACnh%20tr%E1%BA%A1ng-b%E1%BA%A3n%20%C4%91%E1%BA%A7u-b45309)
![Windows, Linux và macOS](https://img.shields.io/badge/Windows%20%7C%20Linux%20%7C%20macOS-0f766e)
![Tiếng Anh và tiếng Việt](https://img.shields.io/badge/ng%C3%B4n%20ng%E1%BB%AF-English%20%7C%20Ti%E1%BA%BFng%20Vi%E1%BB%87t-0f766e)
[![Hướng dẫn](https://img.shields.io/badge/h%C6%B0%E1%BB%9Bng%20d%E1%BA%ABn-wiki-0b3f3b)](https://github.com/aime-mini/aime-assistant/wiki)

[**Tải về**](https://github.com/aime-mini/aime-assistant/releases/latest) · [Hướng dẫn](https://github.com/aime-mini/aime-assistant/wiki) · [Báo lỗi](https://github.com/aime-mini/aime-assistant/issues) · [English](README.md)

<img src="images/home-busy-vi.png" width="820" alt="Trang chủ: trợ lý xin duyệt trước khi gửi mail">

</div>

## Mục lục

[Giới thiệu](#giới-thiệu) · [Tính năng](#tính-năng) · [Cách hoạt động](#cách-hoạt-động) · [Yêu cầu](#yêu-cầu) · [Cài đặt](#cài-đặt) · [Bắt đầu](#bắt-đầu) · [Riêng tư và bảo mật](#riêng-tư-và-bảo-mật) · [Tình trạng](#tình-trạng) · [Hỗ trợ](#hỗ-trợ)

## Giới thiệu

Aime Assistant tự mở app, bấm, gõ, điền trang web và làm việc với file của bạn, rồi báo lại kết quả. Trợ lý dùng ngay các app và trình duyệt bạn đang dùng nên không phải đăng nhập lại. Bạn giao việc và duyệt qua Telegram hoặc trong app.

| Bạn nhắn | Trợ lý làm |
|---|---|
| "Tìm hóa đơn điện mới nhất rồi gửi cho tôi" | Tìm trong máy rồi gửi file cho bạn |
| "Gom các đơn hàng trong mail vào file Excel" | Đọc mail, làm file, cho bạn xem |
| "Thứ Sáu này tôi phải gửi báo giá cho An Phát" | Ghi vào sổ việc, nhắc đúng hẹn |
| "8 giờ sáng mỗi thứ Hai mở báo cáo doanh số" | Tự làm theo lịch |

## Tính năng

| Tính năng | Nghĩa là |
|---|---|
| **Làm việc trong app của bạn** | Thao tác cửa sổ, trang web và file như một người |
| **Hỏi trước chuyện quan trọng** | Gửi đi, trả tiền, xóa và những gì khó quay lại đều cần bạn duyệt; có ba mức để chọn |
| **Làm tiếp khi máy khóa màn hình** | Trợ lý vẫn làm trong app và trình duyệt của bạn, app nào chưa mở thì tự mở |
| **Giữ sổ việc cho bạn** | Ghi lại việc và hạn bạn nhắc tới, nhắc bạn, báo cáo mỗi sáng và mỗi chiều |
| **Hiểu dần cách bạn làm việc** | Nhớ người quen, chỗ để đồ, thói quen; điều gì cũng xem, sửa và xóa được |
| **Lịch và quy trình** | Làm việc theo giờ hẹn; việc đã lưu thì chạy lại nhanh hơn và gần như không tốn phí AI |
| **Bạn làm thay được** | Gặp bước chỉ người thật làm được, như CAPTCHA, bạn làm bước đó từ điện thoại |
| **Dừng ngay lập tức** | `/stop`, một nút bấm, hoặc chỉ cần chạm chuột |

<table>
<tr>
<td width="50%"><img src="images/matters-vi.png" alt="Sổ việc: việc cần làm và người bạn đang chờ"></td>
<td width="50%"><img src="images/memory-vi.png" alt="Trí nhớ: điều trợ lý biết, kèm câu bạn đã nói"></td>
</tr>
<tr>
<td align="center"><sub>Sổ việc: việc cần làm và người bạn đang chờ</sub></td>
<td align="center"><sub>Trí nhớ: điều trợ lý biết, kèm câu bạn đã nói</sub></td>
</tr>
</table>

## Cách hoạt động

<p align="center"><img src="images/how-it-works-vi.svg" width="820" alt="Cách hoạt động: luật an toàn quyết định bước nào được làm, bước nào phải hỏi bạn"></p>

AI đề xuất từng bước. Luật có sẵn trong app, không phải AI, quyết định bước đó được làm hay phải hỏi bạn. Làm xong mỗi bước, trợ lý nhìn lại kết quả rồi mới làm tiếp.

## Yêu cầu

| Mục | Chi tiết |
|---|---|
| Hệ điều hành | Windows 10 hoặc 11 (64 bit), Linux có màn hình desktop (64 bit), hoặc macOS 14 trở lên |
| Tài khoản | Telegram. App chỉ bạn cách tạo bot riêng |
| AI | Claude Code hoặc Codex đã đăng nhập trên máy, hoặc khóa API. Chi phí do nhà cung cấp đó tính; trong app đặt được giới hạn |
| Tùy chọn | Tailscale (miễn phí), để điều khiển máy từ điện thoại |

## Cài đặt

1. Tải file cho máy của bạn ở [bản mới nhất](https://github.com/aime-mini/aime-assistant/releases/latest).

| Máy | File | Cách cài |
|---|---|---|
| Windows 10 và 11 | `aime-assistant-windows-x86_64-setup.exe` | Mở file. Không cần quyền quản trị |
| Debian, Ubuntu | file có đuôi `_amd64.deb` | Mở file, hoặc chạy `sudo apt install ./<file>` |
| Linux khác | file có đuôi `.AppImage` | Cho phép chạy rồi mở |
| Mac chip Apple | `aime-assistant-macos-aarch64.dmg` | Mở file, kéo app vào Applications |
| Mac chip Intel | `aime-assistant-macos-x86_64.dmg` | Mở file, kéo app vào Applications |

2. Mở app và làm theo các bước: ngôn ngữ, mã PIN, bot, AI, tên trợ lý và mức tự chủ.

> [!NOTE]
> Bản đầu này chưa có chứng thư của Microsoft và Apple nên máy có thể cảnh báo. Hãy chắc rằng file tải từ trang này. Trên Windows chọn **More info**, **Run anyway**. Trên Mac vào **System Settings > Privacy & Security**, chọn **Open Anyway**.

Bản mới tự cài lúc máy rảnh. Muốn tự quyết thì tắt trong **Cài đặt**.

## Bắt đầu

Nhắn cho bot, hoặc gõ ở **Trang chủ** của app:

```text
chụp màn hình cho tôi xem
```

Hãy nói kết quả bạn muốn, không cần nói cách làm. Có thêm ví dụ trong [hướng dẫn](https://github.com/aime-mini/aime-assistant/wiki).

## Riêng tư và bảo mật

- **Không thu thập dữ liệu, không máy chủ trung gian.** App không thu thập dữ liệu sử dụng, và Aime Mini Studio không có máy chủ nào nhận dữ liệu của bạn. Mọi điều trợ lý biết nằm trên máy bạn; app kết nối thẳng tới Telegram, tới nguồn AI bạn chọn, và tới GitHub để tìm bản mới.
- **Nội dung màn hình đang làm việc được gửi cho nguồn AI bạn chọn.** App và thư mục không muốn cho xem thì ghi vào **Không được đụng tới**.
- **Chỉ tài khoản Telegram của bạn** ra lệnh được cho trợ lý.
- **Mật khẩu** được điền mà AI không nhìn thấy, và tin nhắn chứa mật khẩu được xóa.
- **Bản cập nhật có chữ ký**, được kiểm tra trước khi cài. Bản mới không chạy được thì app tự quay về bản trước.

> [!IMPORTANT]
> Máy của công ty thì hỏi bộ phận IT trước khi cài.

## Tình trạng

Đây là bản đầu. Hãy bắt đầu với mức **Hỏi kỹ** hoặc **Cân bằng**, và với những việc lỡ sai cũng không sao.

| Hệ điều hành | Tình trạng |
|---|---|
| Windows 10 và 11 | Bản đầu. Vẫn làm việc khi máy khóa màn hình |
| Linux | Bản đầu. Vẫn làm việc khi máy khóa màn hình |
| macOS | Bản thử. Đã thử nhận việc từ Telegram, kể cả khi khóa màn hình, trên máy Mac thuê chạy macOS 15 và 26, nhưng chưa thử trên máy có bật System Integrity Protection như máy của bạn. Chưa thử xem và điều khiển máy Mac từ điện thoại |

## Hỗ trợ

- **Cần hỏi:** xem [hướng dẫn](https://github.com/aime-mini/aime-assistant/wiki).
- **Báo lỗi, góp ý:** [mở một issue](https://github.com/aime-mini/aime-assistant/issues). Ai cũng đọc được, nên đừng gửi mật khẩu, mã bot hay ảnh riêng tư.
- **Lỗ hổng bảo mật:** gửi mail tới <duylinh191@gmail.com>, đừng mở issue.

---

<div align="center">

Sản phẩm của [**Aime Mini Studio**](https://aimeministudio.com)<br>
Linh Pham, Solution Architect · <duylinh191@gmail.com>

<sub>Bản quyền © 2026 Aime Mini Studio. Mã nguồn không công khai.</sub>

</div>
