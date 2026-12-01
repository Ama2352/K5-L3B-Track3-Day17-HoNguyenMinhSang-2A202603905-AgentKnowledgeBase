# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Hồ Nguyễn Minh Sang · **MSSV:** 2A202603905 · **Provider / model:** `LLM_PROVIDER=codex-cli`, `MODEL_STRONG=gpt-6.2-sol`, `MODEL_FAST=gpt-6-luna`

## 0. Đọc repo

- Benchmark dùng chung câu hỏi, model sinh và thang điểm. Các hệ retrieval dùng chung `generate()`. `llm.usage()` lưu số liệu theo thread, `llm.imap()` gộp số liệu worker vào thread cha và `run_one()` tách lượt chấm khỏi số lượt gọi của hệ thống.
- Front matter có URL, tiêu đề, section, `prev`, `next`, `links`, `symbols`. `next` và `links` phục vụ duyệt agentic và tạo cạnh `NEXT`/`LINKS_TO`. `symbols` dùng cho `MENTIONS`/`MEMBER_OF`. `prev` lưu điều hướng ngược. Slug lấy từ tên tệp.
- Bộ câu hỏi gồm `single_hop` (13), `multi_hop` (4), `cross_component` (3), `aggregation` (2), `conflict` (1) và `unanswerable` (2). Từ phép thử CP2, mình kỳ vọng Flat dễ thiếu bằng chứng ở nhóm nhiều nguồn, nhất là `cross_component` và `conflict`.

## 1. Khám phá corpus

| Mục tài liệu | Số trang | Mục tài liệu | Số trang |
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

| Câu hỏi | Trang tham chiếu | Trang tìm được với `fixed` | Trang tìm được với `heading` |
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

| Câu | Số bước | Chuỗi hành động | Lý do dừng |
|---|---:|---|---|
| q01, kiểm tra hỗ trợ WebGL | 1 | `answer` | Đủ bằng chứng để nêu `GraphNexus.webGLSupport()` |
| Câu bổ sung, tìm trang ngay sau Platforms and Dependencies theo liên kết điều hướng | 4 | `open_page` → `search` → `follow_links` → `answer` | Danh sách liên kết xác nhận **Vue Reference** là trang kế tiếp |
| q24, giá giấy phép theo số lập trình viên | 2 | `search` (thêm 1 mục) → `search` (không thêm mục nào) | Không có bằng chứng mới. Agent trả lời “The documentation does not cover this.” |

| Câu | Hệ thống | Lượt gọi LLM | Token vào | Token ra |
|---|---|---:|---:|---:|
| q01 | Agentic | 2 | 1.092 | 49 |
| q01 | Flat | 1 | 632 | 37 |
| Câu điều hướng | Agentic | 5 | 7.204 | 219 |
| Câu điều hướng | Flat | 1 | 939 | 9 |
| q24 | Agentic | 3 | 2.932 | 91 |
| q24 | Flat | 1 | 994 | 9 |
| **Tổng** | **Agentic** | **10** | **11.228** | **359** |
| **Tổng** | **Flat** | **3** | **2.565** | **55** |

Agentic thêm 7 lời gọi judge trên ba câu. Token là ước tính từ `codex-cli`. Ở q01, agent đã có đủ bằng chứng ngay từ đầu nhưng vẫn cần một lượt judge. Ở câu điều hướng, `follow_links` bổ sung dữ liệu mà chunk văn bản của Flat RAG bỏ sót. Câu này được dùng riêng để kiểm tra tool và không có trong 25 câu benchmark.

## 4. Compiled wiki

Wiki biên dịch 110 trang nguồn thành 22 bài chủ đề, nhận diện 16 bản sao khác section và đánh dấu 17 dòng mâu thuẫn cần kiểm tra.

> CONFLICT: PDF chart export requires PDFKit and can optionally use SVG-to-PDFKit [graph-nexus-about-security] [graph-nexus-integrations-third-party-libraries] vs the built-in PDF writer requires no extra dependency, import, or script tag [graph-nexus-features-pdf-export]

