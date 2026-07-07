# BÀI 4: Phân tích & Lựa chọn (Kỹ thuật Prompt lặp tối ưu hóa thuật toán)

**Họ và tên:** Lu Nhựt Đình
**Mã sinh viên:** N24DTCN022

## 1. Đáp án lựa chọn
**Phương án B** là đáp án tối ưu nhất.

## 2. Giải thích lý do lựa chọn Phương án B
Phương án B thể hiện xuất sắc kỹ thuật Iterative Prompting bằng cách giao tiếp với AI bằng **ngôn ngữ kỹ thuật chính xác và các ràng buộc rõ ràng**.
- Đưa ra được đánh giá thực tế của đoạn code lỗi: Độ phức tạp $O(2^N)$ gây treo hệ thống khi $N = 50$.
- Chỉ định đích danh thuật toán thay thế: "Quy hoạch động (Dynamic Programming - Tabulation hoặc Memoization)".
- Thiết lập ràng buộc mục tiêu (Goal constraints): Ép AI phải giới hạn độ phức tạp thời gian ở mức $O(N)$ và giữ nguyên kiểu trả về `long`. Nhờ đó, AI sẽ không "ảo giác" (hallucinate) sinh ra những giải pháp rườm rà hay sai lệch định hướng mà đi thẳng vào vấn đề tối ưu hóa lõi thuật toán.

## 3. Phân tích nhược điểm của 2 phương án còn lại
- **Phương án A ("Code chạy chậm quá, viết lại..."):** Quá cảm tính và chung chung (vague). AI có thể sẽ thử một cách tối ưu hời hợt nào đó (ví dụ như thay đổi thứ tự `if`) mà không giải quyết được bản chất của bài toán đệ quy nhánh đôi phân kỳ.
- **Phương án C (Dùng Stream API để chạy song song):** Đây là định hướng chuyên môn sai lầm ngớ ngẩn (Anti-pattern). Bản chất chuỗi Fibonacci là một quá trình tính toán tuần tự (sequential) và phụ thuộc chặt chẽ vào dữ liệu quá khứ (số thứ N phụ thuộc vào N-1 và N-2). Ta hoàn toàn không thể chia nhỏ mảng tính toán để xử lý song song (parallel) qua Stream API được. Nếu dùng prompt này, AI sẽ bó tay hoặc cố gắng sinh ra một đoạn mã song song kỳ quặc, gây tốn tài nguyên và chạy sai kết quả.
