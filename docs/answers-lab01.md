# Câu trả lời Lab 01

## 1. Cấu hình --global lưu ở đâu? Khác gì --local?

--global thường được lưu trong ~/.gitconfig, áp dụng cho các
repository của tài khoản người dùng trên máy.

--local được lưu trong .git/config, chỉ áp dụng cho repository
hiện tại. Với cùng một thiết lập, cấu hình local được ưu tiên
hơn global.

## 2. Vì sao dùng git mv?

git mv vừa di chuyển hoặc đổi tên file, vừa đưa thay đổi vào
staging, giúp tránh bỏ sót thao tác git add.

Git nhận diện việc đổi tên dựa trên sự tương đồng nội dung,
không phải nhờ một bản ghi đổi tên riêng. Có thể dùng
git log --follow để xem lịch sử qua việc đổi tên.

## 3. release/lab01 có phải baseline không?

Theo quy trình học phần, phiên bản được chốt trên release/lab01
được dùng làm baseline để nộp bài.

Bản thân tên nhánh không làm phiên bản trở nên bất biến.
Cần ghi nhận commit được chốt và kiểm soát các thay đổi tiếp theo.

## 4. Vì sao không commit trực tiếp lên master dù làm một mình?

Nhánh riêng và Pull Request giúp kiểm tra thay đổi trước khi
tích hợp, lưu mục đích và kết quả kiểm thử, đồng thời giữ master
ổn định và rèn luyện quy trình làm việc nhóm.
