# Nhật ký giữ – sửa – loại bỏ (Phần C, Mức AI: AI-2)

Họ tên: ...............................  Mã sinh viên: ...............

Quyết định: **giữ** (đúng ở mọi trường hợp biên, giữ nguyên), **sửa** (giữ cách làm của AI, thêm hoặc thay vài dòng), **loại bỏ** (bỏ cách làm của AI, viết lại). Bằng chứng: tên test `test_em_` em viết, kết quả của test đó với bản của AI (xanh hay đỏ, dòng thông báo của pytest) và với bản em đã sửa.

| Hàm | Trường hợp biên em thử | Test em viết | Kết quả với bản AI | Quyết định | Dòng gây lỗi và cách sửa | Kết quả sau khi sửa |
| --- | --- | --- | --- | --- | --- | --- |
| `remove_all` | Bảng rỗng, phần tử khớp ở đầu, ở cuối, hai phần tử khớp liền nhau, mọi phần tử đều khớp | `test_em_remove_all_adjacent_duplicates`, `test_em_remove_all_at_tail`, `test_em_remove_all_every_node_matches` | Đỏ (`AssertionError`: sai `to_text()`, `size` và `board.tail`) | **sửa** | Dòng `prev = prev.next` chạy vô điều kiện khiến nhảy cóc khi có 2 node khớp liền nhau, và thiếu cập nhật `board.tail = prev` khi xóa node cuối. Sửa bằng cách đưa `prev = prev.next` vào nhánh `else:` và thêm `if prev.next is board.tail: board.tail = prev` trước khi nối `prev.next = prev.next.next` | Xanh (`passed`) |
| `count_with_prefix` | Bảng rỗng, phần tử khớp ở đầu, ở cuối, hai phần tử khớp liền nhau, mọi phần tử đều khớp | `test_em_count_with_prefix_all_and_none` | Xanh (`passed`) | **giữ** | Không có lỗi; hàm duyệt qua toàn bộ node từ `board.head` đến `None` bằng `current = current.next` và kiểm tra chính xác bằng `.startswith(prefix)` mà không làm thay đổi trạng thái bảng tin | Xanh (`passed`) |
| `oldest` | Bảng rỗng, danh sách 1 phần tử, danh sách nhiều phần tử | `test_em_oldest_empty_board` | Đỏ (`AttributeError: 'NoneType' object has no attribute 'value'`) | **sửa** | Dòng `return board.tail.value` truy cập thuộc tính `.value` khi `board.tail` đang là `None`. Sửa bằng cách thêm kiểm tra `if board.tail is None: return None` ở đầu hàm | Xanh (`passed`) |

Kết quả cuối cùng của `python -m pytest -q test_ai_bang_tin.py`: 9 passed

Vì sao 4 test AI viết sẵn đều xanh mà module vẫn sai? Trả lời trong 1-2 câu:

4 test có sẵn chỉ kiểm tra các trường hợp thông thường (xóa phần tử nằm tách nhau ở giữa, không tìm thấy mã, đếm tiền tố cơ bản, và lấy phần tử cuối khi bảng không rỗng) và chưa kiểm tra thuộc tính `tail` sau khi xóa. Vì vậy chúng bỏ sót các trường hợp biên như bảng rỗng ở `oldest`, hai phần tử khớp liền nhau, hay xóa phần tử nằm sát `tail` trong `remove_all`.

Nếu em dùng AI trong phần này, ghi lại câu lệnh đã gửi và chỗ em không đồng ý với câu trả lời:

* Câu lệnh: Phản biện ba hàm `remove_all`, `count_with_prefix`, `oldest` trong `ai_bang_tin.py` với các trường hợp biên (bảng rỗng, khớp đầu, khớp cuối, hai phần tử khớp liền nhau, mọi phần tử đều khớp), viết test `test_em_` kiểm tra cả `tail` và `size`, sửa lỗi và điền nhật ký giữ – sửa – loại bỏ.
* Chỗ không đồng ý và bằng chứng: AI có xu hướng viết lại toàn bộ hoặc thêm kiểm tra thừa vào `count_with_prefix` trong khi hàm gốc đã hoạt động chính xác cho mọi trường hợp biên (được chứng minh qua `test_em_count_with_prefix_all_and_none` chạy xanh trên bản gốc), nên em quyết định **giữ** nguyên hàm này thay vì sửa.
