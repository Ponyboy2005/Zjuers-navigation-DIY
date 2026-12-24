# 我的 ZJUers 轻首页（经典版）

这是从 [JiepengLab/Zjuers-navigation-DIY](https://github.com/JiepengLab/Zjuers-navigation-DIY) fork 的个人 GitHub Pages 部署，用来长期保留我常用的经典版轻首页。原项目的页面设计、代码和默认链接归原作者及贡献者所有。

- 访问地址：<https://ponyboy2005.github.io/Zjuers-navigation-DIY/>
- 经典版直达：<https://ponyboy2005.github.io/Zjuers-navigation-DIY/classic.html>

## 针对个人部署做的调整

- 删除原来指向 `zjuers.jiepeng.tech` 的 `CNAME`，改用 GitHub Pages 提供的 `github.io` 地址。
- 把根入口 `index.html` 改为跳转到本仓库的 `classic.html`，避免受原站“站点已合并”的跳转影响。
- 移除了页头中指向原站“主站”“校外版”和“切换新版”的入口，保留搜索、自定义模式、备份网址和主题切换。
- `classic.html` 中仍保留原有页面名称与原作者署名，默认链接与存储编号未改动。

## 使用说明

- 点右上角齿轮进入「自定义模式」，即可编辑链接；点击分类标题可以直接改名。
- 自定义设置只保存在当前浏览器的 `localStorage`，**不会提交到 GitHub**，也不会跨设备同步。
- 换浏览器、换设备或清理“Cookie 和其他网站数据”可能导致自定义设置丢失。可先用页面顶部的「备份网址」下载 `my-links.json`。
- 需要恢复整套个性化设置时，请使用本地备份中的 `restore-localstorage.js`；脚本中的站点域名需要改成上面这个 GitHub Pages 地址。

## 上游项目

- 源码与说明：<https://github.com/JiepengLab/Zjuers-navigation-DIY>
- 上游新版「求是导航」：<https://nav.jiepeng.tech/>
