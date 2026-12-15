# Hotfix 2.0.0-preview.17

Khôi phục tự động chuyển tài khoản cho các tiến trình Claude Code được CC Auto quản lý, qua cơ chế native `--allow-account-switch`. Không proxy, không sửa transcript/thinking và không thêm UserPromptSubmit hook.

## Hành vi

- Mặc định tự động dùng pool tài khoản đã cấu hình; giữ nguyên lựa chọn tắt hoặc giới hạn pool đã lưu. `cc-account session-routing auto` bật lại chế độ tự động cho các tiến trình quản lý mới.
- Chuyển tài khoản tại ranh giới request an toàn. Khi native báo lỗi quota/auth, StopFailure asyncRewake chuẩn bị tài khoản thay thế rồi đánh thức native tiếp tục; tối đa hai lần phục hồi cho một lượt. Không yêu cầu người dùng gõ continue hay mở lại bằng --resume sau mỗi lần swap. Thông báo lỗi đầu tiên vẫn có thể hiện trước khi phục hồi.
- Tôn trọng pin, pause, pool được phép và thao tác Interrupt/cancel; không lặp vô hạn khi hết tài khoản phù hợp.
- Đồng bộ token đã được native refresh trước khi tái sử dụng refresh token cũ. macOS đồng bộ Keychain cùng credential cache riêng của tiến trình để native nhận thay đổi. Cache có quyền 0600 và được xóa khi tiến trình thoát bình thường; crash có thể để lại trạng thái riêng phục vụ recovery. Profile Keychain chuẩn không bị tự động chuyển thành file plaintext.
- Giữ profile, lịch sử, quota policy, warm-up và tính năng GUI hiện có. Chuyển sang account khác có thể gửi lịch sử hội thoại đến organization của account đó.

## Cập nhật Ubuntu

```sh
sudo apt update
sudo apt install --only-upgrade cc-auto-desktop
/usr/lib/cc-auto-desktop/cc-auto install --root "$HOME/.claude-accounts" --source /usr/lib/cc-auto-desktop --system-package
"$HOME/.local/bin/cc-account" session-routing auto
"$HOME/.local/bin/cc-account" --version
```

Chạy setup bằng user thường. Reload Window của VS Code và mở terminal mới một lần sau nâng cấp để thay helper đang chạy. Không cần làm lại sau mỗi lần route. Có thể nạp shell hiện tại bằng `source ~/.config/claude-accounts/accounts.sh`.

## macOS

```sh
brew update
brew upgrade --cask cuongnguyengit/tap/cc-auto-desktop@preview
```

Mở CC Auto, cập nhật integrations rồi mở lại tiến trình đang dùng. App được ad-hoc signed, chưa Apple notarization.

## Kiểm chứng và giới hạn

Source sản phẩm: `ef1ab00d867d1feb0bc7c37910e25bbd60c37453`. Windows/Linux tests và Linux race tests; Debian cài đặt, GUI, single-instance; macOS Intel/Apple Silicon native builds, signatures, GUI lifecycle và native Claude 2.1.347 probes. Probe dùng provider giả kiểm tra 429, auth failure, cancel, hết pool, resume mất account gốc, tool chỉ thực thi một lần và token rotation. Linux có kiểm tra PTY thật.

API thật được thử trên Windows với Haiku/Sonnet: đổi account và organization, giữ nguyên session, có thinking và mở lại session thành công. Đây không phải kiểm chứng trực tiếp phiên Ubuntu của người dùng. Không thể tự phục hồi nếu tất cả account đều hết quota, credential bị thu hồi hoặc provider từ chối request vì nguyên nhân khác. Native cũ không có cờ hỗ trợ tiếp tục dùng chế độ bảo vệ danh tính.

Changelog native: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
Hook native: https://code.claude.com/docs/en/hooks
