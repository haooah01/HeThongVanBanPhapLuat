Phân cấp điều luật tối đa
https://gemini.google.com/app/e55bdd8cf450151d
User prompt: Điều 125 ├── Khoản 1 │ ├── Điểm a │ ├── Điểm b │ └── Điểm c │ ├── Khoản 1a ├──
Khoản 2 │ ├── Điểm a │ │ ├── Đơn vị con 1 │ │ └── Đơn vị con 2 │ └── Điểm b │ └── Khoản 3 bạn thử
tư duy và tìm cách phân cấp tối đa các đơn vị này k
Response: Để phân cấp tối đa cấu trúc điều luật/quy phạm dạng Điều -> Khoản -> Điểm -> Đơn vị con mà
vẫn giữ được tính nhất quán, truy vết được và mở rộng không giới hạn (kể cả khi gặp các nút chèn như
Khoản 1a hay phân nhánh sâu hơn), cần tách cấu trúc phân cấp (hierarchy) thành các trục độc lập thay vì
nhét mọi thứ vào một cây cứng nhắc.
1. Tư duy cốt lõi: Tách "Cây cấu trúc" khỏi "Thứ tự & Phiên bản"
Trong cây của bạn đang có hai hiện tượng đặc thù:
1. Nút chèn/bổ sung thứ tự (Khoản 1a): Không nằm thuần túy theo số nguyên (1, 2, 3), mà là một
nhánh chèn sau Khoản 1. Nếu chỉ dùng level + index, bạn sẽ dễ bị lệch thứ tự hoặc khó biểu diễn 1a,
1b, hay 2.1.
2. Độ sâu không đồng đều (Điểm có thể dừng hoặc đẻ tiếp Đơn vị con): Nếu cố định 4 tầng (Điều ->
Khoản -> Điểm -> Đơn vị con), hệ thống sẽ gãy khi xuất hiện tầng thứ 5 hoặc khi một điều luật nhảy
cóc.
2. Các mô hình phân cấp tối đa (từ đơn giản đến tối ưu hệ thống)
Cách A: Phân cấp theo Đường dẫn định danh (Path / Materialized Path)
Mỗi nút mang một đường dẫn đầy đủ thể hiện toàn bộ tổ tiên và vị trí chèn:
● d125 → Điều 125
● d125.k01 → Khoản 1
● d125.k01.da → Điểm a
● d125.k01a → Khoản 1a (dùng hậu tố/khóa sắp xếp riêng để đứng ngay sau k01 và trước k02)
● d125.k02.da.s01 → Đơn vị con 1 (sub-unit 1)
● d125.k02.da.s02 → Đơn vị con 2
Ưu điểm: Dễ truy vấn theo tiền tố (LIKE 'd125.k02.%'), dễ lấy toàn bộ nhánh con, không phụ thuộc số tầng
cố định.
Cách B: Phân cấp đa chiều (Multi-Axis Decomposition) — Tối đa hóa khả năng phân tích

-- 1 of 15 --

Thay vì chỉ chia theo hình thức trình bày (Điều / Khoản / Điểm), hãy chia tối đa theo 4 chiều:
1. Trục hình thức văn bản (Structural Axis): Điều → Khoản → Điểm → Tiểu mục / Đoạn / Gạch đầu
dòng / Mệnh đề (nút lá hoặc nút nhánh tùy độ sâu thực tế).
2. Trục thứ tự & hiệu lực (Ordering & Amendment Axis): Tách số gốc (1), hậu tố chèn (a, b), và trạng
thái sửa đổi/bổ sung (ví dụ: khoản 1a được thêm vào ở bản sửa đổi nào, có thay thế hay bổ sung cho
khoản 1 không).
3. Trục ngữ nghĩa / logic pháp lý (Semantic / Rule Axis): Bên trong một Điểm hoặc Đơn vị con, tách
thành các thành phần nhỏ hơn có thể đánh địa chỉ:
○ Chủ thể áp dụng (ai bị chi phối?)
○ Điều kiện / giả định (khi nào kích hoạt?)
○ Hành vi / nghĩa vụ / quyền / chế tài (phải làm gì, cấm gì, hậu quả ra sao?)
○ Ngoại lệ / dẫn chiếu (trừ trường hợp nào, viện dẫn điều khoản nào?)
4. Trục quan hệ liên kết (Graph / Reference Axis): Liên kết ngang giữa các nút (ví dụ: Khoản 3 dẫn
chiếu hoặc loại trừ Điểm b của Khoản 2), biến cây thành đồ thị có hướng không chu trình (DAG) khi
cần phân tích tác động.
Cách C: Phân cấp theo Cây đệ quy tự tham chiếu (Self-Referencing Tree + Sort Key)
Mọi đơn vị đều là một Node (thực thể thống nhất) với các thuộc tính:
● node_id: định danh duy nhất
● parent_id: trỏ tới nút cha (hoặc null nếu là Điều 125)
● node_type: dieu | khoan | diem | doan | menh_de
● label_raw: nhãn hiển thị gốc (Khoản 1a, Điểm a, Đơn vị con 1)
● sort_path: khóa sắp xếp chuẩn hóa (ví dụ 0125.0001.0000.0000 cho Khoản 1, 0125.0001.0001.0000
cho Khoản 1a, 0125.0002.0000.0000 cho Khoản 2)
● depth: độ sâu hiện tại trong cây
3. So sánh nhanh các cách phân cấp
Tiêu chí 	Cây cố định 4 tầng Cây đệ quy +
sort_path
Phân cấp đa chiều
(Cấu trúc + Logic +
Liên kết)
Chịu tải độ sâu bất
kỳ
Kém 	Rất tốt 	Rất tốt
Xử lý nút chèn (1a,
2b)
Khó / phải sửa
schema
Tốt (nhờ sort_path) 	Rất tốt (tách nhãn &
thứ tự)
Truy vấn nhánh con
/ cây con
Trung bình 	Rất nhanh 	Rất nhanh
Phân tích điều kiện,
ngoại lệ, dẫn chiếu
Khó 	Khó 	Rất mạnh

