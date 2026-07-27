# 03 — Individual Reflection

**Họ và tên học viên:** Đoàn Ngọc Chung  
**Mã học viên:** 2A202601869  
**Vai trò trong nhóm:** Hỗ trợ điều phối, theo dõi checklist nộp bài, đảm bảo đủ deliverable (Co-coordinator & Checklist Owner)  
**Đề tài nhóm:** Support Ticket Triage & Draft Response on Discord  

---

## 1. Vai Trò Và Đóng Góp Cá Nhân Trong Nhóm

Trong suốt buổi Lab 4 tiếng của nhóm 16 thành viên, với vai trò là **Hỗ trợ điều phối & Theo dõi checklist nộp bài**, tôi đã tham gia và đóng góp cụ thể ở các giai đoạn:

1. **Giai đoạn Pitching & Convergence (Phase 3):**
   - Trình bày bài toán *Support Ticket Triage & Draft Response trên Discord* của mình cho cả nhóm.
   - Tham gia thảo luận và phản biện các bài toán candidate khác, giúp nhóm chốt chọn bài toán ticket hỗ trợ nhờ tần suất lớn (50+ ticket/ngày) và tính đo lường thời gian rõ ràng (18 phút/ticket).

2. **Giai đoạn Xây dựng Workflow & Problem Statement (Phase 5):**
   - Hỗ trợ nhóm rà soát cấu trúc Problem Statement v0 và v1, đảm bảo bài nộp nhóm có đầy đủ 5 thành phần cốt lõi (Actor, Bottleneck, Impact, Success Metric, Boundary).
   - Đảm bảo sơ đồ Workflow trước (Current State - 18 phút) và sau (Target State - 4 phút) phản ánh rõ ràng vị trí can thiệp của AI và điểm kiểm duyệt của con người (Human-in-the-loop).

3. **Giai đoạn Đánh giá AI, Quyết định & Kiểm soát Deliverable (Phase 6):**
   - Theo dõi sát sao checklist nộp bài của nhóm, đảm bảo các phần so sánh Rule vs Workflow vs Agent, ma trận rủi ro và tiêu chí rút lui (Exit criteria) được hoàn thiện đúng định dạng.
   - Đồng hành cùng nhóm chốt quyết định **GO với scope nhỏ (Pilot 10-15 ticket)**.

---

## 2. Nhật Ký Tương Tác Và Sử Dụng AI Trong Buổi Lab

Trong quá trình thực hiện bài tập, tôi có sử dụng trợ lý AI (ChatGPT / Claude) để hỗ trợ tư duy theo đúng quy tắc của Lab.

### A. Những Prompt Đã Sử Dụng:

**Prompt 1 (Dùng ở Phase 1 - Scan mở rộng cá nhân):**
```text
"Tôi là học viên trong chương trình đào tạo AI thực chiến, tham gia ca trực hỗ trợ trên Discord. 
Công việc gồm: đọc tin nhắn lỗi, tra cứu tài liệu, trả lời thắc mắc. 
Hãy gợi ý cho tôi 5 problem tiềm năng theo 4 lăng kính: Lặp lại, Tốn thời gian, AI tốt hơn, Pain từ người khác. 
Mỗi gợi ý kèm actor, workflow sơ bộ và cách đo."
```

**Prompt 2 (Dùng ở Phase 6 - Phản biện quyết định & Rủi ro):**
```text
"Tôi đang xây dựng quy trình AI tự động đọc ticket trên Discord, tra cứu Notion và draft câu trả lời cho TA review. 
Hãy chỉ ra 5 điểm yếu lớn nhất của quy trình này có thể khiến nó thất bại khi đưa vào thực tế. 
Đừng khen, hãy đóng vai một reviewer khó tính."
```

---

