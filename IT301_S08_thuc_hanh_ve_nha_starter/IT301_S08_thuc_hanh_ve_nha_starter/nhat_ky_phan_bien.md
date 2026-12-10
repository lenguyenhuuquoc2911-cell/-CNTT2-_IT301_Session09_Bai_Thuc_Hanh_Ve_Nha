# Nhật ký giữ – sửa – loại bỏ (Phần C, Mức AI: AI-2)

Họ tên: [Điền họ tên của bạn]  Mã sinh viên: [Điền mã sinh viên của bạn]

Quyết định: **giữ** (đúng ở mọi trường hợp biên, giữ nguyên), **sửa** (giữ cách làm của AI, thêm hoặc thay vài dòng), **loại bỏ** (bỏ cách làm của AI, viết lại).
Bằng chứng: tên test `test_em_` em viết, kết quả của test đó với bản của AI (xanh hay đỏ, dòng thông báo của pytest) và với bản em đã sửa.

| Hàm | Trường hợp biên em thử | Test em viết | Kết quả với bản AI | Quyết định | Dòng gây lỗi và cách sửa | Kết quả sau khi sửa |
|---|---|---|---|---|---|---|
| `remove_all` | Bảng rỗng; khớp ở đầu; khớp ở cuối; 2 phần tử khớp liền nhau ở giữa và ở cuối; mọi phần tử đều khớp | `test_em_remove_all_tail`, `test_em_remove_all_adjacent_middle`, `test_em_remove_all_adjacent_tail` | Đỏ (`FAILED`): `AssertionError: assert 'TB1' == 'TB2'` (không cập nhật `tail`), `AssertionError: assert 1 == 2` (bỏ sót node liền kề), `AttributeError: 'NoneType' object has no attribute 'next'` (`prev` thành `None` ở cuối) | **sửa** | Vòng `while prev.next is not None:` không cập nhật `board.tail = prev` khi xóa node cuối và luôn chạy `prev = prev.next` kể cả khi vừa xóa. Sửa: thêm `if prev.next is board.tail: board.tail = prev` khi xóa và đặt `prev = prev.next` vào nhánh `else`. | Xanh (`3 passed`) |
| `count_with_prefix` | Bảng rỗng; khớp ở đầu, ở cuối; 2 phần tử khớp liền nhau; mọi phần tử đều khớp; không có phần tử khớp | Đã thử đủ các trường hợp biên, đều cho kết quả đúng | Xanh (`test_count_with_prefix` passed) | **giữ** | Không có lỗi, giữ nguyên toàn bộ mã của AI. | Xanh (`passed`) |
| `oldest` | Bảng nhiều phần tử, bảng 1 phần tử, bảng rỗng | `test_em_oldest_empty` | Đỏ (`FAILED`): `AttributeError: 'NoneType' object has no attribute 'value'` | **sửa** | Dòng `return board.tail.value` truy cập `.value` trực tiếp khi `board.tail` là `None`. Sửa: thêm `if board.tail is None: return None` ở đầu hàm. | Xanh (`1 passed`) |

Kết quả cuối cùng của `python -m pytest -q test_ai_bang_tin.py`: `8 passed`

Vì sao 4 test AI viết sẵn đều xanh mà module vẫn sai? Trả lời trong 1-2 câu:

Các test AI viết chỉ thử những dữ liệu thông thường (xóa hai node không đứng cạnh nhau ở đầu và giữa, xóa mã không có, hoặc gọi `oldest` trên bảng có 3 phần tử) nên bỏ qua các trường hợp biên như bảng rỗng, xóa node cuối cùng và xóa hai node khớp liền nhau. Ngoài ra, `test_remove_all_two_places` chỉ kiểm tra `to_text()` và `size` mà không kiểm tra `board.tail`, nên không phát hiện việc `tail` bị trỏ sai.

Nếu em dùng AI trong phần này, ghi lại câu lệnh đã gửi và chỗ em không đồng ý với câu trả lời:

- Câu lệnh: "Kiểm tra giúp các trường hợp biên dễ sai của hàm `remove_all`, `count_with_prefix` và `oldest` trên danh sách liên kết đơn có `head`, `tail`, `size`."
- Chỗ không đồng ý và bằng chứng: AI nhận xét `remove_all` chỉ thiếu cập nhật `board.tail` khi xóa phần tử cuối, nhưng chưa chỉ ra lỗi nhảy cóc con trỏ `prev = prev.next` khi có hai phần tử trùng nhau đứng liền kề. Bằng chứng là khi chạy `test_em_remove_all_adjacent_middle` và `test_em_remove_all_adjacent_tail` trên bản AI gốc, pytest đều báo đỏ (`AssertionError: assert 1 == 2` và `AttributeError: 'NoneType' object has no attribute 'next'`).