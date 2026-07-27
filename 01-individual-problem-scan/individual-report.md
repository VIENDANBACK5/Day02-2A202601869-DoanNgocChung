# 01 — Individual Problem Scan

**Họ và tên học viên:**  Đoàn Ngọc Chung
**Mã học viên:** 2A202601869
**Lớp / Cohort:** K3 - VinUni AI Product Labs (Batch 02)  
**Chủ đề tập trung:** Tự động hóa Phân loại, Tóm tắt và Soạn Phản hồi Ticket Hỗ trợ Học viên / Khách hàng trên Discord (Support Ticket Triage & Draft Response on Discord)

---

## 1. Bảng Scan Rộng (10 Problems)

Thực hiện scan 10 bài toán thực tế quan sát được trong quá trình học tập và làm việc cộng đồng trên Discord / LMS:

| # | Lăng kính | Problem quan sát được | Ai chịu ảnh hưởng? | Dấu hiệu thật (Real Evidence) |
|---|---|---|---|---|
| 1 | **Lặp lại** | TA phải đọc và trả lời các câu hỏi kỹ thuật/cú pháp lặp lại (lỗi cài môi trường, lỗi API key, deadline nộp bài) trên Discord | TA (Teaching Assistant), Học viên | 40-50 câu hỏi/ngày cùng nội dung; TA mất khoảng 10-15 phút/câu trả lời lặp lại. |
| 2 | **Tốn thời gian** | Đọc hiểu thread thảo luận dài (15-30 tin nhắn) trên Discord channel để nắm context trước khi trợ giúp học viên kẹt code | TA, Mentor | Mất 15-20 phút/thread để đọc hết log chat và hình ảnh đính kèm trước khi biết học viên đang nghẽn ở đâu. |
| 3 | **AI có thể tốt hơn** | Phân loại mức độ ưu tiên (Priority/Severity) của ticket hỗ trợ học viên trên Discord tự động theo ngữ cảnh tin nhắn | TA Lead, Học viên kẹt lỗi nặng | Ticket gấp (lỗi nộp bài gần deadline) bị trôi lẫn với câu hỏi thảo luận chung; thời gian phản hồi trung bình 2-4 tiếng. |
| 4 | **Pain từ người khác** | Học viên không biết câu hỏi của mình đã từng được trả lời trong quá khứ hay chưa, tạo thread trùng lặp | Học viên mới, Cộng đồng | 30% thread trên Discord là câu hỏi đã có đáp án ở thread khác hoặc trong FAQ Notion nhưng search Discord kém. |
| 5 | **Tốn thời gian** | Tìm kiếm đoạn tài liệu / bài giảng (LMS/Notion/GitHub) phù hợp để dẫn chứng khi trả lời thắc mắc của học viên | TA | TA phải mở 3-4 tab (Notion, GitHub, Discord, Slide) để copy link tài liệu đính kèm vào câu trả lời (mất 5-7 phút/lần). |
| 6 | **Lặp lại** | Tổng hợp danh sách học viên hay gặp lỗi hoặc có nguy cơ bỏ nộp bài hằng tuần từ log thảo luận Discord | Head TA, Program Manager | Trợ giảng phải đếm thủ công tin nhắn/ticket của từng học viên trên Discord để lập báo cáo tuần (mất 2 tiếng/tuần). |
| 7 | **Pain từ người khác** | Học viên hỏi câu hỏi thiếu thông tin (không gửi screenshot lỗi, không gửi code snippet, không nói OS) khiến TA phải hỏi đi hỏi lại | TA, Học viên | TA mất 2-3 lượt nhắn tin hỏi lại (back-and-forth) chỉ để xin log lỗi, kéo dài thời gian xử lý ticket thêm 1-2 ngày. |
| 8 | **AI có thể tốt hơn** | Soạn thảo câu trả lời mẫu (Draft Response) cá nhân hóa dựa trên bối cảnh lỗi của học viên và tài liệu môn học | TA | TA bị mệt mỏi (cognitive load) khi phải gõ lại các câu trả lời giải thích khái niệm phức tạp từ đầu. |
| 9 | **Lặp lại** | Gửi nhắc nhở định kỳ (Reminder) về deadline assignment hoặc lịch Office Hour trên Discord với format chuẩn | Admin, TA | 3 lần/tuần phải copy-paste và chỉnh sửa ngày giờ thủ công vào từng sub-channel. |
| 10 | **Pain từ người khác** | Khó khăn trong việc bàn giao ticket dở dang giữa ca trực của TA sáng và TA chiều trên Discord | TA ca sáng, TA ca chiều | TA ca chiều phải hỏi lại học viên hoặc đọc lại toàn bộ thread chat ca sáng để hiểu tình hình. |

