---
name: giai-thich
description: Giải thích một tính năng, một function, một đoạn code, một class, một PR hoặc một luồng xử lý bằng tiếng Việt, theo đúng luồng chạy, cụ thể từng bước, có ví dụ thật, để người kém nhất cũng hiểu. Dùng khi người dùng nói "giải thích", "/giai-thich", "cái này chạy thế nào", "hàm này làm gì", "luồng của tính năng X", hoặc dán code và hỏi nó hoạt động ra sao.
---

# Giải thích

Đầu vào là thứ cần giải thích: một tính năng, function, class, đoạn code, file, PR hoặc branch. Đầu ra là lời giải thích mà **người mới vào dự án, chưa biết gì về domain** đọc một lượt là hiểu được.

## Quy tắc

- **Luôn viết bằng tiếng Việt.** Tên hàm, tên biến, mã lỗi và từ khoá kỹ thuật giữ nguyên tiếng Anh, đặt trong backtick.
- **Đọc code thật trước khi viết.** Mọi khẳng định phải khớp với code hiện tại, kể cả phần chưa commit. Không đoán tên hàm hay hành vi. Chỗ nào không chắc thì đọc thêm, hoặc chạy thử. Nếu vẫn không chắc thì ghi rõ là chưa kiểm tra.
- **Ví dụ phải thật.** Nếu chạy được (test, WP-CLI, script nhỏ trong scratchpad) thì chạy để lấy input/output thật, rồi ghi rõ ví dụ lấy từ lần chạy thật. Không chạy được thì ghi "ví dụ minh hoạ" và bám sát code. Dọn file tạm sau khi chạy.
- **Đi theo luồng chạy, không theo thứ tự trong file.** Bắt đầu từ chỗ được gọi (hook, route, nút bấm, lệnh của AI…), đi lần lượt qua từng hàm theo đúng thứ tự thực thi, tới kết quả trả về hoặc dữ liệu được lưu.
- **Không bỏ bước "hiển nhiên".** Người đọc yếu nhất không biết điều mình coi là hiển nhiên. Mỗi bước nói rõ: nhận gì, làm gì, trả gì, sai thì sao.
- **Giải thích "tại sao", không chỉ "cái gì".** Với mỗi điều kiện, nhánh rẽ hoặc chỗ xử lý lạ, nói vì sao nó cần có (chặn lỗi gì, tương thích với cái gì, giữ dữ liệu gì).
- **Giải nghĩa thuật ngữ ngay lần đầu dùng**, bằng một câu đời thường. Ví dụ: "Ability là một 'nút bấm' mà plugin khai báo cho AI gọi".
- **Câu ngắn, mỗi câu một ý.** Ưu tiên danh sách, bảng và sơ đồ ASCII thay cho đoạn văn dài.
- **Trỏ về code** bằng `đường/dẫn/file.php:dòng` hoặc tên `Class::method()` để người đọc mở ra đối chiếu.
- **Không đánh giá, không review.** Chỉ giải thích code đang làm gì. Nếu thấy lỗi hoặc giới hạn quan trọng thì ghi ở mục "Giới hạn và điểm cần lưu ý", nói rõ đó là hành vi hiện tại, không tự sửa code.

## Nơi đặt kết quả

- Thứ nhỏ (một hàm, một đoạn code ngắn): trả lời thẳng trong chat, theo cấu trúc rút gọn ở dưới.
- Thứ lớn (một tính năng, nhiều file, một PR): viết file `giai-thich-<tên-ngắn>.md`. Nếu người dùng chỉ định thư mục thì để ở đó, nếu không thì để ở thư mục gốc đang làm. Gửi file cho người dùng sau khi viết xong. **Không commit file này** trừ khi người dùng yêu cầu.
- Không chắc thì chọn chat cho thứ nhỏ, file cho thứ lớn. Không hỏi lại.

## Cấu trúc cho thứ lớn (file MD)

Bỏ mục nào không áp dụng. Giữ thứ tự:

1. **Tiêu đề và phần đầu**: giải thích cái gì, mô tả code ở trạng thái nào (commit, branch, có gồm thay đổi chưa commit không), ngày viết, ví dụ lấy từ đâu.
2. **Mục lục** có link tới từng mục.
3. **Đọc nhanh trong 1 phút**: 4–6 gạch đầu dòng. Trước đây thế nào, giờ làm được gì, ý chính của cách làm.
4. **Kiến thức nền cần biết trước**: các khái niệm của domain mà người đọc phải biết mới hiểu phần sau, mỗi khái niệm một mục nhỏ, có ví dụ.
5. **Các file liên quan và vai trò**: bảng `File | Vai trò`.
6. **Khởi động**: tính năng được đăng ký và bật lên thế nào, điều kiện để chạy (phiên bản, license, hook…).
7. **Đường đi của một lệnh gọi**: sơ đồ ASCII từ nơi gọi tới code xử lý, đánh số từng bước, chỉ rõ "code của dự án bắt đầu từ đây".
8. **Phân quyền**: ai được gọi cái gì, kiểm tra ở đâu (nếu có).
9. **Dữ liệu được lưu như thế nào**: lưu ở đâu, cấu trúc ra sao, ví dụ thật, giải nghĩa từng key.
10. **Từng chức năng, từng bước**: mỗi chức năng một mục. Mỗi mục có input (ví dụ), các bước xử lý đánh số, output (ví dụ), các lỗi có thể trả về.
11. **Bên trong các phần phức tạp**: mỗi class/hàm lõi một mục. Bắt đầu bằng sơ đồ luồng, rồi đi từng bước. Dùng bảng "Trường hợp | Xử lý" cho các nhánh rẽ, bảng "Input | Kết quả | Ghi chú" cho ví dụ.
12. **Các lỗi có thể trả về**: bảng `Mã lỗi | Khi nào | Status`.
13. **Thay đổi / đợt sửa** (khi giải thích một PR hoặc một bản sửa): mỗi mục ghi trước sai thế nào, giờ sửa ra sao, test nào chứng minh. Ghi cả quyết định không sửa và lý do.
14. **Giới hạn và điểm cần lưu ý.**
15. **Test**: file test nào kiểm tra phần nào, cách chạy.
16. **Bảng thuật ngữ**: `Thuật ngữ | Nghĩa`, gồm mọi từ chuyên môn đã dùng.

## Cấu trúc cho thứ nhỏ (trả lời trong chat)

1. **Một câu**: nó làm gì.
2. **Được gọi từ đâu**, khi nào.
3. **Từng bước**: đánh số, theo thứ tự chạy. Mỗi bước có nhận gì, làm gì, vì sao.
4. **Ví dụ**: một input và output tương ứng.
5. **Lưu ý** (nếu có): trường hợp đặc biệt, giới hạn.

## Tự kiểm tra trước khi gửi

- Mỗi tên hàm, tên file và số dòng đã nhắc tới có tồn tại thật trong code không?
- Thứ tự các bước có đúng thứ tự thực thi không?
- Ví dụ có khớp với code không? Ví dụ ghi là "thật" có đúng là lấy từ lần chạy không?
- Có thuật ngữ nào dùng mà chưa giải nghĩa không?
- Một người mới, chỉ đọc file này, có trả lời được câu "khi tôi gọi X thì chuyện gì xảy ra, theo thứ tự nào" không?
