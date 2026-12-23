# HC-SR501 PIR 人體感測系列

HC-SR501 PIR 人體感測系列程式：
- `HC-SR501_1`：基本版，PIR 偵測（GPIO 27），30 秒無移動提醒
- `HC-SR501_2`：蜂鳴器版（PIR GPIO 27、蜂鳴器 GPIO 26）
- `HC-SR501_3`：WiFi + MQTT 版
- `HC-SR501_TFT-1`：TFT 顯示版（ST7735，PIR + 蜂鳴器 + 顯示）

Wi-Fi 名稱與密碼已改為 `YOUR_WIFI_SSID` / `YOUR_WIFI_PASSWORD` 預留位置，燒錄前請自行填入。

## 使用方式

1. 用 Arduino IDE 開啟對應資料夾內的 `.ino` 檔。
2. 開發板選 ESP32 Dev Module，選對 COM 埠後上傳燒錄。
3. 需要 Wi-Fi／MQTT 的版本，燒錄前先把程式中的 `YOUR_WIFI_SSID` / `YOUR_WIFI_PASSWORD` 改成自己的網路資訊（請勿把真實帳密提交到公開 repo）。
4. 開啟序列埠監控視窗確認感測器輸出與連線狀態。
