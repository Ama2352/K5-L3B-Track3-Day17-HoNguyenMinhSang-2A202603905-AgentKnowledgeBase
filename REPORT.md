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

Cùng dùng BM25, tắt embedding và lấy 6 chunk đầu. Kết quả là số trang gold khác nhau tìm được trên tổng số trang gold của mỗi câu.

| Câu hỏi | Gold page | `fixed` top-6 | `heading` top-6 |
|---|---|---:|---:|
| q01 | WebGL | 1/1 | 1/1 |
| q06 | Self Links, Graph Centrality | 2/2 | 2/2 |
| q07 | Graph Centrality | 1/1 | 1/1 |
| q10 | 3D View, Map Mode | 1/2 | 1/2 |
| q11 | PDF Export, Security, Platforms and Dependencies | 2/3 | 3/3 |

Cả hai tìm thấy ít nhất một trang gold ở 5/5 câu. `heading` tìm được 8/9 trang gold tính theo từng câu, so với 7/9 của `fixed`, nhờ đưa trang PDF Export vào hạng 6 ở q11. Ở q10, cả hai chỉ tìm được trang 3D View và đều bỏ sót Map Mode.

Breadcrumb đưa tên trang và đề mục vào nội dung chunk mà BM25 lập chỉ mục. Chẳng hạn, `PDF Export > Dependencies` giữ các từ về xuất PDF ngay cả khi phần thân mở đầu bằng “None”. Tokenizer giữ tên `chart.load` và thêm `chart`, `load`, đồng thời tách `setMapMode` thành `set`, `map`, `mode`. Nhờ vậy, cả truy vấn dùng tên API đầy đủ và truy vấn viết bằng từ thông thường đều có thể khớp.

## 3. Agentic loop

Trace chạy với `codex-cli`, Luna làm judge và Sol sinh câu trả lời. Số bước chỉ đếm lượt judge sau lần tìm kiếm ban đầu.

| Câu | Số bước | Chuỗi hành động | Dừng vì |
|---|---:|---|---|
| q01, kiểm tra hỗ trợ WebGL | 1 | `answer` | Đủ bằng chứng để nêu `GraphNexus.webGLSupport()` |
| Câu bổ sung, tìm trang ngay sau Platforms and Dependencies theo liên kết điều hướng | 4 | `open_page` → `search` → `follow_links` → `answer` | Danh sách liên kết xác nhận **Vue Reference** là trang kế tiếp |
| q24, giá giấy phép theo số lập trình viên | 2 | `search` (+1 mục) → `search` (+0 mục) | Không có bằng chứng mới. Agent trả lời “The documentation does not cover this.” |

| Câu | Agentic, lời gọi và token vào/ra | Flat, lời gọi và token vào/ra |
|---|---:|---:|
| q01 | 2 · 1.092 / 49 | 1 · 632 / 37 |
| Câu điều hướng | 5 · 7.204 / 219 | 1 · 939 / 9 |
| q24 | 3 · 2.932 / 91 | 1 · 994 / 9 |
| **Tổng** | **10 · 11.228 / 359** | **3 · 2.565 / 55** |

Agentic thêm 7 lời gọi judge trên ba câu. Token là ước tính từ `codex-cli`. Ở q01, agent đã có đủ bằng chứng ngay từ đầu nhưng vẫn cần một lượt judge. Ở câu điều hướng, `follow_links` bổ sung dữ liệu mà chunk văn bản của Flat RAG bỏ sót. Câu này được dùng riêng để kiểm tra tool và không có trong 25 câu benchmark.

## 4. Compiled wiki

Wiki biên dịch 110 trang nguồn thành 22 bài chủ đề, nhận diện 16 bản sao khác section và đánh dấu 17 dòng mâu thuẫn cần kiểm tra.

> CONFLICT: PDF chart export requires PDFKit and can optionally use SVG-to-PDFKit [graph-nexus-about-security] [graph-nexus-integrations-third-party-libraries] vs the built-in PDF writer requires no extra dependency, import, or script tag [graph-nexus-features-pdf-export]

Đối chiếu với bản gốc, [Security](data/raw/graph-nexus-about-security.md#nexus-is-inherently-secure) ghi cần PDFKit và có thể dùng thêm SVG-to-PDFKit. [PDF Export](data/raw/graph-nexus-features-pdf-export.md#dependencies) ghi trình xuất PDF được tích hợp và không cần cài hay import thêm. [Platforms and Dependencies](data/raw/graph-nexus-integrations-third-party-libraries.md#runtime-dependencies) cũng ghi PDF export dùng PDFKit.

Lần build đầy đủ ghi nhận 132 lượt gọi (110 lượt tạo ghi chú, 22 lượt biên dịch), 213.726 token vào và 54.940 token ra. Chi phí lập chỉ mục ước tính **0,4144 USD** theo cấu hình lab. Token từ `codex-cli` là số ước tính. Số liệu nằm trong `out/index_costs.json`.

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
