---
share: true
created: 2023-05-26T14:51
updated: 2026-10-14T13:43
---
Đề xuất thêm một số câu hỏi sau:
- Bạn có chủ đề thảo luận nào muốn được đề xuất không?
- Có thể nói thêm về các nhu cầu, nguồn lực để việc kết nối được thuận tiện hơn

Không phải lúc nào cũng biết khi nào được viết. Thường là thấy một chủ đề mình tự tin là đủ am hiểu và thấy bài viết còn thiếu thì mới bổ sung. Hoặc cũng phải là chủ đề mình đã muốn viết sẵn rồi. Nhưng:
- Mình vào wiki là để đọc một thứ mình chưa biết, chứ không nên cũng ít khi có dịp gặp phải bài mình am hiểu để viết
- Nếu muốn tạo bài mới thì cũng phải theo các quy định, thống nhất từ trước
- Ngay cả việc sửa bài cũng phải theo định dạng của wiki

Dù muốn đóng góp nhiều hơn, mình phải thừa nhận là khả năng đóng góp của mình chỉ nằm ở mức "tiện thì làm".

Mình ghi nhận wikipedia đã có nhiều cố gắng để làm việc đóng góp trở nên dễ dàng hơn, như có sandbox, các trang hỗ trợ, nhóm thảo luận, video hướng dẫn, v.v. Nhưng chúng đều đòi hỏi phải 
Muốn hỏi đáp trực tiếp, được trả lời ngay vào thời điểm câu hỏi được nghỉ ra
Không phải là giới thiệu cho ai chưa biết, mà là giới thiệu cho ai đã từng biên tập một số bài và muốn nhanh chóng hiểu wikipedia sâu hơn. Một số câu hỏi ví dụ:

Không chỉ là kỹ năng chỉnh sửa cơ bản, mà còn là những chủ đề như:
- Lịch sử hình thành và phát triển?
- Có những bộ phận nào?
- Sự khác biệt giữa các vai trò: bảo quản viên, hành chính viên, điều phối viên
- Có những mâu thuẫn nào trong cộng đồng?
- 
Complete guide 

```dataview
LIST rows.file.link
FROM "📜Tài nguyên/Giải pháp kỹ thuật/Cộng đồng online/Wikipedia"
GROUP BY split(file.folder, "/")[4]
WHERE file.name != this.file.name
```

