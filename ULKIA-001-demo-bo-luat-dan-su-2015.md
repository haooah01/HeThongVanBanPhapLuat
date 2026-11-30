# ULKIA-001 — Demo phân rã pháp lý Bộ luật Dân sự 2015

## Mục tiêu demo

Minh họa cách ULKIA biến một bộ luật thành dữ liệu có cấu trúc để người dùng có thể:

- Nắm nhanh phạm vi và kiến trúc của văn bản.
- Đọc một điều luật theo quy tắc, điều kiện áp dụng và hệ quả.
- Theo dõi mối liên hệ giữa các điều khoản.
- Đi từ tình huống thực tế đến danh sách quy định cần kiểm tra.

Demo này dùng **Bộ luật Dân sự số 91/2015/QH13** làm ví dụ. Nội dung dưới đây mô tả phương pháp đọc thử, không khẳng định đã phân tích toàn bộ 689 điều và không thay thế tư vấn pháp lý.

## Thông tin văn bản

| Thuộc tính | Giá trị |
|---|---|
| Tên văn bản | Bộ luật Dân sự 2015 |
| Số hiệu | 91/2015/QH13 |
| Cơ quan ban hành | Quốc hội |
| Ngày ban hành | 24/11/2015 |
| Ngày có hiệu lực | 01/01/2017 |
| Cấu trúc | 6 phần, 27 chương, 689 điều |
| Trạng thái trong demo | Đọc thử ở lớp kiến trúc và các điều nền tảng |

Thông tin văn bản và nội dung phân tích cần được đối chiếu với bản chính thức tại Cơ sở dữ liệu quốc gia về văn bản pháp luật và Công báo Chính phủ trước khi sử dụng cho mục đích pháp lý.

## Màn hình 1 — Bản đồ cấu trúc

| Phần | Điều | Nội dung |
|---|---:|---|
| I | 1–157 | Quy định chung |
| II | 158–273 | Quyền sở hữu và quyền khác đối với tài sản |
| III | 274–608 | Nghĩa vụ và hợp đồng |
| IV | 609–662 | Thừa kế |
| V | 663–687 | Quan hệ dân sự có yếu tố nước ngoài |
| VI | 688–689 | Điều khoản thi hành |

**Điểm nổi bật:** Phần III có phạm vi điều khoản lớn nhất. Demo đánh dấu đây là vùng cần nghiên cứu sâu khi phân tích giao dịch giữa cá nhân, doanh nghiệp và nhà cung cấp dịch vụ công nghệ.

## Màn hình 2 — Đọc nhanh Điều 1–7

| Điều | Chủ đề | Vai trò trong demo |
|---:|---|---|
| 1 | Phạm vi điều chỉnh | Nhận diện quan hệ thuộc phạm vi Bộ luật |
| 2 | Bảo vệ quyền dân sự | Thể hiện việc công nhận và bảo vệ quyền |
| 3 | Nguyên tắc cơ bản | Cung cấp các nguyên tắc nền cho quan hệ dân sự |
| 4 | Áp dụng Bộ luật Dân sự | Xem xét quan hệ giữa luật chung và luật chuyên ngành |
| 5 | Áp dụng tập quán | Bổ sung khi thiếu thỏa thuận và quy định pháp luật |
| 6 | Áp dụng tương tự pháp luật | Hướng xử lý khi chưa có quy định trực tiếp |
| 7 | Chính sách Nhà nước | Thể hiện định hướng và khuyến khích hòa giải phù hợp pháp luật |

### Ví dụ phân rã: Điều 4

**Legal Rule Record**

| Trường | Nội dung demo |
|---|---|
| Rule ID | `BLDS-2015-A04` |
| Rule type | Quy tắc áp dụng pháp luật |
| Subject | Chủ thể áp dụng pháp luật |
| Scope | Quan hệ dân sự |
| Main rule | Bộ luật Dân sự là luật chung |
| Special rule | Luật khác có thể điều chỉnh lĩnh vực cụ thể |
| Constraint | Luật chuyên ngành phải được xem xét cùng nguyên tắc cơ bản tại Điều 3 |
| Fallback | Xem xét áp dụng Bộ luật Dân sự trong trường hợp thuộc khoản 3 |
| International layer | Xem xét điều ước quốc tế theo khoản 4 |
| Dependencies | Điều 3, luật chuyên ngành, điều ước quốc tế |

Đây là bản tóm tắt cấu trúc phân tích. Khi dùng thực tế, cần kiểm tra nguyên văn từng khoản và điều kiện áp dụng trong văn bản chính thức.

