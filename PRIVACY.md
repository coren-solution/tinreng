# Dữ liệu của bạn

[English](PRIVACY.en.md)

Áp dụng cho Tinreng 0.1.x. Bảng và các mục dưới viết cho bản Mac; chỗ khác của bản Windows ở [cuối trang](#bản-windows).

| Tinreng lưu gì | Ở đâu | Xóa thế nào |
|---|---|---|
| 20 kết quả gần nhất: tên, câu trả lời, đường dẫn file, link, ảnh xem trước | Chỉ trên máy bạn, trong `~/Library/Application Support/TrungKetQua/` | Mở bảng Gần đây, bấm **Xóa hết**. File gốc của bạn không bị đụng tới |
| Bộ nhớ tạm: chữ, ảnh, link, file bạn vừa chép ở mọi app, tối đa 50 mục | Chỉ trong bộ nhớ của app, không ghi ra ổ đĩa. Mất sau 8 giờ hoặc khi Tinreng tắt | Mở bảng Bộ nhớ tạm, bấm **Xóa hết** |
| Mục bạn tự ghim trong Bộ nhớ tạm | File `ghim.plist` cùng thư mục, **không mã hóa**, chỉ tài khoản Mac của bạn đọc được. Giữ tới khi bạn bỏ ghim | Xóa từng mục ghim; **Xóa hết** không đụng mục ghim |
| Xem sau: tên, một câu, link hoặc đường dẫn tài liệu bạn nhờ Claude lưu, không lưu nội dung | Cùng thư mục, file `xem-sau.json` | Xóa từng mục trong bảng Xem sau |
| Sổ đếm: giờ, loại thao tác và các bước khi dán góp ý, không có nội dung | Cùng thư mục, file `nhat-ky.csv` | Xóa file |
| Icon của các app hiện trên nút | Cùng thư mục | Xóa thư mục `icon` |

- Tinreng không có máy chủ, không có tài khoản, không gửi số liệu về cho người làm app.
- Tinreng không đọc phím bạn gõ. Nó chỉ hỏi macOS lần gõ cuối cách đây bao lâu, để không hiện thẻ khi bạn đang gõ.
- **Bộ nhớ tạm tắt sẵn.** Chưa bật thì Tinreng không đọc bộ nhớ chép. Bật rồi thì bảng này có thể chứa thứ riêng tư. Tinreng bỏ qua mục mà app nguồn đánh dấu là kín, như nhiều app quản lý mật khẩu làm. App nào chép mật khẩu mà không đánh dấu thì mục đó vẫn hiện trong bảng. Đừng ghim mật khẩu. Muốn tắt lại: bấm chuột phải vào Tinreng, chọn **Tắt Bộ nhớ tạm**. Claude không có công cụ nào để đọc bảng này.
- **Góp ý trên ảnh, video:** chỉ khi bạn bấm gửi, Tinreng mới chép góp ý vào bộ nhớ chép của macOS và mở đoạn chat trong app Claude. Góp ý gồm câu bạn gõ, vị trí khung và đường dẫn file trên máy (có thể chứa tên tài khoản Mac của bạn). Claude chỉ nhận được khi bạn bấm Enter.
- **Quyền điều khiển app Claude (Trợ năng)** chỉ để dán góp ý đó vào ô gõ. macOS hỏi ở lần gửi đầu, không cho thì bạn tự dán. Lúc dán, Tinreng chỉ đọc địa chỉ trang, vị trí các ô gõ và chữ trong ô sắp dán ở app Claude, để không dán nhầm đoạn. Nó không lưu, không gửi những thứ đó đi đâu, không tự bấm gửi, không đọc app khác. Từ macOS 27.3, bạn chỉ cho riêng app Claude được, ở **System & App Protection Override**; macOS cũ hơn thì quyền này áp cho mọi app, ở mục **Accessibility**. Cả hai nằm trong **System Settings > Privacy & Security**, tắt lại cũng ở đó.
- **Video:** để phát và góp ý ngay trên thẻ, Tinreng giữ một bản sao của video cùng các khung hình bạn góp ý trong thư mục của nó. Chúng mất khi kết quả đó bị xóa hoặc không còn trong 20 kết quả gần nhất.
- **Quyền Ghi màn hình** chỉ cần cho nút chụp vùng, và macOS chỉ hỏi khi bạn bấm nút đó lần đầu. Không cho phép thì các phần khác vẫn chạy. Quyền này ghi cho Tinreng, không ghi cho app Claude. Ảnh chụp chỉ vào bộ nhớ chép, không tạo file.
- **Quyền đọc thư mục:** Claude đưa lên thẻ một file trong Tài liệu, Màn hình nền, Tải về hoặc ổ ngoài thì macOS có thể hỏi bạn. Tinreng chỉ đọc file đó để xem trước, không gửi đi đâu.
- Khi bảng Gần đây đang mở, Tinreng để ý có cú bấm ra ngoài hay không để tự đóng. Khi khoanh nút, nó xem vị trí cửa sổ Chrome và để ý lúc bạn cuộn hoặc bấm chuột để biết khi nào cất vòng khoanh, không đọc trang, không lưu lại các cú bấm đó.
- **Tiếng báo:** trước khi kêu, Tinreng hỏi máy xem có app nào đang dùng micro hay đang phát tiếng không, để biết mà im. Nó không mở micro, không nghe, không ghi âm.
- Nút trên thẻ chỉ mở app, file, trang web hoặc đoạn chat khi bạn bấm. Mở ra rồi thì theo quy định của nơi đó.
- Đoạn chat với Claude vẫn theo chính sách của Anthropic. Tinreng không thay đổi điều đó.
- Kết quả hiện ngay trên màn hình, nên người ngồi cạnh có thể thấy. Khi chia sẻ màn hình, hãy bấm chuông để tắt thông báo.

## Bản Windows

- Dữ liệu nằm trong thư mục `.tinreng` ở thư mục người dùng của bạn (`%USERPROFILE%`), xóa thư mục đó là hết.
- Nút chụp vùng mở công cụ chụp có sẵn của Windows, Tinreng không tự chụp.
- Không có Bộ nhớ tạm, không khoanh nút trong Chrome, và không tự dán: góp ý được chép sẵn, bạn tự dán.
- Giao diện chạy bằng WebView2, thành phần có sẵn của Windows, theo chính sách của Microsoft.
