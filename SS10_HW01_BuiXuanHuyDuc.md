1. Phương án được chọn: Phương án B

2. Lý do chọn Phương án B:

Hiểu sâu toàn bộ project: Antigravity có khả năng index toàn bộ codebase (Guai-api), giúp AI hiểu rõ mối quan hệ chéo giữa các tầng (Controller, Service, Repository, JWT Filter) thay vì chỉ nhìn riêng lẻ từng file.

Tối ưu cấu trúc SRS: Sử dụng kỹ thuật Prompt định hình vai trò cụ thể (Act as a System Analyst) và yêu cầu format chuẩn chỉnh (Pre-conditions, Main flow, Exceptions), giúp đầu ra bám sát nghiệp vụ và có cấu trúc tài liệu hóa tốt.

3. Lý do loại trừ hai phương án còn lại (Rủi ro mất ngữ cảnh - Context Loss):

Loại Phương án A (Dùng Copilot Chat trong VSCode): Việc bôi đen từng đoạn và yêu cầu giải thích rời rạc khiến AI bị phân mảnh thông tin, không thể tự kết nối và bao quát được luồng xử lý xuyên suốt từ API đến bảo mật, dẫn đến việc lập trình viên phải tự tổng hợp thủ công rất mất thời gian.

Loại Phương án C (Copy-paste thủ công vào ChatGPT/Gemini): Việc copy thủ công dễ sót file quan trọng. Ngoài ra, việc dán nhiều file lớn cùng lúc dễ làm AI bị quá tải giới hạn ngữ cảnh (context window), dẫn đến hiện tượng "ảo tưởng" (hallucination) hoặc bỏ qua các logic ràng buộc chéo giữa các file.