-- 2 of 15 --

Tiêu chí 	Cây cố định 4 tầng Cây đệ quy +
sort_path
Phân cấp đa chiều
(Cấu trúc + Logic +
Liên kết)
Độ phức tạp triển
khai
Thấp 	Trung bình 	Cao hơn (nhưng bền
vững cho hệ thống
lớn)
4. Cách áp dụng thực tế nên chọn
● Nếu mục tiêu là lưu trữ, hiển thị và duyệt cây văn bản gọn nhẹ: dùng Cây đệ quy + sort_path.
● Nếu mục tiêu là xử lý dữ liệu, trích xuất quy tắc, kiểm tra mâu thuẫn hoặc tự động hóa (AI / rule
engine): dùng Phân cấp đa chiều, trong đó cây hình thức (Điều -> Khoản -> Điểm -> Đơn vị con) là
xương sống định vị, còn các nhánh logic/dẫn chiếu là lớp ngữ nghĩa gắn lên từng nút.
User prompt: Hãy thiết kế schema dữ liệu chi tiết (bảng, trường, quy tắc sinh sort_path) cho cấu trúc phân
cấp điều khoản có nút chèn như Khoản 1a và đơn vị con đa tầng.
Response: Để hỗ trợ cấu trúc phân cấp đa tầng linh hoạt, nút chèn kiểu Khoản 1a (hoặc 1b, 2.1) và khả năng
truy vết/mở rộng lâu dài, mô hình tối ưu là Cây đệ quy tự tham chiếu (clause_nodes) kết hợp sort_path
chuẩn hóa và bảng quan hệ liên kết (clause_relations).
1. Thiết kế các bảng dữ liệu chính
Bảng 1: clause_nodes (Lưu toàn bộ nút phân cấp)
Mỗi đơn vị từ Điều, Khoản, Điểm đến Đơn vị con (hoặc Đoạn, Mệnh đề sâu hơn) là một bản ghi thống nhất:
● id (UUID / BIGINT PK): định danh nội bộ của nút.
● document_id (VARCHAR / UUID, NOT NULL): định danh văn bản / bộ quy phạm / bộ dữ liệu gốc.
● parent_id (UUID / BIGINT, NULL): trỏ tới clause_nodes.id của nút cha (NULL nếu là nút gốc như Điều
125).
● node_type (VARCHAR(32), NOT NULL): loại đơn vị theo cấu trúc (article | clause | point | sub_unit |
segment).
● label_raw (VARCHAR(64), NOT NULL): nhãn hiển thị nguyên bản (Điều 125, Khoản 1, Khoản 1a, Điểm a,
Đơn vị con 1).
● base_num (INT, NOT NULL): số thứ tự gốc dùng để sắp xếp chính (125, 1, 1, 2, 1, 2).
● insert_rank (INT, NOT NULL DEFAULT 0): thứ tự chèn bổ sung sau base_num (0 cho nút gốc như
Khoản 1; 1 cho Khoản 1a; 2 cho Khoản 1b).
● sub_num (INT, NOT NULL DEFAULT 0): số thứ tự phụ nếu có phân nhánh phụ/thứ tự nhỏ hơn trong
cùng bậc (0 nếu không có).
● depth (SMALLINT, NOT NULL): độ sâu trong cây (0 = Điều, 1 = Khoản, 2 = Điểm, 3 = Đơn vị con cấp 1, 4
= Đơn vị con cấp 2...).
● sort_path (VARCHAR(255), NOT NULL, INDEX): chuỗi khóa sắp xếp chuẩn hóa toàn cây (xem quy tắc
ở mục 2).
● hierarchy_path (VARCHAR(512), NOT NULL, INDEX): đường dẫn định danh theo nhánh cha-con (ví dụ:
d125/k01/da hoặc d125/k01a).
● body_text (TEXT, NOT NULL): nội dung văn bản của nút.

-- 3 of 15 --

