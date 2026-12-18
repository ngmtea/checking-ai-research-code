# Mẫu ghi ca

Bản nháp 0.1, tháng 12/2026. [English](case-template.md)

Một ca là một lỗi trong đoạn code do trợ lý AI viết hoặc sửa cho một đề tài nghiên cứu thật. Ca được gọi là **sự cố** nếu lỗi đã ảnh hưởng tới kết quả, và là **suýt sai** nếu lỗi được phát hiện trước đó. Mỗi ca được rút gọn thành một ví dụ nhỏ để người khác chạy lại được.

Sao chép file này, đặt tên `YYYY-NNN-tieu-de-ngan.md` và điền đủ các mục. Mục nào không biết thì ghi "không rõ". Không ghi tên người.

## 1. Tóm tắt

- Tiêu đề (một dòng nói rõ cái gì đã sai):
- Loại: sự cố / suýt sai
- Lĩnh vực và loại code (ví dụ: thư viện erasure coding, script huấn luyện, mô phỏng):
- Ngôn ngữ, và quy mô phần thay đổi:

## 2. Yêu cầu đã đưa ra

- Nhiệm vụ giao cho trợ lý, trong một hoặc hai câu:
- Prompt hoặc chỉ dẫn (dán nguyên văn nếu tác giả đồng ý, nếu không thì tóm tắt):
- Công cụ, mô hình và phiên bản:
- Ngày:
- Cách dùng trợ lý: chat / gợi ý ngay trong trình soạn thảo / agent tự sửa file và chạy lệnh

## 3. Cái gì đã sai

- Lỗi là gì, nằm ở đâu:
- Vì sao code vẫn trông đúng (chạy được, test qua, kết quả hợp lý):
- Ảnh hưởng tới kết quả. Con số, hình hoặc nhận định nào sẽ sai, và sai bao nhiêu nếu biết:
- Kiểu lỗi gần nhất, theo Tambon và cộng sự (2024): hiểu sai yêu cầu / lỗi cú pháp / lỗi ngớ ngẩn / code bị lệch theo prompt / thiếu trường hợp biên / sai kiểu dữ liệu đầu vào / đối tượng không tồn tại / sai thuộc tính / sinh code dở dang / tự thêm điều không được yêu cầu / khác

## 4. Phát hiện bằng cách nào

- Phép kiểm tra đã bắt được lỗi (test viết từ đặc tả, test vector đã công bố, tính tay, cài đặt thứ hai, chạy lại từ bản sao sạch, người khác xem lại, tình cờ):
- Ai phát hiện. Chỉ ghi vai trò (tác giả, sinh viên khác, người hướng dẫn, người phản biện):
- Thời gian từ lúc viết code tới lúc phát hiện lỗi:
- Những phép kiểm tra đã làm trước đó mà không bắt được lỗi:

## 5. Ví dụ tối thiểu

- Các file:
- Cách chạy, tốt nhất là một lệnh:
- Kết quả mong đợi:
- Kết quả thực tế:
- Phép kiểm tra bắt được lỗi, kèm theo dưới dạng test hoặc script:

## 6. Nhật ký chạy lại

- Người chạy lại (vai trò), ngày và môi trường (hệ điều hành, phiên bản ngôn ngữ, thư viện phụ thuộc):
- Kết quả: tái hiện được / không tái hiện được
- Trên mô hình hiện tại. Ngày, công cụ và mô hình, và cùng yêu cầu đó còn sinh ra lỗi không: có / không / lỗi khác

## 7. Bài học

- Điều gì lẽ ra đã giúp bắt lỗi sớm hơn, trong một hoặc hai câu:
- Module của khóa học hoặc mục checklist liên quan:

## 8. Đồng ý và riêng tư

- [ ] Tác giả đoạn code đồng ý công bố ca này.
- [ ] Đã bỏ tên người.
- [ ] Không đưa nội dung nghiên cứu chưa công bố nào ngoài ví dụ tối thiểu.

---

Phần chữ theo giấy phép CC BY 4.0, phần code theo giấy phép MIT.

Tài liệu tham khảo: F. Tambon, A. Moradi Dakhel, A. Nikanjam, F. Khomh, M. C. Desmarais, G. Antoniol. Bugs in Large Language Models Generated Code: An Empirical Study. arXiv:2403.08937, 2024.
