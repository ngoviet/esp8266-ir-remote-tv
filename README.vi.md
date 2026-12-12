# ESP8266 IR Remote TV

<!-- readme-axi type=esp32 -->

[English](README.md) · **Tiếng Việt**

Firmware ESPHome biến mạch phát hồng ngoại ESP8266 giá rẻ thành remote TV qua WiFi cho Home Assistant: mỗi nút remote thành một thực thể nút bấm, mắt thu sẵn trên mạch học mã mới từ remote gốc.

<p align="center">
  <img src="docs/mach-esp8266-ir.jpg" width="520" alt="Mạch IR ESP8266MOD: module ESP-12F, LED hồng ngoại trong suốt, mắt thu VS838 màu đen, cổng nguồn USB-C và hàng 6 chân nạp">
</p>

## Tính năng

- Tối đa 14 nút TV thành nút bấm trong Home Assistant: nguồn, tăng/giảm âm, tắt tiếng, bốn phím mũi tên, OK, quay lại, Home, nguồn vào, menu và YouTube.
- Chế độ học: chĩa remote gốc vào mạch, cảm biến "Ma IR vua nhan" (mã vừa nhận) hiện giao thức và mã, log cũng có.
- Gửi mã bất kỳ từ Home Assistant mà không cần nạp lại: action Samsung32 và Pronto trên cả hai mạch, thêm NEC và Sony SIRC trên `tv-tang-1`.
- Trang web ở cổng 80 có đủ các nút, dùng được khi không có Home Assistant.
- Hai cấu hình sẵn cho hai TV (`tv-tang-1`, `tv-tang-2`), chung một sơ đồ chân.
- CI kiểm và biên dịch cả hai cấu hình mỗi lần sửa (ESPHome 2026.7.4).

## Phần cứng

| Bộ phận | Chi tiết |
| --- | --- |
| Module | ESP8266MOD (ESP-12F), flash 4 MB, bo ESPHome `esp12e` |
| Phát IR | LED hồng ngoại trong suốt qua transistor S8050, chân **GPIO4** |
| Thu IR | VS838 (38 kHz), chân **GPIO14**, mức thấp khi có tín hiệu, bật điện trở kéo lên |
| Nguồn | USB-C 5 V |
| Hàng chân nạp | GND · IO0 · TX · RX · 5V · GND (lỗ, chưa hàn header) |

Chân đã dò trên mạch thật: nhãn in cho hai linh kiện IR bị ngược (LED phát lại ghi `IR_RX`), nên tin YAML chứ đừng tin chữ in.

Lần nạp đầu cần bộ chuyển USB-UART 3,3 V. Bộ CP2102 nhiều chế độ (công tắc trượt TTL/RS232/RS485) dùng được khi gạt về TTL:

<p align="center">
  <img src="docs/usb-uart-cp2102.jpg" width="420" alt="Bộ chuyển USB-UART CP2102 có các chân DTR, +5V, 3V3, TXD, RXD và GND">
</p>

| Bộ chuyển | Mạch |
| --- | --- |
| +5V | 5V |
| GND | GND |
| RXD | TX |
| TXD | RX |
| — | IO0 nối GND lúc cấp điện (chế độ nạp) |

## Bắt đầu nhanh

1. Cài ESPHome và tải repo:

   ```bash
   pip install "esphome==2026.7.4"
   git clone https://github.com/ngoviet/esp8266-ir-remote-tv
   cd esp8266-ir-remote-tv/tv-tang-2   # hoặc tv-tang-1
   ```

2. Tạo tệp secrets rồi điền WiFi và các khoá (`api_encryption_key` là 32 byte ngẫu nhiên dạng base64, vd `openssl rand -base64 32`):

   ```bash
   cp secrets.yaml.example secrets.yaml
   ```

3. Sao lưu firmware gốc trước lần nạp đầu (nối dây bộ chuyển, giữ IO0 xuống GND rồi mới cắm bộ chuyển vào máy):

   ```bash
   esptool --port COM7 read-flash 0 0x400000 backup/original-4MB.bin
   ```

