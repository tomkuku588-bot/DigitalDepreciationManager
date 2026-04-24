# GitHub Pages 部署说明

这个仓库已经生成了一个可直接发布的静态页面入口：

- `docs/index.html`

## 页面能力

- 同页展示隐私协议和用户协议
- 支持中文 / English 切换
- 支持通过 URL 参数分享当前视图，例如 `?lang=en&doc=terms`
- 不依赖构建工具，适合直接部署到 GitHub Pages

## 部署方式

1. 把当前目录上传到 GitHub 仓库。
2. 进入仓库 `Settings -> Pages`。
3. `Build and deployment` 选择 `Deploy from a branch`。
4. Branch 选择你的发布分支，Folder 选择 `/docs`。
5. 保存后等待 GitHub Pages 发布完成。

## 当前配置

页面联系邮箱已经配置为：

```html
const CONTACT_EMAIL = "tomkuku588@gmail.com";
```

如果后续要修改，直接更新 `docs/index.html` 里的这一行即可。