---

## 2. Bảng Xếp Hạng Top 3 Problem Cards

| Rank | Problem | Vì sao chọn? | Điều còn chưa chắc |
|---|---|---|---|
| **1** | **Support Ticket Triage & Draft Response on Discord** | Quy trình xử lý ticket của TA rất rõ ràng, có điểm nghẽn về thời gian đọc context và soạn phản hồi, tần suất lặp lại cao (50+ ticket/ngày), tác động trực tiếp tới sự hài lòng của học viên. | Khả năng trích xuất chính xác tài liệu liên quan từ Notion/GitHub mà không bị hallucination. |
| **2** | **Tự động trích xuất & Tìm kiếm Q&A cũ trên Discord** | Giúp giảm 30% ticket trùng lặp ngay từ đầu, học viên tự phục vụ (self-service) nhanh chóng. | Khả năng hiểu câu hỏi biến thể của học viên bằng ngôn ngữ tự nhiên/tiếng Việt không chuẩn. |
| **3** | **Tự động nhắc nhở bổ sung thông tin khi tạo Ticket (Smart Prompt Form)** | Giải quyết triệt để vấn đề ticket thiếu log/code snippet, giảm lượt nhắn hỏi lại back-and-forth. | Học viên có thể cảm thấy phiền phức nếu bot yêu cầu điền form quá phức tạp trước khi đặt câu hỏi. |

---

## 3. Chi Tiết Top 3 Problem Cards & Draft Workflows

### PROBLEM CARD #1 (Học viên chọn làm trọng tâm)

**Problem 1 câu:**  
Trợ giảng (TA) mất 15-20 phút cho mỗi ticket hỗ trợ trên Discord để đọc lại thread chat dài, tìm tài liệu môn học và soạn câu trả lời, dẫn đến học viên phải chờ 2-4 tiếng mới nhận được phản hồi.

* **Actor:** TA (Teaching Assistant) trực kênh hỗ trợ Discord của khóa học AI/SaaS.
* **Thời điểm / Bối cảnh:** Trong giờ học và ca trực hỗ trợ hàng ngày (8:00 - 22:00), khi học viên gặp lỗi làm bài tập/dự án và tạo ticket trên Discord Forum/Channel.
* **Current Workflow (6 bước):**
  1. Học viên tạo Ticket/Thread trên Discord kèm mô tả lỗi.
  2. TA nhận thông báo, mở thread đọc 10-20 tin nhắn thảo luận rải rác.
  3. TA mở Notion/GitHub khóa học tìm lại đoạn tài liệu/code mẫu liên quan.
  4. TA suy nghĩ và gõ câu trả lời giải thích nguyên nhân lỗi + hướng khắc phục.
  5. TA tự rà soát câu trả lời, đính kèm link tài liệu.
  6. TA bấm gửi câu trả lời lên Discord thread.
* **Bottleneck:** Bước 2 (đọc đọc tin nhắn tìm context) & Bước 4 (soạn câu trả lời giải thích) tốn tới 12-15 phút/ticket.
* **Impact:** 50 ticket/ngày $\times$ 18 phút = 15 giờ công/ngày cho đội ngũ 3 TAs. Học viên bị tắc nghẽn công việc, đánh giá CSAT hạ thấp.
* **Success Metric:**
  * Giảm thời gian xử lý 1 ticket từ **18 phút $\rightarrow$ dưới 4 phút**.
  * Tỷ lệ TA chấp nhận/chỉnh sửa nhẹ bản thảo (Draft Acceptance Rate) **> 85%**.
  * Thời gian phản hồi lần đầu (First Response Time) giảm từ **3 tiếng $\rightarrow$ dưới 15 phút**.
