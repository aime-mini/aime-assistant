<div align="center">

<img src="images/logo.svg" width="104" alt="Logo Aime Assistant">

# Aime Assistant

**Trợ lý riêng, làm việc thay bạn ngay trên máy tính của bạn.**<br>
Nhắn từ điện thoại hay ngay tại bàn, như nhắn cho một người.

[![Bản mới nhất](https://img.shields.io/github/v/release/aime-mini/aime-assistant?label=b%E1%BA%A3n&color=0f766e)](https://github.com/aime-mini/aime-assistant/releases/latest)
![Windows 10 và 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0f766e)
![Tiếng Anh và tiếng Việt](https://img.shields.io/badge/ng%C3%B4n%20ng%E1%BB%AF-English%20%7C%20Ti%E1%BA%BFng%20Vi%E1%BB%87t-0f766e)
[![Hướng dẫn](https://img.shields.io/badge/h%C6%B0%E1%BB%9Bng%20d%E1%BA%ABn-wiki-0b3f3b)](https://github.com/aime-mini/aime-assistant/wiki)

[**Tải cho Windows**](https://github.com/aime-mini/aime-assistant/releases/latest) · [Hướng dẫn](https://github.com/aime-mini/aime-assistant/wiki) · [Báo lỗi](https://github.com/aime-mini/aime-assistant/issues) · [English](README.md)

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

| | |
|---|---|
| **Làm việc trong app của bạn** | Thao tác cửa sổ, trang web và file như một người |
| **Hỏi trước chuyện quan trọng** | Gửi đi, trả tiền, xóa và những gì khó quay lại đều cần bạn duyệt; có ba mức để chọn |
| **Làm tiếp khi máy khóa màn hình** | Trên Windows, trợ lý vẫn làm trong app của bạn và tự mở app chưa mở |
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

```mermaid
flowchart LR
    You["Bạn<br/>Telegram hoặc app"] <--> A
    subgraph PC["Máy tính của bạn"]
        A["Aime Assistant"] --> R{"Luật an toàn"}
        R -->|bước thường ngày| W["App, trình duyệt, file"]
        R -->|gửi, trả tiền, xóa| Q["Hỏi bạn trước"]
        W -->|kiểm lại kết quả| A
    end
    A <--> AI["Nguồn AI bạn chọn"]
```

AI đề xuất từng bước. Luật có sẵn trong app, không phải AI, quyết định bước đó được làm hay phải hỏi bạn. Làm xong mỗi bước, trợ lý nhìn lại kết quả rồi mới làm tiếp.

## Yêu cầu

| | |
|---|---|
| Hệ điều hành | Windows 10 hoặc 11, 64 bit |
| Tài khoản | Telegram. App chỉ bạn cách tạo bot riêng |
| AI | Claude Code hoặc Codex đã đăng nhập trên máy, hoặc khóa API. Chi phí do nhà cung cấp đó tính; trong app đặt được giới hạn |
| Tùy chọn | Tailscale (miễn phí), để điều khiển máy từ điện thoại |

## Cài đặt

1. Tải `aime-assistant-windows-x86_64-setup.exe` ở [bản mới nhất](https://github.com/aime-mini/aime-assistant/releases/latest).
2. Mở file. Không cần quyền quản trị.
3. Làm theo các bước trong app: ngôn ngữ, mã PIN, bot, AI, tên trợ lý và mức tự chủ.

> [!NOTE]
> Bản đầu này chưa có chứng thư của Windows nên SmartScreen có thể cảnh báo. Kiểm tra đúng là file tải từ trang này, rồi chọn **More info**, **Run anyway**.

Bản mới tự cài lúc máy rảnh. Muốn tự quyết thì tắt trong **Cài đặt**.

## Bắt đầu

Nhắn cho bot, hoặc gõ ở **Trang chủ** của app:

```text
chụp màn hình cho tôi xem
```

Hãy nói kết quả bạn muốn, không cần nói cách làm. Có thêm ví dụ trong [hướng dẫn](https://github.com/aime-mini/aime-assistant/wiki).

## Riêng tư và bảo mật

- **Dữ liệu nằm trên máy bạn.** Aime Mini Studio không có máy chủ nào nhận dữ liệu đó.
- **Nội dung màn hình đang làm việc được gửi cho nguồn AI bạn chọn.** App và thư mục không muốn cho xem thì ghi vào **Không được đụng tới**.
- **Chỉ tài khoản Telegram của bạn** ra lệnh được cho trợ lý.
- **Mật khẩu** được điền mà AI không nhìn thấy, và tin nhắn chứa mật khẩu được xóa.
- **Bản cập nhật có chữ ký**, được kiểm tra trước khi cài. Bản mới không chạy được thì app tự quay về bản trước.

> [!IMPORTANT]
> Máy của công ty thì hỏi bộ phận IT trước khi cài.

## Tình trạng

Đây là bản đầu. Hãy bắt đầu với mức **Hỏi kỹ** hoặc **Cân bằng**, và với những việc lỡ sai cũng không sao.

| Hệ điều hành | |
|---|---|
| Windows 10 và 11 | Bản đầu |
| Linux, macOS | Chưa phát hành |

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
