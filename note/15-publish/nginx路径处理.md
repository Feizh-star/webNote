# **Nginx 静态资源路径处理笔记**

## **1. 指令及路径规则**

| 指令          | 作用         | 路径处理规则                      |
| ----------- | ---------- | --------------------------- |
| `location`  | 匹配请求 URI   | 选择配置块，不修改 URI               |
| `root`      | 指定资源根目录    | 根目录 + 完整 URI                |
| `alias`     | 指定资源映射目录   | 指定目录 + URI 去掉匹配前缀后的部分       |
| `index`     | 指定目录默认入口   | 当前目录 + 文件名，或重定向到绝对 URI      |
| `try_files` | 依次检查资源是否存在 | 根据 root/alias 检查，最后一个参数用于回退 |

**注意区分 URI 路径（浏览器访问路径）和文件系统路径（服务器磁盘路径）。**

## **2. location、root、alias**

`location` 负责匹配请求，`root` 和 `alias` 负责将 URI 映射为文件系统路径。

### **root：拼接完整 URI**

```
location /playmap/ {
    root /var/www;
}
```

```
请求 URI：/playmap/assets/main.js
root：    /var/www
实际路径：/var/www/playmap/assets/main.js
```

### **alias：替换匹配前缀**

```
location /playmap/ {
    alias /var/www/demo/;
}
```

```
请求 URI：/playmap/assets/main.js
匹配前缀：/playmap/
alias：   /var/www/demo/
实际路径：/var/www/demo/assets/main.js
```

![](./images/1.svg)

对于普通前缀 location，`alias` 的末尾斜杠应与 `location` 保持对应。

## **3. index**

处理以 `/` 结尾的目录 URI。

```
index index.html index.htm;
```

依次检查当前目录下的入口文件，找到后进行内部重定向。

```
请求 URI：    /playmap/demo/
检查文件：    /var/www/playmap/demo/index.html
内部重定向：  /playmap/demo/index.html
```

如果以 `/` 开头：

```
index /playmap/index.html;
```

则直接内部重定向到指定 URI，而不是拼接当前目录。

**index 中以&#x20;**`/`**&#x20;开头的路径是绝对 URI，不是磁盘绝对路径。**

## **4. try_files**

```
try_files $uri $uri/ /playmap/index.html;
```

从左到右依次执行：

| 参数                    | 处理方式                   |
| --------------------- | ---------------------- |
| `$uri`                | 根据 root/alias 检查文件是否存在 |
| `$uri/`               | 根据 root/alias 检查目录是否存在 |
| `/playmap/index.html` | 前面均未命中，内部重定向到该 URI     |

前面的参数用于检查文件系统，**最后一个参数用于回退，不进行同样的文件存在性检查**。

最后一个参数也可以是状态码或命名 location：

```
try_files $uri $uri/ =404;
try_files $uri @backend;
```

## **5. 完整处理流程**

以常见的 SPA 部署配置为例：

```
location /playmap/ {
    root /var/www;
    index index.html;
    try_files $uri $uri/ /playmap/index.html;
}
```

![](./images/2.svg)

假设入口文件和静态资源均存在：

| 请求 URI                    | 处理结果                 |
| ------------------------- | -------------------- |
| `/playmap/`               | 通过 index 返回入口文件      |
| `/playmap/index.html`     | 直接返回入口文件             |
| `/playmap/assets/main.js` | 直接返回 JS 文件           |
| `/playmap/user/detail`    | 通过 try_files 回退到入口文件 |

## **6. 关键注意事项**

- `location` 不会自动截断 URI。
- `root` 和 `alias` 是两种不同的路径映射方式，不是依次执行的指令。
- `index` 和 `try_files` 引发内部重定向时，会重新匹配 location，但浏览器地址不变。
- `try_files` 先于 `index` 处理，与配置文件中的书写顺序无关。
- 如果回退 URI 对应的文件不存在，可能产生内部重定向循环，最终返回 500。

以上规则以普通前缀 location 和静态资源服务为例，不涉及正则 location、rewrite 等特殊情况。