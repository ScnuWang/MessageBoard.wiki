[官方安装方式](https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions)

不知道为什么，直接在虚拟机里面安装官网的方式安装nodejs，安装出来的版本不是最新版，修改数据源之后仍然不是最新版的。故采用下面这种方式：
### 使用nvm管理和安装nodejs

**nvm 安装**：
* curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.8/install.sh | bash

**新开一个命令窗口（Ctrl + Alt + T）**：
* nvm -v 查看nvm的版本说明安装成功

**安装指定版本的nodejs  **
* nvm install  <version> 如：8.11.1