## Màn hình 3 — Đồ thị quan hệ điều luật

```text
Điều 1: Phạm vi điều chỉnh
          |
          v
Điều 2: Quyền dân sự  <-->  Điều 3: Nguyên tắc cơ bản
                                  |
                                  v
                         Điều 4: Chọn quy phạm áp dụng
                           /                   \
                          v                     v
                 Điều 5: Tập quán       Luật chuyên ngành /
                          |              điều ước quốc tế
                          v
                 Điều 6: Áp dụng tương tự

Điều 7: Chính sách Nhà nước và hòa giải
```

Đồ thị thể hiện các mối liên hệ phục vụ phân tích, không thể hiện thứ bậc hiệu lực giữa các điều.

## Màn hình 4 — Thử phân tích tình huống SaaS

**Tình huống giả định:** Doanh nghiệp cung cấp phần mềm SaaS cho khách hàng. Dịch vụ bị gián đoạn và khách hàng yêu cầu bồi thường.

| Câu hỏi cần phân tích | Nhóm quy định cần kiểm tra |
|---|---|
| Đây là quan hệ dân sự nào, giữa những chủ thể nào? | Điều 1 |
| Quyền và lợi ích dân sự nào có liên quan? | Điều 2 |
| Các nguyên tắc nào chi phối việc giao kết và thực hiện? | Điều 3 |
| Có luật chuyên ngành hoặc điều ước quốc tế liên quan không? | Điều 4 và văn bản liên quan |
| Hợp đồng được giao kết và thực hiện theo cơ chế nào? | Điều 274 trở đi |
| Có vi phạm nghĩa vụ hay căn cứ miễn trách nhiệm không? | Điều 351 và các điều liên quan |
| Thiệt hại, quan hệ nhân quả và bồi thường được xem xét ra sao? | Điều 360–361 và các quy định liên quan |
| Quan hệ có thuộc hợp đồng dịch vụ không? | Điều 513 trở đi |

**Kết quả demo:** ULKIA đưa ra danh sách vấn đề và điều khoản cần kiểm tra, không tự kết luận doanh nghiệp chắc chắn phải bồi thường. Việc đánh giá còn phụ thuộc vào hợp đồng, nguyên nhân gián đoạn, lỗi, thiệt hại, quan hệ nhân quả và trường hợp miễn trách nhiệm.

Các nhánh pháp luật có thể cần đối chiếu thêm theo tình huống gồm pháp luật về công nghiệp công nghệ số, giao dịch điện tử, bảo vệ dữ liệu cá nhân, an ninh mạng, bảo vệ quyền lợi người tiêu dùng và sở hữu trí tuệ. Phạm vi áp dụng cụ thể cần được xác minh theo văn bản hiện hành.

## Luồng trải nghiệm demo

1. **Chọn văn bản:** mở hồ sơ Bộ luật Dân sự 2015 và xem thuộc tính cơ bản.
2. **Khám phá cấu trúc:** xem 6 phần, phạm vi điều và nhóm nội dung.
3. **Đọc điều luật:** mở Điều 1–7, xem chủ đề và cơ chế pháp lý được phân rã.
4. **Theo dõi liên kết:** chuyển từ một điều sang các điều và nguồn liên quan.
5. **Thử tình huống:** nhập sự cố SaaS, nhận danh sách câu hỏi và điều khoản cần nghiên cứu.
6. **Xem giới hạn kết quả:** phân biệt điều khoản cần kiểm tra với kết luận pháp lý.

## Phạm vi và trạng thái

| Hạng mục | Kết quả |
|---|---|
| Xác định phạm vi và cấu trúc | Đã minh họa |
| Đọc thử các điều nền tảng 1–7 | Đã minh họa ở mức ban đầu |
| Phân rã một điều thành Legal Rule Record | Đã minh họa với Điều 4 |
| Kết nối điều khoản thành đồ thị | Đã minh họa |
| Áp dụng thử vào tình huống CNTT | Đã minh họa ở mức định hướng |
| Phân tích toàn bộ 689 điều | Chưa thực hiện |
| Kiểm chứng toàn bộ pháp luật liên quan | Chưa thực hiện |

**Thông điệp chính:** Demo cho thấy ULKIA không chỉ lưu từng điều luật như các đoạn văn rời rạc. Hệ thống hướng tới việc làm rõ phạm vi điều chỉnh, chủ thể, điều kiện, cơ chế áp dụng, quan hệ giữa các quy định và những vấn đề cần kiểm tra khi gặp một tình huống thực tế.