● version_tag (VARCHAR(32), NULL): phiên bản / đợt sửa đổi bổ sung (ví dụ: amendment_2026_01).
● is_active (BOOLEAN, NOT NULL DEFAULT TRUE): trạng thái hiệu lực.
Bảng 2: clause_relations (Lưu liên kết ngang / dẫn chiếu / loại trừ)
Tách quan hệ phi-cây ra bảng riêng để giữ clause_nodes là cây thuần túy:
● id (UUID / BIGINT PK)
● source_node_id (UUID / BIGINT, FK -> clause_nodes.id)
● target_node_id (UUID / BIGINT, FK -> clause_nodes.id)
● relation_type (VARCHAR(32)): references (dẫn chiếu) | amends (sửa đổi/bổ sung) | excludes (loại trừ) |
overrides (ưu tiên áp dụng)
● note (TEXT, NULL)
2. Quy tắc sinh sort_path (Đảm bảo đúng thứ tự khi chèn & mở rộng sâu)
Mỗi cấp phân cấp được mã hóa thành một khối cố định độ dài (ví dụ 10 ký tự cho mỗi cấp: BBBB.IIII.SSSS
hoặc BBBB_IIII_SSSS), phân tách bằng dấu chấm . giữa các cấp độ sâu:
segment=pad4(base_num)+pad3(insert_rank)+pad3(sub_num)
Trong đó:
● pad4(base_num): số nguyên đệm 4 chữ số (hỗ trợ tới 9999 mục ở mỗi cấp).
● pad3(insert_rank): thứ tự chèn đệm 3 chữ số (000 = gốc, 001 = chèn lần 1 như 1a, 002 = chèn lần 2
như 1b...).
● pad3(sub_num): thứ tự phụ đệm 3 chữ số (000 mặc định).
Áp dụng vào cây ví dụ của bạn:
● Điều 125 (base=125, ins=0, sub=0): 0125000000
● Khoản 1 (base=1, ins=0, sub=0): 0125000000.0001000000
● Khoản 1 -> Điểm a (base=1, ins=0, sub=0): 0125000000.0001000000.0001000000
● Khoản 1a (base=1, ins=1, sub=0): 0125000000.0001001000 (So sánh chuỗi: 0001000000 <
0001001000 < 0002000000 → Khoản 1a luôn nằm ngay sau Khoản 1 + toàn bộ con của Khoản 1, và
đứng trước Khoản 2.)
● Khoản 2 (base=2, ins=0, sub=0): 0125000000.0002000000
● Khoản 2 -> Điểm a (base=2, ins=0, sub=0): 0125000000.0002000000.0001000000
● Khoản 2 -> Điểm a -> Đơn vị con 1: 0125000000.0002000000.0001000000.0001000000
● Khoản 2 -> Điểm a -> Đơn vị con 2: 0125000000.0002000000.0001000000.0002000000
● Khoản 3: 0125000000.0003000000
3. Lưu ý vận hành để tránh lỗi
1. Chèn giữa hai nút đã có (1a rồi sau đó phát sinh thêm nút chen giữa 1 và 1a): dùng số thực/bước
nhảy (ví dụ insert_rank tăng theo bước 10: 0, 10, 20...) để có thể chèn 5 vào giữa mà không cần cập
nhật lại toàn bộ hàng.
2. Dịch chuyển/đổi chỗ một nhánh cha: khi đổi base_num hoặc insert_rank của nút cha, chỉ cần cập
nhật tiền tố sort_path cho chính nút đó và các nút có sort_path LIKE old_path || '%'.
3. Sắp xếp: luôn dùng ORDER BY sort_path ASC (hoặc COLLATE "C" / byte-wise sort) để thứ tự từ điển
khớp 100% với thứ tự phân cấp.

-- 4 of 15 --

