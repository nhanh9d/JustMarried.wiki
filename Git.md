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
  - Gõ vào cmd git pull
- Cách 2:
  - Chuột phải -> chọn TortoiseGit -> chọn Pull...
  - Nhấn Ok 
  - 