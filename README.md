<p align="center"><img src="anh/tinreng.png" width="112" alt="Mặt của Tinreng: hình tròn đen, hai mắt trắng, sóng tím ở đáy"></p>

<h1 align="center">Tinreng</h1>

<p align="center">
  Giao việc cho Claude xong cứ làm việc khác.<br>
  Có gì Tinreng sẽ nhắc bạn.
</p>

<p align="center">
  <a href="#làm-được-gì">Làm được gì</a> ·
  <a href="#cài">Cài</a> ·
  <a href="#dữ-liệu-của-bạn">Dữ liệu</a> ·
  <a href="#khi-có-gì-không-ổn">Hỏi đáp</a> ·
  <a href="CHANGELOG.md">Các bản</a> ·
  <a href="README.en.md">English</a>
</p>

<p align="center">
  <img src="anh/n-thu.svg" alt="Bản dùng thử">
  <img src="anh/n-may.svg" alt="Mac chip Apple, macOS 13 trở lên">
  <img src="anh/n-phi.svg" alt="Miễn phí">
</p>

<p align="center"><a href="../../releases"><img src="anh/nut-tai.svg" alt="Tải Tinreng cho Mac"></a></p>

<p align="center"><a href="#cài-trên-windows-bản-thử">Dùng Windows? Có bản thử</a></p>

<p align="center"><img src="anh/dau-trang.jpg" width="880" alt="Đang viết trong app ghi chú thì hai ảnh Claude vừa làm xong hiện ở góc phải dưới màn hình, bên dưới là Tinreng"></p>

Tinreng là app nhỏ nằm ở góc màn hình Mac. Claude làm xong, gặp lỗi hay cần bạn trả lời thì Tinreng hiện lên ngay, dù bạn đang ở app nào. Không phải mở lại từng đoạn chat để xem việc nào xong.

> Còn lỗi, còn thay đổi, giao diện có tiếng Việt và tiếng Anh. Tinreng do Coren Solution làm, không phải sản phẩm của Anthropic.

## Làm được gì

<table>
  <tr>
    <td width="50%"><img src="anh/xong.jpg" alt="Thẻ Xong báo cáo tháng 12, có nút Mở báo cáo"></td>
    <td width="50%"><img src="anh/hong.jpg" alt="Thẻ Chưa đưa được web lên mạng, có nút Mở file lỗi"></td>
  </tr>
  <tr>
    <td valign="top"><b>Xong là biết.</b> Thẻ báo việc đã xong kèm nút mở thẳng kết quả. Bạn đang gõ thì thẻ đợi gõ xong mới hiện.</td>
    <td valign="top"><b>Lỗi cũng biết ngay.</b> Việc hỏng hoặc đang chờ bạn thì thẻ ở lại tới khi bạn xem. Thẻ khác tự cất sau 20 giây, đổi được.</td>
  </tr>
  <tr>
    <td width="50%"><img src="anh/gop-y.jpg" alt="Khoanh khung tranh trên ảnh và gõ: Bỏ khung tranh này đi"></td>
    <td width="50%"><img src="anh/gan-day.jpg" alt="Bảng Gần đây có bốn kết quả kèm giờ"></td>
  </tr>
  <tr>
    <td valign="top"><b>Góp ý ngay trên ảnh.</b> Kéo khung quanh chỗ chưa ưng, gõ một câu, bấm gửi. Tinreng mở đúng đoạn chat và dán góp ý kèm vị trí vào ô gõ, bạn bấm Enter là gửi. Không cấp quyền dán hộ thì góp ý vẫn được chép sẵn.</td>
    <td valign="top"><b>Lỡ thì xem lại.</b> Bấm vào Tinreng để mở 20 kết quả gần nhất, hoặc những tài liệu bạn đã nhờ lưu vào Xem sau.</td>
  </tr>
</table>

### Để Claude trình bày (đang thử)

<p align="center"><img src="anh/bang-lon.jpg" width="880" alt="Bảng lớn đang phóng vào màn hình và chiếc đèn trong ảnh, kèm một câu giải thích ở dưới"></p>

Nhờ Claude giải thích hay so sánh hình, Tinreng mở bảng lớn: mỗi phần một câu, nói tới đâu phóng vào chỗ đó. Bạn bấm Tiếp để đi theo nhịp của mình.

### Và những thứ nhỏ hơn

- **Về đúng chỗ:** thẻ có nút mở lại đoạn chat, file, hoặc trang làm ra kết quả.
- **Góp ý trên video:** quét vào chỗ cần sửa, Tinreng ghi lại đúng giây đó kèm hình.
- **Chọn ngay trên thẻ (đang thử):** Claude hỏi A hay B thì bấm luôn trên thẻ.
- **Xem ảnh kỹ hơn:** phóng to, thu nhỏ ngay trong thẻ.
- **Kêu đúng lúc:** cần bạn hoặc bị hỏng thì kêu; có kết quả chỉ kêu khẽ khi bạn rời máy hơn một phút. Micro đang dùng hoặc máy đang khóa thì im. Chỉnh hay tắt ở nút loa.
- **Im khi cần:** đang họp thì tắt thông báo, kết quả vẫn nằm trong Gần đây.
- **Bộ nhớ tạm:** giữ lại những thứ bạn vừa chép để lấy lại. Phần này tắt sẵn, bạn tự bật.

