---
share: true
created: 2026-07-03T15:10
updated: 2026-11-10T11:45
aliases:
  - chat
---
Bạn ở trong nhiều nhóm ở nhiều nền tảng chat khác nhau, cần thường xuyên trao đổi và kiểm tra tin nhắn và lọc dữ liệu ra. [[Sự giàu có về thông tin tạo ra sự nghèo đói về chú ý]]. Việc này gây ra những vấn đề sau:
- Có quá nhiều nền tảng chat khác nhau, mỗi nền tảng lại có nhiều nhóm khác nhau. [[Bội thực chat nhóm gây phân tán nguồn lực, mất tập trung, tăng rủi ro lộ dữ liệu]]. [[Các lý do dẫn đến loạn chủ đề khi chat]]
- Các nền tảng không cấp API nên không có một công cụ nào có thể gom chúng lại thành một chỗ. Kiểm tra lại ý này [Matrix.org - Bridges](https://matrix.org/ecosystem/bridges/)
- Không biết đã dùng các [zalo tool](https://www.google.com/search?client=firefox-b-d&q=zalo+tool) này chưa
- Việc có trợ lý riêng thì họ vẫn bị lệ thuộc vào mình, và mình bị lệ thuộc vào họ. Họ cũng có thể có sai sót

## Yêu cầu
Phải dùng được với những nền tảng không cấp API

Có thì tốt:
- Phân loại độ khẩn cấp, quan trọng
- Có log 
- Nhắc hẹn
- Trả lời tự động những thứ bot có thể trả lời được
- Bấm vào là mở ra được nơi chat 
- Có bản web 

## Giải pháp 
Về lâu dài thì cần chuyển đổi sang các nền tảng có cấp API, hoặc tốt nhất là [[Tự trị dữ liệu, local-first, phần mềm dẻo|local-first]]. Điều đó đòi hỏi người mình chat cùng cũng phải chuyển đổi theo. Nếu điều đó chưa làm được ngay thì bài toán sẽ trở thành [lấy dữ liệu từ các phần mềm không cung cấp API](https://lậptrình.quảcầu.cc/📎Nhu%20cầu%20công%20nghệ/Lấy%20dữ%20liệu%20từ%20các%20phần%20mềm%20không%20cung%20cấp%20API?utm_source=Vault+C+Obsidian%2C+quản+lý+dự+án+và+công+cụ+nghĩ+(Dự+án)&utm_medium=Vault&utm_campaign=C2&utm_content=📜Tài+nguyên%2FNhu+cầu+công+nghệ%2FHệ+thống+thông+tin%2FTrích+xuất+và+lọc+thông+tin+từ+các+nền+tảng+nhắn+tin.md&utm_term=). Đây là một [demo](https://anxin.quacau.deno.net/) về việc chuyển tiếp thông báo nhận được trên Android sang một nơi khác.

## Xem thêm
Việc [[Trích xuất và lọc thông tin từ các nền tảng nhắn tin]] sẽ hữu ích cho các công việc sau:
```dataview
LIST
FROM "📜Tài nguyên/Nhu cầu công việc"
WHERE contains(nhu-cầu-công-nghệ, [[]])
```

[[Cách để tìm công cụ đúng nhu cầu của mình]]

![The Lost Discipline of the Alarm: What Notification Design Forgot - YouTube](https://youtu.be/Ira28fgSF7M?si=g7EDSswXs3JxAA7I)

Khái niệm:: [[Email, chat]]