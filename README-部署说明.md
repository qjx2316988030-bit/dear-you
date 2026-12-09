# 冬日来信 / Dear You —— 静态站点部署包

## 包含文件
- index.html             主站（冬日来信，约 17 MB，字体已全部内联）
- tree.html              独立圣诞树页面（「圣诞树与落雪」）
- LICENSE                许可说明（务必一并上传）
- THIRD_PARTY_NOTICES.txt 第三方组件许可（务必一并上传）

所有页面都是单文件，字体/图片均已内联为 data URI，不依赖任何外部资源或服务器端脚本，
任何纯静态托管（Apache/Nginx/OSS/COS/GitHub Pages/Netlify/Vercel/宝塔等）都能直接使用。

## 上传方法
1) HTTP 服务器 / 虚拟主机：用 scp / rsync / FTP / 宝塔面板，把这 4 个文件放到网站根目录
   （通常是 /var/www/html 或 public_html），index.html 即为默认首页。
   rsync 示例：
     rsync -avz ./ user@your-server:/var/www/html/
2) Nginx：把文件放入 root 指向的目录即可；确认 index 指令包含 index.html。
3) Apache：默认即可（.htaccess 未包含，不需要额外配置）。
4) 云对象存储（阿里云 OSS / 腾讯 COS / 七牛）：控制台上传这 4 个文件，
   index.html 设为默认首页；对外访问时 HTML 的 Content-Type 建议为 text/html; charset=utf-8。
   LICENSE 与 THIRD_PARTY_NOTICES.txt 可正常作为 text/plain 访问。
5) Netlify Drop（https://app.netlify.com/drop）：把整个文件夹拖进去；
   GitHub Pages：新建仓库上传这 4 个文件并开启 Pages。

## 注意
- 不要只上传 index.html 而漏掉 LICENSE / THIRD_PARTY_NOTICES.txt：许可要求随分发保留。
- tree.html 中有占位符 "INLINE_LETTER_FONT"（原文件即如此），该页面会退化到系统字体，
  若有 letter 字体文件可自行替换该占位符后重新上传。
- 服务器需允许传输 17 MB 的响应体；若 Nginx/Apache、CDN 有响应大小限制请调大。
- 如用 HTTPS，无需额外证书配置以外的特殊要求（页面无外部依赖）。
