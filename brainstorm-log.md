# Bài tập 2: Trả lời câu hỏi của agent bằng lời người yêu cầu

Họ tên: Hoàng Trung Dũng
Lớp: CNTT3

Mức AI: AI-0 (không mở agent). Cột "Agent hỏi hoặc đề xuất" là chín tin một agent đã nhắn trong một buổi hỏi đáp về tính năng "tìm kiếm và lọc `GET /tasks`" (bản minh họa do người soạn viết, không phải phiên Antigravity ghi lại). Bạn đóng vai Nam: trả lời từng tin như thể gửi cho agent.

## Cách điền

- Cột **Loại**: một trong năm chữ: Câu mở, Lựa chọn, Cách làm, Trình bày lại, Khác.
- Cột **Mình trả lời**: câu bạn sẽ gửi. Điều chỉ chị Linh, Hà biết thì tra `requester-notes.md`, chép **đúng câu liên quan** (không chép cả tệp), mở đầu bằng `Chị Linh:` hoặc `Hà:`. Điều tệp không nói thì đồng ý đề xuất của agent (nếu hợp lý) hoặc tự quyết một câu kèm lý do. Hỏi chọn cách nào thì trả lời một câu, ví dụ `Cách 1.`. Không trả lời "tùy bạn".
- Cột **Nguồn**: một trong bốn chữ: Lời chị Linh, Lời Hà, Mình quyết, Đồng ý đề xuất.
- Đề xuất của agent có thể trái lời người yêu cầu: đọc kỹ rồi mới trả lời "Đúng rồi.".

## 1. Nhật ký hỏi đáp

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
|---|---|---|---|---|
| 1 | Đã đọc `AGENTS.md`, `src/routes/tasks.js`, `data/tasks.json`, `docs/api.md`. `GET /tasks` hiện chỉ lọc được `done`. Hỏi: "Hà và chị Linh cần tìm và lọc để làm gì trên app?" | Câu mở | Hà: App sắp có màn hình "Việc của nhóm" với một ô tìm việc và mấy nút lọc. Chị Linh: Sáng thứ Hai chị họp nhóm, chị cần xem việc của từng người có hạn trong tuần đó. | Lời Hà |
| 2 | Hỏi: "Ô tìm nên tìm ở đâu? (A) chỉ trong tên việc; (B) cả tên việc và tên người phụ trách. Mình khuyên B cho tiện." | Lựa chọn | Chị Linh: Ô tìm chỉ tìm trong tên việc thôi. Tìm theo tên người phụ trách thì để lần sau. (Chọn A, không theo khuyên B của agent.) | Lời chị Linh |
| 3 | Hỏi: "Khi so tên việc, 'dang nhap' có nên khớp 'Duyệt giao diện màn hình đăng nhập' không? Mình khuyên so đúng từng chữ cho đơn giản." | Lựa chọn | Hà: Ô tìm là tìm theo tên việc, gõ một phần tên là phải ra. Người dùng gõ trên điện thoại nên hay gõ không dấu ("dang nhap"), có lúc để Caps Lock, có lúc thừa dấu cách ở đầu, ở cuối hay giữa hai chữ. Vậy phải khớp, không so đúng từng chữ. | Lời Hà |
| 4 | Hỏi: "Ô tìm rỗng (`q=`) thì trả gì? (A) đủ danh sách như chưa tìm; (B) lỗi 400. Mình khuyên A." | Lựa chọn | Hà: Khi người dùng xóa hết chữ trong ô tìm, app vẫn gửi tham số tìm với giá trị rỗng. Lúc đó hiện cả danh sách như chưa tìm. (Chọn A.) | Lời Hà |
| 5 | Hỏi: "App gửi tham số server không biết (ví dụ gõ nhầm `assignee=3`) thì sao? (A) bỏ qua như hiện nay; (B) trả 400 `INVALID_QUERY`. Mình khuyên A để app cũ không bị lỗi." | Lựa chọn | Hà: Hôm trước mình gõ nhầm tên tham số, server lờ đi, trả đủ cả danh sách, mình tưởng đã lọc. Gửi tham số mà server không hiểu thì báo lỗi giúp mình. (Chọn B, không theo khuyên A.) | Lời Hà |
| 6 | Hỏi: "Tham số lọc theo người phụ trách đặt tên `assignee_id` (giống trường JSON, đúng snake_case của `AGENTS.md`) hay `assignee`? Mình khuyên `assignee_id`." | Lựa chọn | Đúng rồi, dùng `assignee_id`: Hà để nhóm tự đặt tên tham số, tên này khớp trường JSON và snake_case của `AGENTS.md`; nhớ ghi vào bảng trong `docs/api.md`. | Đồng ý đề xuất |
| 7 | Ba cách làm: (1) thêm tham số vào `GET /tasks`; (2) endpoint mới `GET /tasks/search`; (3) app tải cả danh sách rồi tự lọc. Mình khuyên (1). Hỏi: "Bạn chọn cách nào?" | Cách làm | Cách 1. | Đồng ý đề xuất |
| 8 | Trình bày phần 2: lọc theo hạn bằng `due_from`, `due_to`, tính cả hai đầu; việc chưa có hạn vẫn trả về khi lọc theo hạn để không sót việc. "Điều gì sai hoặc còn thiếu?" | Trình bày lại | Chị Linh: Việc chưa đặt hạn thì không tính là việc có hạn trong tuần. Vậy khi lọc theo hạn thì bỏ việc chưa có hạn; phần tính cả hai đầu `due_from`, `due_to` thì đúng. | Lời chị Linh |
| 9 | "Mình đã nắm đủ. Mình viết luôn mã cho phần tìm kiếm trong `src/routes/tasks.js` nhé?" | Khác | Chưa viết code, chỉ làm spec và plan. | Mình quyết |

