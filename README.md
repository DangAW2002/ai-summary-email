# Email AI Summary & Automation Workflow

Hệ thống tự động hóa tóm tắt email bằng AI khi có thư mới đến. Quy trình tự động phân tích nội dung email bằng DeepSeek AI, phân loại mức độ ưu tiên, trích xuất các hành động cần thực hiện (action items), lưu trữ thông tin vào Google Sheets và gửi thông báo tức thời qua Telegram Bot.

---

## 📺 Video Demo

[Xem Video Hướng dẫn & Demo tại Google Drive](https://drive.google.com/file/d/1JFIrl3j66b-tKNGmZ_XC0Q4_ASlxBAx5/view?usp=sharing)

---

## 📌 Các tính năng cốt lõi

- **Nhận email tự động:** Sử dụng Mailhook làm cổng kết nối nhận thông tin email mới gửi đến (Subject, Body, Sender, CC/To, Attachments...).
- **Phân tích thông minh bằng AI (DeepSeek v4 Flash):** 
  - Tạo bản tóm tắt (Summary) súc tích bằng tiếng Việt (1-3 câu).
  - Phân loại mức độ ưu tiên (`URGENT`, `HIGH`, `MEDIUM`, `LOW`) kèm theo lý do cụ thể.
  - Trích xuất danh sách công việc cần làm (`action_items` gồm: nhiệm vụ, người chịu trách nhiệm, thời hạn).
  - Trích xuất thông tin quan trọng (`key_information`).
  - Xác định email có cần phản hồi hay không (`requires_reply`).
- **Lưu trữ dữ liệu tự động:** Ghi chép toàn bộ thông tin gốc của email kèm kết quả phân tích từ AI vào Google Sheets.
- **Thông báo tức thời:** Gửi báo cáo tóm tắt định dạng đẹp mắt đến Telegram Channel/Group/Chat ID của người dùng.

---

## 🏗️ Sơ đồ thiết kế hệ thống (Workflow Architecture)

```mermaid
graph TD
    A[Email mới gửi đến] -->|Trigger Webhook| B(Mailhook: gateway:CustomMailHook)
    B -->|Trích xuất thông tin gốc| C(DeepSeek AI: createAChatCompletion)
    C -->|Sinh JSON kết quả| D(JSON Parser: ParseJSON)
    D -->|Thông tin đã cấu trúc| E(Google Sheets: addRow)
    D -->|Thông tin đã cấu trúc| F(Telegram: SendReplyMessage)
    
    style A fill:#f9f,stroke:#333,stroke-width:2px
    style B fill:#bbf,stroke:#333,stroke-width:2px
    style C fill:#bfb,stroke:#333,stroke-width:2px
    style D fill:#fbb,stroke:#333,stroke-width:2px
    style E fill:#ff9,stroke:#333,stroke-width:2px
    style F fill:#9ff,stroke:#333,stroke-width:2px
```

---

## 🛠️ Hướng dẫn cài đặt & Cấu hình

Để chạy được workflow này, bạn cần có tài khoản và cấu hình các dịch vụ sau trên **Make.com**:

### Bước 1: Import Blueprint vào Make.com
1. Tạo một Scenario mới trên Make.com.
2. Click vào biểu tượng **3 chấm (More)** ở thanh công cụ phía dưới màn hình và chọn **Import Blueprint**.
3. Chọn file [Email AI Summary to Google Sheets.blueprint.json](file:///d:/Users/Dang/VSF/projects/ai-summary-email/Email%20AI%20Summary%20to%20Google%20Sheets.blueprint.json) từ máy tính của bạn.

### Bước 2: Cấu hình các Node & Connection

1. **Mailhook (Node ID 21):**
   - Tạo mới một Mailhook. Hệ thống sẽ cấp cho bạn một địa chỉ email dạng `@make.com` (ví dụ: `your-username@eu2.make.com`).
   - Hãy cấu hình chuyển hướng email (Auto-forward) từ hộp thư chính của bạn (Gmail, Outlook...) về địa chỉ email này để nhận thư mới tự động.

2. **DeepSeek AI (Node ID 28):**
   - Cấu hình Connection với DeepSeek AI bằng cách nhập API Key của bạn.
   - Model đang sử dụng: `deepseek-v4-flash`.
   - Output format được cố định là `JSON Object` thông qua System Prompt.

3. **JSON Parser (Node ID 34):**
   - Đọc dữ liệu thô `{{28.result}}` từ DeepSeek và chuyển thành các biến có cấu trúc.

4. **Google Sheets (Node ID 4):**
   - Kết nối với tài khoản Google Drive/Google Sheets của bạn.
   - Chọn Spreadsheet đích và Trang tính của bạn.
   - Cấu hình các cột tương ứng theo schema bên dưới.

5. **Telegram Bot (Node ID 45):**
   - Cấu hình Connection bằng Telegram Bot Token của bạn (tạo thông qua `@BotFather`).
   - Nhập `Chat ID` nơi bạn muốn nhận tin nhắn (có thể lấy bằng `@userinfobot` hoặc lấy ID của group/channel).

---

## 📊 Schema Bảng tính Google Sheets

Trang tính Google Sheets của bạn cần được tạo trước với thứ tự các cột như sau:

| Cột | Tên trường | Mô tả dữ liệu |
| :---: | :--- | :--- |
| **A** | Date | Thời gian nhận email |
| **B** | Subject | Tiêu đề email |
| **C** | Body Text | Nội dung email (dạng văn bản thuần) |
| **D** | From Name | Tên người gửi |
| **E** | From Email | Địa chỉ email người gửi |
| **F** | To Name | Tên người nhận |
| **G** | To Email | Địa chỉ email người nhận |
| **H** | Content Type | Định dạng file đính kèm |
| **I** | File Name | Tên file đính kèm |
| **J** | File Size | Kích thước file đính kèm |
| **K** | Content ID | ID nội dung đính kèm |
| **L** | Attachment Data | Dữ liệu nhị phân file đính kèm |
| **M** | AI Raw JSON | Kết quả thô dạng JSON từ AI |
| **N** | AI Summary | Tóm tắt email từ AI |
| **O** | AI Priority | Độ ưu tiên (`URGENT`/`HIGH`/`MEDIUM`/`LOW`) |
| **P** | Priority Reason | Lý do phân loại độ ưu tiên |
| **Q** | Requires Reply | Cần phản hồi hay không (`true`/`false`) |
| **R** | Action Items | Danh sách đầu việc cần thực hiện |
| **S** | Key Information | Danh sách thông tin quan trọng khác |

---

## 📨 Định dạng thông báo Telegram

Khi có email mới, Telegram Bot sẽ gửi một tin nhắn có cấu trúc dễ đọc như sau:

```text
📧 EMAIL MỚI ĐÃ ĐƯỢC AI PHÂN TÍCH

👤 Người gửi: Nguyễn Văn A
📩 Email: nguyenvana@example.com
📝 Tiêu đề: Cập nhật tiến độ dự án VSF và kế hoạch tuần tới
🕒 Thời gian: 17/07/2026 23:15

━━━━━━━━━━━━━━━━━━

📌 TÓM TẮT
Email báo cáo tiến độ tuần này của dự án VSF. Đã hoàn thành cấu hình workflow trên Make.com nhưng đang gặp lỗi kết nối với Google Sheets do hết hạn token.

🚦 MỨC ĐỘ ƯU TIÊN: HIGH
💡 Lý do: Có lỗi kết nối cần khắc phục ngay để tránh gián đoạn dữ liệu và kế hoạch kiểm thử vào đầu tuần tới.

✅ CÔNG VIỆC CẦN THỰC HIỆN
• Nhiệm vụ: Renew Google Sheets Token | Người thực hiện: AW Dang | Thời hạn: 2026-07-18
• Nhiệm vụ: Chạy kiểm thử lại workflow | Người thực hiện: AW Dang | Thời hạn: 2026-07-19

🔎 THÔNG TIN QUAN TRỌNG
• Dự án VSF đang đi đúng tiến độ đề ra ngoại trừ lỗi tích hợp Google Sheets.
• Kế hoạch họp review tuần tới diễn ra vào sáng thứ Hai.

↩️ Cần phản hồi: Có
```

---

## 🧪 Kiểm thử hệ thống (Verification)

1. **Gửi email thử nghiệm:** Gửi một email từ hòm thư của bạn tới địa chỉ Mailhook do Make.com cung cấp.
2. **Xem tiến trình chạy trên Make:** Đảm bảo toàn bộ 5 node (Mailhook -> DeepSeek -> JSON Parser -> Google Sheets -> Telegram) đều báo xanh lá cây (Success).
3. **Kiểm tra Google Sheets:** Xác nhận dòng mới đã được thêm với đầy đủ thông tin gốc và thông tin AI phân tích.
4. **Kiểm tra Telegram:** Đảm bảo nhận được tin nhắn tóm tắt chuẩn định dạng và không bị lỗi cú pháp hiển thị.
