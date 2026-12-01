# PHP

[FrankenPHP：现代 PHP 应用服务器](https://frankenphp.dev/cn/)

## 安装

Ubuntu 26.04.1 LTS:

检查并移除 `ondrej` 或 `sury` 相关的源文件:

```bash
grep -rn "ondrej\|sury" /etc/apt/sources.list /etc/apt/sources.list.d/
```

如果发现类似 `ondrej-ubuntu-php-*.list` 或手动添加的 `php.list` 文件，请将其删除或重命名备份：

```bash
sudo rm /etc/apt/sources.list.d/<问题源文件名>
```

为 Ubuntu 26.04 正确配置 Sury PHP 源:

```bash
curl -sSL https://packages.sury.org/php/README.txt | sudo bash -x

# 刷新包列表
sudo apt update
```

安装：

``` bash
sudo apt install php8.5-cli php8.5-common php8.5-fpm php8.5-mysql php8.5-xml php8.5-mbstring php8.5-curl php8.5-zip
```

- [Ubuntu 服务器配置 LEMP 环境](https://hefengbao.github.io/blog/20170418-ubuntu-install-lemp)
- [Windows10 搭建 php 环境](https://hefengbao.github.io/blog/20200206-windows-10-php-env)
- [Ubuntu 安装 PHP 的 PDO_OCI 扩展](https://hefengbao.github.io/blog/20200410-intall-php-pdo-oci-extension-on-ubuntu)
- [PHP Opcache](https://hefengbao.github.io/blog/20211013-php-opcache-01)

## 使用

- [如何通过 PHP-FPM 配置 Nginx 与 PHP 协同工作](https://hefengbao.github.io/blog/20241206-how-to-configure-nginx-to-work-with-php-via-php-fpm)


## `pm.max_children`

`pm.max_children` 的配置位于 PHP-FPM 的池配置文件（通常是 `www.conf`）中。具体路径因系统而异，常见位置包括 `/etc/php/{version}/fpm/pool.d/www.conf` 或 `/usr/local/etc/php-fpm.d/www.conf`。

**一个 4核8GB 服务器的 `dynamic` 模式参考配置**：

``` bash
pm = dynamic
; 最大进程数，根据内存计算得出
pm.max_children = 100
; 启动时创建的进程数，可设为 CPU 核心数
pm.start_servers = 4
; 保证空闲进程的最小数量
pm.min_spare_servers = 2
; 限制空闲进程的最大数量，避免资源浪费
pm.max_spare_servers = 8
; 每个进程处理 500 个请求后自动重启，可防止潜在的内存泄漏累积
pm.max_requests = 500
```

## Q & A

- [ErrorException  : symlink(): Input/output error](https://hefengbao.github.io/blog/20200115-ErrorException-symlink-Input-output-error)

- Repository 'https://ppa.launchpadcontent.net/ondrej/php/ubuntu noble InRelease' changed its 'Label' value from 'PPA for PHP' to 'Use https://packages.sury.org/php/ instead'

``` shell
sudo wget -O /etc/apt/trusted.gpg.d/php.gpg https://packages.sury.org/php/apt.gpg
echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/php.list
```

移除 `/etc/apt/sources.list.d/` 目录下包含 `ondrej/php` 或 `ppa.launchpadcontent.net` 的 `.list` 文件
## Composer

### Usage

- [Composer 安装使用](./composer/learn-composer)

### Q & A

- [composer update: Discard changes [y,n,v,d,s,?]?](https://hefengbao.github.io/blog/20200103-composer-update-discard-changes-ynvds)
- [proc_open(): fork failed - Cannot allocate memory](https://hefengbao.github.io/blog/20200103-proc_open-fork-failed%20-cannot-allocate-memory)
## PIE

[Home :: Documentation :: PIE Documentation](https://php.github.io/pie/#docs/index)
## WAMPServer

### Usage

- [WAMPServer为Laravel项目配置alias](https://hefengbao.github.io/blog//20180412-wampserver-add-alias-for-laravel-programe)
- [WAMPServer之Apache日志分割](https://hefengbao.github.io/blog/20180813-wampserver-apche-logs-setting)

### Q & A

- [WAMP: You don\'t have permission to access on this server](https://hefengbao.github.io/blog/20170619-wamp-403)