Bài 4: Phân tích & Lựa chọn (Liêm chính học thuật và Kiểm chứng đầu ra)
1. Đáp án lựa chọn
Phương án B là đáp án chính xác và tối ưu nhất.

2. Phân tích lập luận lý do chọn Phương án B
Phương án B thể hiện xuất sắc vai trò "người kiểm duyệt" (Human-in-the-loop) và tinh thần liêm chính học thuật của một lập trình viên:

Tư duy phản biện và làm chủ kiến thức: Thay vì nhắm mắt tin tưởng AI, người học đã nhận diện được điểm yếu chí mạng của ngôn ngữ Java khi xử lý số thực trong bài toán tài chính (lỗi sai số dấu phẩy động của double/float). Việc tự tra cứu tài liệu chính thức cho thấy người học coi AI là công cụ hỗ trợ, không phải "người làm thay".

Tuân thủ tiêu chuẩn kỹ thuật thực tế: Trong các hệ thống tài chính/ngân hàng, việc sử dụng lớp BigDecimal kết hợp cùng chế độ làm tròn RoundingMode là tiêu chuẩn bắt buộc để đảm bảo độ chính xác tuyệt đối. Việc ép AI viết lại theo tiêu chuẩn này giúp mã nguồn đạt chất lượng thực tế (Production-ready).

Kỹ năng kiểm chứng (Verification): Việc tự viết hàm main với các trường hợp kiểm thử biên (edge cases) như số tiền cực lớn, lãi suất cực nhỏ, hoặc thời gian dài là bước bắt buộc để xác nhận AI thực sự đã sửa lỗi đúng cách. Đây là minh chứng rõ nhất cho việc người học hoàn toàn hiểu và chịu trách nhiệm về đoạn mã mình nộp.

3. Phân tích nhược điểm và hành vi vi phạm ở các phương án còn lại
Phương án A: Sao chép nguyên văn vì test cơ bản qua và AI nói đúng
Thiên kiến tự động hóa (Automation Bias): Người học mắc lỗi tin tưởng mù quáng vào AI. Lời khẳng định "chính xác" của AI không có giá trị bảo chứng cho chất lượng mã nguồn trong thực tế.

Thiếu trách nhiệm kiểm duyệt: Việc các test case đơn giản (số chẵn, số nhỏ) vượt qua không đồng nghĩa với việc logic lõi không có rủi ro tiềm ẩn. Việc phó mặc bài làm cho AI rồi nộp mà không tự đánh giá sâu hơn vi phạm nghiêm trọng tính tự chủ và liêm chính học thuật. Nó biến người học thành một cỗ máy sao chép (Copy-paster) thay vì kỹ sư phần mềm.

Phương án C: Đổi sang float để tiết kiệm bộ nhớ và lười tra cứu
Sai lầm trầm trọng về mặt kỹ thuật: Kiểu float (32-bit) thực chất có độ chính xác thấp hơn và gây ra sai số còn nặng nề và nhanh chóng hơn kiểu double (64-bit). Quyết định này cho thấy sự hổng kiến thức nghiêm trọng về khoa học máy tính.

Thái độ học tập đối phó: Lý do "chỉ là bài tập trên lớp, không cần tra cứu mất thời gian" đi ngược lại hoàn toàn với mục đích của giáo dục đại học. Tư duy thỏa hiệp với code kém chất lượng từ lúc đi học sẽ tạo thói quen xấu, có thể gây ra hậu quả thảm họa nếu áp dụng vào dự án thực tế sau này.