* **Non-AI Alternative:** Tạo danh sách tin nhắn mẫu (Saved Replies / Discord AutoMod macros). Không hiệu quả vì mỗi lỗi code của học viên có ngữ cảnh và log lỗi khác nhau.
* **AI Hypothesis:** Dùng AI tự động đọc thread Discord + RAG tìm kiến thức trong Notion khóa học $\rightarrow$ tạo bản thảo câu trả lời (Draft Response) gửi riêng cho TA trong kênh Admin $\rightarrow$ TA chỉ cần review và bấm 1-click Approve để gửi.
* **Quick Gut:** `Workflow` (Zapier/n8n/Discord Bot + LLM API + TA Human Review).

#### Draft Current Workflow vs Target Workflow (#1)

```mermaid
graph TD
    subgraph CURRENT_STATE ["CURRENT STATE (18 phút/ticket)"]
        A1[Học viên tạo Ticket trên Discord] --> A2[TA đọc 10-20 msg rải rác để tìm context - 5']
        A2 --> A3[TA mở Notion/GitHub tìm doc & code mẫu - 4']
        A3 --> A4[TA gõ câu trả lời & hướng dẫn sửa lỗi - 6']
        A4 --> A5[TA self-review & đính kèm link - 3']
        A5 --> A6[Gửi câu trả lời lên Thread Discord]
    end
```

```mermaid
graph TD
    subgraph TARGET_STATE ["TARGET STATE (3.5 phút/ticket)"]
        B1[Học viên tạo Ticket trên Discord] --> B2[Discord Bot bắt Event & trích xuất context + log lỗi]
        B2 --> B3[AI RAG Search tài liệu Notion/GitHub khoá học]
        B3 --> B4[AI LLM Soạn Draft Response + Phân loại Priority]
        B4 --> B5[Bot gửi Ephemeral Msg/Draft vào Admin Channel cho TA]
        B5 --> B6{TA Review Draft - 2'}
        B6 -- "Đồng ý (1-Click Approve)" --> B7[Bot tự động publish phản hồi vào Thread học viên]
        B6 -- "Chỉnh sửa nhẹ" --> B8[TA sửa trực tiếp trên Modal -> Approve]
        B6 -- "AI sai sót / Lỗi nặng" --> B9[TA tự viết tay & Flag để AI học lại]
    end
```

---

### PROBLEM CARD #2

**Problem 1 câu:**  
Học viên liên tục tạo các ticket hỏi lại câu hỏi đã được giải đáp trước đó trên Discord vì công cụ tìm kiếm mặc định của Discord không hiểu ngữ cảnh và không tổng hợp được kết quả.

* **Actor:** Học viên khóa học AI/SaaS & TA.
* **Thời điểm / Bối cảnh:** Khi học viên gặp lỗi phổ biến trong tuần (VD: lỗi API Rate Limit, lỗi cài đặt Docker).
* **Current Workflow (5 bước):**
  1. Học viên gặp lỗi, mở thanh Search Discord gõ từ khóa.
  2. Search trả về hàng trăm tin nhắn rời rạc, học viên đọc thử 2-3 tin không thấy đúng ý.
  3. Học viên nản lòng, bấm tạo Ticket mới.
  4. TA nhận ticket, nhận ra lỗi quen thuộc, đi tìm lại link câu trả lời cũ.
  5. TA gửi lại link/câu trả lời cũ cho học viên.
