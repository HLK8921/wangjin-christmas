# 给王锦的绿色圣诞树

移动端单文件圣诞祝福页，祝福会沿树身绕行，24 条播完后继续从第 1 条循环。

## 本地打开

在项目目录运行：

```powershell
python -m http.server 4173 --bind 127.0.0.1
```

浏览器访问 `http://127.0.0.1:4173/`。

## 发到微信

微信里发送网页链接需要 HTTPS 地址。把 `index.html` 上传到 GitHub Pages、Cloudflare Pages、Netlify 或其他静态托管后，直接发送生成的链接即可。

页面没有外部依赖，也不需要后端。微信内首次打开时要点击“让这棵树亮起来”，之后八音盒音乐才会播放，这是浏览器的音频策略限制。

## 修改祝福

编辑 `index.html` 中的 `wishes` 数组即可。顺序播放，整轮结束后自动回到第一条。

## 验收

```powershell
node scripts/visual-check.js
node scripts/flow-check.js
```

验收覆盖手机、小屏手机和桌面布局，并检查 24 条祝福不重复、第 25 条回到第 1 条、点星与最终页流程。
