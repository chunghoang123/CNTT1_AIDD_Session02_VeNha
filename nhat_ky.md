# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | `36d6571` | Hỏi trước (Manual) | `src/filters.js` | tests 14, pass 7, fail 7 | Giữ | Diff chỉ thêm thân hàm `filterByStatus` trong `src/filters.js`; 3/3 test phần A và 4 test cũ đều qua; chạy `node -e` xác nhận `' Done '` trả `['T3']`, `filterByStatus(tasks) !== tasks` (`true`), dữ liệu bẩn `done: 'false'` và `done: 1` được tính là chưa xong. |
| 2 | B | `ee4399b` | Hỏi trước (Manual) | `src/report.js` | tests 14, pass 9, fail 5 | Giữ | Diff chỉ sửa `src/report.js`, tái sử dụng `todayLocal` theo giờ máy; 2/2 test phần B qua; chạy `node -e` xác nhận `09:00 07/12` ra `{ Nam: 2, 'Chưa giao': 1 }`, `00:30 08/12` ra `{ Nam: 2, Linh: 1, 'Chưa giao': 1 }`, và `new Date('invalid')` ném `Thời điểm không hợp lệ`. |
| 3 | C | `1f31e50` | Hỏi trước (Manual) | `src/tasks.js` | tests 14, pass 12, fail 2 | Giữ | Diff chỉ thêm thân hàm `renameTask` trong `src/tasks.js`; 3/3 test phần C qua; chạy `node -e` xác nhận tiêu đề toàn dấu cách / `null` ném `Tiêu đề phải là chuỗi khác rỗng`, chuỗi 61 ký tự ném `Tiêu đề tối đa 60 ký tự`, mã `T9` ném `Không có việc T9`, và `tasks[1].title` gốc giữ nguyên `'Họp nhóm'`. |
| - | D | `6ceb6ab` | Không dùng agent | `src/tabs.js` | tests 14, pass 14, fail 0 | Giữ | Tự viết `renderTabs` trong `src/tabs.js`, không dùng agent; toàn bộ 14/14 test qua; chạy `node -e` xác nhận `'ACTIVE'` in `Tất cả (6) · [Đang làm (5)] · Đã xong (1)` và `null` chọn mặc định `[Tất cả (6)]`. |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1
Chỉ sửa đúng hàm `filterByStatus(tasks, status)` trong `src/filters.js`, không sửa các tệp khác và không cài thêm gói. Quy tắc: một việc đã xong khi và chỉ khi `done === true` (mọi giá trị khác như `'false'`, `1`, `undefined` là chưa xong); `status` bỏ khoảng trắng hai đầu, không phân biệt hoa thường (`'all'`, `'active'`, `'done'`; giá trị khác hoặc không truyền thì lấy tất cả); luôn trả về mảng mới giữ nguyên thứ tự và không làm đổi `tasks`.

### Lượt 2
Chỉ sửa đúng hàm `countOverdueByAssignee(tasks, now)` trong `src/report.js`, không sửa các tệp khác. Quy tắc: nếu `now` không phải `Date` hợp lệ thì ném `new Error('Thời điểm không hợp lệ')`; dùng ngày theo giờ máy (`todayLocal(now)`) để đúng ở mọi múi giờ; chỉ đếm việc chưa xong (`done !== true`) có hạn `due` khác rỗng và nhỏ hơn ngày hôm nay; tên người phụ trách bỏ khoảng trắng hai đầu, nếu trống/null/không có thì ghi `'Chưa giao'`; chỉ đưa vào đối tượng kết quả những người có ít nhất 1 việc quá hạn (không ai thì trả `{}`).

### Lượt 3
Chỉ sửa đúng hàm `renameTask(list, id, newTitle)` trong `src/tasks.js`, không sửa các tệp khác. Quy tắc: nếu `newTitle` không phải chuỗi hoặc rỗng sau khi bỏ khoảng trắng hai đầu thì ném `new Error('Tiêu đề phải là chuỗi khác rỗng')`; nếu sau khi bỏ khoảng trắng hai đầu dài hơn 60 ký tự thì ném `new Error('Tiêu đề tối đa 60 ký tự')`; nếu không có việc mã `id` thì ném `new Error('Không có việc ' + id)`; khi hợp lệ thì trả về mảng mới có việc `id` mang tiêu đề đã cắt khoảng trắng hai đầu, không làm đổi mảng `list` và đối tượng gốc.