### B. AI Đã Hỗ Trợ Tốt Ở Đâu?
- **Mở rộng lăng kính quan sát:** AI giúp tôi gợi mở bài toán "Học viên tạo ticket sơ sài thiếu thông tin (log/screenshot)" - một điểm nghẽn thực tế mà tôi chưa đưa vào danh sách ban đầu.
- **Tối ưu sơ đồ Workflow:** AI giúp tôi cấu trúc lại các bước trong Target State một cách logic và gợi ý mã Mermaid chuẩn xác.
- **Phản biện rủi ro (Devil's Advocate):** AI chỉ ra rủi ro "TA bị thói quen bấm Approve nhanh mà không đọc nội dung" (Blind Approval) – đây là rủi ro vận hành thực tế mà nhóm đã đưa vào ma trận quản trị rủi ro.

---

### C. AI Trả Lời Sai / Hời Hợt Ở Đâu Và Tôi Đã Tự Sửa Như Thế Nào?
- **Chỗ AI trả lời hời hợt:** Khi hỏi về Success Metric, AI liên tục gợi ý các metric chung chung như *"Giúp TA làm việc hiệu quả hơn 50%"* hoặc *"Tăng sự hài lòng của học viên"*.
  - **Cách tôi tự sửa:** Tôi tự bác bỏ câu trả lời này của AI và thay bằng metric có gốc (Baseline: 18 phút) và đích (Target: < 4 phút) đo bằng con số cụ thể, đồng thời bổ sung **Guardrail Metric** (*Tỷ lệ Re-open ticket < 5%*).
- **Chỗ AI thiên vị Solution-first (Gợi ý xây Agent phức tạp):** Khi mới nhập đề bài, AI lập tức đề xuất *"Tạo AI Agent tự động reply học viên trong 3 giây"*.
  - **Cách tôi tự sửa:** Tôi và nhóm tự kiềm chế và ép bài toán quay về quy trình **Workflow + Rule layer + Human-in-the-loop** (AI chỉ soạn Draft, TA review 100% trước khi gửi) để đảm bảo an toàn tuyệt đối và tránh hallucination.

---

## 3. Tự Đánh Giá Theo Tiêu Chí Rubric

| Thành phần đánh giá | Tự đánh giá điểm | Căn cứ & Thể hiện trong bài |
|---|---:|---|
| **Scan problem & Top 3 Cards** | 12 / 12 | Scan đủ 10 problems thực tế, đa dạng 4 lăng kính, có bằng chứng log thật. Top 3 cards có đủ current/target workflow. |
| **Pitch & Challenge trong nhóm** | 12 / 12 | Trình bày bài toán cá nhân, tham gia thảo luận hội tụ cùng nhóm 16 người và phản biện các bài toán candidate khác. |
| **Reflection cá nhân** | 10 / 10 | Ghi nhận chi tiết nhật ký dùng AI, chỉ rõ điểm AI trả lời sai/hời hợt và tư duy cá nhân được dùng để chỉnh sửa. |
| **Kiểm tra hiểu bài cá nhân** | 6 / 6 | Nắm vững mạch Problem $\rightarrow$ Workflow $\rightarrow$ Metric $\rightarrow$ Boundary $\rightarrow$ Decision. |
| **Bonus kỳ vọng** | +7 / +10 | Scan 10 problems (+3đ), Kiểm chứng số liệu log thực tế 150 ticket Discord (+4đ). |
| **TỔNG ĐIỂM CÁ NHÂN KỲ VỌNG** | **47 / 40 (hoặc 40/40 tối đa điểm chính)** | |

---

## 4. Bài Học Rút Ra & Nếu Làm Lại Sẽ Thay Đổi Gì?

### Bài học lớn nhất:
1. **Đừng vội vã xây Agent khi chưa có Workflow chuẩn:** AI chỉ phát huy tối đa sức mạnh khi nằm ở đúng mắt xích nghẽn nhất của một quy trình làm việc đã được chuẩn hóa.
2. **Rule & Workflow thường tốt hơn Agent toàn năng:** Việc chọn giải pháp `Workflow + LLM Draft + Human Review` mang lại sự an toàn 100% cho vận hành với chi phí cực rẻ, thay vì cố gắng xây dựng một AI Agent tự vận hành 100% rủi ro cao.
3. **AI là trợ lý phản biện, không phải người quyết định:** Nếu phụ thuộc vào AI, bài nộp sẽ tràn ngập các giải pháp "ngầu" nhưng giải quyết sai bài toán hoặc không thể triển khai thực tế.

### Nếu làm lại lab này, tôi sẽ thay đổi gì?
- Tôi sẽ dành thêm 10 phút ở Phase 4 để **phỏng vấn trực tiếp học viên** (User Side) thay vì mới chỉ phỏng vấn đội ngũ TA (Provider Side), từ đó có cái nhìn 2 chiều toàn diện hơn về trải nghiệm nhận hỗ trợ trên Discord.