Đối chiếu với bản gốc, [Security](data/raw/graph-nexus-about-security.md#nexus-is-inherently-secure) ghi cần PDFKit và có thể dùng thêm SVG-to-PDFKit. [PDF Export](data/raw/graph-nexus-features-pdf-export.md#dependencies) ghi trình xuất PDF được tích hợp và không cần cài hay import thêm. [Platforms and Dependencies](data/raw/graph-nexus-integrations-third-party-libraries.md#runtime-dependencies) cũng ghi PDF export dùng PDFKit.

Lần build đầy đủ ghi nhận 132 lượt gọi (110 lượt tạo ghi chú, 22 lượt biên dịch), 213.726 token vào và 54.940 token ra. Chi phí lập chỉ mục ước tính **0,4144 USD** theo cấu hình lab. Token từ `codex-cli` là số ước tính. Số liệu nằm trong `out/index_costs.json`.

## 5. Knowledge graph

Graph đầy đủ có **1.084 node** và **3.781 cạnh**. Lớp suy ra không tạo thêm node.

| Loại node từ metadata | Số node | Loại node do LLM thêm | Số node |
| --- | ---: | --- | ---: |
| Page | 110 | Feature | 213 |
| Section | 11 | Option | 129 |
| Symbol | 266 | Value | 112 |
| Object | 11 | Component | 94 |
|  |  | Method | 57 |
|  |  | Library | 34 |
|  |  | Event | 28 |
|  |  | Mode | 19 |
| **Cộng** | **398** | **Cộng** | **686** |

| Quan hệ từ metadata | Số cạnh | Quan hệ do LLM trích | Số cạnh | Quan hệ suy ra | Số cạnh |
| --- | ---: | --- | ---: | --- | ---: |
| `IN_SECTION` | 110 | `CONFIGURED_BY` | 214 | `MENTIONED_IN` | 1.148 |
| `NEXT` | 95 | `PART_OF` | 209 | `RELATED` | 580 |
| `LINKS_TO` | 347 | `REQUIRES` | 152 |  |  |
| `MENTIONS` | 434 | `DEFAULT_IS` | 103 |  |  |
| `MEMBER_OF` | 256 | `ALTERNATIVE_TO` | 46 |  |  |
|  |  | `IGNORES` | 40 |  |  |
|  |  | `INCOMPATIBLE_WITH` | 33 |  |  |
|  |  | `REPLACED_BY` | 14 |  |  |
| **Cộng** | **1.242** | **Cộng** | **811** | **Cộng** | **1.728** |

Trong 811 triple ứng viên từ 110 phản hồi, bộ lọc loại **0/811 (0%)** vì sai ontology và **0/811 (0%)** vì evidence không đạt. Bản chỉ dùng metadata và lớp derived có 398 node, 1.398 cạnh. Bản đầy đủ dùng 110 lượt gọi, 147.480 token vào và 51.779 token ra, với chi phí ước tính **0,8127 USD**.

Ba triple hữu ích trong lần chạy gồm

- `view3d —INCOMPATIBLE_WITH→ map mode`, giải thích vì sao bật bản đồ khiến tùy chọn 3D bị bỏ qua ở q10. [3D View](data/raw/graph-nexus-features-3d-view.md)
- `pageRank —IGNORES→ Self Links`, trả lời phần PageRank của q06. [Self Links](data/raw/graph-nexus-features-self-links.md)
- `chart.layout —DEFAULT_IS→ Organic`, trả lời phần layout mặc định của q03. [Layout Basics](data/raw/graph-nexus-basics-layout-basics.md)

Triple `chart.load —INCOMPATIBLE_WITH→ map mode` diễn đạt sai phạm vi của tài liệu. Nguồn chỉ nói rằng tải dữ liệu **sau khi** gọi `chart.map().show()` sẽ đóng bản đồ và quay về network mode. Evidence có thật và quan hệ thuộc ontology nên bộ lọc vẫn giữ triple, dù đã mất điều kiện về thứ tự gọi. [Map Mode](data/raw/graph-nexus-basics-map-mode.md)

## 6. GraphRAG

Ở q11, cả GraphRAG và Flat top-6 đều tìm được **3/3 trang gold** gồm PDF Export, Security và Platforms and Dependencies. Trong các đoạn được gửi cho model, GraphRAG xếp PDF Export đầu tiên. Ba trang còn lại của Flat top-6 là Architecture, Nexus Documentation và Chart Export.

| Giới hạn mở rộng qua hub | Số node | Số cạnh | Số trang trong subgraph | Câu trả lời q11 |
|---|---:|---:|---:|---|
| Dừng mở rộng ở hub có bậc trên 40 | 194 | 401 | 51 | Cần PDFKit |
| Không giới hạn bậc | 366 | 975 | 93 | Cần PDFKit |

Bỏ ngưỡng thêm 42 trang và câu trả lời vẫn như cũ. GraphRAG chọn đoạn `Introduction` của PDF Export và giữ một fact rằng trình ghi PDF được tích hợp. Ngữ cảnh thiếu câu đầy đủ trong `Dependencies` nói không cần cài hay import thêm. Hai fact từ Security và Platforms and Dependencies cùng nêu PDFKit, và model bỏ sót mâu thuẫn dù recall ở cấp trang đạt 100%.

## 7. Benchmark

Đã chạy 150 lượt (6 hệ thống × 25 câu), 0 lỗi. Sol sinh và chấm câu trả lời, Luna điều khiển retrieval của Agentic. Bảng từng câu và chi phí index nằm trong [out/benchmark.md](out/benchmark.md).

| Hệ thống | Độ chính xác | Truy hồi trang gold | Độ trễ (giây) | Lượt gọi LLM | Token vào | Token ra | Chi phí mỗi câu (USD) | Số lỗi |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `closed_book` | 36% | 0% | 13.68 | 1.0 | 67 | 42 | 0.0006 | 0 |
| `flat` | 86% | 93% | 10.26 | 1.0 | 1137 | 55 | 0.0028 | 0 |
| `agentic` | 88% | 92% | 23.72 | 2.3 | 2368 | 89 | 0.0025 | 0 |
| `wiki` | 74% | 98% | 10.74 | 1.0 | 1735 | 45 | 0.0039 | 0 |
| `graph` | 76% | 93% | 10.98 | 1.0 | 2737 | 42 | 0.0059 | 0 |
| `hybrid` | 78% | 98% | 12.04 | 1.0 | 2820 | 41 | 0.0061 | 0 |

**Theo loại câu.** Flat và Agentic cùng dẫn đầu `single_hop` (92%). Ở q03, cả hai nêu đúng layout organic và tính chất force-directed. Flat, Agentic và Wiki cùng dẫn `multi_hop` (88%). Ở q17, cả ba nêu được Beta dùng được trong production và giải thích rủi ro thay đổi API. Agentic dẫn `aggregation` (100%) nhờ trả lời đầy đủ hơn ở q07. Wiki dẫn `conflict` (100%, một câu) nhờ nêu cả hai phía về PDFKit ở q11. Flat, Agentic, Graph và Hybrid cùng đạt 67% ở `cross_component`. Graph và Hybrid trả lời đủ hơn ở q09 nhưng hụt q14. Năm hệ truy hồi đều đạt 100% ở `unanswerable`. Closed-book nhầm SDK ở q24 và bịa giá 0 USD.

**Recall và accuracy.** Graph đạt recall 100% ở q17 nhưng từ chối trả lời và nhận 0 điểm. Flat đạt recall 50% ở q10 nhưng vẫn nhận 1 điểm vì trang 3D View chứa cả chi tiết bản đồ luôn 2D và `view3d` bị bỏ qua. Recall cấp trang đo độ phủ nguồn. Việc chọn đoạn chứa đúng bằng chứng quyết định liệu nguồn đó có giúp trả lời được câu hỏi hay không.

**Hòa vốn.** Số câu hòa vốn là `chi phí index / (chi phí Flat mỗi câu − chi phí hệ có index mỗi câu)` khi mẫu số dương. So với Flat (0,002822 USD/câu), Wiki đắt thêm 0,001102 USD/câu và Graph đắt thêm 0,003069 USD/câu, nên cả hai không hòa vốn theo chi phí token trong phép đo này. Hybrid cũng dùng index của Graph và đắt hơn Flat.

**Kiểm tra judge.** Chấm tay theo đáp án tham chiếu và đồng ý **5/5** với judge. Các ca là q03/Flat (1), q06/Agentic (1), q10/Flat (1), q11/Wiki (1) và q24/Closed-book (0). Judge cùng model có thể ưu ái cách diễn đạt quen thuộc hoặc câu dài. Mẫu kiểm nhỏ và chỉ có một lần chạy. Token từ CLI là ước tính. Cột USD dùng giá cấu hình và loại trừ chi phí judge.

**Bootstrap ghép cặp.** Lấy mẫu lại 25 câu có hoàn lại, 1.000 lần với seed 2026. Agentic hơn Flat **2 điểm phần trăm**, với khoảng tin cậy 95% **[−4, +8] điểm phần trăm**. Khoảng chứa 0 nên chưa đủ bằng chứng Agentic tốt hơn trên tổng thể.

## 8. Khuyến nghị

Với bộ tài liệu SDK tương tự, mình sẽ chọn Flat làm mặc định vì đạt 86% với độ trễ trung bình 10,26 giây. Với câu tổng hợp, mình sẽ dùng Agentic khi có thể chấp nhận độ trễ trung bình 23,72 giây để lấy thêm bằng chứng. Với tài liệu thường có mô tả mâu thuẫn, mình sẽ dùng Wiki cho nhóm đó và đo lại trên nhiều câu hơn vì kết quả 100% hiện dựa trên một câu.