4. Nạp qua cổng serial một lần, từ đó về sau nạp qua WiFi:

   ```bash
   esphome run remote-tv.yaml --device COM7            # lần đầu, qua USB-UART
   esphome run remote-tv.yaml --device 192.168.1.50    # các lần sau, OTA theo IP
   ```

   Thay `COM7` bằng cổng của mình (`/dev/ttyUSB0` trên Linux) và IP bằng địa chỉ của mạch. Trả mạch về nguyên trạng: `esptool --port COM7 write-flash 0x0 backup/original-4MB.bin`.

## Home Assistant

Home Assistant tự phát hiện mạch qua tích hợp ESPHome; khi được hỏi thì nhập `api_encryption_key`. Sau đó có:

- `button.*` cho từng nút (vd `button.remote_tv_nguon` là nút nguồn của `tv-tang-2`).
- `sensor.*_wifi` độ mạnh sóng, `sensor.*_ip` địa chỉ IP và `sensor.*_ma_ir_vua_nhan` mã vừa nhận.
- Action gửi mã chưa có nút:

```yaml
action: esphome.remote_tv_gui_samsung     # remote_tv_t1_gui_samsung trên tv-tang-1
data:
  code: "0x707030CF"                      # dạng chuỗi để mã 32-bit không tràn số
```

`tv-tang-1` có thêm `esphome.remote_tv_t1_gui_nec` (`address`, `command`) và `esphome.remote_tv_t1_gui_sony` (`data`, `nbits`); cả hai mạch có `gui_pronto` (`data: "0000 006D ..."`).

## Cấu hình

### Đổi tên và mật khẩu

`substitutions:` đầu mỗi YAML đặt `name` và `friendly_name` của thiết bị. Mật khẩu chỉ nằm trong `secrets.yaml` (git bỏ qua): `wifi_ssid`, `wifi_password`, `api_encryption_key`, `ota_password`, `ap_password`. Không vào được WiFi thì mạch phát điểm truy cập dự phòng `<name>-ap` kèm trang cấu hình.

### Bảng mã IR

Cả hai TV trong repo này nhận mã Samsung32 địa chỉ `0x70`, dù TV tầng 1 (`tv-tang-1`) là Android/Google TV:

| Nút | Mã | Nút | Mã |
| --- | --- | --- | --- |
| Nguồn | `0x707030CF` | OK | `0x7070629D` |
| Tăng âm | `0x707028D7` | Quay lại | `0x707026D9` |
| Giảm âm | `0x7070A857` | Home | `0x70701EE1` |
| Tắt tiếng | `0x7070B04F` | Nguồn vào | `0x7070F00F` |
| Lên / Xuống | `0x707042BD` / `0x7070C23D` | YouTube | `0x707007F8` |
| Trái / Phải | `0x707022DD` / `0x7070A25D` | Menu (`tv-tang-2`) | `0x70708877` |

### Học thêm nút

1. Mở `http://<IP của mạch>/` hoặc xem log (`esphome logs remote-tv.yaml`).
2. Chĩa remote gốc vào mắt thu, bấm **từng nút một**, mỗi nút 2–3 lần.
3. Khi mã trong ô "Ma IR vua nhan" lặp lại giống nhau, thêm một dòng dưới `button:` theo đúng giao thức:

   ```yaml
   - { platform: template, name: "Netflix", icon: mdi:netflix, on_press: [ remote_transmitter.transmit_samsung: { data: 0x7070XXXX } ] }
   ```

Ô cảm biến không đổi và log chỉ có dữ liệu thô thì thêm `pronto` vào `dump:` trong `remote_receiver`, chép chuỗi Pronto trong log rồi gửi bằng `gui_pronto` hoặc `remote_transmitter.transmit_pronto`.

## Xử lý sự cố

