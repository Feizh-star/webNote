## 1. Nginx：安装、常用命令与目录

适用环境：Ubuntu 24，使用系统默认 apt 软件源安装，并通过 systemd 管理服务。以下命令在 Linux 服务器终端执行；后文示例来自实际服务器的 `static-source` 和 `reverse-proxy` 配置。Ubuntu / Debian 的常见目录布局也可参考。

### 1.1 安装与启动

```bash
sudo apt update
sudo apt install nginx nano
sudo systemctl enable --now nginx
```

最后一条命令表示：立即启动，并设置开机自启。安装方式参考 [Ubuntu 官方文档](https://ubuntu.com/server/docs/how-to/web-services/install-nginx/)。

### 1.2 最常用命令

| 操作         | 命令                                                       | 说明                               |
| ------------ | ---------------------------------------------------------- | ---------------------------------- |
| 查看状态     | `systemctl status nginx`                                   | 按 `q` 退出状态页面                |
| 启动 / 停止  | `sudo systemctl start nginx` / `sudo systemctl stop nginx` | 按需选择其中一条                   |
| 检查配置     | `sudo nginx -t`                                            | 修改配置后先执行；报错时按提示修正 |
| 重载配置     | `sudo systemctl reload nginx`                              | 日常改配置后使用，平滑应用配置     |
| 重启服务     | `sudo systemctl restart nginx`                             | 停止后重新启动，会短暂中断服务     |
| 查看错误日志 | `sudo tail -n 50 /var/log/nginx/error.log`                 | 排查启动或访问异常                 |

**日常只需记住：修改配置 → `sudo nginx -t` → 检查通过后 reload。** 静态文件内容更新通常立即生效，无需重载；浏览器可能需要刷新缓存。重载机制参考 [Nginx 官方入门文档](https://nginx.org/en/docs/beginners_guide.html)。

### 1.3 常见目录及其作用

| 路径                          | 作用                                                         |
| ----------------------------- | ------------------------------------------------------------ |
| `/etc/nginx/`                 | Nginx 配置总目录                                             |
| `/etc/nginx/nginx.conf`       | 主配置，包含全局设置并加载其他配置文件                       |
| `/etc/nginx/sites-available/` | 存放站点配置；仅放在这里通常不会生效                         |
| `/etc/nginx/sites-enabled/`   | 存放已启用站点的软链接，指向 `sites-available` 中的文件      |
| `/etc/nginx/conf.d/`          | 通常自动加载其中的 `*.conf`；与站点目录是两种配置组织方式，避免重复配置同一站点 |
| `/etc/nginx/snippets/`        | 可复用配置片段，通过 `include` 引用                          |
| `/etc/nginx/mime.types`       | 文件扩展名与响应类型的对应关系，例如 HTML、PNG               |
| `/var/www/html/`              | 默认网站根目录；自己的站点可以另建目录                       |
| `/var/log/nginx/`             | `access.log` 记录请求，`error.log` 记录错误                  |
| `/var/lib/nginx/`             | 系统软件包常用的临时数据目录，一般无需手动修改               |

日常主要接触：**站点配置目录、网页资源目录、日志目录**。站点启用方式参考 [Ubuntu 配置说明](https://ubuntu.com/server/docs/how-to/web-services/configure-nginx/)。

## 2. Nginx：实际服务器配置示例

下面使用 Ubuntu 24 服务器上的两个配置文件，首行注释标明服务器上的实际路径：

- [static-source](./static-source)：监听 `9008` 端口，提供单页网站、桌面端 / 移动端页面、静态图片以及公开文档请求转发。
- [reverse-proxy](./reverse-proxy)：监听 `13416` 端口，将 `/checking/` 请求反向代理到本机 `5005` 端口，并处理跨域请求。

两个文件分别包含一个 `server`，保留为两个独立站点配置，不合并到同一个 `server` 中。

### 2.1 准备资源

静态资源目录与访问路径对应如下；上传构建产物时，将 `dist/` **内部的内容**放到对应目录，不要多套一层 `dist`：

| 用途 | 服务器资源路径 | 访问路径 |
| ---- | -------------- | -------- |
| playmap 单页网站 | `/var/www/playmap/index.html` | `/playmap/` |
| 桌面端页面 | `/var/www/energydistagg/desktop/index.html` | `/` |
| 移动端页面 | `/var/www/energydistagg/mobile/index.html` | `/mobile/` |
| 静态图片 | `/var/www/testmapimg/` 下的实际图片文件 | `/testmapimg/文件名` |

可先创建目录，再上传各项目的构建产物和图片：

```bash
sudo mkdir -p /var/www/playmap /var/www/energydistagg/desktop /var/www/energydistagg/mobile /var/www/testmapimg
```

这些目录只放公开资源，并确保 Nginx 工作进程对目录有执行权限、对文件有读取权限。

Vue 项目构建前，按部署入口设置资源和路由前缀，再运行 `npm run build`：

| 项目 | Vite `base`（Vue CLI 为 `publicPath`） | Vue Router history |
| ---- | ------------------------------------ | ------------------ |
| playmap | `'/playmap/'` | `createWebHistory('/playmap/')` |
| 桌面端 | `'/'` | `createWebHistory('/')` |
| 移动端 | `'/mobile/'` | `createWebHistory('/mobile/')` |

子路径设置参考 [Vite base 配置](https://vite.dev/config/shared-options.html#base)和 [Vue Router 官方 Nginx 示例](https://router.vuejs.org/guide/essentials/history-mode.html#example-server-configurations)。反向代理还要求后端服务已在服务器的 `127.0.0.1:5005` 上运行。

### 2.2 配置示例

#### 2.2.1 静态资源与请求转发：static-source

用 `sudo nano /etc/nginx/sites-available/static-source` 编辑配置，内容如下。`server_name` 当前被注释，可通过服务器 IP 和 `9008` 端口访问；需要按域名匹配时再取消注释并修改域名。

```nginx
# /etc/nginx/sites-available/static-source
server {
    listen 9008;
    # server_name app.example.com;

    # 1. 单页网站：通过 /playmap/ 访问
    location /playmap/ {
        root /var/www;
        index index.html;
        try_files $uri $uri/ /playmap/index.html;

        # 统一重新校验缓存，避免发布后仍使用旧页面或旧资源
        add_header Cache-Control "no-cache" always;
        gzip on;
        gzip_vary on;
        gzip_types text/css application/javascript;
    }
    
    # 2.桌面端和移动端配置-桌面端，使用根路径不会影响其他location
    location / {
        root /var/www/energydistagg/desktop;
        index index.html;
        try_files $uri $uri/ /index.html;
    }
    # 3.桌面端和移动端配置-移动端
    location /mobile/ { 
        root /var/www/energydistagg;
        index index.html;
        try_files $uri $uri/ /mobile/index.html;
    }
    # 4.转发代理
    location /portal-api/public/ {
        # 仅代理参考站公开文档路径，保留查询参数。
        proxy_pass https://data.cnpresky.com/portal-api/public/;
        proxy_ssl_server_name on;
        proxy_set_header Host data.cnpresky.com;

        # 不向上游传递能源平台的凭证，也不接收上游登录 Cookie。
        proxy_set_header Authorization "";
        proxy_set_header Cookie "";
        proxy_hide_header Set-Cookie;

        proxy_connect_timeout 10s;
        proxy_read_timeout 30s;
        limit_except GET HEAD {
            deny all;
        }
    }
    
    location /testmapimg/ {
        alias /var/www/testmapimg/;
        
        # 允许访问静态文件
        try_files $uri =404;

        # 浏览器缓存7天
        expires 7d;
        add_header Cache-Control "public";

        # 禁止目录浏览
        autoindex off;
    }
}
```

路径与行为说明：

| 入口 | 关键说明 |
| ---- | -------- |
| `/playmap/` | `root` 会拼接请求路径：`/playmap/assets/app.js` → `/var/www/playmap/assets/app.js`；刷新前端子路由时回退到 `/playmap/index.html`。使用 `no-cache`，再次使用缓存前先校验。 |
| `/` | 桌面端入口，资源根目录为 `/var/www/energydistagg/desktop`；前端路由回退到 `/index.html`。其他更长的匹配前缀会优先于 `/`，例如 `/mobile/`。 |
| `/mobile/` | `/mobile/assets/app.js` → `/var/www/energydistagg/mobile/assets/app.js`；前端路由回退到 `/mobile/index.html`。当前配置按 URL 区分桌面端和移动端，不会自动识别设备跳转。 |
| `/portal-api/public/` | 请求转发到 `https://data.cnpresky.com/portal-api/public/`，保留后续路径和查询参数；只允许 `GET` / `HEAD`，不向上游传递 `Authorization` / `Cookie`，也不向客户端转发上游 `Set-Cookie`。 |
| `/testmapimg/` | `alias` 替换路径前缀：`/testmapimg/a.png` → `/var/www/testmapimg/a.png`；文件不存在返回 404，禁止目录列表，浏览器缓存七天。同名图片更新可能不会立即显示，建议更新时更换文件名。 |

这里的“转发代理”是让前端通过本站路径访问固定上游，从 Nginx 的工作方式看也属于反向代理，不是供客户端任意指定目标的通用正向代理。静态资源规则参考 [Nginx 静态资源说明](https://docs.nginx.com/nginx/admin-guide/web-server/serving-static-content/)。

#### 2.2.2 反向代理与跨域：reverse-proxy

用 `sudo nano /etc/nginx/sites-available/reverse-proxy` 编辑配置，内容如下：

```nginx
# /etc/nginx/sites-available/reverse-proxy
server {
    listen 13416;
    # server_name your.domain.com;

    location /checking/ {
        proxy_pass http://127.0.0.1:5005;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # ===== 跨域（CORS）=====
        # 预检请求直接由 nginx 返回，不转发给后端
        if ($request_method = OPTIONS) {
            add_header Access-Control-Allow-Origin  * always;
            add_header Access-Control-Allow-Methods "GET, POST, PUT, DELETE, PATCH, OPTIONS" always;
            add_header Access-Control-Allow-Headers "Origin, X-Requested-With, Content-Type, Accept, Authorization" always;
            add_header Access-Control-Max-Age 86400 always;
            add_header Content-Length 0;
            add_header Content-Type text/plain;
            return 204;
        }

        # 普通请求的响应头（* 表示允许任意来源）
        add_header Access-Control-Allow-Origin  * always;
        add_header Access-Control-Allow-Methods "GET, POST, PUT, DELETE, PATCH, OPTIONS" always;
        add_header Access-Control-Allow-Headers "Origin, X-Requested-With, Content-Type, Accept, Authorization" always;
        add_header Access-Control-Expose-Headers "Content-Length, Content-Range" always;

        # 访问控制：只允许指定网段
        # allow 10.0.0.0/8;
        # allow 192.168.0.0/16;
        # deny all;
    }
}
```

注意以下几点：

- `proxy_pass http://127.0.0.1:5005` 没有末尾 `/`，会保留 `/checking/` 前缀。例如 `/checking/status` → `http://127.0.0.1:5005/checking/status`，后端需存在对应接口。
- `OPTIONS` 预检由 Nginx 直接返回 204，允许的预检缓存时间为 86400 秒；普通请求转发给后端后，由 Nginx 添加跨域响应头。后端应避免重复输出 CORS 响应头。
- `Access-Control-Allow-Origin: *` 允许任意来源，适用于不携带跨域 Cookie 等凭证的请求；需要浏览器携带跨域 Cookie 时，必须改为明确的允许来源并配置凭证支持，不能继续使用 `*`。
- 末尾的 `allow` / `deny` 当前都是注释，**没有启用网段访问限制**；CORS 也不能替代接口鉴权或网络访问控制。

CORS 规则参考 [Fetch 标准](https://fetch.spec.whatwg.org/#http-cors-protocol)；缓存与路径规则参考 [Nginx 响应头配置](https://nginx.org/en/docs/http/ngx_http_headers_module.html)和[代理配置](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_pass)。

### 2.3 启用与验证

在 nano 中按 `Ctrl+O`、回车保存，`Ctrl+X` 退出。配置文件保存后，创建对应的软链接以启用站点：

```bash
# 启用静态资源与请求转发配置
sudo ln -s /etc/nginx/sites-available/static-source /etc/nginx/sites-enabled/static-source

# 启用反向代理配置（需要该服务时执行）
sudo ln -s /etc/nginx/sites-available/reverse-proxy /etc/nginx/sites-enabled/reverse-proxy

# 检查通过后再重载
sudo nginx -t && sudo systemctl reload nginx
```

软链接只需创建一次；如果已经存在，先用 `ls -l /etc/nginx/sites-enabled/` 检查指向，不要重复创建。以后修改配置，只需执行检查与重载命令。

将下面地址中的 `服务器IP` 替换为实际 IP 或指向该服务器的域名：

- playmap：`http://服务器IP:9008/playmap/`，并刷新一个实际存在的前端子路由。
- 桌面端：`http://服务器IP:9008/`。
- 移动端：`http://服务器IP:9008/mobile/`。
- 图片：`http://服务器IP:9008/testmapimg/实际图片文件名`；访问目录不应列出文件。
- 公开文档转发：`http://服务器IP:9008/portal-api/public/实际接口路径`，使用上游真实存在的公开接口验证。
- 后端 API：`http://服务器IP:13416/checking/实际接口路径`，需本机 `5005` 端口的后端存在对应 `/checking/...` 接口；跨域请求应从另一来源的前端页面发起验证。

无法连接先检查服务状态、防火墙和云安全组是否按需放行 `9008` / `13416`；404 / 403 检查请求路径与文件读取权限；502 检查后端服务、上游地址及连通性。公网使用 HTTPS 时，可将对应配置中的 `location` 放入已配置证书的 HTTPS `server` 中，并同步调整访问地址与端口。

