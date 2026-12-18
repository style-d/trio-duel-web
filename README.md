# 三段比大小 / Trio Duel — 网页版

在线地址：https://style-d.github.io/trio-duel-web/

两台手机连同一个 Wi-Fi，用浏览器打开上面的网址：一台点「创建房间」，另一台用手机相机扫它屏幕上的二维码，再让房主扫回来，就能直接对战（不需要电脑，也不需要账号）。也可以和机器人练习。打开过一次、添加到主屏幕以后，没网也能玩。

这个仓库只放生成好的网页（GitHub Pages 从 main 分支的根目录发布）。源代码在私有仓库 `style-d/Trio_duel`：改完代码运行 `node build-p2p.js`，再把 `docs/` 里的文件复制到这里。

第三方库：qrcode-generator（MIT，Kazuhiko Arase）、jsQR（Apache-2.0，Cosmo Wolfe），已内联在 index.html 里。
