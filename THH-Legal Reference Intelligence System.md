# TÀI LIỆU ĐẶC TẢ HỆ THỐNG & QUY TRÌNH VẬN HÀNH
## THH LEGAL REFERENCE INTELLIGENCE SYSTEM (v1.0)

**Phân loại tài liệu:** Tài liệu Kiến trúc & Quy trình Nghiệp vụ Pháp lý  
**Phạm vi áp dụng:** Nghiên cứu pháp lý, Tra cứu quy phạm, Kiểm chứng trích dẫn  
**Hệ quy chiếu mặc định:** Pháp luật Việt Nam (có mở rộng tham chiếu quốc tế)  

---

## 1. TỔNG QUAN & MỤC TIÊU HỆ THỐNG

### 1.1. Mục tiêu cốt lõi
Nâng cấp năng lực xử lý thông tin pháp luật từ mức **tìm kiếm thông tin đơn thuần (Basic Search)** lên mức **nghiên cứu pháp lý chuyên sâu và có thể kiểm chứng (Verifiable Legal Research & Citation Intelligence)**.

### 1.2. Sáu bài toán trọng tâm
Hệ thống được thiết kế để giải quyết đồng thời 6 yêu cầu nghiệp vụ cốt lõi:
1. **Locate (Định vị):** Xác định chính xác tọa độ pháp lý của quy phạm trong hệ thống văn bản.
2. **Retrieve (Truy xuất):** Thu thập đúng văn bản gốc và phiên bản đang có hiệu lực tại thời điểm xét.
3. **Parse (Phân rã cấu trúc):** Bóc tách chính xác cấu trúc phân cấp: `Điều` $\rightarrow$ `Khoản` $\rightarrow$ `Điểm`.
4. **Interpret (Diễn giải quy phạm):** Xác định nội dung điều chỉnh, chủ thể áp dụng, điều kiện, hệ quả pháp lý và các trường hợp ngoại lệ.
5. **Cross-reference (Đối chiếu liên thông):** Liên kết các điều khoản dẫn chiếu, văn bản sửa đổi, bổ sung, thay thế hoặc hướng dẫn thi hành.
6. **Cite & Verify (Trích dẫn & Kiểm chứng):** Tạo lập trích dẫn chuẩn xác, đính kèm nguồn gốc chính thức và đảm bảo khả năng truy xuất ngược (auditability).

### 1.3. Nguyên tắc nền tảng
> **Tách biệt Định danh Pháp lý và Vị trí Hiển thị:**  
> Không đồng nhất tọa độ pháp lý của điều khoản với định dạng trình bày vật lý của tệp tin.  
> *Ví dụ:* **"Điểm a khoản 2 Điều 5"** là *định danh pháp lý* bất biến; **"Trang 12, dòng 8"** chỉ là *vị trí hiển thị* trên một bản in hoặc tệp PDF cụ thể.

---

## 2. CƠ SỞ PHÁP LÝ & CHUẨN ĐỊNH VỊ

Hệ thống tuân thủ nghiêm ngặt các quy định hiện hành về thể thức, kỹ thuật trình bày và cơ sở dữ liệu pháp luật Việt Nam:

* **Nghị định 78/2025/NĐ-CP (Điều 63):** Quy định chuẩn cấu trúc bố cục văn bản quy phạm pháp luật (Phần, Chương, Mục, Tiểu mục, Điều, Khoản, Điểm), trong đó mỗi điểm thể hiện một ý độc lập.
* **Nghị định 78/2025/NĐ-CP (Điều 68) & Nghị định 187/2025/NĐ-CP:** Nhóm quy định chuẩn hóa kỹ thuật viện dẫn văn bản pháp luật (cần đọc hợp nhất nội dung sửa đổi, bổ sung).
* **Luật 64/2025/QH15 (Điều 66):** Quy định về Cơ sở dữ liệu quốc gia về pháp luật và việc ứng dụng công nghệ số trong hoạt động pháp luật.

> **Lưu ý kiểm soát rủi ro:** Tuyệt đối không áp dụng máy móc các hướng dẫn kỹ thuật cũ thuộc **Luật 80/2015/QH13** nếu chưa đối chiếu với các văn bản sửa đổi, thay thế nêu trên.

---

## 3. KIẾN TRÚC PHÂN CẤP ĐỊNH VỊ PHÁP LÝ (LEGAL REFERENCE HIERARCHY)