## Cài

Phần này cho Mac. Máy Windows xem [mục riêng](#cài-trên-windows-bản-thử).

Cần có [app Claude cho máy tính](https://claude.com/download), đã đăng nhập.

1. Vào [Releases](../../releases), tải file `Tinreng-….mcpb` mới nhất. File có chữ `Windows` trong tên là cho máy Windows.
2. Mở app Claude, bấm đúp vào file vừa tải, rồi bấm cài.
   Bấm đúp không được thì vào **Settings > Extensions > Advanced settings > Install Extension…** và chọn file.
3. Mở một đoạn chat mới, gửi thử: `Dùng Tinreng hiện câu "Xin chào" lên màn hình.` Claude hỏi quyền dùng công cụ thì cho phép.
4. Tinreng mở ra bằng tiếng Anh. Muốn đổi: bấm chuột phải vào Tinreng, chọn **Language > Tiếng Việt**.

Tinreng chưa được Apple kiểm, vì bản thử này chưa dùng tài khoản nhà phát triển trả phí. Máy nào chặn thì xem mục dưới.

<details>
<summary><b>macOS chặn, báo không kiểm tra được Tinreng</b></summary>

Cài tiếp hay không là bạn quyết.

1. Bấm **Xong**, đừng bấm Chuyển vào Thùng rác.
2. Mở **Cài đặt hệ thống > Quyền riêng tư & Bảo mật** (System Settings > Privacy & Security), kéo xuống phần Bảo mật.
3. Cạnh tên Tinreng, bấm **Vẫn mở** (Open Anyway), rồi nhập mật khẩu máy. Nút này chỉ có khoảng một tiếng sau lần bị chặn.
4. Quay lại Claude, nhờ hiện câu "Xin chào" lần nữa.

Chỉ làm vậy với file tải từ trang Releases này. Đừng tắt hẳn phần bảo vệ của macOS, và đừng chạy lệnh Terminal nào mà người khác bảo là để "sửa lỗi" Tinreng. Hướng dẫn của Apple: [Mở app an toàn trên máy Mac](https://support.apple.com/vi-vn/102445).

</details>

<details>
<summary><b>Cho Tinreng dán góp ý hộ bạn (không bắt buộc)</b></summary>

Không bật thì Tinreng vẫn chép sẵn, bạn bấm `⌘V` để dán. Muốn nó dán hộ thì cho phép nó điều khiển app Claude. Nó chỉ dán, bạn luôn là người bấm Enter.

**macOS 27.3 trở lên**

1. Mở **System Settings > Privacy & Security > System & App Protection Override**.
2. Bấm nút thông tin cạnh Tinreng, thêm **Claude**, chọn **At Any Time**, rồi bấm **Done**.

Chỉ bấm Allow trong hộp hỏi của macOS thì quyền là tạm, hôm sau máy hỏi lại. Đừng chọn **Bypass System Protections**, Tinreng không cần mức đó.

**macOS cũ hơn:** bật Tinreng trong **Privacy & Security > Accessibility**. Cách này chưa thử trên máy cũ.

</details>

<details>
<summary><b>Để Claude nhớ gọi Tinreng</b></summary>

Claude đôi khi quên. Dán đoạn này vào phần lời dặn chung (Instructions) trong Settings của Claude:

```text
Khi làm xong một việc có thứ đáng xem (ảnh, file, câu trả lời cần biết), hoặc một việc chạy lâu đã xong, bị hỏng hay phải chờ tôi mới làm tiếp được, hãy dùng Tinreng báo lên màn hình Mac của tôi trước khi viết câu trả lời cuối: hien_ket_qua cho ảnh và câu ngắn, hien_danh_sach_file cho file, hien_viec_xong cho việc chạy lâu hoặc đang chờ tôi. Không thấy công cụ thì tìm theo tên. File đang ở cloud thì chép về máy Mac trước. Đừng gọi khi chỉ hỏi thêm cho rõ, đang làm dở hay trò chuyện. Không đưa mật khẩu, mã xác nhận, số tài khoản lên thẻ.
```

</details>

<details>
<summary><b>Đoạn chat chạy trên cloud</b></summary>

Tinreng nằm trên máy Mac, nên đoạn chat chạy trên cloud phải nối với máy trước. Mỗi đoạn chat mới nối một lần: nhờ Claude "nối với máy Mac của tôi", rồi bấm đồng ý. Máy phải đang thức và app Claude đang mở.

</details>

### Cài trên Windows (bản thử)

Bản này mới chạy trong một máy ảo Windows 11, **chưa chạy trên máy Windows thật nào**. Cân nhắc trước khi cài trên máy bạn cần để làm việc.

1. Cài [app Claude cho Windows](https://claude.com/download) và đăng nhập.
2. Vào [Releases](../../releases), tải file `Tinreng-Windows-….mcpb`.
3. Trong app Claude, vào **Settings > Extensions > Advanced settings > Install Extension…** rồi chọn file đó. Bấm đúp vào file không có tác dụng trên Windows.
4. Mở một đoạn chat mới, gửi thử: `Dùng Tinreng hiện câu "Xin chào" lên màn hình.`

File chưa có chữ ký số nên Windows có thể cảnh báo hoặc chặn. Cài tiếp hay không là bạn quyết. Chỉ dùng file tải từ trang Releases này, và đừng tắt phần bảo vệ của Windows để cài.

Khác bản Mac: góp ý được chép sẵn, bạn tự bấm `Ctrl+V` để dán. Chưa có Bộ nhớ tạm, chưa khoanh được nút trong Chrome.

## Gỡ

1. Bấm chuột phải vào Tinreng, chọn **Thoát Tinreng** (Quit Tinreng).
2. Trong app Claude, vào **Settings > Extensions**, gỡ Tinreng.
3. Muốn xóa hết dữ liệu: trong Finder bấm `⇧⌘G`, dán `~/Library/Application Support/`, xóa thư mục `TrungKetQua`. Trên Windows, xóa thư mục `.tinreng` trong thư mục người dùng của bạn (`%USERPROFILE%`).

## Dữ liệu của bạn

Tinreng không có máy chủ, không cần tài khoản, không gửi gì về cho người làm app. 20 kết quả gần nhất lưu trên máy bạn, xóa được bất cứ lúc nào. Chi tiết: [PRIVACY.md](PRIVACY.md).

Trên Mac, cài xong không phải cấp quyền nào. Dùng tới đâu macOS hỏi tới đó, không cho thì các phần khác vẫn chạy.

| Quyền | Khi nào hỏi | Không cho thì mất gì |
|---|---|---|
| Đọc thư mục Tài liệu, Màn hình nền, Tải về, ổ ngoài | Claude đưa lên thẻ một file nằm ở đó | Thẻ có thể không xem trước được file. Máy đang hỏi thì thẻ đợi bạn trả lời rồi mới hiện |
| Điều khiển app Claude (Trợ năng) | Bạn gửi góp ý lần đầu | Tinreng không dán hộ được, bạn tự dán bằng `⌘V` |
| Ghi màn hình | Bạn bấm nút chụp vùng lần đầu | Chỉ mất nút chụp vùng |

Không cần dán hộ thì đừng bật quyền điều khiển, nhất là trên macOS cũ hơn 27.3, nơi quyền này áp cho mọi app. Tinreng dùng quyền này làm gì, không làm gì: xem [PRIVACY.md](PRIVACY.md).

Lên bản mới, macOS có thể hỏi lại các quyền này.

## Cần có

- Mac chip Apple (M1 trở lên). Máy Mac Intel chưa chạy được.
- macOS 13 trở lên. Bản thử gần đây đã chạy trên macOS 15, 26 và 27, riêng bản mới nhất chỉ thử trên macOS 27; macOS 13 và 14 chưa thử. Nền kính trong chỉ có từ macOS 26, máy cũ hơn dùng nền mờ.
- Hoặc Windows 11, bản thử. Windows 10 chưa thử.
- App Claude cho máy tính. Chưa dùng được với AI khác.

## Khi có gì không ổn

- **Claude không gọi Tinreng.** Claude tự quyết lúc nào gọi nên có lúc quên. Nhắc thẳng "dùng Tinreng", hoặc dán đoạn lời dặn ở phần Cài.
- **Nút về đoạn chat mở sai chỗ.** Nút này dựa vào dạng link của app Claude, không có trong tài liệu chính thức, Claude cập nhật là có thể hỏng. Gặp thì báo giúp.
- **Gửi góp ý mà Claude không trả lời.** Tinreng chỉ dán vào ô gõ, bạn phải tự bấm Enter. Không chắc đúng đoạn chat thì nó không dán, khi đó bấm `⌘V` rồi gửi.
- **Muốn biết khi có bản mới.** Tinreng chưa tự báo. Bấm **Watch > Custom > Releases** ở đầu trang này.
- **Chỗ khác.** Mở [Issues](../../issues/new/choose). Trang này ai cũng đọc được, nên che thông tin riêng trong ảnh chụp trước khi gửi.

Đang thử, chưa chắc chạy ổn: cả bản Windows, bảng lớn, chọn đáp án ngay trên thẻ, và khoanh nút cần bấm trong Chrome khi Claude làm hộ bạn.

## Giấy phép

Dùng thử miễn phí, cả cho việc cá nhân lẫn công việc. Không được bán, đăng lại, sửa rồi phát hành. Mã nguồn không mở. Đầy đủ ở [LICENSE](LICENSE). Phần của bên khác: [THIRD-PARTY.md](THIRD-PARTY.md).

Hình trên trang này chụp từ giao diện của Tinreng, đặt trên màn máy và dữ liệu mẫu.

Claude là nhãn hiệu của Anthropic. Mac và macOS là nhãn hiệu của Apple Inc. Chrome là nhãn hiệu của Google LLC. Windows là nhãn hiệu của Microsoft. Tinreng không liên kết với các hãng này và không được họ bảo trợ.

<p align="center"><sub>Coren Solution</sub></p>
