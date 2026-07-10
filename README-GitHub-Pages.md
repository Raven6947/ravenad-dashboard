# GitHub Pages 发布步骤

1. 登录 GitHub，新建仓库：`ad-dashboard`
2. 进入仓库，点击 `Add file` -> `Upload files`
3. 上传本文件夹里的 `index.html`
4. 进入仓库 `Settings` -> `Pages`
5. `Source` 选择 `Deploy from a branch`
6. `Branch` 选择 `main`，目录选择 `/root`
7. 保存后等待 1-3 分钟

发布完成后访问：

```text
https://你的GitHub用户名.github.io/ad-dashboard/
```

注意：这是静态网页链接。你同事可以打开工作台页面，但本地导入的数据不会自动同步；需要他在网页里导入同样的数据表，或后续增加服务器数据库。