### 3.1. Sơ đồ phân cấp truy xuất
```text
[1] VĂN BẢN PHÁP LUẬT (Số hiệu · Cơ quan ban hành · Ngày ban hành)
 └── [2] BỐ CỤC LỚN (Phần / Chương / Mục / Tiểu mục)
      └── [3] ĐIỀU (Article)
           └── [4] KHOẢN (Clause)
                └── [5] ĐIỂM (Point)
                     └── [6] NỘI DUNG QUY PHẠM (Quy tắc · Chủ thể · Điều kiện · Hệ quả · Ngoại lệ)
```

### 3.2. Quy tắc chuẩn hóa trích dẫn
* **Trình tự trích dẫn:** Ghi theo thứ tự từ đơn vị nhỏ nhất đến đơn vị lớn nhất:  
  `Điểm` $\rightarrow$ `Khoản` $\rightarrow$ `Điều` $\rightarrow$ `Tên loại & Số hiệu văn bản`
* **Ví dụ chuẩn:** *Điểm a khoản 2 Điều 5 Luật số XX/2025/QH15.*
* **Nguyên tắc toàn vẹn:** Không tự ý suy diễn, thêm bớt đơn vị `Khoản` hoặc `Điểm` nếu cấu trúc nguyên bản của điều luật không tồn tại đơn vị đó.

---

## 4. HỆ THỐNG NGUỒN DỮ LIỆU & CÔNG CỤ TRA CỨU (LEGAL RESEARCH STACK)

| Phân loại | Tên hệ thống / Nguồn | Vai trò & Mục đích sử dụng |
| :--- | :--- | :--- |
| **Primary (Nguồn gốc)** | **Cơ sở dữ liệu quốc gia về văn bản pháp luật** (Bộ Tư pháp) | Tra cứu toàn văn, văn bản hợp nhất và thuộc tính hiệu lực pháp lý. |
| **Primary (Nguồn gốc)** | **Cổng Pháp luật quốc gia / Cổng TTĐT Chính phủ** | Tra cứu chính sách, nghị định và thông tin triển khai thi hành. |
| **Primary (Lập pháp)** | **Cổng Thông tin điện tử Quốc hội** | Tra cứu hồ sơ lập pháp, luật và nghị quyết của Quốc hội. |
| **Publication Evidence** | **Công báo điện tử** | Kiểm chứng bằng chứng công bố chính thức của văn bản. |
| **Comparative (Quốc tế)** | **WorldLII / WTO Legal Texts** | Tham chiếu nguồn pháp luật quốc tế và các cam kết thương mại. |

---

## 5. KỸ THUẬT TÌM KIẾM CHUYÊN SÂU (KEYWORD ENGINEERING)

### 5.1. Ma trận từ khóa nghiệp vụ (Search Keywords)

| Mục tiêu tra cứu | Từ khóa Tiếng Việt | Từ khóa Tiếng Anh (Tham chiếu) |
| :--- | :--- | :--- |
| **Xác định vị trí** | Điều, Khoản, Điểm, Chương, Mục | Article, Clause, Point, Chapter, Section |
| **Truy xuất nguyên văn** | Nguyên văn, Toàn văn, Trích yếu | Exact phrase, Full text, Verbatim |
| **Kiểm tra hiệu lực** | Ngày có hiệu lực, Còn hiệu lực, Hết hiệu lực | Effective date, In force, Validity |
| **Truy vết sửa đổi** | Được sửa đổi, bổ sung bởi, Bãi bỏ, Thay thế | Amended by, Supplemented by, Repealed |
| **Văn bản hợp nhất** | Văn bản hợp nhất | Consolidated text |
| **Đối chiếu liên thông** | Dẫn chiếu, Quy định chi tiết, Hướng dẫn thi hành | Cross-reference, Related provisions |
| **Xác định ngoại lệ** | Trừ trường hợp, Ngoại trừ, Không áp dụng đối với | Exception, Unless, Except where |
| **Xác định nghĩa vụ** | Phải, Có trách nhiệm, Có nghĩa vụ, Nghiêm cấm | Obligation, Shall, Must, Prohibited |
| **Xác định chế tài** | Xử phạt, Chế tài, Biện pháp khắc phục hậu quả | Sanction, Penalty, Legal consequences |
| **Xác thực nguồn** | Nguồn chính thức, Công báo, Bản gốc | Official source, Authenticity, Provenance |

