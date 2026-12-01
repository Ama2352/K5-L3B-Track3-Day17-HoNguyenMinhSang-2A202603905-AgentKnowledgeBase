# Báo cáo Lab Day 17 — Agent Knowledge Base

> Sao chép tệp này thành `REPORT.md` ở gốc repo. Tối đa 4 trang. Mỗi nhận định nên dẫn về một con số hoặc một câu hỏi cụ thể (`q11`, `q14`…).

**Họ tên:** Hồ Nguyễn Minh Sang · **MSSV:** 2A202603905 · **Provider / model:** `LLM_PROVIDER=codex-cli`, `MODEL_STRONG=gpt-6.2-sol`, `MODEL_FAST=gpt-6-luna`

## 0. Đọc repo (mục 0.1)

1. Vì sao benchmark công bằng giữa các hệ thống? Token của các thread song song được cộng vào đâu?
2. Metadata của một trang trong `data/raw/`; `prev/next`, `links`, `symbols` dùng ở phần nào?
3. Các loại câu hỏi trong `questions.json`; loại nào bạn đoán flat RAG sẽ thua (ghi lại để đối chiếu ở mục 7)?

## 1. Khám phá corpus

| Section | Số trang | Section | Số trang |
|---|---:|---|---:|
| `about` | 5 | `basics` | 8 |
| `best-practices` | 7 | `examples` | 13 |
| `features` | 12 | `graph-nexus` | 3 |
| `installing` | 10 | `integrations` | 6 |
| `site` | 1 | `timeline-js` | 24 |
| `timeline-react` | 21 | **Tổng** | **110** |

- Dài nhất: `graph-nexus-timeline-js-api` (41.246 ký tự nội dung Markdown). Ngắn nhất: `examples-teammessages` (105 ký tự).
- Gần trùng: 17 cặp (34 trang) theo Jaccard ≥ 0,5 trên tập cụm 5 từ liên tiếp, sau khi chuyển chữ thường và tách từ. Có 16 cặp giữa `timeline-js` và `timeline-react`, và 1 cặp trong `installing`.
- API symbol phổ biến nhất: `Chart.load` (12 trang), `Chart.layout` (10), `Chart.foreground` (8). Mỗi symbol được tính tối đa một lần trên mỗi trang, dựa vào metadata `symbols`.

Trong 17 cặp gần trùng, 16 cặp nằm giữa `timeline-js` và `timeline-react`, nên các đoạn lặp lại có thể chiếm nhiều vị trí trong top-k và làm giảm số nguồn khác nhau mà mô hình đọc được. Thông tin về xuất PDF cũng nằm ở hai trang: `PDF Export` nói trình ghi PDF đã tích hợp sẵn, còn `Security` nói cần PDFKit. Nếu top-k chỉ chứa đoạn từ một trong hai trang, mô hình có thể trả lời dứt khoát mà bỏ qua mâu thuẫn trong tài liệu.

## 2. Chunking, BM25, flat RAG

| Câu hỏi | Gold page | `fixed` top-6 có gold? | `heading` top-6 có gold? |
|---|---|---|---|
| … | … | … | … |

Vì sao breadcrumb và tokenizer tách `camelCase` giúp BM25?

## 3. Agentic loop

| Câu | Số bước | Chuỗi hành động | Dừng vì |
|---|---|---|---|
| (dừng ngay bước 1) | | | |
| (phải `follow_links`) | | | |
| q24 hoặc q25 | | | |

Agentic tốn thêm bao nhiêu lời gọi LLM / token so với flat?

## 4. Compiled wiki

- Dòng `CONFLICT:` tìm được (trích nguyên văn) và kết quả kiểm tra trên trang gốc: …
- Chi phí index wiki (`out/index_costs.json`): … lời gọi, … token vào / … token ra.

## 5. Knowledge graph

| Loại node / quan hệ | Số lượng | Lớp |
|---|---|---|
| … | … | … |

- Tỉ lệ triple bị loại: sai ontology …%, sai evidence …%.
- 3 triple hữu ích nhất: …
- 1 triple sai lọt qua bộ lọc, và vì sao lọt: …

## 6. GraphRAG

- q11: trang nào lọt vào subgraph? So với top-6 của flat: …
- Bỏ hub cut-off thì sao (số node, chất lượng câu trả lời): …

## 7. Benchmark

Dán bảng chính từ `out/benchmark.md`:

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|

1. Hệ thống thắng ở từng loại câu, và vì sao (1–2 câu cụ thể làm dẫn chứng): …
2. Recall có giải thích được accuracy không? Trường hợp recall cao mà vẫn sai: …
3. Điểm hoà vốn của wiki / graph (cách tính và kết quả): …
4. Kiểm tra tay 5 câu: đồng ý với judge …/5. Thiên lệch có thể có khi judge cùng model với generator: …

Giới hạn của kết quả (cỡ mẫu, số lần chạy, giá token có thật hay placeholder): …

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật của công ty, tôi sẽ chọn … vì …"*

(3–5 câu, dựa trên số liệu ở mục 7.)
