# Nhật ký sửa bài thư viện sau lần chấm đầu

Bản sửa ngày 30/12/2026 do Codex thực hiện trong một hội thoại theo yêu cầu sửa bài và cung cấp link nộp lại. Khi kiểm tra commit 7d218e0 bằng check.mjs, ứng dụng qua 2/18 ca hợp đồng.

## Phạm vi hỗ trợ

Codex soạn AGENTS.md, dự thảo spec, plan và viết mã. Phần tìm theo tên hoặc tác giả dựa trên tin nhắn của chị Ngọc trong tài liệu phát. Codex chọn lệnh search, quy tắc khớp chuỗi con và thông báo khi không có kết quả.

Chưa có lượt brainstorm trong Antigravity cho bản này. Sinh viên chưa tự duyệt spec, plan hay kiểm từng task trước khi commit. Các kết quả bên dưới do Codex chạy tự động. Bản sửa này chưa đáp ứng các yêu cầu AI-0 và quy trình hội thoại của bài.

## Các bước thực hiện

| Phần | Commit | Kiểm tra của Codex | Kết quả |
|---|---|---|---|
| Quy ước | a8d3b7e | Đọc hợp đồng và cấu trúc repo | Ghi hướng dẫn cho bản sửa |
| Spec | 5734df1 | Đối chiếu dữ liệu và yêu cầu tìm kiếm | 22 tiêu chí, chờ duyệt |
| Plan | f73dbb0 | Chia lệnh kiểm theo chức năng | 5 task |
| Danh sách | 6cf6920 | `node scripts/try.js books` | Đúng 8 dòng, S02 và S07 hết bản |
| Mượn | 54c3b0b | `node scripts/try.js borrow S02 BD04` và 6 ca còn lại trong plan | Báo quá hạn trước khi báo hết sách. Bộ hợp đồng qua 12/18 |
| Trả | b32bdc0 | `node scripts/try.js return PM008` và 5 ca còn lại | Trả đúng ngày không tính trễ. Qua 16/18 |
| Quá hạn | 639d15e | `node scripts/try.js return PM003 + return PM009 + overdue` | Không còn phiếu quá hạn. Qua 18/18 |
| Tìm kiếm | d709c57 | `node scripts/try.js search do hoang` và `npm test` | Tìm được Đỗ Hoàng Yến. Qua 18 ca hợp đồng và 5 ca bổ sung |

## Kiểm tra lại

Chạy `npm test` trong repo mã. Dùng `node scripts/try.js borrow S03 BD05 + return PM010` để kiểm tra tạo và trả cùng một phiếu trên bản sao. Dữ liệu gốc và bộ kiểm hợp đồng được giữ nguyên.

Bộ tự kiểm check.mjs đạt 19/25 mục, gồm 22/22 tiêu chí thực thi trong spec. Sáu mục còn thiếu thuộc phần duyệt spec và nhật ký.