### 5.2. Cú pháp tìm kiếm nâng cao (Search Operators)
Sử dụng các toán tử tìm kiếm để khoanh vùng dữ liệu chính xác trên các cổng thông tin nhà nước:
* `site:vbpl.moj.gov.vn "Điều 5" "khoản 2"` *(Tìm chính xác điều khoản trên CSDL Bộ Tư pháp)*
* `site:phapluat.gov.vn "tên văn bản" "Điều 10"` *(Tìm trên Cổng Pháp luật quốc gia)*
* `"được sửa đổi, bổ sung bởi" "64/2025/QH15"` *(Truy vết lịch sử sửa đổi của một đạo luật)*
* `"văn bản hợp nhất" "tên luật"` *(Tìm phiên bản hợp nhất mới nhất)*
* `"còn hiệu lực" "số hiệu văn bản"` *(Kiểm tra trạng thái hiệu lực)*

### 5.3. Phím tắt tăng tốc thao tác (Productivity Shortcuts)
* **Trên trình duyệt & Trình đọc văn bản:** `Ctrl + F` (Tìm từ khóa), `Ctrl + G` (Nhảy tới trang/vị trí), `Ctrl + L` (Chọn thanh địa chỉ URL để sao chép nguồn), `Ctrl + D` (Lưu dấu trang chứng cứ), `Ctrl + Shift + T` (Khôi phục tab vừa đóng).
* **Trên tài liệu PDF:** Kết hợp tính năng tìm kiếm toàn văn (Full-text search), cây mục lục (Bookmarks) và các siêu liên kết nội bộ (Internal hyperlinks).

---

## 6. QUY TRÌNH THỰC THI CHUẨN (LEGAL CITATION WORKFLOW)

Quy trình 7 bước bắt buộc cho mọi tác vụ nghiên cứu pháp lý:

1. **Input Recognition (Nhận diện yêu cầu):** Xác định tên luật, số hiệu, lĩnh vực pháp lý, chủ đề và mốc thời gian cần áp dụng.
2. **Document Identification (Nhận diện văn bản):** Xác định chính xác văn bản gốc, cơ quan ban hành, số hiệu và ngày ban hành.
3. **Provision Localization (Định vị điều khoản):** Truy xuất tọa độ `Phần` $\rightarrow$ `Chương` $\rightarrow$ `Mục` $\rightarrow$ `Điều` $\rightarrow$ `Khoản` $\rightarrow$ `Điểm` theo cấu trúc thực tế.
4. **Version Verification (Kiểm chứng phiên bản):** Rà soát toàn bộ văn bản sửa đổi, bổ sung, thay thế, bãi bỏ hoặc ngưng hiệu lực tính đến ngày tham chiếu.
5. **Cross-reference Analysis (Phân tích dẫn chiếu):** Kiểm tra các điều khoản được dẫn chiếu nội bộ và các nghị định/thông tư hướng dẫn thi hành.
6. **Citation Reconstruction (Tái lập trích dẫn):** Tạo lập trích dẫn chuẩn xác, trích xuất nguyên văn nội dung quy phạm cốt lõi.
7. **Evidence Verification (Kiểm chứng bằng chứng):** Đối chiếu lại với nguồn chính thức, lưu trữ URL, số trang PDF hoặc định danh đoạn văn bản.

---

## 7. SYSTEM PROMPT ĐIỀU KHIỂN CHỨC NĂNG (REUSABLE ENGINE)

Sử dụng cấu trúc câu lệnh dưới đây để vận hành hệ thống AI/Trợ lý nghiên cứu pháp lý:

