# Native session identity hotfix — preview.16

Claude Code mới có thể từ chối tiếp tục hội thoại khi account/organization thay đổi. Đồng bộ credential thành công không chứng minh native chấp nhận request tiếp theo.

## Hành vi

- Mặc định giữ account của tiến trình đã mở, vẫn cập nhật token mới của cùng account. Quota routing vẫn chọn account cho phiên mới.
- Agent, thao tác đổi thủ công, recovery và đồng bộ định kỳ cùng chịu chốt danh tính. Không thêm hook chặn prompt.
- Với `--resume <UUID>` / `-r <UUID>`, đọc bản ghi native `session-owner` và đối chiếu cả accountUUID/organizationUUID để khôi phục account gốc trước khi chạy. Không sửa transcript.
- Nếu không có bản ghi owner, không đoán account; kiểm tra native của Claude vẫn áp dụng. Chưa tự giải account cho tên phiên, picker hoặc `--continue`. Các bản sao owner mâu thuẫn bị từ chối.

## Đổi account trong phiên

[Changelog chính thức của Claude](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) công bố cờ `--allow-account-switch`. CC Auto kiểm tra `--help` của đúng executable trước khi thêm cờ. Bản không hỗ trợ giữ account hiện tại. Không đặt biến tắt dialog toàn cục.

Chọn rõ các profile được phép nhận lịch sử, ví dụ:

```sh
cc-account session-routing allow --profiles work,personal --acknowledge-history-transfer
cc-account session-routing status
```

Lịch sử trước đó có thể được gửi dưới account đích và quản trị viên organization đó có thể đọc được. Lệnh trên ghi xác nhận theo phạm vi profile và áp dụng cho tiến trình quản lý mới. Nâng cấp không tự bật. Cờ native người dùng truyền trực tiếp được giữ nguyên, áp dụng pool của tiến trình đó.

```sh
cc-account session-routing disable
```

Thu hồi chính sách ngăn các lần đổi tiếp theo của tiến trình dùng chính sách này. Tiến trình được chạy trực tiếp với cờ native riêng không dùng chính sách chung.

## Cập nhật Ubuntu

```sh
sudo apt update
sudo apt install --only-upgrade cc-auto-desktop
/usr/lib/cc-auto-desktop/cc-auto install --root "$HOME/.claude-accounts" --source /usr/lib/cc-auto-desktop --system-package
cc-account --version
```

Chạy setup bằng user thường, rồi mở lại tiến trình VS Code/terminal một lần và tiếp tục hội thoại cũ. Giữ profiles và lịch sử. Nếu cài CLI 1.5.3 song song, setup trên đưa helper Desktop mới vào `~/.local/bin`.

## Giới hạn kiểm chứng

Có kiểm thử wrapper với tiến trình giả lập: mặc định A→A, xác nhận A→B, token cùng account đổi vẫn được đồng bộ và PID con giữ nguyên. Kiểm thử phạm vi/thu hồi xác nhận, khôi phục đúng account+organization, transcript không đổi.

Probe native dùng accountUUID/organizationUUID khác nhau và provider giả, không quota thật. Mock chưa tái hiện gate rollout trên dịch vụ thật. Không tuyên bố mọi phiên production đã được sửa, không tự fork/replay lịch sử. Token đã bị nhà cung cấp thu hồi vẫn cần đăng nhập lại. Local proxy chưa được triển khai trong hotfix này.