User prompt: mở tối đa r đấy à
Response: Chưa đâu — phần vừa rồi mới mở theo cấu trúc cây hình thức và khóa sắp xếp (Điều / Khoản /
Điểm / Đơn vị con + sort_path + liên kết ngang). Nếu muốn "mở tối đa" thực sự cho hệ thống xử lý sâu hoặc
AI/rule engine, vẫn còn nhiều lớp có thể bóc tách tiếp:
● Phân rã ngữ nghĩa bên trong 1 câu/điểm: tách một điểm thành chủ thể, điều kiện kích hoạt, hành
vi/nghĩa vụ/quyền, chế tài, ngoại lệ (vì 1 điểm thực tế thường gộp nhiều vế logic).
● Phiên bản theo thời gian (effective_from / effective_to): nếu quy phạm thay đổi theo từng giai
đoạn hiệu lực, cần quản lý lịch sử theo khoảng thời gian chứ không chỉ cờ is_active hay version_tag
đơn giản.
● Trọng số / độ ưu tiên / xung đột: khi nhiều điều khoản cùng áp dụng hoặc loại trừ nhau, thêm lớp
quy tắc giải quyết xung đột.
● Tối ưu đọc/ghi ở quy mô lớn: tách bảng đọc nhanh hoặc đánh chỉ mục/phân mảnh (partition) nếu dữ
liệu lên tới hàng triệu nút.
Mở rộng tới đâu còn tùy bài toán thực tế của bạn đang cần lưu trữ/hiển thị văn bản, truy xuất/tìm kiếm,
hay tính toán logic/tự động hóa.
User prompt: Hãy phân tích cách bóc tách sâu ngữ nghĩa (chủ thể, điều kiện, hành vi, ngoại lệ, chế tài) bên
trong một Khoản hoặc Điểm của Điều 125.
Response: Khi đưa dữ liệu từ dạng văn bản phân cấp (Điều -> Khoản -> Điểm -> Đơn vị con) sang tầng ngữ
nghĩa / logic quy tắc, một Khoản hoặc Điểm không còn là một đoạn text nguyên khối mà trở thành một bộ
quy tắc có cấu trúc.
Thực tế, một Điểm thường gộp nhiều vế hoặc có nhiều mệnh đề phụ lồng nhau, nên bóc tách sâu cần đi
qua 5 thành phần cốt lõi và các mối quan hệ phụ thuộc giữa chúng.
1. Năm thành phần ngữ nghĩa cốt lõi trong 1 Khoản / Điểm
1. Chủ thể (actor / subject):
○ Xác định ai là đối tượng chịu sự chi phối, được trao quyền, gánh nghĩa vụ hoặc bị xử lý (ví dụ: cá
nhân, tổ chức, cơ quan có thẩm quyền, bên liên quan...).
○ Cần phân biệt chủ thể chính và chủ thể phụ/đối ứng (nếu hành vi có tác động sang bên thứ
ba).
2. Điều kiện (condition / trigger):
○ Xác định khi nào hoặc trong hoàn cảnh nào quy tắc được kích hoạt.
○ Thường chia thành:
■ Điều kiện cần/đủ (mệnh đề "nếu / khi / trong trường hợp...").
■ Điều kiện tiên quyết / trạng thái (ví dụ: đã hoàn tất thủ tục X, vượt ngưỡng Y, thuộc nhóm
Z).
■ Tổ hợp logic giữa các điều kiện: AND (đồng thời thỏa mãn) hay OR (chỉ cần một trong các
vế).
3. Hành vi / Quyền / Nghĩa vụ (action / norm_type):
○ Xác định nội dung tác động hoặc chuẩn mực hành xử gắn với chủ thể:

-- 5 of 15 --