- **esptool báo "No serial data received".** Thử bộ chuyển trước: nối TXD với RXD, gõ chữ phải thấy quay về. Công tắc chế độ lệch chỗ thì đèn TX vẫn nháy nhưng chân TXD không phát gì.
- **Mạch không vào chế độ nạp.** Tắt bật nguồn bằng cách rút cả bộ chuyển khỏi máy tính. Rút riêng dây 5V không đủ: TXD lúc rảnh ở 3,3 V nuôi ngược ESP qua chân RX, chip không khởi động lại nên không đọc lại IO0. Dấu hiệu: log ở 74880 baud chỉ lặp `Fatal exception`, không có dòng `ets Jan 8 ... boot mode`.
- **Sau `read-flash`, lệnh esptool kế tiếp không kết nối được.** Có `--after no-reset` thì stub vẫn chạy ở baud cũ: chạy tiếp bằng `--before no-reset-no-sync` cùng baud.
- **Windows báo "A device attached to the system is not functioning".** Driver CP210x treo sau hàng trăm lần mở cổng liên tục; rút ra cắm lại bộ chuyển.
- **Nút đã học lại ra lệnh khác.** Học nhiều nút trong một lượt mà sót một lần bấm thì mọi mã phía sau trượt một vị trí. Học lại từng nút nghi ngờ một.
- **TV không phản hồi.** LED cần nhìn thẳng tới mắt nhận của TV; thử nút trên trang web trước, rồi mới thử từ Home Assistant.

## Cấu trúc dự án

```
tv-tang-1/remote-tv-t1.yaml      TV tầng 1 (Android/Google TV): 13 nút, action gửi NEC/Samsung/Sony/Pronto, bật mọi bộ giải mã phổ biến
tv-tang-2/remote-tv.yaml         TV tầng 2: 14 nút, action gửi Samsung/Pronto
tv-tang-*/secrets.yaml.example   các khoá cần chép sang secrets.yaml
docs/                            ảnh mạch và bộ chuyển (đã xoá EXIF)
.github/workflows/esphome.yml    CI: esphome config + compile cho cả hai cấu hình
.github/scripts/secrets_gia.py   CI: tạo secrets.yaml giả theo khoá trong tệp mẫu
```

<!-- support:start -->
## Ủng hộ dự án

<p align="center">
  <img src="https://raw.githubusercontent.com/ngoviet/.github/main/assets/support/banner-v2.svg" width="560" alt="Built and maintained by one person in Việt Nam">
</p>

<p align="center">Một người Việt tự xây dựng và duy trì, miễn phí và mã nguồn mở. Sự ủng hộ của bạn giúp hỗ trợ thêm thiết bị, sửa lỗi nhanh hơn và ra bản mới đều đặn.</p>

<p align="center">
  <a href="https://buymeacoffee.com/ngoviet"><img src="https://raw.githubusercontent.com/ngoviet/.github/main/assets/support/btn-coffee.svg" height="56" alt="Buy me a coffee"></a>
  &nbsp;
  <a href="https://github.com/sponsors/ngoviet"><img src="https://raw.githubusercontent.com/ngoviet/.github/main/assets/support/btn-sponsors.svg" height="56" alt="GitHub Sponsors"></a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/ngoviet/.github/main/assets/support/vietqr-card.svg" width="300" alt="VietQR — MB Bank — NGO DUC VIET — 911051212">
  &nbsp;
  <img src="https://raw.githubusercontent.com/ngoviet/.github/main/assets/support/crypto-card.svg" width="300" alt="Crypto — BNB Smart Chain (BEP20) — 0xcbf0402b232cb24b4d998f09a4884f87b5f74750">
</p>

<p align="center"><b>Ví tiền mã hoá, chỉ gửi qua mạng BNB Smart Chain (BEP20):</b><br><code>0xcbf0402b232cb24b4d998f09a4884f87b5f74750</code></p>

<p align="center">🇻🇳 VietQR: quét bằng app ngân hàng bất kỳ, nội dung <code>Ung ho esp8266-ir-remote-tv</code>. Cảm ơn bạn đã giúp dự án tiếp tục phát triển!</p>
<!-- support:end -->

## Giấy phép

[MIT](LICENSE) © Ngô Đức Việt
