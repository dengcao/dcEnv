<div align="center">

# dcEnv

**便携式 Windows 离线 Web 运行环境 · 免安装 · 免登录 · 免联网**

解压即用的全栈开发/部署环境，为内网、离线、隔离环境而生。

[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20%7C%20Server%202016%2B-0078D4?style=flat-square)](https://github.com/dengcao/dcEnv)
[![PHP](https://img.shields.io/badge/PHP-5.2%20~%208.6%20%2813%20versions%29-777BB4?style=flat-square&logo=php&logoColor=white)](https://www.php.net/)
[![Python](https://img.shields.io/badge/Python-3.9%20~%203.14%20%286%20versions%29-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Node](https://img.shields.io/badge/Node.js-24-339933?style=flat-square&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Go](https://img.shields.io/badge/Go-1.27-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev/)
[![Java](https://img.shields.io/badge/OpenJDK-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Panel](https://img.shields.io/badge/panel-web%20GUI%20built--in-2cb3e8?style=flat-square)](#可视化控制面板)
[![License](https://img.shields.io/badge/license-MIT%20%2B%20third--party-blue?style=flat-square)](LICENSE)

[官网](http://d.5300.cn/dcEnv) · [GitHub](https://github.com/dengcao/dcEnv) · [Gitee](https://gitee.com/dengzhenhua/dcEnv) · [English](README.en.md)

</div>

---

## 下载dcEnv

下载 `dcEnv` 压缩包。

下载地址1：https://github.com/dengcao/dcEnv/releases/download/v1.0.0/dcEnv-v1.0.0.7z

下载地址2：https://pan.baidu.com/s/1a-hU5E4M54deb1dc_oBFHA?pwd=3w5t    提取码: 3w5t

下载地址3：https://115cdn.com/s/swllt5a3npn?password=e088&#dcEnv-v1.0.0.7z   访问码：e088


## 这是什么

**dcEnv** 是一个免安装的 Windows 全栈运行环境。解压到任意目录，双击 `面板.vbs`，
本机立刻拥有 PHP + Python + Nginx + MariaDB + Redis + Node.js + Go + Java 的完整运行能力，
并通过**可视化面板**一键启停服务、切换版本、添加站点。可以真实运行 WordPress、
Laravel、ThinkPHP、Django、Flask、FastAPI、Next.js、Spring Boot、Go Web 等各类项目。

它专为这几种场景设计：

- **内网 / 离线 / 物理隔离环境**——全程不联网、不激活、不校验账号
- **不想在客户机器上留痕迹**——不写注册表、不装服务、不占系统目录，整个环境就是一个文件夹
- **需要多个运行时共存**——**PHP 5.2 / 5.4 / 5.6 / 7.0 / 7.3 / 7.4 / 8.0 / 8.1 / 8.2 / 8.3 / 8.4 / 8.5 / 8.6 共 13 个版本**、
  **Python 3.9 / 3.10 / 3.11 / 3.12 / 3.13 / 3.14 共 6 个版本**，随时切换，
  兼容十年来任何老项目；Node、Go、Java 各自独立版本
- **教学 / 演示 / 移动办公**——放 U 盘里带走，插上就能跑

## 和宝塔 / phpStudy 的区别

| | dcEnv | 宝塔 Windows 面板 | phpStudy |
|---|---|---|---|
| 需要登录账号 | **否** | 是（会员机制） | 否 |
| 离线可用 | **完全可用** | 内网无法登录 | 可用 |
| 免安装 | **是，解压即用** | 否，需安装服务 | 部分 |
| 可放 U 盘 / 移动硬盘 | **是** | 否 | 否 |
| 卸载干净度 | **删文件夹即可** | 需卸载 + 清残留 | 需卸载 |
| 可视化面板 | **有，内置且免装** | 有（功能更全） | 有 |
| PHP 多版本 | **5.6 / 7.0 / 7.3 / 7.4 / 8.0 / 8.1 / 8.2 / 8.3 / 8.4 / 8.5 / 8.6** | 支持 | 支持 |
| Python 多版本 | **3.9 ~ 3.14 共 6 个** | 需单独装 | 无 |
| Node / Go / Java | **全部内置** | 需单独装 | 无 |
| 开源可审计 | **是** | 否 | 否 |

> dcEnv 不是宝塔的替代品，也不包含任何宝塔代码。它解决的是另一个问题：
> 在没有网络、没有账号、不能安装任何东西的机器上，如何快速获得一个能跑的真环境。

## 包含什么

| 组件 | 版本 | 说明 |
|---|---|---|
| **Nginx** | 1.30.8 | Web 服务器，配置在 `conf/` |
| **PHP** | **5.2.17 · 5.4.45 · 5.6.40 · 7.0.33 · 7.3.33 · 7.4.33 · 8.0.30 · 8.1.34 · 8.2.36 · 8.3.37 · 8.4.28 · 8.5.13 · 8.6.0** | 13 个版本并存，NTS x86/x64，各含 40~51 个扩展 + OPcache |
| **Python** | **3.9.13 · 3.10.11 · 3.11.9 · 3.12.10 · 3.13.17 · 3.14.10** | 6 个版本并存，embeddable 版，已启用 site + 预装 pip |
| **MariaDB** | 11.4.8 | 与 MySQL 完全兼容，默认 `root / root123456` |
| **Redis** | 5.0.14.1 | 缓存 / 队列，端口 6379 |
| **Node.js** | 24.23.0 LTS | 含 npm / npx / corepack |
| **Go** | 1.27.4 | 含完整编译工具链 |
| **OpenJDK** | 21.0.2 LTS | 含 javac / jar / jlink |
| **Composer** | 2.11.3 | PHP 依赖管理 |
| **phpMyAdmin** | 5.2.2 | 数据库图形化管理 |

Python 附带**按版本隔离**的离线 wheel 缓存（`data/wheels/<版本>/`，每个版本 31~34 个包），
预置 Flask、FastAPI、Django、Tornado、Bottle、aiohttp、uvicorn、gunicorn、
waitress、requests 等常用 Web 框架，**断网也能 `pip install`**。

PHP 已启用的扩展（48 个，均为官方 DLL）：

```
curl  exif  fileinfo  ftp  gd  gettext  intl  mbstring  mysqli
openssl  pdo_mysql  pdo_sqlite  shmop  soap  sockets  sodium
sqlite3  sysvshm  xsl  zip  opcache  + 全部内置模块
```

`bcmath / ctype / iconv / tokenizer / xml / json / pcre / session` 等为 PHP 内置模块，
无需也无法通过 `extension=` 加载——模板里已注明，避免误配产生启动告警。

## 可视化控制面板

双击 **`面板.vbs`** 即可打开控制面板。它以无边框窗口运行，看起来就是一个桌面应用，
而不是浏览器标签页。

```
┌─────────────────────────────────────────────────────────────┐
│  dcEnv                                        ● Nginx  ● PHP │
│                                                              │
│  概览         所有服务运行中                    [启动全部]    │
│  服务管理     PHP 8.6 · Python 3.13 · HTTP 8080  [停止全部]  │
│  版本切换  ┌──────────┬──────────┬──────────┬──────────┐     │
│  网站管理  │  Nginx   │ PHP-CGI  │ MariaDB  │  Redis   │     │
│  数据库    │  :8080   │  :9000   │  :3306   │  :6379   │     │
│  日志      │  运行中  │  运行中  │  运行中  │  运行中  │     │
│  设置      └──────────┴──────────┴──────────┴──────────┘     │
└─────────────────────────────────────────────────────────────┘
```

### 面板能做什么

| 页面 | 功能 |
|---|---|
| **概览** | 四个服务的实时状态、一键启停、快捷入口、端口冲突提示 |
| **服务管理** | 单独启动 / 停止 / 重启每个服务，显示端口与运行状态 |
| **版本切换** | PHP 13 个版本、Python 6 个版本，点一下即切换并自动重启 |
| **网站管理** | 站点的完整增删改查：新建 / 编辑 / 复制 / 删除，支持多域名、伪静态模板、自定义 nginx 指令，显示文件数与体积 |
| **数据库** | 引擎切换（MariaDB / MySQL 8）、建库删库、查看表结构、**大文件导入导出** |
| **日志** | 实时查看 Nginx / 站点 / MariaDB 日志 |
| **设置** | 修改 HTTP 端口、查看环境路径、退出面板 |

### 几个细节

- **端口冲突会自动诊断**：如果 80 被别的软件（IIS、加速器）占了，面板会直接告诉
  你是哪个进程占的，并给出建议端口，一键就能改。
- **切换版本不迷路**：切 PHP 版本时面板会先停旧进程、确认端口释放、再起新版本，
  整个过程约 5 秒，不会出现"切了但没生效"。
- **只用标准库**：面板后端 `panel/server.py` 完全基于 Python 标准库，没有任何
  第三方依赖，离线环境直接能跑。
- **只监听本机**：绑定 `127.0.0.1:9527` 并校验 Host 头，外部机器访问不到。
- **关面板不停服务**：面板只是管理界面，关掉它网站照常运行。

### 网站管理：增删改查

站点列表会显示每个站点的域名、端口、PHP 状态、**文件数与占用体积**、伪静态类型，
右侧有四个操作按钮：打开、编辑、复制、删除。

新建 / 编辑表单支持：

| 字段 | 说明 |
|---|---|
| 域名 | 支持空格分隔的多个域名，例如 `site.local www.site.local` |
| 端口 | 留空跟随全局 HTTP 端口；同端口下域名冲突会被拦下 |
| 根目录 | 不存在会自动创建。Laravel 请指向 `public` 目录 |
| **站点类型** | PHP / 静态 / Node.js / Go / Java / Python，选后表单会自动切换字段 |
| PHP 支持 | 关闭后站点变成纯静态（仅 PHP 类型可选） |
| **PHP 版本** | 每个站点单独选版本，互不影响（见下节） |
| 伪静态 | 通用 / Laravel / ThinkPHP / WordPress / 无 |
| **自定义伪静态** | 直接粘贴 nginx `location` 规则原文，**会覆盖上面的模板** |
| 首页顺序 | 自定义 `index` 指令 |
| 自定义指令 | 原样追加到 `server` 块末尾，可加 `client_max_body_size`、反代等 |
| 运行时版本 | 语言站点专用：选这个站点用哪个版本的 Node / Go / JDK / Python |
| 应用端口 | 语言站点专用：应用自己监听的端口，留空自动分配 |
| 启动命令 | 语言站点专用：如 `app.js`、`-jar app.jar`、`app.py` |

**自定义伪静态** 这个字段是给"模板覆盖不到"的场景用的。比如 ThinkPHP 的
`rewrite ^(.*)$ /index.php?s=$1 last;` 写法、或者只想给某个路径单独加规则：

```nginx
location ~ ^/api/(.*)$ {
    return 200 "api $1";
}
```

填了它就完全替换模板生成的 `location /`，不会两份规则打架。

#### PHP 扩展可以在建站时勾选

PHP 类型的站点表单里有一块扩展复选框（`curl` / `gd` / `mbstring` …），
勾选状态直接对应 `php.ini` 里的 `extension=` 行开关。

> **注意：这是全局开关**，改完影响所有 PHP 站点，需要重启 PHP-CGI 生效。
> 没有做"每站点独立扩展"是因为那要给每个站点单独起一个 `php-cgi` 进程，
> 内存占用按站点数翻倍，在便携场景里不划算。界面上的说明文字也写了这一点。

### 语言运行时站点：Node / Go / Java / Python

面板内置了这四种运行时，可以像 PHP 站点一样在"网站管理"里建站：

| 运行时 | 内置版本 | 启动命令示例 |
|---|---|---|
| Node.js | v24.23.0 | `app.js` 或 `server.js` |
| Go | go1.27.4 | `main.exe`（需先 `go build`） |
| Java | OpenJDK 21.0.2 | `-jar app.jar` 或 `-cp . App` |
| Python | 3.9 ~ 3.14 | `app.py` 或 `manage.py runserver 0.0.0.0:8000` |

**工作原理**（和宝塔一样）：

```
浏览器 → Nginx(80) → 反向代理 → 应用进程(自己的端口)
```

建站时面板会：

1. 生成反代 vhost（带 WebSocket 支持、`X-Forwarded-*` 头）
2. 把端口 / 启动命令 / 运行时版本记到 `conf/apps.json`
3. 之后可以在**网站管理**或**服务管理**里单独启停这个进程

服务管理页里它们以 `node.local 站点（Node.js）` 的形式出现，
带 `N` / `Go` / `J` / `Py` 徽标和独立的应用端口，和核心服务一起管理。

> Go 站点跑的是编译产物，Windows 下不能直接 `go run` 源码。
> 先 `go build -o main.exe main.go`，再在启动命令里填 `main.exe`。

日志在 `logs/apps/<站点名>.log`，站点行的"日志"按钮可以直接看。

删除时有两道确认：第一道说明只删配置，第二道问是否连目录一起删。
**目录删除有边界保护**——只允许删 `www` 下的子目录，不会碰 `www` 本身或外部路径。

> PHP 关闭的站点会自动生成 `index.html` 而不是 `index.php`，
> 并且在 vhost 里加 `location ~ \.php$ { return 403; }`。
> 否则 nginx 会把 `.php` 当静态文件直接返回，**把源码吐给访问者**。

### 每个站点可以用不同的 PHP 版本

同一台机器上的不同站点可以跑不同 PHP 版本 —— 老项目留在 7.4，
新项目上 8.6，互不干扰。建站表单里的「PHP 版本」就是要这个。

**怎么实现的**

每个 PHP 版本对应一个独立的 `php-cgi.exe` 进程，各自监听一个端口：

| 版本 | 端口 | 说明 |
|---|---|---|
| 默认版本（`PHP_VER`） | 9000 | 沿用原端口，phpMyAdmin 也用它 |
| 其它版本 | 9160 起依次分配 | 按 `PHP_VERSIONS` 的顺序 |

站点的 vhost 里 `fastcgi_pass` 指向自己那个版本的端口，所以：

```
site-a.local:80 → fastcgi_pass 127.0.0.1:9000  (PHP 8.6)
site-b.local:80 → fastcgi_pass 127.0.0.1:9163  (PHP 7.4)
```

**几个设计取舍**

- 端口是**固定映射**，不动态分配。vhost 里写死了端口号，
  如果某个版本换了端口，已保存的站点就全指错了
- 「跟随默认」是下拉框第一项。不想管版本的用户行为完全不变，
  老站点（vhost 里没有版本注释）也按默认版本走
- 版本记在 vhost 的注释里（`# dcEnv php: ver=7.4 port=9163`），
  这样编辑站点时能回显，不用另存一份元数据
- 「全部启动」会**按站点实际用到的版本**逐个拉起进程，
  没用到的版本不会白占内存
- 服务管理页里每个在跑的版本是一个独立条目（`PHP-CGI 7.4`），
  可以单独启停

> 停某个版本时按**端口**精确定位进程，不会误杀其他版本 ——
> 这点很关键，按进程名一刀杀会把所有站点一起打挂。

### 端口管理：所有端口都能改

「设置 → 端口管理」一屏列出全部端口的当前值，改完点保存即可：

| 服务 | 默认端口 | 改了要重启 |
|---|---|---|
| Nginx | 80 | Nginx |
| PHP-CGI | 9000 | PHP-CGI + Nginx |
| MySQL 8 | 3306 | MySQL 8 |
| MariaDB | 3307 | MariaDB |
| Redis | 6379 | Redis |
| phpMyAdmin | 1986 | Nginx |
| 面板 | 1985 | 面板本身 |

几个不显眼但重要的处理：

- **改 Nginx 端口会同步重写所有站点的 `listen`**。只改主配置的话，
  其它站点还在听旧端口，访问会整片失效
- **改 PHP 端口会同步所有 `fastcgi_pass` 引用**（主配置、`fastcgi_params`、
  每个 vhost 各一份）。漏一处就是全站 502
- **改数据库端口只精确替换 ini 里的 `port` 行**，不整份重渲染 ——
  你手调过的 `innodb_buffer_pool_size` 之类不会被冲掉
- **冲突会直接拦下**：不管是和另一个内置服务撞了，还是被系统里其它程序占着，
  都会提示"已被 XXX 使用，换一个"，不会让你改成一个用不了的端口
- 端口写进 `conf/dcenv.cfg`，改完重启面板也还在；也可以直接改这个文件

数据库页的引擎卡片上也有「改端口」按钮，从那里改走的是同一套逻辑。

### 配置文件在线编辑

"设置"页顶部有一块配置文件编辑器，可以像 phpStudy 那样直接改：

| 文件 | 说明 | 改完要重启 |
|---|---|---|
| Nginx 主配置 | `runtime/nginx/conf/nginx.conf` | Nginx |
| PHP 主配置 | `runtime/php/<版本>/php.ini`，跟着当前 PHP 版本走 | PHP-CGI |
| FastCGI 参数 | `conf/fastcgi_params` | Nginx |
| Redis 配置 | `conf/redis.conf` | Redis |
| MariaDB / MySQL 配置 | `conf/my.ini` 或 `conf/my8.ini`，跟着当前引擎走 | 数据库 |
| dcEnv 运行配置 | `conf/dcenv.cfg` | 刷新面板 |

几个刻意的设计：

- **只做白名单**。只有上面这些文件能读写，不接受任意路径 ——
  面板本来就有删站、删库的能力，再开放任意文件写入，误操作代价太大
- **保存前自动备份**到 `conf/backup/`，同名文件只留最近 10 份
- **保存后不自动重启服务**。配置写错了直接重启会让服务起不来，
  所以只提示"请到服务管理页重启 XXX"，由你决定什么时候重启
- 编辑器里 `Ctrl+S` 直接保存，`Tab` 插入四个空格（不跳焦点）

### phpMyAdmin（独立端口 1986）

以前 phpMyAdmin 挂在默认站点的 `/phpmyadmin/` 路径下，会有两个问题：
站点自己的路由可能和它打架；而且"到底连的是哪个库"不直观。

现在它是**独立站点**，端口 1986：

```
http://127.0.0.1:1986/
```

**登录时可以选择管理哪个库**

登录页左上角的服务器下拉框里有两条：

| 选项 | 实际连接 |
|---|---|
| MySQL 8 | 127.0.0.1:3306 |
| MariaDB | 127.0.0.1:3307 |

两个库的账号相同（`root` / `root123456`），选哪个都能登进去，
只是看到的库内容不一样。之前只能连 3306，想管 MariaDB 时
会觉得"密码不对"——其实是连错了库。

端口从 `conf/dcenv.cfg` 读，在面板里改过数据库端口后，
phpMyAdmin 自动指向新端口，不需要手动改配置。

需要 Nginx + PHP + 至少一个数据库在运行。

### 数据库：双引擎与大文件传输

#### MariaDB 与 MySQL 8 可以同时运行

两个引擎**各用各的端口**，所以能同时开着，不用来回切：

| 引擎 | 位置 | 数据目录 | 默认端口 | 说明 |
|---|---|---|---|---|
| MySQL 8.0 | `runtime/mysql8` | `data/mysql8db` | **3306** | 官方 MySQL 8.0，生态默认值 |
| MariaDB 11.4 | `runtime/mariadb` | `data/mysql` | **3307** | 兼容 MySQL 5.7 协议，体积小 |

端口分工的考虑：MySQL 8 占 3306，因为绝大多数工具、客户端、教程默认都连这个端口，
不用改任何现成配置就能用；MariaDB 挪到 3307 让出位置。
两个都在「数据库」页独立显示，各有启动 / 停止 / 改端口按钮。

两边 root 密码都统一为 `root123456`，PHP 代码连哪个库只改端口就行：

```php
// 连 MySQL 8
new mysqli('127.0.0.1', 'root', 'root123456', '', 3306);
// 连 MariaDB
new mysqli('127.0.0.1', 'root', 'root123456', '', 3307);
```

> 早期版本让两者共用 3306 并互斥运行，切换时要先停一个再起另一个。
> 改成双端口后不需要"当前是哪个引擎"这个概念了，两个都在跑也不冲突。
> 站点自检页会自动探测哪个库可用，并把连上的那个显示出来。

**MySQL 8 的二进制不塞进默认发行包**（约 200 MB）。两种装法：

```cmd
install-mysql8.bat                                   自动下载安装
install-mysql8.bat D:\下载\mysql-8.0.44-winx64.zip    用本地包
```

也可以把任何一份 MySQL 8.0 的 `bin/lib/share` 目录直接放到 `runtime/mysql8`，
面板认这个位置。

首次启用时面板会自动执行 `mysqld --initialize-insecure` 初始化数据目录
（实测约 5 秒），然后把 root 密码设成统一的 `root123456`。

> 配置模板里特意保留了 `default_authentication_plugin = mysql_native_password`。
> MySQL 8 默认用 `caching_sha2_password`，PHP 5.6 / 7.0 / 7.3 的 mysqlnd 不支持，
> 会报 `The server requested authentication method unknown`。

#### 导入导出支持大文件

导出和导入都在「数据库」页，全程**流式处理，内存占用恒定**：

- **导出**：单库或全部库，可选是否含数据、是否 gzip 压缩。实测 61 MB 库导出内存占用无增长。
- **导入**：支持 `.sql` 和 `.sql.gz`，最大 8 GB。上传边收边写盘（每块 1 MB），
  导入时把文件分块喂给 `mysql` 客户端，**进度实时显示百分比**。

实测数据：导入 61 MB / 12 万行 SQL，耗时 11.7 秒，**面板进程内存峰值仅 90 MB**。

导入的两个细节：

- 文件里如果自带 `CREATE DATABASE` / `USE`，就不再指定 `--db`，
  避免客户端在连接阶段因「库不存在」失败
- 大文件导入/导出跑在后台线程，前端轮询任务进度，不会卡住界面

#### 关于面板进程的一个已知限制（已解决）

Windows 上有一个坑：**长期驻留的进程反复调用 `CreateProcess` 之后，
会永久进入一种"之后所有子进程都返回 rc=5 (ACCESS_DENIED)"的状态**，
而且不会自愈。此时句柄数、线程数、内存全都正常，但任何服务都起不来。

早期版本尝试过几种缓解（把 spawn 挪到 .bat、挪到独立 python 脚本），
都只是把问题推后 —— 因为面板每次启停仍然要 spawn 一次。

**现在的做法：面板一次启停都不 spawn。**

```
面板 ──写 req.json──> svc-daemon.py（常驻，只启动一次）
     <──读 res/*.json──       │
                              ├─> mysqld.exe
                              ├─> php-cgi.exe
                              ├─> nginx.exe
                              └─> redis-server.exe
```

- `bin/svc-daemon.py` 是单例守护进程，面板启动时拉起它（**就一次**）
- 之后所有启停请求都通过 `data/run/svc/req.json` 传递，
  守护进程轮询取任务、执行、把结果写到 `res/<id>.json`
- 守护进程自己 spawn 各种服务是完全正常的
  （实测连续两轮 `stopall` + `startall`，5/5 服务全部正常）
- 守护进程每 3 秒写一次 `data/run/svc/alive` 心跳，
  面板靠它的 mtime 判断守护进程是否还活着，需要时自动重启它

顺手修掉的问题：

- 数据库查询 / 导入 / 导出**完全不碰子进程** ——
  `panel/mysqlwire.py` 用 socket 直接实现 MySQL 协议
- 两个数据库按端口 / 数据目录精确定位进程，停一个不会误伤另一个

实测：

| 场景 | 结果 |
|---|---|
| 启动 + 全部服务 | 5/5 通过 |
| 连续 2 轮 stopall + startall | 5/5 通过 |
| 改端口后重启生效 | 通过（Redis 6380 → 6390 验证） |
| 双库同时启停 | 通过 |
| 站点自检 | 16/16 |

如果守护进程意外挂了，面板下次操作时会自动重新拉起，不需要手动干预。
它的日志在 `logs/daemon.log`。


### 关于 `面板.vbs` 的编码（重要）

`面板.vbs` 必须保存为 **UTF-16 LE + BOM**，不要改成 UTF-8。

原因：Windows 的 VBScript 引擎在文件没有 BOM 时，会按**系统 ANSI 代码页**解析 `.vbs`。
中文系统是 GBK，而 UTF-8 的中文字节序列在 GBK 下会被拆成无效字符，连字符串的引号
都可能被"吃掉"，于是启动时弹出：

```
Windows Script Host
  错误:  未结束的字符串常量
  代码:  800A0409
  源:    Microsoft VBScript 编译器错误
```

UTF-16 带 BOM 是 VBScript 唯一能可靠识别中文的编码方式。
`.gitattributes` 里已把 `*.vbs` 声明为 `binary`，防止 git 做行尾转换破坏文件。

> 如果坚持用 UTF-8，唯一可行的做法是把脚本里的中文全部删掉改成纯英文——
> 但那样对中文用户反而更难读。保持 UTF-16 是更省事的选择。

### 命令行方式

不想用界面也行，所有功能都有对应的 bat：

```cmd
dcenv.bat            启动面板并打开窗口
dcenv.bat /cli       只启动面板，占用当前控制台
dcenv.bat /stop      停止面板
停止面板.bat          同上，双击即可
```

面板端口默认 `9527`，可在 `panel/server.py` 顶部改 `PANEL_PORT`。

## 快速开始

### 1. 下载和解压

下载 `dcEnv` 压缩包。把压缩包解压到**任意目录**，路径可以含空格和中文，例如：

```
D:\dcEnv
C:\Program Files\dcEnv
E:\我的工具\dcEnv
```

> 建议避开 `C:\Windows`、`C:\Program Files\Common Files` 这类受保护目录。
> 其余位置均可，不需要管理员权限。

### 2. 初始化（只需一次）

双击 **`install.bat`**，它会：

- 创建运行所需目录
- 生成全部配置文件（自动填入当前路径）
- 初始化 MariaDB 数据目录，设置 root 密码
- 校验 PHP / Node / Go / Java 是否可用

看到下面这样就是成功了：

```
  [4/5] initialising MariaDB ...
        database created (root / root123456)
  [5/5] verifying runtimes ...
        PHP   OK
        Node  OK
        Go    OK
        Java  OK
```

### 3. 启动

双击 **`start.bat`**：

```
  [1/4] MariaDB ...
        - MariaDB listening on 3306
  [2/4] PHP-CGI (FastCGI :9000) ...
        - PHP-CGI listening on 9000
  [3/4] Nginx ...
        - Nginx listening on 80
  [4/4] Redis ...
        - Redis listening on 6379

   dcEnv is running
     Web        http://localhost/
     phpMyAdmin http://localhost/phpmyadmin/
     MariaDB    127.0.0.1:3306  root / root123456
     Redis      127.0.0.1:6379
```

浏览器打开 <http://localhost/> 即可看到运行状态页。

> **端口被占用会自动顺延**：如果 80 已被占用（比如机器上装了 IIS 或别的 Web 服务），
> 脚本会自动改用 8080，再冲突则用 8888，并在启动信息里明确告诉你实际端口。

### 4. 停止

双击 **`stop.bat`**。所有进程会被优雅关闭（MariaDB 走 `mysqladmin shutdown`，Nginx 走 `-s quit`）。

## 脚本说明

| 文件 | 作用 |
|---|---|
| **`面板.vbs`** | **打开可视化控制面板**（推荐，无控制台窗口） |
| **`dcenv.bat`** | 启动面板；`/cli` 只启动不弹窗，`/stop` 停止面板 |
| `停止面板.bat` | 停止面板（双击即可） |
| `install.bat` | 首次初始化。可重复运行，已有数据不会被覆盖 |
| `start.bat` | 启动全部服务，自动检测端口冲突 |
| `stop.bat` | 停止全部服务（优雅关闭） |
| `restart.bat` | 重启 |
| `phpver.bat` | **PHP 版本切换**（交互式，列出 13 个版本及实际版本号） |
| `pyver.bat` | **Python 版本切换**（交互式，列出 6 个版本及 pip 状态） |
| `pip.bat` | pip 包装器，支持 `--offline` 走本地 wheel 缓存 |
| `pyrun.bat` | Python 应用启动器（固定用包内解释器） |
| `shell.bat` | 打开一个已配好 PATH 的命令行（php/node/go/java/composer/mysql 直接可用） |
| `env.cmd` | 在当前 cmd 窗口注入环境变量，用法：`call env.cmd` |
| `autostart.bat` | 设置/取消开机自启（当前用户，无需管理员） |
| `uninstall.bat` | 卸载：停服务、清 PATH、删计划任务、可选删数据与整个目录 |
| `install-mysql8.bat` | 安装 MySQL 8（需单独下载，约 200 MB） |
| `wp.bat` | wp-cli 便捷入口（需自行放置 `wp-cli.phar`） |

## 站点部署

### 站点根目录

把项目文件放进 **`www/`**，访问 <http://localhost/> 即可。

自带的两个页面：

- `www/index.php` — 示例首页，可直接覆盖
- `www/index-check.php` — 环境自检页（16 项检查），排障时很有用

### 添加新站点（多站点 / 多端口）

复制 `conf/vhosts/00-default.conf.tpl` 为任意名字（如 `20-blog.conf.tpl`），修改三处：

```nginx
server {
    listen       8080;                          # 改端口
    server_name  blog.local;                    # 改域名
    root   {{ROOT}}/www/blog;                   # 改目录
    ...
}
```

重启服务后生效。`{{ROOT}}` 会在启动时自动替换成实际路径，**不要手写绝对路径**——
这样整个环境才能任意移动位置。

### 多域名与独立 SSL 证书

一个站点可以绑定多个域名，**每个域名单独配一张证书**——这在同一台机器上跑
多个子域、或者同时有通配符证书和单域名证书时很有用。

面板「网站管理 → 新建/编辑站点」里，域名不再是单个输入框，而是一个列表：

```
[ mysite.local    ] [✓ HTTPS]  [删除]
    证书 [ D:/certs/mysite.crt  ] [浏览]
    私钥 [ D:/certs/mysite.key  ] [浏览]
[ www.mysite.local ] [ ] HTTPS  [删除]
[ admin.local      ] [✓ HTTPS]  [删除]
    证书 [ D:/certs/admin.crt   ] [浏览]
    私钥 [ D:/certs/admin.key   ] [浏览]
```

生成的 nginx 配置会按证书分组：

- 共用同一张证书的域名 → 合并进同一个 `server` 块（省一份重复配置）
- 证书不同的域名 → 各自拆成独立的 `443 ssl` 服务器块
- 配了证书的域名 → 额外生成 80 端口 `301` 跳转到 HTTPS
- 没配证书的域名 → 继续走 HTTP，**与有证书的域名可以共存**

证书路径可以直接手填，也可以点**「浏览」**用内置的文件选择器挑——
选择器会按扩展名过滤（证书看 `.crt/.pem/.cer`，私钥看 `.key`），
避免选错文件。保存时会校验文件是否真实存在，防止写进一个 nginx 起不来的配置。

### 一键生成自签名证书

本地开发不想买证书？点域名行里的**「生成临时证书」**即可。

- 用 PHP 内置的 openssl 扩展生成（**不需要外部 openssl.exe**，发行包里没有）
- 证书带 **SAN（subjectAltName）** 扩展，把站点里所有域名都写进去，
  外加 `localhost`。这一步很重要：只写 CN 的证书，现代浏览器会直接判无效，
  连"继续访问"的入口都不给
- 有效期 825 天（浏览器对自签证书的宽松上限）
- 存放在 `conf/ssl/`，文件名带时间戳，不会互相覆盖
- 生成后自动填入同一站点的所有域名，省得一个个填

浏览器会提示"不安全"，这是自签证书的正常表现，点「高级 → 继续前往」即可。
要彻底消除警告，把 `conf/ssl/*.crt` 导入系统的"受信任的根证书颁发机构"。

> 自签证书**只适合本地/内网**。对外提供服务的站点，请用真实 CA 签发的证书，
> 或者用 Let's Encrypt 之类的免费证书。

### 让站点支持 AI / API 调用

新建站点时把**「API / AI 站点」**设为「开启」，会自动加上这些能力：

| 能力 | 作用 |
|---|---|
| 转发 `Authorization` 头 | Bearer Token 能到达 PHP（`$_SERVER['HTTP_AUTHORIZATION']`）|
| 转发 `Content-Type` | `application/json` 请求体原样传递 |
| 转发 `X-Api-Key` / `X-Request-Id` | 自定义鉴权头与链路追踪 ID |
| CORS 响应头 | 允许跨域调用，含 `Allow-Credentials` / `Expose-Headers` |
| `OPTIONS` 预检 → 204 | 浏览器跨域预检直接放行，不会打到框架鉴权中间件上 |
| 超时放宽到 600s | 大模型生成可能要好几分钟 |
| 关闭响应缓冲 | PHP 输出立刻下发，SSE 流式逐字返回不被攒批 |

不开这个选项，普通站点行为不变。**这些头对反向代理站点（Node/Go/Java/Python）
同样生效**，并且 `Connection` 头按是否有 `Upgrade` 动态取值，
WebSocket 与普通请求/SSE 都正常。

验证方法（假设站点域名是 `api.test`）：

```cmd
curl -X POST http://127.0.0.1/ -H "Host: api.test" ^
     -H "Content-Type: application/json" ^
     -H "Authorization: Bearer sk-test-123" ^
     -d "{\"msg\":\"hi\"}"
```

PHP 侧能拿到：

```php
echo $_SERVER['HTTP_AUTHORIZATION'];   // Bearer sk-test-123
echo $_SERVER['CONTENT_TYPE'];         // application/json
echo file_get_contents('php://input'); // {"msg":"hi"}
```

### 目录与文件快速选择

表单里凡是需要填路径的地方，右侧都有**「浏览」**按钮：

- 站点根目录 → 打开目录浏览器，逐层进入，点「就用当前目录」确认
- 启动命令 → 打开文件浏览器，选中后**自动转成相对站点根目录的路径**（更便于迁移）
- SSL 证书 / 私钥 → 按扩展名过滤，只能选到正确的文件类型

选择器从驱动器列表开始，也提供「用户目录 / 桌面 / 下载」的快捷入口，不用手打路径。

### 用真实项目验证

```cmd
:: Laravel
cd www
composer create-project laravel/laravel blog
:: 然后按上面方法加一个 vhost 指向 www/blog/public

:: ThinkPHP
composer create-project topthink/think tp
```

> `composer` 已配好 CA 证书（`conf/cacert.pem`），HTTPS 请求可正常校验。
> 完全离线的机器上，`composer install` 需要提前把 `vendor/` 一起拷过去，
> 或配置本地 `COMPOSER_HOME` 镜像缓存。

## 命令行环境

双击 **`shell.bat`**，得到的窗口里这些命令直接可用：

```cmd
php -v                  :: PHP 8.4（默认版本）
node -v                 :: Node 24
npm -v
go version              :: Go 1.27
java -version           :: OpenJDK 21
javac -version
composer --version
mysql -u root -p        :: root123456
redis-cli
nginx -v
```

### 切换 PHP 版本

**方式一：交互式（推荐）**

双击 **`phpver.bat`**，会列出所有已安装版本（含实际版本号和 php.ini 状态），
输入序号即可切换，配置会立即写回：

```
    1) PHP 5.6  实际 5.6.40   php.ini 已生成
    2) PHP 7.0  实际 7.0.33   php.ini 已生成
    ...
    11) PHP 8.6  实际 8.6.0    php.ini 已生成

  当前使用：PHP 8.4
  输入序号切换，直接回车取消：
  > 11

  [ok] 已切换到 PHP 8.6
```

切换后运行 `start.bat` 重启服务即生效。

**方式二：直接改配置**

编辑 `conf/dcenv.cfg`：

```ini
PHP_VER=8.6
```

然后重新运行 `start.bat` 和 `shell.bat`。

> **每个版本都有独立、自动生成的 php.ini**，互不干扰：
> `runtime/php/{5.6,7.0,7.3,7.4,8.0,8.1,8.2,8.3,8.4,8.5,8.6}/php.ini`
>
> 它们**不是**用同一份模板套出来的。因为跨越十年，各版本差异极大：
> `php_gd2.dll` vs `php_gd.dll`、`mysql` 扩展在 7.0 被移除、
> `php_json.dll` 只存在于 7.3/7.4、`opcache` 在 8.x 要用裸名加载……
> 所以由 `bin/build-php-ini.py` **扫描每个版本真实的 ext 目录**后生成，
> 只写实际存在的 DLL。想重新生成，运行：
>
> ```cmd
> python bin\build-php-ini.py .
> ```

### 旧版本兼容说明

| 版本 | 编译工具链 | 备注 |
|---|---|---|
| 5.6.40 | VC11 | 需要 VC++ 2012 运行库；含已废弃的 `mysql` 扩展 |
| 7.0.33 | VC14 | 需要 VC++ 2015 运行库 |
| 7.3 / 7.4 | VC15 | `json` 为独立扩展，需显式加载 |
| 8.0 ~ 8.3 | VS16 | `json` 已内置 |
| 8.4 / 8.5 | VS17 | |
| 8.6.0 | **VS18** | 需要 VCRUNTIME140 **14.51+**，已内置私有运行库 |

> **关于 VC++ 运行库**：多数机器已装 2015-2022 运行库，5.6/7.0 另需
> 2012/2013 版。若某版本启动报「缺少 DLL」，装一次官方运行库即可：
> <https://aka.ms/vs/17/release/vc_redist.x64.exe>
>
> **PHP 8.6 特殊处理**：它用 VS18 工具链编译，要求 VCRUNTIME140 达 14.51，
> 而多数系统只有 14.4x。因此 `runtime/php/8.6/` 与 `8.4/`、`8.5/` 目录内
> **已直接放置 `vcruntime140.dll` / `vcruntime140_1.dll`**（Windows 的
> DLL 搜索优先级让应用目录优先于系统目录），无需改系统、无需管理员权限。

---

## Python Web 服务

内置 **6 个 Python 版本**，全部可直接运行 Flask / FastAPI / Django / Tornado
等任意 WSGI / ASGI 框架。

### 版本与切换

| 版本 | 实际版本号 | 状态 |
|---|---|---|
| 3.9 | 3.9.13 | 含 pip |
| 3.10 | 3.10.11 | 含 pip |
| 3.11 | 3.11.9 | 含 pip |
| 3.12 | 3.12.10 | 含 pip |
| 3.13 | 3.13.17 | 含 pip（默认） |
| 3.14 | 3.14.10 | 含 pip |

双击 **`pyver.bat`** 交互式切换，或直接编辑 `conf/dcenv.cfg`：

```ini
PY_VER=3.14
```

切换后 `shell.bat` 里的 `python` / `pip` 立即指向新版本。

### 跑一个 Flask 服务

```cmd
:: 1. 打开带环境的命令行
shell.bat

:: 2. 确认解释器
python -V
pip -V

:: 3. 装依赖（有网走网络，无网自动回落本地轮子）
pip install flask

:: 4. 写个最小应用并运行
```

```python
# app.py
from flask import Flask
app = Flask(__name__)

@app.route("/")
def index():
    return {"hello": "dcEnv"}

if __name__ == "__main__":
    app.run(host="127.0.0.1", port=5000)
```

```cmd
python app.py
:: 浏览器打开 http://127.0.0.1:5000/
```

也可以用便捷启动器：

```cmd
pyrun.bat app.py
pyrun.bat -m uvicorn api:app --host 127.0.0.1 --port 8000
pyrun.bat manage.py runserver 127.0.0.1:8000
```

### 离线安装依赖

这是 Python 在离线环境里最关键的一环。包里按 Python 版本分别预置了
wheel 缓存（`data/wheels/3.9/` … `data/wheels/3.14/`，每版本 31~34 个包）：

Flask、FastAPI、Django、Tornado、Bottle、aiohttp、uvicorn、gunicorn、
waitress、requests、Jinja2、Werkzeug、pydantic 等及其依赖。

> **为什么要按版本分开？**
> `pydantic-core`、`aiohttp`、`markupsafe`、`charset-normalizer` 这些包带
> C 扩展，wheel 文件名里带版本标记（`cp39` / `cp310` / `cp313` …），
> **一个版本编译的二进制包无法装到另一个版本**。放在共用目录会导致
> 「Could not find a version that satisfies the requirement」这类错误。

```cmd
:: 方式一：默认先联网，失败自动回落本地轮子
pip.bat install flask

:: 方式二：强制只用本地轮子，完全不联网
pip.bat install flask --offline

:: 方式三：直接用 pip（需先 call env.cmd）
python -m pip install flask --no-index --find-links=data\wheels\3.13
```

`pip.bat` 会自动按当前 `PY_VER` 选用对应目录，无需手写路径。

> 需要包里没有的包时，**必须用目标版本对应的 Python** 去下载：
> ```cmd
> :: 假设项目要跑在 3.12
> runtime\python\3.12\python.exe -m pip download <包名> -d data\wheels\3.12
> ```
> 纯 Python 包（`py3-none-any.whl`）也可放到
> `data\wheels\common\`，所有版本共享。

### 让 Nginx 反代 Python 服务

Python 应用通常自己监听端口。想让 80 端口访问，加一个反代 vhost：

```nginx
# 保存为 conf/vhosts/20-flask.conf.tpl
server {
    listen       80;
    server_name  flask.local;

    location / {
        proxy_pass         http://127.0.0.1:5000;
        proxy_set_header   Host              $host;
        proxy_set_header   X-Real-IP         $remote_addr;
        proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
        proxy_read_timeout 300s;
    }
}
```

重启服务后生效。也可以直接用 Python 监听 80（需管理员权限，不推荐）。

### 为什么用 embeddable 版

官方 `embeddable` 包体积只有普通安装版的三分之一、无需安装程序、完全便携，
但有三处默认限制，`bin/setup-python.py` 已自动处理：

| 问题 | 处理方式 |
|---|---|
| `pythonXY._pth` 里 `import site` 被注释 | 取消注释，否则 pip 装的包搜不到 |
| 包内不含 pip | 自动运行 `get-pip.py` 安装（3.9 用专用脚本） |
| 无 `Lib\site-packages` 目录 | 自动创建 |

> **3.9 的特殊情况**：官方 `get-pip.py` 已不再支持 3.9（最低要求 3.10），
> 因此包内额外附带了 `bin/get-pip-39.py`，初始化时自动选用。

## 目录结构

```
dcEnv/
├── start.bat             启动
├── stop.bat              停止
├── install.bat           初始化
├── shell.bat             带环境的命令行
├── 面板.vbs              打开可视化面板（无控制台窗口）
├── dcenv.bat             面板启动器（/cli /stop）
├── 停止面板.bat           停止面板
├── panel/                可视化面板
│   ├── server.py         后端（仅标准库，HTTP API）
│   ├── mysqlwire.py      极简 MySQL 协议客户端（socket 实现，不用子进程）
│   └── ui/
│       ├── index.html    界面结构
│       ├── app.css       样式（深/浅色）
│       └── app.js        交互逻辑
├── phpver.bat            PHP 版本切换（交互式）
├── pyver.bat             Python 版本切换（交互式）
├── pip.bat               pip 包装器（支持 --offline）
├── pyrun.bat             Python 应用启动器
├── bin/
│   ├── render-config.py  通用配置渲染（把 {{ROOT}} 换成实际路径）
│   ├── build-php-ini.py  按各版本 ext 目录自适应生成 php.ini
│   ├── setup-python.py   初始化各版本 Python（site + pip）
│   ├── get-pip.py        pip 安装引导（3.10+）
│   ├── get-pip-39.py     pip 安装引导（3.9 专用）
│   ├── test-all-php.py   PHP 全版本验收（Web + 数据库）
│   └── test-all-python.py Python 全版本验收（Flask）
├── conf/                 所有可编辑的配置
│   ├── nginx.conf.tpl    Nginx 主配置模板
│   ├── my.ini.tpl        MariaDB 模板
│   ├── redis.conf.tpl    Redis 模板
│   ├── fastcgi_params    FastCGI 参数
│   ├── mime.types        MIME 类型表
│   ├── cacert.pem        HTTPS 根证书
│   └── vhosts/           站点配置
│       └── 00-default.conf.tpl
├── runtime/              运行时二进制（不要手动改）
│   ├── nginx/
│   ├── php/5.6|7.0|7.3|7.4|8.0|8.1|8.2|8.3|8.4|8.5|8.6/
│   ├── python/3.9|3.10|3.11|3.12|3.13|3.14/
│   ├── mariadb/
│   ├── redis/
│   ├── node/
│   ├── go/
│   ├── jdk/
│   └── composer/
├── www/                  站点根目录
│   ├── index.php         示例首页
│   ├── index-check.php   环境自检
│   └── phpmyadmin/       数据库管理
├── data/                 运行时数据（会被 git 忽略）
│   ├── mysql/            数据库文件
│   ├── redis/            Redis 持久化
│   ├── sessions/         PHP 会话
│   ├── wheels/           Python 离线 wheel 缓存
│   ├── pip-cache/        pip 下载缓存
│   └── tmp/              临时文件
└── logs/                 日志
    ├── nginx-access.log
    ├── nginx-error.log
    ├── php-error.log
    ├── mariadb-error.log
    └── redis.log
```

## 配置说明

### PHP

`conf/php.ini.tpl` 中的关键项（按需修改后重新运行 `install.bat` 会重新生成，
如需保留改动请直接改生成后的 `runtime/php/8.x/php.ini`）：

```ini
memory_limit = 512M
upload_max_filesize = 64M
post_max_size = 64M
max_execution_time = 300
date.timezone = Asia/Shanghai
display_errors = On          ; 生产环境请改为 Off
opcache.enable = 1
opcache.memory_consumption = 128
```

### Nginx

`conf/nginx.conf.tpl` 是主配置，`conf/vhosts/` 下按文件名顺序加载。
默认已配置：

- PHP FastCGI 指向 `127.0.0.1:9000`
- 静态资源 7 天缓存
- 隐藏文件与敏感后缀（`.ini/.conf/.log/.sql/.bak`）拒绝访问
- gzip 压缩
- 请求体上限 64MB

### MariaDB

`conf/my.ini.tpl` 关键项：

```ini
port = 3306
bind-address = 127.0.0.1        ; 只监听本机
character-set-server = utf8mb4
lower_case_table_names = 1      ; Windows 必须为 1
innodb_buffer_pool_size = 256M
```

> `lower_case_table_names` 在 Windows 上**必须**为 1。NTFS 不区分大小写，
> 设为 0 会导致 MariaDB 直接拒绝启动——这是最常见的踩坑点，模板里已注明。

### Redis

`conf/redis.conf.tpl`：只监听 `127.0.0.1:6379`，`maxmemory 256mb`，
启用 AOF 关闭、RDB 快照开启。

## 卸载

双击 **`uninstall.bat`**，它会按顺序处理：

1. 停止所有进程
2. 删除开机自启的计划任务
3. 从用户 PATH 里移除本环境的路径
4. 删除防火墙规则（如有）
5. **询问**是否删除数据库与日志
6. **询问**是否删除整个目录

> dcEnv 不写系统目录、不装 Windows 服务、不修改全局环境变量（只动当前用户 PATH，
> 且仅在被 `autostart.bat` 显式添加过时才有内容可清）。
> 最彻底的卸载方式：`stop.bat` 之后直接把文件夹删掉。

## 常见问题

<details>
<summary><b>启动时提示端口被占用</b></summary>

脚本会自动顺延端口（80 → 8080 → 8888），看启动信息里的实际端口即可。

如果不想顺延、想找出占用者：

```cmd
netstat -ano | findstr :80
tasklist | findstr <上一步的PID>
```

若占用者是 IIS，可在「服务」里停掉 `W3SVC`，或把 dcEnv 固定到 8080：
编辑 `conf/dcenv.cfg` 写入 `HTTP_PORT=8080`。
</details>

<details>
<summary><b>打开页面显示 502 Bad Gateway</b></summary>

PHP-CGI 没起来。检查：

```cmd
netstat -ano | findstr :9000
```

若没监听，看 `logs/php-error.log`。最常见原因是 php.ini 里写了不存在的扩展，
或者 PHP 目录被移动过导致 `extension_dir` 失效——删掉
`runtime/php/8.4/php.ini` 重新运行 `install.bat` 即可重新生成。
</details>

<details>
<summary><b>MariaDB 启动失败，日志报 lower_case_table_names</b></summary>

Windows 上该值必须为 1。确认 `conf/my.ini` 里有：

```ini
lower_case_table_names = 1
```

如果曾经用 0 初始化过数据目录，需要删掉 `data/mysql/` 下所有内容重新初始化
（**会丢失数据**）。
</details>

<details>
<summary><b>PHP 报 "Unable to load dynamic library"</b></summary>

`php.ini` 里 `extension=` 列出的都是该版本 `ext\` 下**真实存在**的 DLL
（由 `bin/build-php-ini.py` 扫描生成）。如果手动加过扩展名，先确认
`runtime/php/<版本>/ext/` 下存在对应的 `php_xxx.dll`。

注意 `bcmath / ctype / iconv / tokenizer / xml / json(8.x) / session / pcre`
等是**内置模块**，不能也不需要在 ini 里加载——加载反而会报错。

`oci8 / pdo_oci / sybase_ct / imap / snmp` 虽然打包了 DLL，但运行时需要
Oracle Client、Sybase 等外部库，默认已排除。确实需要时自行下载对应
客户端库，再把扩展加进 ini。
</details>

<details>
<summary><b>PHP 5.6 / 7.0 报缺少 DLL 或无法启动</b></summary>

这两个版本分别用 **VC11**（VS2012）和 **VC14**（VS2015）编译，
而 8.x 用的是 VS16/17/18。装一次对应的 VC++ 运行库即可：

- VC++ 2012 x64（PHP 5.6）：搜索 `vcredist_x64 2012`
- VC++ 2015-2022 x64（PHP 7.0+）：<https://aka.ms/vs/17/release/vc_redist.x64.exe>

装完重开命令行再试。也可用 `install.bat` 里的逐个版本检测确认是哪一环失败。
</details>

<details>
<summary><b>PHP 8.6 报 VCRUNTIME140 版本不兼容</b></summary>

PHP 8.6 用 **VS18** 工具链编译，要求 `VCRUNTIME140.dll` 版本 ≥ **14.51**，
而大多数系统只有 14.4x。包里已经在以下目录内置了匹配的运行库：

```
runtime/php/8.4/vcruntime140.dll      runtime/php/8.4/vcruntime140_1.dll
runtime/php/8.5/vcruntime140.dll      runtime/php/8.5/vcruntime140_1.dll
runtime/php/8.6/vcruntime140.dll      runtime/php/8.6/vcruntime140_1.dll
```

Windows 的 DLL 搜索顺序是「应用所在目录优先于 System32」，所以这几个版本
会用到包内的私有运行库，不污染系统、不需要管理员权限。

如果 8.6 仍报错，检查该目录下的两个 DLL 是否被误删；删了可运行
`install.bat` 不会恢复，请重新解压对应版本，或从官方
`vc_redist.x64.exe`（vs/18）中提取同名文件放回。
</details>

<details>
<summary><b>切换版本后网站仍是旧版本</b></summary>

`php-cgi.exe` 进程启动后不会自动换版本。切换后必须重启：

```cmd
stop.bat
start.bat
```

用 `phpver.bat` 切换时，脚本会提示这一步。验证当前实际版本：

```cmd
:: 看启动信息里的 php : 8.x
:: 或访问 /index-check.php，页面顶部显示运行时 PHP 版本
```
</details>

<details>
<summary><b>某个旧版本没有需要的扩展</b></summary>

各版本扩展清单不同，这是 PHP 官方决定的，不是打包遗漏。典型差异：

- `mysql`（旧 MySQL 扩展）：仅 5.6 有，7.0 起被官方移除，请改用 `mysqli` / `pdo_mysql`
- `json`：5.6/7.0 内置，7.3/7.4 需显式加载 `php_json.dll`，8.0+ 内置
- `gd`：5.6 的文件名是 `php_gd2.dll`，7.x 起是 `php_gd.dll`
- `sodium`：仅 7.2+ 提供

需要某个版本**确实不提供**的扩展时，只能换版本，或自行编译。
</details>

<details>
<summary><b>Python 装不了包 / ModuleNotFoundError</b></summary>

按顺序排查：

1. **用的是哪个解释器？** `python -V` 确认版本，`python -c "import sys;print(sys.executable)"`
   确认路径在 `runtime\python\` 下。装到别的 Python 里就会找不到。
2. **pip 是否可用？** `python -m pip -V`。若报 `No module named pip`，
   运行 `python bin\setup-python.py .` 重新初始化。
3. **`._pth` 是否启用了 site？** 检查
   `runtime\python\3.13\python313._pth`，末尾应有未注释的 `import site`。
   没有的话 pip 装的包不会被搜索到——这是 embeddable 版最常见的坑。
4. **是否离线？** 用 `pip.bat install xxx --offline` 走本地 wheel 缓存；
   包里没有的包需在有网机器用**同版本** Python 下载后拷进
   `data\wheels\<版本>\`（带 C 扩展的包不能跨版本复用）。
</details>

<details>
<summary><b>Python 的包能装到别的位置吗</b></summary>

默认装在各版本自己的 `Lib\site-packages`，各版本互相隔离（3.13 装的包
3.14 看不到）——这与正常 Python 行为一致。

想给某个项目单独建虚拟环境：

```cmd
cd www\myproject
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

想全局共享，可设置 `PYTHONPATH` 指向共享目录，或用
`pip install --target=D:\shared-pkgs` 再把它加进 `PYTHONPATH`。
</details>

<details>
<summary><b>Python 服务怎么开机自启 / 后台运行</b></summary>

Python 应用不是 dcEnv 托管的服务，需要自己管理。几种做法：

**最简单**——用 `pyrun.bat` 启动，把窗口最小化，别关。

**开机自启**——把启动命令写成 `.bat`，放到
`shell:startup` 目录（Win+R 输入 `shell:startup`）。

**作为 Windows 服务**——用 [NSSM](https://nssm.cc/) 把
`runtime\python\3.13\python.exe` + 你的 app.py 注册成服务。

**推荐**——生产环境用 `waitress`（Windows 友好）或
`gunicorn`+反向代理，而不是 Flask 自带的开发服务器：

```cmd
pip install waitress
waitress-serve --host=127.0.0.1 --port=5000 app:app
```
</details>

<details>
<summary><b>换台机器 / 换路径后跑不起来</b></summary>

配置里含有绝对路径。删掉所有生成物后重新初始化：

```cmd
del conf\my.ini conf\redis.conf conf\dcenv.cfg conf\vhosts\00-default.conf
del runtime\nginx\conf\nginx.conf
del runtime\php\8.4\php.ini runtime\php\8.3\php.ini runtime\php\8.2\php.ini
install.bat
```

数据目录 `data/` 可以一起带走，数据库不会丢。
</details>

<details>
<summary><b>能不能在 Windows Server / 无桌面环境用</b></summary>

可以。所有组件都是控制台程序，不依赖图形界面。
`start.bat` 里的 `/min` 只是让窗口最小化，无桌面环境下同样运行。

需要开机自启时用 `autostart.bat`，或用任务计划程序指向 `start.bat`。
</details>

<details>
<summary><b>杀毒软件报毒</b></summary>

全部二进制来自官方发布渠道（nginx.org / windows.php.net / nodejs.org /
go.dev / openjdk / mariadb.org），未做任何修改或加壳。误报时可对比官方
SHA256 校验值。仓库内的 `.bat` 脚本全部为明文，可直接审阅。
</details>

## 已验证

以下均为实际跑通的验证，不是理论推测：

**PHP 全版本（11/11 通过）**

每个版本都真实启动了 `php-cgi` → 经 Nginx（FastCGI）→ 返回 HTTP 响应，
并在页面中完成：连接 MariaDB 11.4.8、UTF-8 中文多字节处理、
GD 图像函数、时区校验。

```
  PHP 5.6   PASS  v5.6.40 ext=51 db=OK mb=6 gd=Y
  PHP 7.0   PASS  v7.0.33 ext=48 db=OK mb=6 gd=Y
  PHP 7.3   PASS  v7.3.33 ext=49 db=OK mb=6 gd=Y
  PHP 7.4   PASS  v7.4.33 ext=48 db=OK mb=6 gd=Y
  PHP 8.0   PASS  v8.0.30 ext=48 db=OK mb=6 gd=Y
  PHP 8.1   PASS  v8.1.34 ext=48 db=OK mb=6 gd=Y
  PHP 8.2   PASS  v8.2.36 ext=49 db=OK mb=6 gd=Y
  PHP 8.3   PASS  v8.3.37 ext=49 db=OK mb=6 gd=Y
  PHP 8.4   PASS  v8.4.28 ext=49 db=OK mb=6 gd=Y
  PHP 8.5   PASS  v8.5.13 ext=51 db=OK mb=6 gd=Y
  PHP 8.6   PASS  v8.6.0  ext=51 db=OK mb=6 gd=Y
  ----------------------------------------------------
  passed 11 / 11
```

**Python 全版本（6/6 通过）**

每个版本都真实启动了 Flask 服务并返回 HTTP 200 + 正确 JSON：

```
  Python 3.9    PASS  flask ok  python=3.9.13
  Python 3.10   PASS  flask ok  python=3.10.11
  Python 3.11   PASS  flask ok  python=3.11.9
  Python 3.12   PASS  flask ok  python=3.12.10
  Python 3.13   PASS  flask ok  python=3.13.17
  Python 3.14   PASS  flask ok  python=3.14.10
  ------------------------------------------------
  passed 6 / 6
```

另外单独验证过：FastAPI + uvicorn（ASGI）返回 200；
`pip install --no-index --find-links=data\wheels\3.13 flask` 完全不联网安装成功，
卸载后经 `pip.bat install flask --offline` 重装同样成功。
另外用 Python 3.14 实测：`pip.bat install fastapi uvicorn --offline` 装好后
启动 uvicorn，`/`、`/hello/{name}`、`/docs` 全部返回 200；
再经 Nginx 反代（`proxy_pass` 到 Flask）访问同样返回 200。

**其他**

- ✅ `install.bat` 全流程初始化，MariaDB 数据目录创建成功
- ✅ `install.bat` 逐个版本实测 PHP 可执行性（11 个全部 OK）
- ✅ `install.bat` 逐个版本实测 Python + pip 状态（6 个全部 OK）
- ✅ `start.bat` 四个服务全部正常监听
- ✅ 环境自检页 **16/16 全部通过**
- ✅ `phpver.bat` / `pyver.bat` 交互式切换版本，配置写回正确、不产生重复行
- ✅ 切换后 `env.cmd` / `shell.bat` 的 `php` / `python` 指向新版本
- ✅ WordPress 7.1.5 完整安装 → 首页渲染 → 后台登录页 → 写入文章落库
- ✅ phpMyAdmin 5.2.2 正常打开
- ✅ Node.js 24 启动 HTTP 服务并正确响应
- ✅ Go 1.27 编译出可执行文件并运行 Web 服务
- ✅ OpenJDK 21 `javac` 编译 + `java` 运行
- ✅ Redis `PING` / `SET` / `GET` 读写
- ✅ Composer 2.11.3 安装依赖
- ✅ `stop.bat` 优雅停止全部服务

> 复现上面的全版本验收：
> ```cmd
> python bin\test-all-php.py .
> ```
> 注意：脚本会临时启动/停止 Nginx 与 php-cgi，请在空闲机器上运行。

## 许可

本仓库的脚本、配置与文档为 **MIT** 许可。

`runtime/` 下的二进制分别遵循各自的上游许可：

| 组件 | 许可 |
|---|---|
| nginx | BSD-2-Clause |
| PHP | PHP License 3.01 |
| MariaDB | GPLv2 |
| Redis 5.0.14.1 | BSD-3-Clause |
| Node.js | MIT |
| Go | BSD-3-Clause |
| OpenJDK (Oracle build) | GPLv2 + Classpath Exception |
| Composer | MIT |
| phpMyAdmin | GPLv2 |

详见 [LICENSE](LICENSE) 与 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。

> 本项目**不包含**宝塔面板（BT Panel）或 aaPanel 的任何代码、安装包或补丁，
> 与其无任何关联。项目目标是提供一个完全开放、可审计、无账号体系的
> 离线运行环境，而非绕过任何商业软件的授权机制。

## 贡献

欢迎提 Issue 和 PR。特别欢迎：

- 补充其他运行时（Python / Ruby / .NET）
- 更多真实项目的兼容性测试
- 文档翻译

## 相关链接

- 官网：<http://d.5300.cn/dcEnv>
- GitHub：<https://github.com/dengcao/dcEnv>
- Gitee：<https://gitee.com/dengzhenhua/dcEnv>
- 作者：[@dengcao](https://github.com/dengcao)

---

<div align="center">

**如果这个项目帮到了你，欢迎点个 Star ⭐**

</div>
