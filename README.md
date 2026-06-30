# LÃO BTC SPOT GRID CONTROL APP V1

**Sống trong vùng. Rút lãi đổi BTC. Lệch vùng thì dịch, không cố chấp.**

Đây là mini app PWA tĩnh giúp lão điều khiển thủ công bot **OKX BTC/USDT Spot Grid**. App không đặt lệnh, không kết nối tài khoản, không dùng private API và không yêu cầu API key.

## 1. App dùng để làm gì?

App giúp lão mở lên và trả lời nhanh:

- BTC/USDT hiện đang bao nhiêu.
- Cấu hình Spot Grid nào đang phù hợp nhất.
- Cấu hình đạt bao nhiêu % so với cấu hình hoàn hảo.
- Bot nên KEEP, WATCH hay SHIFT vùng.
- Nếu có lãi lưới thì rút bao nhiêu để convert thêm BTC.

Triết lý: bot lưới không phải máy in tiền. Bot lưới là công cụ thu dao động. Mục tiêu cuối là gom thêm BTC, không phải khoe PNL ngắn hạn.

## 2. Cách chạy local

Cách đơn giản nhất:

```bash
mở file index.html bằng trình duyệt
```

Cách chạy bằng local server nếu muốn service worker hoạt động chuẩn hơn:

```bash
python -m http.server 8080
```

Sau đó mở:

```text
http://localhost:8080
```

## 3. Cách test

Cần Node.js để chạy validator:

```bash
npm run check
npm run validate
```

Validator kiểm tra file bắt buộc, manifest, service worker cache version, root app, localStorage keys, placeholder, và các dấu hiệu không nên có trong release.

## 4. Cách deploy Vercel

Vì đây là app tĩnh, chỉ cần push toàn bộ source lên GitHub rồi import repo vào Vercel.

Lệnh mẫu:

```bash
npm run validate
git add .
git commit -m "Release V1.0.0 Static PWA"
git push origin main
```

Trên Vercel:

- Framework Preset: Other
- Build Command: để trống
- Output Directory: để trống hoặc `.`

## 5. Cách deploy GitHub Pages

1. Push source lên GitHub.
2. Vào Settings → Pages.
3. Chọn Deploy from branch.
4. Chọn branch `main`, folder `/root`.
5. Save.

## 6. Cách cài PWA lên điện thoại

### iPhone / Safari

1. Mở link app bằng Safari.
2. Bấm nút Share.
3. Chọn **Add to Home Screen**.
4. Đặt tên app và xác nhận.

### Android / Chrome hoặc Brave

1. Mở link app.
2. Bấm menu ba chấm.
3. Chọn **Install app** hoặc **Add to Home screen**.

## 7. Ba cấp cấu hình

### Cấp 1 — An toàn / Ít chỉnh

**LÃO BTC GRID SAFE — 42K–78K — 500U — A10**

- Pair: BTC/USDT
- Bot type: Spot Grid
- Capital: 500 USDT
- Lower: 42,000 USDT
- Upper: 78,000 USDT
- Grid: 10
- Mode: Arithmetic / Số học
- Mục tiêu: sống dai, ít chỉnh, phù hợp để lâu.

### Cấp 2 — Cân bằng / Khuyến nghị chính

**LÃO BTC GRID ACTIVE HARVEST — 48K–70K — 500U — G18**

- Pair: BTC/USDT
- Bot type: Spot Grid
- Capital: 500 USDT
- Lower: 48,000 USDT
- Upper: 70,000 USDT
- Grid: 18
- Mode: Geometric / Hình học
- Mục tiêu: khớp đều hơn, vẫn còn biên an toàn.

### Cấp 3 — Active / Khớp nhiều

**LÃO BTC GRID ACTIVE PLUS — 50K–75K — 500U — G20**

- Pair: BTC/USDT
- Bot type: Spot Grid
- Capital: 500 USDT
- Lower: 50,000 USDT
- Upper: 75,000 USDT
- Grid: 20
- Mode: Geometric / Hình học
- Mục tiêu: tăng tần suất khớp lệnh, cần theo dõi thường xuyên hơn.

## 8. Giải thích % so với cấu hình hoàn hảo

App chấm điểm 0–100 dựa trên:

- Vị trí giá trong vùng.
- Độ rộng vùng sống sót.
- Độ dày grid.
- An toàn phí.
- Vốn mỗi grid.
- Mức phù hợp với mục tiêu tích sản BTC.

Màu điểm:

- 85–100%: Rất phù hợp.
- 70–84%: Có thể dùng.
- 55–69%: Chỉ nên theo dõi / paper.
- Dưới 55%: Không ưu tiên.

## 9. Giải thích KEEP / WATCH / SHIFT

- **KEEP**: Giá nằm trong vùng vận hành tốt, chưa cần chỉnh.
- **WATCH DOWN**: Giá gần phần dưới vùng, cần theo dõi yếu tố phá đáy.
- **SHIFT DOWN**: Giá dưới vùng, chuẩn bị dịch vùng xuống nếu đóng ngày xác nhận hoặc nằm dưới vùng 2–3 ngày.
- **WATCH UP**: Giá gần phần trên vùng, cần theo dõi yếu tố vượt đỉnh.
- **SHIFT UP**: Giá trên vùng, chuẩn bị dịch vùng lên nếu đóng ngày xác nhận hoặc nằm trên vùng 2–3 ngày.
- **OUT OF RANGE**: Giá đã lệch xa khỏi vùng. Không mở mới theo cấu hình đó; chỉ xem xét vùng mới sau khi tự kiểm tra nến ngày và bối cảnh thị trường.

## 10. Backup / Restore dữ liệu

App lưu dữ liệu bằng localStorage:

- Giá BTC gần nhất.
- Cấu hình đề xuất gần nhất.
- Net grid profit.
- Tỷ lệ convert BTC.
- Ghi chú cá nhân.
- Lịch sử giá ngắn.

Trong app có nút:

- Export JSON
- Import JSON
- Reset dữ liệu có xác nhận

## 11. Giới hạn của app

- Không dự đoán tương lai.
- Không tính được trạng thái đóng nến ngày thực tế nếu lão không tự kiểm tra.
- Không đọc tài khoản OKX.
- Không biết bot thật đang chạy cấu hình nào.
- Không có cảnh báo realtime.
- Không thay thế quản trị vốn cá nhân.

## 12. Cảnh báo bắt buộc

Không all-in. Không futures. Không leverage. Không coi bot là thu nhập chắc chắn. Không giấu phí. Không chạy cấu hình chỉ vì muốn gỡ lỗ.

**Sống trong vùng. Rút lãi đổi BTC. Lệch vùng thì dịch, không cố chấp.**
"# btcluoi" 
