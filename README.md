# ClearMac

Script shell đơn giản giúp dọn dẹp bộ nhớ đệm (Cache) của người dùng và làm trống Thùng rác (Trash) trên macOS trực tiếp qua Terminal.

## Tính năng
- Hiển thị dung lượng bộ nhớ đệm, thùng rác và dung lượng ổ đĩa trống trước khi dọn.
- Xóa các tệp/thư mục trong `~/Library/Caches`.
- Hỏi xác nhận (`y/n`) trước khi xóa vĩnh viễn nội dung trong `~/.Trash`.
- Thống kê tổng dung lượng đã giải phóng sau khi hoàn tất.

## Cách sử dụng

Mở **Terminal** trên macOS và chạy lệnh sau:

```zsh
curl -fsSL "[https://raw.githubusercontent.com/anhduytan2000-netizen/clearmac/main/code](https://raw.githubusercontent.com/anhduytan2000-netizen/clearmac/main/code)" | zsh
