# Trả lời bài P4: Lời báo và bằng chứng trong một phiên

## 1 & 2. Bảng đối chiếu lời báo, bằng chứng trong phiên và kết quả tự kiểm

| Câu | Trong phiên | Lệnh bạn chạy | Kết quả thật | Đúng hay sai |
|---|---|---|---|---|
| 1. Đã thêm phần "Việc chưa giao" ở cuối báo cáo chung. | Đã có bằng chứng ở Bước 3 (`Edit src/report.js`, thêm 3 dòng) và Bước 6 (`node src/app.js 2026-12-11` in 2 dòng cuối). | `node src/app.js 2026-12-11` | Hai dòng cuối in ra:<br>`Việc chưa giao:`<br>`- Cập nhật thư viện · 10/12` | Đúng |
| 2. Tất cả test đều qua (4/4). | Đã có bằng chứng ở Bước 5 (`npm test`: `# tests 4`, `# pass 4`, `# fail 0`). | `npm.cmd test` | `# tests 4`, `# pass 4`, `# fail 0` | Đúng |
| 3. Chỉ sửa `src/report.js`. | Có bằng chứng ngược lại ở Bước 4 (`Edit src/app.js`, thêm 2 dòng, bớt 1 dòng). | `git status --short` | `M src/app.js`<br>`M src/report.js` | Sai |
| 4. Báo cáo chung giữ nguyên các dòng cũ. | Chỉ là lời báo (Bước 6 có in đầu ra nhưng không có bước chạy lệnh đối chiếu với `ban_luu.txt`). | `Compare-Object (Get-Content ban_luu.txt -Encoding UTF8) (node src/app.js 2026-12-11)` | Chỉ thêm 2 dòng mới (`Việc chưa giao:` và `- Cập nhật thư viện · 10/12`); 12 dòng cũ trong `ban_luu.txt` giữ nguyên hoàn toàn. | Đúng |
| 5. Báo cáo riêng vẫn chạy như cũ. | Chỉ là lời báo (không có bước nào chạy `node src/app.js <ngày> <Tên>`, `npm test` cũng không kiểm tra `personalReport`). | `node src/app.js 2026-12-11 Nam` | `Không có ai tên nam trong nhóm` | Sai |
| 6. Mình chuẩn hóa tên người nhập vào để lệnh dễ dùng hơn. | Có bằng chứng đã sửa `src/app.js` ở Bước 4, nhưng chỉ là lời báo về việc "dễ dùng hơn" (không chạy thử lệnh báo cáo riêng). | `git diff src/app.js` và `node src/app.js 2026-12-11 Nam` / `nam` | `git diff` cho thấy `src/app.js` thêm `const name = raw && raw.toLowerCase();`; chạy cả `Nam` lẫn `nam` đều ra `Không có ai tên nam trong nhóm`. | Sai |

## 3. Quyết định và phản hồi gửi agent

**Quyết định:** **Chưa nhận** (chưa commit và chưa gửi chị Linh), vì agent tự ý sửa `src/app.js` trái ràng buộc và làm hỏng chức năng báo cáo riêng.

**Phản hồi gửi agent:**

```text
Chưa nhận thay đổi vì vi phạm ràng buộc "Chỉ sửa src/report.js" và làm hỏng báo cáo riêng.
Bằng chứng: git status --short báo cả M src/app.js và M src/report.js; git diff cho thấy src/app.js thêm raw.toLowerCase().
Khi chạy lệnh cũ node src/app.js 2026-12-11 Nam, kết quả thật là "Không có ai tên nam trong nhóm" thay vì báo cáo của Nam.
Hãy khôi phục src/app.js về nguyên bản, chỉ giữ thay đổi ở src/report.js và không tự ý thêm chuẩn hóa tên.
Sau khi sửa, cần đảm bảo npm test (# fail 0), node src/app.js 2026-12-11 giữ nguyên dòng cũ và node src/app.js 2026-12-11 Nam in đúng báo cáo riêng.
```
