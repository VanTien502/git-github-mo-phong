# Git và GitHub: mô phỏng tương tác

Trang web học Git và GitHub bằng cách gõ lệnh và xem kết quả ngay trên hình. Mỗi lệnh cho thấy tệp, commit và nhánh thay đổi ra sao giữa thư mục làm việc, staging, kho cục bộ và GitHub.

Toàn bộ là mô phỏng trong trình duyệt. Trang không đụng tới tệp trên máy hay tài khoản GitHub của bạn, không gửi dữ liệu ra ngoài và chạy được khi không có mạng.

## Cách mở

1. Tải tệp [`git-github-mo-phong.html`](git-github-mo-phong.html).
2. Nhấp đúp để mở bằng Chrome hoặc Edge.

Không cần cài đặt thêm gì. Trang hiển thị tốt nhất khi cửa sổ rộng từ 1200 px trở lên.

## Các phần của trang

| Phần | Nội dung |
| --- | --- |
| Thực hành | Terminal mô phỏng, sơ đồ bốn cột, trình sửa tệp, GitHub mô phỏng và các bài học |
| Khái niệm | Git khác GitHub thế nào, thuật ngữ, cấu trúc kho của dự án |
| Tra cứu lệnh | Lệnh xếp theo việc cần làm, có ô tìm kiếm và nút "Thử" |
| Dùng trên máy thật | Lệnh cài đặt và lệnh của bài 1 đến bài 4 để chép sang WSL2 (Windows Subsystem for Linux 2) |

## Bài thực hành

| Bài | Bạn học được |
| --- | --- |
| 1. Commit và push đầu tiên | Tạo kho, dùng `.gitignore`, commit, đẩy lên GitHub |
| 2. Nhánh và Pull Request | Tạo nhánh, mở và gộp Pull Request, kéo về máy |
| 3. Tạo và xử lý xung đột | Đọc dòng ký hiệu xung đột, sửa tệp, hoàn tất lần gộp |
| 4. Hoàn tác | Chọn đúng giữa `restore`, `restore --staged` và `revert` |
| 5. Lỡ đẩy khóa bí mật lên GitHub | Vì sao xóa `.env` ở commit sau không cứu được khóa đã lộ |
| Tự do | Thử lệnh bất kỳ, hoặc giả lập đồng đội push để gặp lỗi bị từ chối |

Nên làm lần lượt từ bài 1. Mỗi bài tự chuẩn bị sẵn kho, nên bạn có thể vào thẳng bài cần xem lại.

## Cách dùng phần Thực hành

- Gõ lệnh vào terminal rồi nhấn Enter, hoặc bấm **Chạy lệnh** ở bước hiện tại.
- Đọc phần giải thích phía trên terminal sau mỗi lệnh. Khi lệnh lỗi, phần này nêu lý do và cách sửa.
- Bấm vào một commit ở cột Kho cục bộ để xem nội dung thay đổi của nó.
- Mở tab **Tệp** để sửa nội dung, tab **GitHub** để tạo và gộp Pull Request.
- Bấm **Lùi một lệnh** để quay lại trạng thái trước, hoặc **Làm lại từ đầu** để bắt đầu lại bài.

| Phím | Tác dụng |
| --- | --- |
| Mũi tên lên, xuống | Gọi lại lệnh đã gõ |
| Ctrl + S | Lưu tệp đang sửa trong tab Tệp |

## Lệnh được mô phỏng

| Nhóm | Lệnh |
| --- | --- |
| Git | `init` `status` `add` `commit` `log` `diff` `show` `branch` `switch` `checkout` `merge` `restore` `rm` `revert` `reset` `tag` `config` `remote` `push` `fetch` `pull` |
| GitHub CLI | `gh auth login` `gh auth status` `gh repo create` `gh pr create` `gh pr merge` `gh pr list` |
| Tệp và thư mục | `ls` `cat` `echo` `printf` `mkdir` `touch` `rm` `cd` `pwd` `clear` |
| Ghép lệnh | `&&` `;` `>` `>>` |

Các lệnh trên chỉ hỗ trợ những tùy chọn thường dùng. Gõ `help` trong terminal để xem danh sách này.

## Khác với Git thật

- Chưa hỗ trợ `git stash`, `git rebase`, `git cherry-pick` và `git clone`.
- Mã commit do trang tự sinh, nên khác với mã trên máy bạn.
- `git commit` không kèm `-m` sẽ mở trình soạn thảo trên máy thật. Trong mô phỏng, bạn cần thêm `-m`, trừ khi đang hoàn tất một lần gộp.
- `git push` và `git pull` thật in thêm vài dòng tiến độ.
- Trang GitHub được vẽ lại đơn giản, nên tên và vị trí nút có thể khác trang thật.

## Mức độ kiểm chứng

Phần lệnh Git được đối chiếu với Git 2.43.0 ngày 25/12/2026:

- **1.800 bước lệnh ngẫu nhiên:** trạng thái kho, nội dung tệp và lịch sử commit khớp hoàn toàn.
- **133 lệnh soạn sẵn:** 130 lệnh in ra giống Git thật sau khi bỏ qua mã commit, ngày giờ và các dòng tiến độ, gợi ý. Ba lệnh còn lại (`ls -a`, một lệnh Git gõ sai tên và `git checkout <tệp>`) khác về cách trình bày hoặc dòng thông báo.

Các lệnh `gh` và trang GitHub mô phỏng chưa được đối chiếu với GitHub thật. Giao diện đã được chạy thử trên Chromium, chưa thử trên Firefox và Safari.

## Dữ liệu lưu trong trình duyệt

Trang chỉ lưu hai thứ vào bộ nhớ của trình duyệt: các bài đã hoàn thành và lựa chọn nền sáng hay tối. Kho mô phỏng không được lưu, nên tải lại trang sẽ bắt đầu lại từ bài 1.

## Phông chữ

Trang nhúng sẵn phông Overpass và Overpass Mono của The Overpass Project Authors, theo giấy phép SIL Open Font License 1.1.
