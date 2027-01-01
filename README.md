<p align="center"><img src="anh/tinreng.png" width="96" alt="Mặt của Tinreng: hình tròn đen, hai mắt trắng, sóng tím ở đáy"></p>

# Tinreng

Claude làm xong thì kết quả tự hiện lên góc màn hình Mac. Bạn đang ở app khác cũng thấy, không phải quay lại khung chat để tìm.

[English](README.en.md)

![Hai ảnh Claude vừa làm xong hiện ở góc phải dưới màn hình, bên dưới là Tinreng](anh/hai-anh.png)

> **Bản dùng thử.** Còn lỗi, còn thay đổi, giao diện mới có tiếng Việt. Tinreng là app do cá nhân làm, không phải sản phẩm của Anthropic.

## Làm được gì

- **Xem kết quả ngay:** một hoặc hai ảnh, câu trả lời ngắn, hoặc danh sách file có xem trước.
- **Biết việc chạy lâu ra sao:** xong, hỏng, hay đang chờ bạn.
- **Về đúng chỗ:** thẻ có nút mở lại đoạn chat, file, hoặc trang làm ra kết quả.
- **Chỉ nút cần bấm:** khi Claude làm hộ trong Chrome mà vướng một nút chỉ bạn được bấm, Tinreng khoanh nút đó. Tinreng không bấm thay.
- **Xem lại:** bấm vào Tinreng để mở 20 kết quả gần nhất. Cũng ở đó có nút tắt thông báo.
- **Tự dọn:** thẻ tự tắt sau 20 giây, đổi thời gian được trong bảng Gần đây. Thẻ báo hỏng hoặc đang chờ bạn thì ở lại.

## Cần có

- Mac chip Apple (M1 trở lên). Máy Intel chưa chạy được.
- macOS 13 trở lên. Nền kính trong chỉ có từ macOS 26, máy cũ hơn dùng nền mờ. Đã chạy thử trên macOS 15, 26 và 27; macOS 13 và 14 chưa thử.
- [App Claude cho máy tính](https://claude.com/download), đã đăng nhập.

## Cài

1. Vào [Releases](../../releases), tải file `Tinreng-….mcpb` mới nhất.
2. Mở app Claude, bấm đúp vào file vừa tải, rồi bấm cài trong cửa sổ hiện ra.
   Bấm đúp không được thì vào **Settings > Extensions > Advanced settings > Install Extension…** và chọn file.
3. Mở một đoạn chat mới, gửi thử: `Dùng Tinreng hiện câu "Xin chào" lên màn hình.` Claude hỏi quyền dùng công cụ thì cho phép.

### macOS chặn?

Tinreng chưa được Apple kiểm, vì bản thử này chưa dùng tài khoản nhà phát triển trả phí. Nhiều máy cài xong là chạy, máy nào chặn thì sẽ báo đại ý "Apple không thể kiểm tra Tinreng để phát hiện phần mềm độc hại". Cài tiếp hay không là bạn quyết:

1. Bấm **Xong**, đừng bấm Chuyển vào Thùng rác.
2. Mở **Cài đặt hệ thống > Quyền riêng tư & Bảo mật** (System Settings > Privacy & Security), kéo xuống phần Bảo mật.
3. Cạnh tên Tinreng, bấm **Vẫn mở** (Open Anyway), rồi nhập mật khẩu máy. Nút này chỉ có khoảng một tiếng sau lần bị chặn.
4. Quay lại Claude, nhờ hiện câu "Xin chào" lần nữa.

Chỉ làm vậy với file tải từ trang Releases này. Đừng tắt hẳn phần bảo vệ của macOS, và đừng chạy lệnh Terminal nào mà người khác bảo là để "sửa lỗi" Tinreng. Hướng dẫn của Apple: [Mở app an toàn trên máy Mac](https://support.apple.com/vi-vn/102445).

### Tinreng xin quyền gì

Cài xong không phải cấp quyền nào. Dùng tới đâu macOS hỏi tới đó, không cho thì các phần khác vẫn chạy.

| Quyền | Khi nào hỏi | Không cho thì mất gì |
|---|---|---|
| Đọc thư mục Tài liệu, Màn hình nền, Tải về, ổ ngoài | Claude đưa lên thẻ một file nằm ở đó | Thẻ có thể không xem trước được file |
| Ghi màn hình | Bạn bấm nút chụp vùng lần đầu | Chỉ mất nút chụp vùng |

Lên bản mới, macOS có thể hỏi lại các quyền này.

### Để Claude nhớ gọi Tinreng

Claude đôi khi quên. Dán đoạn này vào phần lời dặn chung (Instructions) trong Settings của Claude:

```text
Khi làm xong một việc có thứ đáng xem (ảnh, file, câu trả lời cần biết), hoặc một việc chạy lâu đã xong hay bị hỏng, hãy dùng Tinreng báo lên màn hình Mac của tôi trước khi viết câu trả lời cuối: hien_ket_qua cho ảnh và câu ngắn, hien_danh_sach_file cho file, hien_viec_xong cho việc chạy lâu. Không thấy công cụ thì tìm theo tên. File đang ở cloud thì chép về máy Mac trước. Đừng gọi khi đang hỏi lại, làm dở hay chỉ trò chuyện. Không đưa mật khẩu, mã xác nhận, số tài khoản lên thẻ.
```

### Đoạn chat chạy trên cloud

Tinreng nằm trên máy Mac, nên đoạn chat chạy trên cloud phải nối với máy trước. Mỗi đoạn chat mới nối một lần: nhờ Claude "nối với máy Mac của tôi", rồi bấm đồng ý. Máy phải đang thức và app Claude đang mở.

## Dữ liệu của bạn

Tinreng không có máy chủ, không gửi gì về cho người làm app. 20 kết quả gần nhất lưu trên máy bạn, xóa được bất cứ lúc nào. Chi tiết: [PRIVACY.md](PRIVACY.md).

## Chỗ có thể hỏng

- Nút về đúng đoạn chat dựa vào dạng link của app Claude. Phần này không có trong tài liệu chính thức, Claude cập nhật là có thể hỏng.
- Claude quyết định lúc nào gọi Tinreng, nên có lúc quên.
- Tinreng chưa tự báo bản mới. Muốn biết thì bấm **Watch > Custom > Releases** ở đầu trang này.

## Gỡ

1. Bấm chuột phải vào Tinreng, chọn Thoát.
2. Trong app Claude, vào **Settings > Extensions**, gỡ Tinreng.
3. Muốn xóa hết dữ liệu: trong Finder bấm `⇧⌘G`, dán `~/Library/Application Support/`, xóa thư mục `TrungKetQua`.

## Báo lỗi

Mở [Issues](../../issues/new/choose). Trang này ai cũng đọc được, nên che thông tin riêng trong ảnh chụp trước khi gửi.

## Giấy phép

Dùng thử miễn phí, cả cho việc cá nhân lẫn công việc. Không được bán, đăng lại, sửa rồi phát hành. Mã nguồn không mở. Đầy đủ ở [LICENSE](LICENSE). Phần của bên khác: [THIRD-PARTY.md](THIRD-PARTY.md).

Claude là nhãn hiệu của Anthropic. Mac và macOS là nhãn hiệu của Apple Inc. Chrome là nhãn hiệu của Google LLC. Tinreng không liên kết với các hãng này và không được họ bảo trợ.
