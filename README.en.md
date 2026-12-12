<div align="center">

# dcEnv

**Portable offline web stack for Windows · no install · no signup · no internet required**

A full-stack dev/deploy environment that runs straight from a folder — built for
intranets, air-gapped machines, and isolated environments.

[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20%7C%20Server%202016%2B-0078D4?style=flat-square)](https://github.com/dengcao/dcEnv)
[![PHP](https://img.shields.io/badge/PHP-5.2%20~%208.6%20%2813%20versions%29-777BB4?style=flat-square&logo=php&logoColor=white)](https://www.php.net/)
[![Python](https://img.shields.io/badge/Python-3.9%20~%203.14%20%286%20versions%29-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Node](https://img.shields.io/badge/Node.js-24-339933?style=flat-square&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Go](https://img.shields.io/badge/Go-1.27-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev/)
[![Java](https://img.shields.io/badge/OpenJDK-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Panel](https://img.shields.io/badge/panel-web%20GUI%20built--in-2cb3e8?style=flat-square)](#control-panel)
[![License](https://img.shields.io/badge/license-MIT%20%2B%20third--party-blue?style=flat-square)](LICENSE)

[Website](http://d.5300.cn/dcEnv) · [GitHub](https://github.com/dengcao/dcEnv) · [Gitee](https://gitee.com/dengzhenhua/dcEnv) · [中文文档](README.md)

</div>

---

## Download dcEnv

Download URL1：https://github.com/dengcao/dcEnv/releases/download/v1.0.0/dcEnv-v1.0.0.7z

Download URL2：https://pan.baidu.com/s/1a-hU5E4M54deb1dc_oBFHA?pwd=3w5t    Pickup code: 3w5t

Download URL3：https://115cdn.com/s/swllt5a3npn?password=e088&#dcEnv-v1.0.0.7z   Pickup code: e088


## What this is

**dcEnv** is a zero-install Windows full-stack runtime. Unzip it anywhere, double-click
`面板.vbs` (or `panel.vbs`), and you immediately have PHP + Python + Nginx + MariaDB +
Redis + Node.js + Go + Java ready to go, managed through a **visual control panel**
that starts/stops services, switches versions, and adds sites with one click.

It runs real projects: WordPress, Laravel, ThinkPHP, Django, Flask, FastAPI, Next.js,
Spring Boot, Go web apps, and more.

## Why not BaoTa / phpStudy

| | dcEnv | Typical panel |
|---|---|---|
| Installation | Unzip and run | Installer + services + admin account |
| Internet required | **No** | Usually yes for downloads and licensing |
| Multiple PHP versions | **13 side by side, each with its own process/port** | Usually one, switching restarts everything |
| Data location | Everything inside the folder | Spread across `C:\ProgramData`, registry, services |
| Moving machines | Copy the folder | Reinstall |
| Footprint on host | Nothing left behind | Services, registry keys, scheduled tasks |

The whole point: **one folder, fully self-contained, delete it and the machine is clean.**

## What's included

| Component | Version | Notes |
|---|---|---|
| **Nginx** | 1.30.8 | Web server, config in `conf/` |
| **PHP** | **5.2.17 · 5.4.45 · 5.6.40 · 7.0.33 · 7.3.33 · 7.4.33 · 8.0.30 · 8.1.34 · 8.2.36 · 8.3.37 · 8.4.28 · 8.5.13 · 8.6.0** | 13 versions side by side, NTS x86/x64, 40–51 extensions each + OPcache |
| **Python** | **3.9.13 · 3.10.11 · 3.11.9 · 3.12.10 · 3.13.17 · 3.14.10** | 6 versions side by side, embeddable builds, site enabled + pip preinstalled |
| **MariaDB** | 11.4.8 | Fully MySQL-compatible, default `root / root123456` |
| **MySQL** | 8.4.x | Runs alongside MariaDB on a different port |
| **PostgreSQL** | 16.x | Runs alongside the MySQL-family engines |
| **Redis** | 5.0.14.1 | Cache / queue, port 6379 |
| **Node.js** | 24.23.0 LTS | Includes npm / npx / corepack |
| **Go** | 1.27.4 | Full toolchain |
| **OpenJDK** | 21.0.2 LTS | Includes javac / jar / jlink |
| **Composer** | 2.11.3 | PHP dependency management |
| **phpMyAdmin** | 5.2.2 | Web-based database admin |

Python ships with **per-version offline wheel caches** (`data/wheels/<version>/`,
31–34 packages each) covering Flask, FastAPI, Django, Tornado, Bottle, aiohttp,
uvicorn, gunicorn, waitress, requests and friends — so **`pip install` works offline**.

PHP extensions enabled by default (official DLLs):

```
curl  exif  fileinfo  ftp  gd  gettext  intl  mbstring  mysqli
openssl  pdo_mysql  pdo_sqlite  shmop  soap  sockets  sodium
sqlite3  sysvshm  xsl  zip  opcache  + all built-in modules
```

`bcmath / ctype / iconv / tokenizer / xml / json / pcre / session` are compiled in.
They cannot and should not be loaded via `extension=` — the config template notes this
to avoid startup warnings.

## Control panel

Double-click **`面板.vbs`**. It opens as a frameless window, so it feels like a native
desktop app rather than a browser page.

Design decisions worth knowing:

- **Local only.** The panel binds to `127.0.0.1` and rejects requests whose `Host`
  header is not local — no auth needed because it is not reachable from the network.
- **No `npx`/CDN dependencies.** The UI is plain HTML/CSS/JS served by the panel's own
  bundled Python. Works with zero internet.
- **Services run under a restricted token.** PostgreSQL refuses to run as administrator,
  so the panel spawns service processes with a de-elevated token.

### Panel features

| Section | What you can do |
|---|---|
| **Overview** | Running state of every service, one-click start/stop, environment summary |
| **Services** | Start / stop / restart each process individually; change ports |
| **Versions** | Switch PHP (13 versions) and Python (6 versions); each version runs in its own process on its own port |
| **Sites** | Add / edit / delete vhosts, multiple domains per site, per-domain SSL, API mode |
| **Databases** | MariaDB / MySQL / PostgreSQL status, connection info, import/export |
| **Logs** | Tail nginx, PHP, MySQL, site logs without opening files |
| **Settings** | Edit config files in-browser, change ports, switch theme and language |

### Language and theme

The panel is **bilingual (Chinese / English)**. Click the language toggle at the bottom
of the sidebar to switch — the choice is remembered in `localStorage`.

Implementation note: the i18n layer keys off the **Chinese source text** rather than
adding `data-i18n` attributes to hundreds of elements. Dynamic content rendered by JS
is re-translated after each render via `I18N.apply()`. This keeps the HTML untouched
and adding a new string to the dictionary is a one-line change — at the cost of relying
on a reverse map when switching back to Chinese.

A dark and light theme are both included.

## Quick start

1. Unzip anywhere (avoid paths with spaces if you can — some tools handle them poorly).
2. Double-click `面板.vbs` to open the control panel.
3. Click **Start all** in the overview, or start services individually.
4. Open <http://localhost/>.

Default credentials: `root / root123456` for the MySQL-family engines.

If the panel does not start, run `诊断.bat` (diagnostics) — it checks ports, file
integrity, and service reachability, then writes a report.

## Site deployment

### Document root

Drop your project into **`www/`** and open <http://localhost/>.

Two pages ship by default:

- `www/index.php` — sample landing page, safe to overwrite
- `www/index-check.php` — environment self-check (16 items), handy for troubleshooting

### Adding a site

Use the panel's **Sites → New site**. Domains, root directory, PHP version, rewrite
rules, and SSL are all configurable there, and the vhost is generated and nginx
reloaded automatically.

If you prefer editing files by hand, copy `conf/vhosts/00-default.conf.tpl` to any name
(e.g. `20-blog.conf.tpl`) and change three things:

```nginx
server {
    listen       8080;                          # port
    server_name  blog.local;                    # domain
    root   {{ROOT}}/www/blog;                   # document root
    ...
}
```

`{{ROOT}}` is substituted with the real path at startup — **do not hard-code absolute
paths**, or the whole environment stops being movable.

### Real-world check

```cmd
:: Laravel
cd www
composer create-project laravel/laravel blog
:: then add a vhost pointing at www/blog/public

:: ThinkPHP
composer create-project topthink/think tp
```

> `composer` is configured with a CA bundle (`conf/cacert.pem`) so HTTPS validates
> correctly. On a fully offline machine, either copy `vendor/` along with the project
> or set up a local `COMPOSER_HOME` mirror cache.

## Multiple domains and per-domain SSL

A single site can bind multiple domains, and **each domain can use its own certificate**.
That matters when one machine serves several subdomains, or when you have both a wildcard
certificate and single-domain certificates.

In the panel (**Sites → New/Edit site**) the domain field is a list, not a single input:

```
[ mysite.local    ] [✓ HTTPS]  [remove]
    cert [ D:/certs/mysite.crt  ] [Browse]
    key  [ D:/certs/mysite.key  ] [Browse]
[ www.mysite.local ] [ ] HTTPS  [remove]
[ admin.local      ] [✓ HTTPS]  [remove]
    cert [ D:/certs/admin.crt   ] [Browse]
    key  [ D:/certs/admin.key   ] [Browse]
```

Generated nginx config groups domains by certificate:

- Domains sharing one certificate → merged into a single `server` block
- Domains with different certificates → separate `443 ssl` server blocks
- Any domain with a certificate → also gets an HTTP `301` redirect to HTTPS
- Domains without a certificate → stay on HTTP, **coexisting with HTTPS domains**

Paths can be typed or picked through the built-in file browser, which filters by
extension (`.crt/.pem/.cer` for certificates, `.key` for private keys). On save the
panel verifies the files actually exist, so you cannot end up with a config nginx
refuses to start.

## Generating a self-signed certificate

Local development usually does not warrant a paid certificate. Click **Generate temp
cert** on a domain row.

- Generated with PHP's bundled openssl extension — **no external `openssl.exe` required**
  (the distribution does not ship one)
- The certificate includes a **subjectAltName (SAN)** listing every domain on the site
  plus `localhost`. This matters: a CN-only certificate is rejected outright by modern
  browsers, with no "proceed anyway" option
- Valid for 825 days (the generous ceiling browsers allow for self-signed certs)
- Stored under `conf/ssl/` with a timestamped filename, so certificates never overwrite
  each other
- Applied to every domain on the site in one go

Browsers will show "Not secure" — expected for self-signed certificates. Click
**Advanced → Proceed**. To suppress the warning entirely, import `conf/ssl/*.crt`
into the system's Trusted Root Certification Authorities store.

> Self-signed certificates are for **local and intranet use only**. Anything public
> should use a real CA or a free certificate from Let's Encrypt.

## Making sites AI / API friendly

Set **API / AI site** to "on" when creating a site and these are applied automatically:

| Capability | Effect |
|---|---|
| `Authorization` forwarding | Bearer tokens reach PHP (`$_SERVER['HTTP_AUTHORIZATION']`) |
| `Content-Type` forwarding | `application/json` bodies pass through intact |
| `X-Api-Key` / `X-Request-Id` | Custom auth headers and request tracing |
| CORS response headers | Cross-origin calls allowed, including `Allow-Credentials` / `Expose-Headers` |
| `OPTIONS` preflight → 204 | Preflight answered directly, never hits the framework's auth middleware |
| 600s timeout | Large model generations can take minutes |
| Response buffering off | PHP output flushes immediately; SSE streams token by token |

Leave the option off and a normal site behaves exactly as before. **The same headers
apply to reverse-proxied sites (Node / Go / Java / Python)**, and the `Connection`
header is chosen dynamically based on `Upgrade` — so WebSocket and plain requests/SSE
both work.

Verify (assuming the site domain is `api.test`):

```cmd
curl -X POST http://127.0.0.1/ -H "Host: api.test" ^
     -H "Content-Type: application/json" ^
     -H "Authorization: Bearer sk-test-123" ^
     -d "{\"msg\":\"hi\"}"
```

On the PHP side:

```php
echo $_SERVER['HTTP_AUTHORIZATION'];   // Bearer sk-test-123
echo $_SERVER['CONTENT_TYPE'];         // application/json
echo file_get_contents('php://input'); // {"msg":"hi"}
```

## Quick path picking

Every form field that expects a path has a **Browse** button:

- **Document root** → directory browser; navigate, then click "Use this folder"
- **Start command** → file browser; the selection is converted to a path **relative to
  the document root** so the site stays portable
- **SSL certificate / key** → filtered by extension, so only valid file types appear

The picker starts at a drive list and offers shortcuts to the user profile, Desktop,
and Downloads — no typing required.

## Command line

Double-click **`shell.bat`** for a terminal with everything on `PATH`:

```cmd
php -v
python --version
node -v
go version
java -version
composer --version
mysql -u root -proot123456
```

## Directory layout

```
dcEnv/
├─ 面板.vbs               panel launcher
├─ shell.bat             terminal with PATH configured
├─ panel/                control panel (Python stdlib only)
│  ├─ server.py          HTTP server + API
│  └─ ui/                HTML / CSS / JS
├─ runtime/              all runtimes, one folder per version
│  ├─ nginx/  php/<ver>/  python/<ver>/  mysql8/  mariadb/  postgresql/
│  ├─ redis/  node/  go/  java/  composer/
├─ conf/                 configuration templates
│  ├─ vhosts/            site configs (*.conf generated from *.tpl)
│  ├─ ssl/               generated self-signed certificates
│  └─ dcenv.cfg          panel settings
├─ www/                  default document root
├─ data/                 databases, logs, wheel caches
└─ logs/                 service logs
```

## Configuration

- `conf/dcenv.cfg` — ports and panel settings. The panel rewrites this; editing by hand
  is fine too, restart the panel afterwards.
- `conf/vhosts/*.conf` — one file per site. Generated ones begin with `# dcEnv` comments
  recording the PHP version, certificate mapping, and API mode, which is how the panel
  restores settings when you edit a site.
- `runtime/php/<ver>/php.ini` — per-version PHP config.
- `conf/my.ini` / `conf/my8.ini` / `conf/redis.conf` — rendered from `*.tpl` on startup.
  Edit the templates, not the generated files.

## Uninstall

Close the panel and all services, then delete the folder. Nothing is written to the
registry, `C:\ProgramData`, or Windows services. That is the whole point.

If you imported self-signed certificates into the trusted store, remove them manually
via `certmgr.msc`.

## FAQ

**Port 80 is taken.**
Change it in **Settings → Port management**; the panel rewrites nginx.conf and every
vhost.

**PHP version changed but the site still runs the old one.**
Each site pins its own PHP version in the vhost comment. Edit the site and pick the
version you want. Note that adding or removing PHP versions shifts the port table —
the panel re-syncs site configs on startup to compensate.

**PostgreSQL will not stay up.**
PostgreSQL refuses to run as administrator. The panel launches it with a de-elevated
token. If you are running the panel itself as administrator inside a restricted job
object (some sandboxes/launchers do this), process creation can be blocked — run the
panel as a normal user instead.

**Browser shows a certificate warning.**
Expected with a self-signed certificate. See the section above.

**`pip install` fails offline.**
Use the bundled wheels: `pip install --no-index --find-links=data/wheels/3.13 <package>`.

## Verified

The following were run against this build on Windows 11 x64:

```
PHP 8.6    PASS  v8.6.0    ext=51 db=OK mb=6 gd=Y
PHP 5.6    PASS  v5.6.40   ext=51 db=OK mb=6 gd=Y
PHP 5.4    PASS  v5.4.45   served via FastCGI on port 9161
PHP 5.2    PASS  v5.2.17   served via FastCGI on port 9160
Nginx      PASS  1.30.8    config test successful
MariaDB    PASS  11.4.8    connect and query OK
PostgreSQL PASS  16.x      connect and query OK
Redis      PASS  5.0.14.1  PING → PONG
Node       PASS  24.23.0   hello world
Go         PASS  1.27.4    build and run
Java       PASS  21.0.2    compile and run
SSL        PASS            self-signed generated with SAN, HTTPS served
AI headers PASS            Authorization + JSON body reach PHP; OPTIONS → 204
Panel i18n PASS            zh ↔ en switch, no console errors
```

## License

MIT, plus the licenses of the bundled third-party components. See `LICENSE` and
`THIRD-PARTY-NOTICES.md`.

## Contributing

Issues and pull requests are welcome. Please keep the core promise intact:
**zero install, fully portable, works offline**.

## Links

- Website: <http://d.5300.cn/dcEnv>
- GitHub: <https://github.com/dengcao/dcEnv>
- Gitee: <https://gitee.com/dengzhenhua/dcEnv>
- Chinese docs: [README.md](README.md)
