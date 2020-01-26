# Hướng dẫn sử dụng Git và Tortoise Git
## Tài liệu
- [https://rogerdudler.github.io/git-guide/index.vi.html](https://rogerdudler.github.io/git-guide/index.vi.html)
## Cài đặt
- Link cài Git: [https://git-scm.com/download/win](https://git-scm.com/download/win)
- Link cài Tortoise Git: [https://tortoisegit.org/download/](https://tortoisegit.org/download/)
- Chạy bộ cài đặt Git trước: chỉ cần quan tâm phần đặt folder còn lại thì next hết
- Cài Git xong mới cài được Tortoise Git: cũng chỉ cần quan tâm phần đặt folder và phần đường dẫn trỏ đến folder của Git có đúng hay không, còn lại thì next hết
## Clone Repository
![](https://user-images.githubusercontent.com/41713343/72236855-07b40580-360b-11ea-8ff9-75ce61f8460e.png)
- Nhấn vào Nút màu xanh Clone Or download
- Copy đường dẫn
![](https://user-images.githubusercontent.com/41713343/72236968-6b3e3300-360b-11ea-98dd-65dc6788c3d8.png)
- Chọn folder cần dùng để lưu bản sao của repository
- Nếu dùng Tortoise Git:
  - Chuột phải và chọn Git Clone...
  - ![](https://user-images.githubusercontent.com/41713343/72237075-d851c880-360b-11ea-8c0d-e260e02e5b62.png)
  - Paste đường dẫn vào Url và nhấn Ok
- Nếu không dùng Tortoise Git:
  - Chuột phải và chọn Git Bash Here
  - ![](https://user-images.githubusercontent.com/41713343/72237132-0df6b180-360c-11ea-8540-851c31fb76a2.png)
  - Gõ ' git clone ' và nhấn shift + insert để paste url vào cmd git bash rồi nhấn enter
## Pull Repository
- Mở folder repository ở máy bạn (là folder mà có file ẩn .git)
- Cách 1:
  - Chuột phải và chọn git bash
  - Gõ 'git pull'
- Cách 2:
  - Chuột phải -> chọn TortoiseGit -> chọn Pull...
  - Nhấn Ok 
## Push Repository
- Lưu ý: 
  - Ở phía dưới có chỗ nào mình dùng #abc thì có nghĩa là thay đổi nội dung vào đây, còn không thì để nguyên
  - Ví dụ #message -> first commit
- Cần phải pull repository về trước
- Nếu có conflict giữa file ở máy local của bạn và file trên server thì phải giải quyết (Resolve) và sát nhập 2 file (Merge) (Phần giải quyết conflict mình sẽ nói kĩ ở dưới)
- Sau khi resolve xong hoặc không có file conflict thì bắt đầu commit:
- Cách 1:
  - Chuột phải ở folder repository và chọn Git Bash
  - Gõ 'git add #File' với #File là tên của file mà bạn thay đổi code của file này
  - Nếu thêm nhiều file và thêm hết thì có thể gõ 'git add *' với * là toàn bộ các file bạn thay đổi trong repository
  - Sau khi add các file bạn cần đẩy lên repository local thì bạn commit: 'git commit -m "#message"' với -m là message của commit (message là bắt buộc phải có khi commit) và #message là nội dung của message này.
  - Khi commit thành công trên máy local thì bạn mới bắt đầu tiến hành đẩy file thay đổi lên máy server: 'git push origin master' với master mặc định là tên nhánh chính (Sau này khi phân chia nhánh ra mình sẽ giải thích sau)
  - Nếu như bạn chưa config trên máy bạn tài khoản đăng nhập sẵn vào GitHub thì họ sẽ yêu cầu bạn phải đăng nhập trước
  - ![](https://user-images.githubusercontent.com/41713343/73130114-94f05480-4024-11ea-8642-9a543b6df240.png)
  - Và dưới đây là ảnh commit thành công:
  - ![](https://user-images.githubusercontent.com/41713343/73130124-d8e35980-4024-11ea-8e14-ef101e6c2370.png)
- Cách 2:
  - Chuột phải và chọn Git Commit -> "master"...
  - Chọn các file bạn muốn commit vào repository ở local và thêm message
  - Nhấn Commit
  - ![](https://user-images.githubusercontent.com/41713343/73130162-a7b75900-4025-11ea-8c46-d042ad5f575a.png)
  - Nhấn Push... để đẩy lên repository ở server
  - Hiện tại chỉ cần nhấn ok là được
  - ![](https://user-images.githubusercontent.com/41713343/73130177-e6e5aa00-4025-11ea-96a0-faae3d4a07a4.png)
  - Và ảnh trên là khi bạn đã đẩy lên được repository trên server thành công