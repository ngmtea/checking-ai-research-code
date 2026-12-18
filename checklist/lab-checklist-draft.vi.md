# Checklist cho nhóm nghiên cứu: code nghiên cứu có AI hỗ trợ

Bản nháp 0.1, tháng 12/2026. [English](lab-checklist-draft.md)

Dành cho người hướng dẫn. Dùng trước khi một kết quả từ code do trợ lý AI viết hoặc sửa được đưa vào báo cáo, luận văn hay bài báo. Mỗi mục yêu cầu một bằng chứng mở ra xem được. Đánh dấu mà không có bằng chứng thì không tính.

Đây là bản nháp và chưa được thử nghiệm. Chúng tôi sẽ thử trong nhóm mình và với các giảng viên ngoài nhóm trong năm 2027.

| # | Hỏi sinh viên | Bằng chứng cần xem |
| --- | --- | --- |
| 1 | Phần nào của code do trợ lý AI viết hoặc sửa, và bằng công cụ nào? | Ghi chú hoặc commit message đánh dấu các phần đó, kèm công cụ, mô hình và ngày. |
| 2 | Code này phải tính ra cái gì? | Bản đặc tả do sinh viên viết: công thức, đầu vào, đầu ra và các trường hợp biên. Một đoạn văn có thể là đủ. |
| 3 | Em đã tự viết những test nào từ đặc tả đó? | Ít nhất một test không do trợ lý viết, có một trường hợp biên hoặc một trường hợp đối kháng. Sinh viên cho thấy test đó báo lỗi trên một bản code cố tình làm sai. |
| 4 | Phép kiểm tra độc lập nào cho cùng kết quả? | Test vector đã công bố, phép tính tay trên một trường hợp nhỏ, hoặc một cài đặt thứ hai, với hai kết quả đặt cạnh nhau. |
| 5 | Người khác có chạy lại được không? | Log của một lần chạy từ bản sao mới của repo trong môi trường sạch, khởi động bằng một lệnh, có ghi phiên bản. |
| 6 | Kết quả nào phụ thuộc vào đoạn code này? | Danh sách các con số, bảng và hình sẽ thay đổi nếu code sai. |
| 7 | Còn gì chưa được kiểm tra? | Danh sách ngắn các điểm còn nghi ngờ, kèm lý do chấp nhận được hoặc cách sẽ xử lý. |

**Quyết định:** chấp nhận / chấp nhận với giới hạn nêu rõ / trả lại cho sinh viên. Ghi quyết định và link tới bằng chứng ngay cạnh kết quả.

**Không tính là bằng chứng:**

- Code chạy được.
- Test do chính trợ lý viết cho code của nó chạy qua.
- Kết quả trông hợp lý.
- Trợ lý nói rằng code đúng.

Trong khảo sát tháng 12/2026 của chúng tôi, 32 trong 50 sinh viên có dùng code do AI viết cho biết họ thường kiểm tra bằng test do trợ lý viết, và 7 người tự viết test. Xem [kết quả](../survey/results-2026-12-18.md).

---

Theo giấy phép CC BY 4.0.
