# 🎰 Auto Spin Bot (Telegram + Flask)

Bot quay số tự động có dashboard web theo dõi kết quả và gửi cảnh báo về Telegram.

## 🔧 Chức năng chính
- Quay tự động theo API được cấu hình.
- Dashboard hiển thị 100 lượt quay gần nhất.
- Gửi cảnh báo khi có chuỗi thắng/thua.
- Gửi log lỗi về Telegram (nếu cấu hình).
- Dễ dàng deploy lên Heroku miễn phí.

## ⚙️ Cấu hình
Cập nhật file `config.json`:

```json
{
  "api_url": "https://your-api/spin",
  "token": "api_token_here",
  "bet_amount": 1,
  "lines": 5,
  "sleep_time_min": 1.5,
  "sleep_time_max": 3.0,
  "alert_streak": 5,
  "telegram_token": "123456:ABCDEF...",
  "telegram_chat_id": "123456789"
}
