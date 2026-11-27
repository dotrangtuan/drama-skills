# Phát hành mã nguồn (Source release)

Kho lưu trữ này phát hành gói lưu trữ mã nguồn được theo dõi thông qua các cơ chế kiểm soát phát hành mã nguồn dùng chung của ZenStory đã qua rà soát. Một tag ổn định gắn kết mã nguồn đã rà soát, kết quả CI tại đúng commit đó và các tài sản phát hành công khai.

## Quy ước (Contract)

- `.release/policy.json` gắn chặt với mã nguồn và khai báo file phiên bản (`VERSION`),
  changelog có ghi ngày, danh sách chính xác các file được cài đặt, các mục loại trừ và các job CI chính xác trên `main`.
- Các Pull Request chạy bước kiểm tra hợp đồng/lưu trữ ở chế độ chỉ đọc.
- `workflow_dispatch` chỉ được phép chạy trên `main` và không bao giờ phát hành bản chính thức. Nó cũng
  chứng minh các job CI được cấu hình đã chạy trên đúng commit `main` đó.
- Chỉ khi đẩy một tag ổn định `vX.Y.Z` có phiên bản và tiêu đề changelog khớp nhau thì mới có thể
  phát hành. Commit gắn tag phải nằm trên nhánh `main` được bảo vệ với CI thành công tại đúng SHA đó.
  Tài sản phát hành chỉ thêm mới (append-only); nếu trùng tên mà byte không khớp thì báo lỗi chứ không ghi đè.
- Sau khi tài sản mã nguồn trên GitHub vượt qua bước xác minh byte ẩn danh, một job riêng biệt
  sẽ kích hoạt workflow ClawHub hiện có với đúng tag và mã nguồn SHA 40 ký tự. `CLAWHUB_QUEUED` nghĩa là lệnh điều phối đã được tiếp nhận, chưa phải đã xuất bản hay quét sạch.

## Quy trình phát hành

1. Cập nhật `VERSION` và thêm tiêu đề changelog có ghi ngày.
2. Merge thông qua các bước kiểm tra sản phẩm và kiểm kê ClawHub hiện có.
3. Chạy thủ công **Source release** trên `main` dưới dạng chạy thử không phát hành (nonpublishing dry-run).
4. Tạo tag ổn định đã rà soát từ đúng commit `main` xanh đó và đẩy lên.
5. Kiểm tra riêng biệt manifest phát hành mã nguồn, kết quả xác minh tài sản ẩn danh và
   báo cáo kiểm toán ClawHub. Không bao giờ suy diễn ClawHub đã thành công chỉ từ job điều phối.

## Chạy lại an toàn và xử lý lỗi

Chỉ chạy lại cùng một lượt workflow sau khi đã chẩn đoán kênh bị lỗi. Một tài sản đã tải lên trước đó chỉ được chấp nhận khi byte công khai của nó khớp với cùng ứng viên; không có workflow nào xóa, thay thế hoặc dùng `--clobber` lên tài sản phát hành. Lỗi API/xác thực/mạng của GitHub là một lần thất bại, không phải bằng chứng cho thấy tài sản không tồn tại. Lệnh bàn giao ClawHub có thể được điều phối lại cho cùng một tag/mã nguồn chính xác, trong khi các cổng kiểm tra hiện có về quyền sở hữu, bản quyền, phiên bản/hash, quét mã và kiểm toán ẩn danh vẫn giữ nguyên hiệu lực quyết định.

Lệnh gọi hiện tại ghim bộ kiểm soát mã nguồn dùng chung ở `d098c09a27f8fe58ccf3a13a894ecc3804747b7c`.
Khi nâng cấp bộ kiểm soát, hãy đổi đồng loạt cả bốn tham chiếu và vượt qua bước kiểm tra tính nhất quán ghim phát hành mã nguồn trước khi merge. Mã ghim trình ghi ClawHub riêng biệt không đổi và vẫn được rà soát độc lập.
