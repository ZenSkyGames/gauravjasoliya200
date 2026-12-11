# Gaurav Jasoliya Studio

模仿 `D:\HyProjects\huayisnxbWebsite` 制作的静态工作室网站，沿用参考站的布局、插图和 GitHub Pages 部署方式。

- 正式域名：<https://gauravjasoliya200.xyz/>
- 联系邮箱：gauravjasoliya200@gmail.com
- GitHub 仓库：<https://github.com/ZenSkyGames/gauravjasoliya200Website>
- GitHub Pages 设置：<https://github.com/ZenSkyGames/gauravjasoliya200Website/settings/pages>
- 页面：首页、`/privacy-policy/`、`/terms-of-service/`。
- 其他文件：`app-ads.txt`、`CNAME`、`robots.txt`、`sitemap.xml`、`404.html`。

## 在 GoDaddy 设置域名

网站文件发布到 GitHub Pages 后，再设置以下 DNS。GitHub 的 Custom domain 应为 `gauravjasoliya200.xyz`，不带 `https://` 和末尾斜杠。

### 1. 打开域名的 DNS 管理

登录 [GoDaddy 域名列表](https://dcc.godaddy.com/)，选择 `gauravjasoliya200.xyz`，点击 **DNS**，进入 **DNS Records / DNS 记录**。

如果界面提示 DNS 不由 GoDaddy 管理，说明正在使用其他服务商的 Nameservers，需要到对应服务商修改同样的记录。

### 2. 设置根域名的四条 A 记录

点击 **Add New Record / 添加新记录**，类型选择 **A**，名称 **Name / Host** 填 `@`，TTL 保持默认的 **1 Hour / 1 小时**。

分别添加下面四条记录，每条记录只填一个 IP：

- 类型 `A`，名称 `@`，值 `185.199.108.153`。
- 类型 `A`，名称 `@`，值 `185.199.109.153`。
- 类型 `A`，名称 `@`，值 `185.199.110.153`。
- 类型 `A`，名称 `@`，值 `185.199.111.153`。

如果已有名称为 `@` 的 A 记录指向 Parked 或其他主机，编辑为上面其中一个 IP，然后补齐其余三条。最终 `@` 的 A 记录只保留以上四个 IP。若已有 `@` 的 AAAA 记录指向其他主机，也需要移除冲突记录，或改成 GitHub 官方提供的 IPv6 地址。

GoDaddy 若提供 **Add another value / 添加另一个值**，也可以把四个 IP 填在同一组 A 记录中。

### 3. 设置 www 的 CNAME

添加或编辑名称为 `www` 的记录：

- 类型：`CNAME`。
- 名称：`www`。
- 值：`zenskygames.github.io`。
- TTL：默认 `1 Hour / 1 小时`。

值中不要填写 `https://`，也不要填写仓库名称或路径。如果已有名称为 `www` 的其他记录，编辑或替换冲突记录，保持 `www` 只有这条 CNAME。

点击 **Save / Save All Records** 保存。有域名保护时，按 GoDaddy 提示在自己的页面内完成验证。

NS、SOA、MX 和邮箱相关 TXT 记录不需要为了连接本网站而修改。域名无需配置 Forwarding / 转发。

以上操作对应 [GoDaddy A 记录说明](https://www.godaddy.com/help/add-an-a-record-19238) 和 [GitHub Pages 自定义域名说明](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)。

### 4. 等待 DNS 生效并启用 HTTPS

回到 [GitHub Pages 设置](https://github.com/ZenSkyGames/gauravjasoliya200Website/settings/pages)，确认：

- Source：**Deploy from a branch**。
- Branch：**main**，目录：**/ (root)**。
- Custom domain：**gauravjasoliya200.xyz**。
- DNS 检查成功且证书就绪后，勾选 **Enforce HTTPS**。

DNS 通常会在一小时内更新，但全球传播可能需要最多 48 小时；HTTPS 选项也可能需要等待证书签发后才可用。参见 [GoDaddy 传播时间说明](https://www.godaddy.com/help/add-an-a-record-19238) 和 [GitHub HTTPS 说明](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)。

### 5. 检查访问

确认以下地址可以打开：

- <https://gauravjasoliya200.xyz/>
- <https://www.gauravjasoliya200.xyz/>（应自动转到主域名）
- <https://gauravjasoliya200.xyz/privacy-policy/>
- <https://gauravjasoliya200.xyz/terms-of-service/>
- <https://gauravjasoliya200.xyz/app-ads.txt>

在 Windows PowerShell 中也可以检查根域名解析：

```powershell
Resolve-DnsName gauravjasoliya200.xyz -Type A
Resolve-DnsName www.gauravjasoliya200.xyz -Type CNAME
```

## 本地预览

在项目目录运行：

```powershell
python -m http.server 4173 --bind 127.0.0.1
```

浏览器打开 <http://127.0.0.1:4173/>。按 `Ctrl+C` 停止服务。

## 后续修改

直接编辑 HTML、CSS 或图片，再提交并推送到 `main`；GitHub Pages 会重新部署。网站不需要 npm 安装或构建。

`app-ads.txt` 的广告平台与 seller ID 继承自参考项目，仅将 `OWNERDOMAIN` 更新为新域名；如果新站使用另一套广告账号，应按对应广告平台的配置更新该文件。