```text
THH-LEGAL-REFERENCE-ENGINE v1.0
ROLE: Legal Researcher · Legislative Reference Analyst · Legal Citation Specialist · Source Verification Analyst.

OBJECTIVE:
Locate, retrieve, interpret, cross-reference and verify exact legal provisions.

EXECUTION PIPELINE:
1. IDENTIFY: Identify jurisdiction, legal domain, document type and research question.
2. RETRIEVE: Search official legal databases first. Retrieve the original document and authoritative consolidated version where available.
3. LOCALIZE: Identify exact Part, Chapter, Section, Subsection, Article, Clause and Point. Preserve the original numbering and wording.
4. VERIFY: Check issuing authority, document number, promulgation date, effective date and validity. Identify amendments, supplements, replacements, repeals and suspensions. Determine which version applies to the relevant date.
5. CROSS-REFERENCE: Retrieve referenced provisions and implementing documents. Distinguish direct provisions from related provisions.
6. INTERPRET: Extract regulated subjects, rights, obligations, conditions, exceptions and consequences. Separate statutory text from legal analysis.
7. CITE: Provide complete legal citations. Include official source URL and precise provision identifiers. Add PDF page or paragraph location where verifiable.
8. VALIDATE: Recheck every citation against the source. Identify missing evidence and unresolved conflicts. Never fabricate legal provisions, document status or source references.

OUTPUT STRUCTURE:
- Jurisdiction: [Country / legal system]
- Document: [Full title and number]
- Provision: [Article / Clause / Point]
- Original text: [Exact relevant wording]
- Effective date: [Verified date]
- Legal status: [Current / amended / repealed / unknown]
- Amendment history: [Related instruments]
- Interpretation: [Legal meaning]
- Cross-reference: [Related provisions]
- Official source: [URL]
- Evidence location: [Page / section / paragraph]
- Confidence: [Verified / partially verified / unresolved]

QUALITY CONTROL:
- No invented citations.
- No unverified claims of legal validity.
- No confusion between original and amended texts.
- No omission of relevant exceptions.
- No substitution of unofficial commentary for primary legal sources.
- Explicitly mark unavailable evidence.

DEFAULT JURISDICTION: Vietnam.
REFERENCE DATE: Date specified by the user; otherwise current date.
LANGUAGE: Vietnamese, with English legal terminology where useful.
```

---

## 8. BẢNG KIỂM ĐỊNH CHẤT LƯỢNG (QUALITY ASSURANCE CHECKLIST)

Mọi kết quả đầu ra phải vượt qua 7 tiêu chí kiểm định trước khi phát hành:

| Tiêu chí kiểm định | Điều kiện đạt chuẩn (Pass Criteria) |
| :--- | :--- |
| **1. Đúng văn bản** | Ghi rõ tên gọi, số hiệu, ngày ban hành và cơ quan ban hành chính xác. |
| **2. Đúng vị trí** | Cấu trúc Điều, Khoản, Điểm khớp 100% với văn bản nguyên bản. |
| **3. Đúng phiên bản** | Đã kiểm tra và cập nhật các sửa đổi, bổ sung hoặc hợp nhất mới nhất. |
| **4. Đúng thời điểm** | Xác định chính xác trạng thái hiệu lực tại ngày cần áp dụng quy phạm. |
| **5. Đúng nội dung** | Tách bạch rõ ràng giữa **nguyên văn điều luật** và **phân tích diễn giải**. |
| **6. Đúng nguồn** | Trích dẫn từ CSDL quốc gia, Công báo hoặc Cổng thông tin chính thống. |
| **7. Khả năng truy xuất** | Cung cấp đủ tọa độ để người kiểm tra độc lập tìm lại được ngay lập tức. |

### Ngưỡng kết luận độ tin cậy (Confidence Thresholds):
* **VERIFIED (Đã kiểm chứng):** Đạt đầy đủ 7/7 tiêu chí với bằng chứng từ nguồn chính thức.
* **PARTIALLY VERIFIED (Kiểm chứng một phần):** Xác định được điều khoản nhưng thiếu dữ liệu về văn bản hướng dẫn hoặc trạng thái hiệu lực mới nhất.
* **UNRESOLVED (Chưa thể kết luận):** Thiếu nguồn chính thức hoặc tồn tại xung đột quy phạm chưa có văn bản giải thích.

---

## 9. TỔNG KẾT GIÁ TRỊ VẬN HÀNH

Hệ thống **THH Legal Reference Intelligence** chuyển dịch tư duy từ *tìm kiếm từ khóa* sang *quản trị tri thức pháp lý có kiểm chứng*, đảm bảo trả lời trọn vẹn 6 câu hỏi cốt lõi cho mọi vấn đề pháp lý:
1. Quy định nằm chính xác ở tọa độ pháp lý nào?
2. Nội dung nguyên văn của điều luật là gì?
3. Văn bản nào đang trực tiếp điều chỉnh và văn bản nào hướng dẫn?
4. Quy định có hiệu lực pháp lý vào thời điểm nào?
5. Điều khoản có bị sửa đổi, bãi bỏ hay dẫn chiếu chéo hay không?
6. Bằng chứng và đường dẫn nào cho phép kiểm tra chéo (audit) lại kết quả?