■ Bắt buộc phải làm (obligation)
■ Bị cấm làm (prohibition)
■ Được phép làm (permission)
■ Được trao quyền/thẩm quyền (power)
○ Tách động từ hành động chính, đối tượng chịu tác động, phạm vi/thời hạn/điều kiện thực hiện.
4. Ngoại lệ (exception / carve_out):
○ Các mệnh đề làm giảm phạm vi áp dụng hoặc vô hiệu hóa quy tắc chung trong tình huống
đặc biệt (ví dụ: "trừ trường hợp...", "ngoại trừ...", "không áp dụng đối với...").
○ Cần gắn rõ ngoại lệ này đứng trên toàn bộ Khoản, chỉ một Điểm, hay chỉ một điều kiện cụ thể.
5. Chế tài / Hậu quả pháp lý (sanction / consequence):
○ Kết quả hoặc biện pháp xử lý khi vi phạm nghĩa vụ/điều cấm, hoặc hệ quả phát sinh khi hành vi
xảy ra (ví dụ: phạt tiền, buộc khắc phục hậu quả, đình chỉ, thu hồi, vô hiệu, hoặc phát sinh
quyền/nghĩa vụ tiếp theo).
○ Lưu ý: chế tài có thể nằm ngay trong cùng Điểm/Khoản hoặc dẫn chiếu sang Khoản/Điều
khác (clause_relations).
2. Các ca thực tế khiến việc bóc tách dễ sai lệch
● Một Điểm chứa nhiều hành vi hoặc nhiều nhánh điều kiện: nếu ép thành 1 bản ghi phẳng duy nhất
sẽ mất tính chính xác. Giải pháp là tách thành nhiều rule_atoms (đơn vị quy tắc nguyên tử) cùng
trỏ về node_id của Điểm/Khoản đó.
● Ngoại lệ nằm ở câu cuối hoặc ở Khoản khác: nếu chỉ đọc từng Điểm độc lập, hệ thống dễ hiểu sai
phạm vi áp dụng. Cần liên kết ngoại lệ với mục tiêu bị loại trừ (target_rule_id hoặc target_node_id).
● Dẫn chiếu chéo ("theo quy định tại điểm b khoản 1 Điều này"): không nên lưu chuỗi text dẫn chiếu
thô làm logic chính; cần phân giải thành liên kết tham chiếu có cấu trúc để kiểm tra vòng lặp hoặc
thay đổi về sau.
● Ngữ cảnh thừa kế từ nút cha: nhiều Điểm (a, b, c) dùng chung chủ thể hoặc điều kiện mở đầu của
Khoản cha. Khi bóc tách từng Điểm, phải kế thừa ngữ cảnh cha (hoặc ghi đè khi Điểm tự định nghĩa
lại).
3. Cách tổ chức dữ liệu ngữ nghĩa gắn với cây phân cấp
Thay vì nhét thêm hàng chục cột NULL vào clause_nodes, nên tách thành lớp dữ liệu ngữ nghĩa riêng gắn
với node_id:
● rule_units (Đơn vị quy tắc thuộc node_id): đại diện cho một mệnh đề/quy tắc cụ thể (norm_type,
logic_operator, priority_order, raw_span_text).
● rule_elements (Các thành phần bóc tách của rule_units): mỗi dòng là một mẩu ngữ nghĩa (role:
subject | condition | action | exception | sanction, value_text, structured_json, ref_node_id).
● rule_dependencies (Quan hệ giữa các quy tắc/điều kiện): biểu diễn AND / OR / EXCEPT_WHEN /
TRIGGERS giữa các thành phần hoặc giữa các rule_units để đánh giá logic chính xác.
Nhờ vậy, cây Điều -> Khoản -> Điểm -> Đơn vị con giữ vai trò định vị & hiển thị văn bản, còn lớp ngữ nghĩa
đóng vai trò truy vấn, đối khớp điều kiện và suy diễn quy tắc.
User prompt: Hãy lấy một ví dụ giả định về Khoản 2 Điểm a Đơn vị con 1 của Điều 125 và bóc tách chi tiết
thành chủ thể, điều kiện, hành vi, ngoại lệ, chế tài.
Response: Giả định đoạn văn bản tại nhánh Điều 125 → Khoản 2 → Điểm a → Đơn vị con 1 như sau (kèm

-- 6 of 15 --

ngữ cảnh kế thừa từ nút cha):
Điều 125 (Quản lý dữ liệu vận hành): Khoản 2: Khi xảy ra sự cố gián đoạn hệ thống quá 30 phút, đơn vị vận
hành phải thực hiện các biện pháp ứng phó sau: Điểm a: Đối với sự cố làm mất tính toàn vẹn dữ liệu giao
dịch: Đơn vị con 1: Đơn vị vận hành phải khóa tạm thời luồng ghi dữ liệu trong vòng 15 phút và gửi báo cáo
cảnh báo cho bộ phận giám sát rủi ro, trừ trường hợp hệ thống đã tự động chuyển sang cụm dự phòng đạt
chuẩn; nếu không thực hiện đúng thời hạn thì bị đình chỉ quyền xử lý lô dữ liệu trong 24 giờ.
1. Bóc tách 5 thành phần ngữ nghĩa (kèm kế thừa từ nút cha)
Thành phần (role) 	Nguồn gốc 	Nội dung bóc tách 	Dữ liệu chuẩn hóa
gợi ý
Chủ thể (subject) 	Kế thừa Khoản 2 +
nhắc lại tại Đơn vị
con 1
Đơn vị vận hành
(actor chính); Bộ
phận giám sát rủi ro
(actor nhận thông
báo)
{"primary":
"don_vi_van_hanh",
"recipient":
"bo_phan_giam_sat_
rui_ro"}
Điều kiện
(condition)
Kết hợp Khoản 2
(AND) + Điểm a
(AND)
1. Sự cố gián đoạn hệ
thống > 30 phút
2. Sự cố làm mất tính
toàn vẹn dữ liệu giao
dịch
{"logic": "AND",
"rules":
["outage_minutes >
30",
"data_integrity_lost
== true"]}
Hành vi (action) 	Tại Đơn vị con 1
(obligation, nối AND)
1. Khóa tạm thời
luồng ghi dữ liệu
(thời hạn ≤ 15 phút)
2. Gửi báo cáo cảnh
báo cho bộ phận
giám sát rủi ro
[{"verb":
"lock_write_stream",
"deadline_min": 15},
{"verb":
"send_alert_report",
"to":
"bo_phan_giam_sat_
rui_ro"}]
Ngoại lệ (exception) Mệnh đề "trừ trường
hợp..." tại Đơn vị con
1
Hệ thống đã tự động
chuyển sang cụm dự
phòng đạt chuẩn
(failover_compliant
== true)
{"operator":
"EXCEPT_WHEN",
"condition":
"auto_failover_compl
iant == true", "scope":
"unit_rules"}

-- 7 of 15 --

Thành phần (role) 	Nguồn gốc 	Nội dung bóc tách 	Dữ liệu chuẩn hóa
gợi ý
Chế tài (sanction) 	Mệnh đề "nếu không
thực hiện..." tại Đơn vị
con 1
Đình chỉ quyền xử lý
lô dữ liệu trong 24
giờ (kích hoạt khi vi
phạm action và
không rơi vào
exception)
{"trigger":
"action_violated AND
NOT exception",
"penalty":
"suspend_batch_pro
cessing",
"duration_hours": 24}
2. Ánh xạ vào cấu trúc rule_units và rule_elements
Trong cơ sở dữ liệu, nút d125.k02.da.s01 sinh ra 2 đơn vị quy tắc nguyên tử (rule_units) liên kết logic với
nhau:
1. rule_unit_1 (Quy tắc nghĩa vụ chính — norm_type = obligation):
○ subject: Đơn vị vận hành (kế thừa node_id = d125.k02).
○ condition (AND):
■ outage_minutes > 30 (kế thừa node_id = d125.k02).
■ data_integrity_lost = true (kế thừa node_id = d125.k02.da).
○ action (AND):
■ Khóa tạm thời luồng ghi dữ liệu trong vòng 15 phút (node_id = d125.k02.da.s01).
■ Gửi báo cáo cảnh báo cho bộ phận giám sát rủi ro (node_id = d125.k02.da.s01).
○ exception (EXCEPT_WHEN):
■ Hệ thống đã tự động chuyển sang cụm dự phòng đạt chuẩn (node_id = d125.k02.da.s01).
2. rule_unit_2 (Quy tắc chế tài — norm_type = sanction, liên kết TRIGGERS_ON_VIOLATION từ
rule_unit_1):
○ subject: Đơn vị vận hành.
○ condition: VIOLATED(rule_unit_1) (tức điều kiện của rule_unit_1 đúng, exception sai, nhưng một
trong hai action không hoàn thành trong 15 phút).
○ sanction: Đình chỉ quyền xử lý lô dữ liệu trong 24 giờ.
3. Điểm mấu chốt khi triển khai tự động hóa
● Kế thừa ngữ cảnh cây (inherited_from_node_id): Mỗi rule_element lưu thêm trường
source_node_id để biết điều kiện đó đến từ Khoản 2, Điểm a, hay chính Đơn vị con 1. Khi Khoản 2 sửa
ngưỡng từ 30 phút thành 15 phút, toàn bộ các Điểm và Đơn vị con bên dưới tự động cập nhật điều
kiện kích hoạt mà không cần sửa thủ công từng nút lá.
● Tách rule_unit nghĩa vụ và rule_unit chế tài: Giúp engine đánh giá theo 2 bước rõ ràng: (1) Có phải
làm không? → (2) Vi phạm thì bị gì?
User prompt: ok
Response: Dưới đây là cây quyết định đánh giá tự động cho nhánh Điều 125 → Khoản 2 → Điểm a →
Đơn vị con 1, chia theo từng bước đánh giá để engine thực thi không bị mù ngữ cảnh hay nhầm thứ tự.

-- 8 of 15 --

1. Cây quyết định đánh giá tự động (từ trên xuống dưới)
Bước 1: Kiểm tra ngữ cảnh kế thừa từ Khoản 2 và Điểm a
● Nút quyết định N1 (Khoản 2): Gián đoạn hệ thống có kéo dài hơn 30 phút không (outage_minutes >
30)?
○ Nếu FALSE: Dừng đánh giá (NO_ACTION_REQUIRED). Không kích hoạt nghĩa vụ hay chế tài.
○ Nếu TRUE: Chuyển sang N2.
● Nút quyết định N2 (Điểm a): Sự cố có làm mất tính toàn vẹn dữ liệu giao dịch không
(data_integrity_lost == true)?
○ Nếu FALSE: Chuyển sang nhánh Điểm khác (nếu có) hoặc kết thúc nhánh này.
○ Nếu TRUE: Chuyển sang N3.
Bước 2: Kiểm tra ngoại lệ tại Đơn vị con 1
● Nút quyết định N3 (exception): Hệ thống đã tự động chuyển sang cụm dự phòng đạt chuẩn chưa
(auto_failover_compliant == true)?
○ Nếu TRUE: Kích hoạt trạng thái Miễn áp dụng nghĩa vụ / ngoại lệ (EXEMPT_BY_FAILOVER). Kết
thúc nhánh này, không phát sinh nghĩa vụ xử lý thủ công và không phát sinh chế tài.
○ Nếu FALSE: Chuyển sang N4.
Bước 3: Đánh giá thực thi nghĩa vụ (rule_unit_1 — obligation)
● Nút quyết định N4 (action_1): Đã khóa tạm thời luồng ghi dữ liệu trong vòng 15 phút kể từ lúc kích
hoạt chưa (lock_write_stream_elapsed_min <= 15)?
● Nút quyết định N5 (action_2): Đã gửi báo cáo cảnh báo cho bộ phận giám sát rủi ro trong thời hạn
chưa (alert_sent_to_risk_team == true và đúng hạn)?
● Tổng hợp N4 và N5 (AND):
○ Nếu cả N4 và N5 đều TRUE: Đạt tuân thủ (COMPLIANT). Kết thúc nhánh.
○ Nếu thiếu ít nhất một hành vi hoặc quá hạn (NOT (N4 AND N5)): Chuyển sang N6 (tầng chế
tài).
Bước 4: Đánh giá và kích hoạt chế tài (rule_unit_2 — sanction)
● Nút quyết định N6 (sanction_trigger): Xác nhận N1 == TRUE AND N2 == TRUE AND N3 == FALSE
AND NOT (N4 AND N5)?
○ Nếu TRUE: Kích hoạt chế tài (TRIGGER_SANCTION): đình chỉ quyền xử lý lô dữ liệu trong 24 giờ
(suspend_batch_processing, duration_hours = 24) cho chủ thể don_vi_van_hanh, đồng thời ghi
nhận source_node_id = d125.k02.da.s01 và inherited_from đầy đủ.
○ Nếu FALSE: Không áp dụng chế tài.
2. Lưu ý khi chạy cây quyết định trên dữ liệu thật
● Thứ tự đánh giá: Luôn kiểm tra điều kiện + ngoại lệ trước rồi mới kiểm tra tuân thủ hành vi, tránh
báo vi phạm giả khi hệ thống đã tự động failover đạt chuẩn.
● Truy vết nguồn gốc mỗi quyết định: Mỗi kết quả đầu ra (COMPLIANT, EXEMPT_BY_FAILOVER,
TRIGGER_SANCTION) nên lưu kèm danh sách node_id đã đi qua để giải trình hoặc kiểm toán khi cần.
● Xử lý thời gian thực: Các điều kiện có mốc thời gian (> 30 phút, trong vòng 15 phút, 24 giờ) cần gắn
event_timestamp và cơ chế timer/SLA rõ ràng thay vì chỉ kiểm tra trạng thái tĩnh tại một thời điểm.
User prompt: Hãy xuất JSON payload hoàn chỉnh cho ví dụ Điều 125 Khoản 2 Điểm a Đơn vị con 1 bao gồm

-- 9 of 15 --

cả cây cấu trúc và các rule_units.
Response: Dưới đây là JSON payload hoàn chỉnh cho nhánh Điều 125 → Khoản 2 → Điểm a → Đơn vị
con 1, gộp cả cây cấu trúc phân cấp (kèm sort_path và hierarchy_path) lẫn các rule_units và liên kết ngữ
nghĩa để có thể nạp thẳng vào API, database hoặc rule engine.
{
"document_id": "doc_ops_governance_v1",
"target_focus_node_id": "d125.k02.da.s01",
"hierarchy_tree": [
{
"id": "d125",
"parent_id": null,
"node_type": "article",
"label_raw": "Điều 125",
"base_num": 125,
"insert_rank": 0,
"sub_num": 0,
"depth": 0,
"sort_path": "0125000000",
"hierarchy_path": "d125",
"body_text": "Quản lý dữ liệu vận hành",
"is_active": true,
"children": [
{
"id": "d125.k01",
"parent_id": "d125",
"node_type": "clause",
"label_raw": "Khoản 1",
"base_num": 1,
"insert_rank": 0,
"sub_num": 0,
"depth": 1,
"sort_path": "0125000000.0001000000",
"hierarchy_path": "d125/k01",
"body_text": "Quy định chung về giám sát dữ liệu vận hành",
"is_active": true,
"children": [
{
"id": "d125.k01.da",
"parent_id": "d125.k01",
"node_type": "point",
"label_raw": "Điểm a",
"base_num": 1,
"insert_rank": 0,
"sub_num": 0,
"depth": 2,
"sort_path": "0125000000.0001000000.0001000000",
"hierarchy_path": "d125/k01/da",
"body_text": "Kiểm tra định kỳ tính toàn vẹn dữ liệu",
"is_active": true,
"children": []

-- 10 of 15 --

}
]
},
{
"id": "d125.k01a",
"parent_id": "d125",
"node_type": "clause",
"label_raw": "Khoản 1a",
"base_num": 1,
"insert_rank": 1,
"sub_num": 0,
"depth": 1,
"sort_path": "0125000000.0001001000",
"hierarchy_path": "d125/k01a",
"body_text": "Bổ sung yêu cầu ghi nhật ký kiểm soát truy cập",
"is_active": true,
"children": []
},
{
"id": "d125.k02",
"parent_id": "d125",
"node_type": "clause",
"label_raw": "Khoản 2",
"base_num": 2,
"insert_rank": 0,
"sub_num": 0,
"depth": 1,
"sort_path": "0125000000.0002000000",
"hierarchy_path": "d125/k02",
"body_text": "Khi xảy ra sự cố gián đoạn hệ thống quá 30 phút, đơn vị
vận hành phải thực hiện các biện pháp ứng phó sau:",
"is_active": true,
"children": [
{
"id": "d125.k02.da",
"parent_id": "d125.k02",
"node_type": "point",
"label_raw": "Điểm a",
"base_num": 1,
"insert_rank": 0,
"sub_num": 0,
"depth": 2,
"sort_path": "0125000000.0002000000.0001000000",
"hierarchy_path": "d125/k02/da",
"body_text": "Đối với sự cố làm mất tính toàn vẹn dữ liệu giao
dịch:",
"is_active": true,
"children": [
{
"id": "d125.k02.da.s01",
"parent_id": "d125.k02.da",
"node_type": "sub_unit",

-- 11 of 15 --

"label_raw": "Đơn vị con 1",
"base_num": 1,
"insert_rank": 0,
"sub_num": 0,
"depth": 3,
"sort_path": "0125000000.0002000000.0001000000.0001000000",
"hierarchy_path": "d125/k02/da/s01",
"body_text": "Đơn vị vận hành phải khóa tạm thời luồng ghi dữ
liệu trong vòng 15 phút và gửi báo cáo cảnh báo cho bộ phận giám sát rủi ro, trừ
trường hợp hệ thống đã tự động chuyển sang cụm dự phòng đạt chuẩn; nếu không thực
hiện đúng thời hạn thì bị đình chỉ quyền xử lý lô dữ liệu trong 24 giờ.",
"is_active": true,
"children": []
}
]
}
]
}
]
}
],
"rule_units": [
{
"rule_unit_id": "ru_d125_k02_da_s01_obligation",
"node_id": "d125.k02.da.s01",
"norm_type": "obligation",
"logic_operator": "AND",
"priority_order": 1,
"evaluation_stage": "primary_duty",
"rule_elements": [
{
"element_id": "re_sub_1",
"role": "subject",
"subject_role": "primary",
"source_node_id": "d125.k02",
"value_text": "Đơn vị vận hành",
"structured_json": {
"actor_code": "don_vi_van_hanh"
}
},
{
"element_id": "re_sub_2",
"role": "subject",
"subject_role": "recipient",
"source_node_id": "d125.k02.da.s01",
"value_text": "Bộ phận giám sát rủi ro",
"structured_json": {
"actor_code": "bo_phan_giam_sat_rui_ro"
}
},
{
"element_id": "re_cond_1",

-- 12 of 15 --

"role": "condition",
"logic_operator": "AND",
"source_node_id": "d125.k02",
"value_text": "Sự cố gián đoạn hệ thống quá 30 phút",
"structured_json": {
"metric": "outage_minutes",
"operator": ">",
"threshold": 30,
"unit": "minutes"
}
},
{
"element_id": "re_cond_2",
"role": "condition",
"logic_operator": "AND",
"source_node_id": "d125.k02.da",
"value_text": "Sự cố làm mất tính toàn vẹn dữ liệu giao dịch",
"structured_json": {
"field": "data_integrity_lost",
"operator": "==",
"value": true
}
},
{
"element_id": "re_act_1",
"role": "action",
"logic_operator": "AND",
"source_node_id": "d125.k02.da.s01",
"value_text": "Khóa tạm thời luồng ghi dữ liệu trong vòng 15 phút",
"structured_json": {
"verb": "lock_write_stream",
"deadline_minutes": 15,
"anchor": "trigger_activated_at"
}
},
{
"element_id": "re_act_2",
"role": "action",
"logic_operator": "AND",
"source_node_id": "d125.k02.da.s01",
"value_text": "Gửi báo cáo cảnh báo cho bộ phận giám sát rủi ro",
"structured_json": {
"verb": "send_alert_report",
"recipient_code": "bo_phan_giam_sat_rui_ro",
"deadline_minutes": 15,
"anchor": "trigger_activated_at"
}
},
{
"element_id": "re_exc_1",
"role": "exception",
"operator": "EXCEPT_WHEN",

-- 13 of 15 --

"source_node_id": "d125.k02.da.s01",
"value_text": "Hệ thống đã tự động chuyển sang cụm dự phòng đạt chuẩn",
"structured_json": {
"field": "auto_failover_compliant",
"operator": "==",
"value": true,
"outcome_status": "EXEMPT_BY_FAILOVER"
}
}
]
},
{
"rule_unit_id": "ru_d125_k02_da_s01_sanction",
"node_id": "d125.k02.da.s01",
"norm_type": "sanction",
"logic_operator": "AND",
"priority_order": 2,
"evaluation_stage": "post_violation_enforcement",
"rule_elements": [
{
"element_id": "re_sub_3",
"role": "subject",
"subject_role": "primary",
"source_node_id": "d125.k02",
"value_text": "Đơn vị vận hành",
"structured_json": {
"actor_code": "don_vi_van_hanh"
}
},
{
"element_id": "re_cond_3",
"role": "condition",
"source_node_id": "d125.k02.da.s01",
"value_text": "Không thực hiện đúng thời hạn và không thuộc trường hợp
ngoại lệ",
"structured_json": {
"depends_on_rule_unit": "ru_d125_k02_da_s01_obligation",
"state": "VIOLATED_AND_NOT_EXEMPT"
}
},
{
"element_id": "re_sanc_1",
"role": "sanction",
"source_node_id": "d125.k02.da.s01",
"value_text": "Đình chỉ quyền xử lý lô dữ liệu trong 24 giờ",
"structured_json": {
"penalty_code": "suspend_batch_processing",
"duration_hours": 24,
"outcome_status": "TRIGGER_SANCTION"
}
}
]

-- 14 of 15 --

}
],
"rule_dependencies": [
{
"from_rule_unit_id": "ru_d125_k02_da_s01_obligation",
"to_rule_unit_id": "ru_d125_k02_da_s01_sanction",
"relation_type": "TRIGGERS_ON_VIOLATION"
}
]
}
Điểm nổi bật của payload này
● Phẳng hóa được khi lưu DB: hierarchy_tree minh họa trực quan cấu trúc phân cấp, còn khi lưu vào
bảng clause_nodes bạn chỉ cần làm phẳng theo id + parent_id + sort_path.
● Truy xuất ngược nguồn gốc: Mỗi rule_element đều có source_node_id, giúp biết rõ điều kiện nào
đến từ Khoản 2, Điểm a, hay chính Đơn vị con 1.

-- 15 of 15 --