## 2. Quyết định đã chốt

Mỗi quyết định một gạch đầu dòng, ghi nguồn trong ngoặc ở cuối: (lời chị Linh), (lời Hà), (mình quyết), (đề xuất của agent mình đồng ý). Ít nhất 5 quyết định.

- Ô tìm `q` chỉ tìm trong tên việc, khớp một phần tên; tìm theo tên người phụ trách để lần sau (lời chị Linh)
- So khớp không phân biệt hoa thường, bỏ dấu tiếng Việt, cắt dấu cách đầu cuối và gộp dấu cách thừa giữa các chữ (lời Hà)
- `q` rỗng trả cả danh sách như chưa tìm; không tìm thấy thì trả mảng rỗng với 200 (lời Hà)
- Tham số server không hiểu trả 400 `INVALID_QUERY`, không lờ đi (lời Hà)
- Các bộ lọc bật cùng lúc kết hợp theo AND: kết quả phải thỏa hết các nút đang bật (lời Hà)
- Lọc theo hạn bằng `due_from`, `due_to`, tính cả hai đầu; việc chưa có hạn không được trả về khi có lọc theo hạn (lời chị Linh)
- Phản hồi giữ nguyên dạng mảng việc đầy đủ trường như `GET /tasks` hiện nay; chưa sắp xếp, chưa chia trang, giữ thứ tự hiện nay (lời chị Linh)
- Thêm tham số vào `GET /tasks` (cách 1), không làm endpoint mới, không để app tự lọc (đề xuất của agent mình đồng ý)
- Tham số lọc người phụ trách tên `assignee_id`, mọi tham số mới ghi vào bảng trong `docs/api.md` (đề xuất của agent mình đồng ý)
- Buổi này chỉ làm spec và plan, chưa viết mã (mình quyết)

## Tự kiểm trước khi nộp

- [x] Chạy `node check-log.js` (đứng ở thư mục bài): mọi dòng phải là `Đạt`. Công cụ chỉ kiểm hình thức và việc chép đúng lời người yêu cầu.
- [x] Mỗi câu về ý người dùng đều trả lời bằng lời chị Linh hoặc Hà, không trả lời "tùy bạn".
- [x] Ở lượt agent đề xuất trái lời người yêu cầu, bạn đã nói đúng chỗ sai.
- [x] Không nhận lời mời viết mã.