* **Bottleneck:** Bước 2 (Search kém) $\rightarrow$ Học viên bỏ qua tự tìm kiếm và tạo ngay ticket mới.
* **Impact:** 30% ticket trên Discord là ticket trùng lặp (15 ticket/ngày), lãng phí 4.5 giờ làm việc của TA.
* **Success Metric:** Giảm **30% số lượng ticket trùng lặp**, học viên nhận được câu trả lời tức thì (< 10 giây).
* **Non-AI Alternative:** Tạo kênh FAQ tĩnh trên Discord. Học viên hiếm khi tự vào đọc kênh FAQ nếu có nhiều bài.
* **AI Hypothesis:** Dùng Semantic Search (Vector DB) quét lịch sử câu trả lời trên Discord. Khi học viên gõ tiêu đề ticket, Bot gợi ý ngay 3 câu trả lời tương tự có khả năng giải quyết vấn đề.
* **Quick Gut:** `Rule` + `Semantic Search` (Workflow).

#### Draft Current Workflow vs Target Workflow (#2)

```text
CURRENT STATE:
[Lỗi phát sinh] → [Search Discord kém] → [Tạo Ticket trùng] → [TA mất 15' tìm link cũ gửi lại]

TARGET STATE:
[Lỗi phát sinh] → [Gõ tiêu đề Ticket] → [AI Semantic Search gợi ý 3 Thread tương tự] → [Học viên tự giải quyết (Self-service)] 
                                                                                       ↳ (Nếu chưa xong -> Tiếp tục tạo Ticket)
```

---

### PROBLEM CARD #3

**Problem 1 câu:**  
Học viên tạo ticket hỗ trợ với mô tả quá sơ sài ("Lỗi code không chạy được", "Bot bị lỗi") khiến TA phải nhắn tin hỏi đi hỏi lại nhiều lần để xin log lỗi và môi trường.

* **Actor:** TA và Học viên trên Discord.
* **Thời điểm / Bối cảnh:** Khi học viên mới tạo ticket hỗ trợ kỹ thuật.
* **Current Workflow (5 bước):**
  1. Học viên đăng ticket: "Cho em hỏi bài tập 2 bị lỗi".
  2. TA đọc ticket, không thấy log lỗi hay ảnh chụp màn hình.
  3. TA gõ nhắn lại: "Em chụp giúp anh màn hình terminal và file .env nhé".
  4. Học viên offline 2 tiếng, sau đó mới gửi lại ảnh.
  5. TA mới bắt đầu tiến hành hỗ trợ.
* **Bottleneck:** Vòng lặp chờ phản hồi back-and-forth mất 2-4 tiếng thời gian chết.
* **Impact:** Kéo dài tổng thời gian giải quyết ticket (Lead Time) từ 30 phút lên 6 tiếng.
* **Success Metric:** 100% ticket khi tạo mới có đầy đủ 3 trường thông tin: Mô tả lỗi, Screenshot/Log, Môi trường chạy.
* **Non-AI Alternative:** Ép điền Form cố định khi bấm tạo ticket trên Discord.
* **AI Hypothesis:** Dùng AI đọc bài đăng ticket ban đầu của học viên, nếu phát hiện thiếu log/ảnh/code, Bot tự động phân tích và nhắc nhở học viên bổ sung thông tin cụ thể theo loại lỗi.
* **Quick Gut:** `Rule` / `Workflow`.

#### Draft Current Workflow vs Target Workflow (#3)

```text
CURRENT STATE:
[Tạo ticket sơ sài] → [TA nhắn hỏi xin log] → [Học viên offline 2h] → [Học viên gửi log] → [Mới bắt đầu xử lý]

TARGET STATE:
[Tạo ticket] → [AI Check thông tin tin nhắn] → (Thiếu log/ảnh) → [Bot nhắc bổ sung ngay tức thì] → [Đủ thông tin -> Chuyển TA xử lý]
```

---

## 4. Xác nhận sự chuẩn bị cho buổi làm việc nhóm

* [x] Đã scan đủ 10 bài toán từ trải nghiệm thực tế.
* [x] Đã chọn Top 3 bài toán kèm lập luận chi tiết.
* [x] Đã xây dựng Problem Card & Workflow Current/Target cho cả 3 bài toán.
* [x] Sẵn sàng pitch Problem Card #1 với nhóm và nhận challenge.
