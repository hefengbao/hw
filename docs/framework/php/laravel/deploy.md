# 部署

## 优化 composer 加载

```shell
composer install --no-dev
```

```
1. `composer dump-autoload --optimize`:
   - `composer dump-autoload`：这个命令会重新生成Composer的自动加载映射。在Laravel等PHP项目中，当你安装或更新依赖时，
      Composer会自动创建或更新一个`autoload.php`文件，以及一个`vendor/composer`目录，这些文件和目录包含了类和接口的自动加载信息。
   - `--optimize`：这个选项会优化自动加载的生成过程，减少自动加载文件的数量，从而加快自动加载的速度。这在生产环境中特别有用，因为它可以提高应用程序的启动速度。
2. `composer install --no-dev --prefer-dist --prefer-stable`:
   - `composer install`：这个命令会根据`composer.json`文件中定义的依赖，安装所需的库。
   - `--no-dev`：这个选项指示Composer只安装运行应用程序所需的依赖，而不包括开发时使用的依赖（如测试框架、代码分析工具等）。
      这通常用于生产环境，因为开发依赖在生产环境中不需要。
   - `--prefer-dist`：这个选项告诉Composer优先从远程仓库下载压缩包（"dist"），而不是克隆整个源代码仓库。这可以加快安装速度，并且减少磁盘空间的使用。
   - `--prefer-stable`：这个选项让Composer在安装依赖时优先选择稳定的版本，而不是预发布或开发中的版本。这有助于确保生产环境中的稳定性。

```

## 缓存

```shell
php artisan config:cache

php artisan route:cache

php artisan view:cache
```

## 部署用户

创建一个新的用户， 如 `deploy`，不使用 root 用户。

``` bash
sudo useradd -m deploy

sudo passwd deploy
```

## 目录权限

Ubuntu 系统安装的 nginx 默认使用 `www-data` 用户组，假设你的项目路径为 `/var/www/laravel-app`。

**1. 设置所有权与基础权限**

``` bash
# 将项目所有者设为部署用户，所属组设为 www-data
chown -R deploy:www-data /var/www/laravel-app

# 设置基础权限：目录 755，文件 644
find /var/www/laravel-app -type d -exec chmod 755 {} \;
find /var/www/laravel-app -type f -exec chmod 644 {} \;
```

这表示：所有者 (`deploy`) 可读写；组 (`www-data`) 和其他用户只能读和执行（进入目录）。

**2. 为运行时目录授予组写权限**

仅对 Laravel 需要写入的目录，赋予 `www-data` 组写权限。将权限从 `755` 提升到 `775`，即让组也拥有写权限。

``` bash
chmod -R 775 /var/www/laravel-app/storage
chmod -R 775 /var/www/laravel-app/bootstrap/cache
```

完成以上两步后，`www-data` 进程就能正常写入日志和缓存，而项目其他目录（如 `app`, `config`, `public`）对 `www-data` 仍然是只读的。

**3. 将部署用户加入 `www-data` 组**  
方便部署用户在命令行中以 `www-data` 组的身份操作文件。加入组后需要重新登录或使用 `newgrp` 生效。

``` bash
sudo usermod -aG www-data deploy
# 当前会话立即生效可执行
sudo newgrp www-data
```

**4. 让 CLI 和 FPM 都能写日志**

对 `storage/logs` 设置组写 + 默认 ACL，保证新日志文件也继承组写权限：

``` bash
# 1. deploy 加入 www-data 组
sudo usermod -aG www-data deploy
# 当前会话立即生效
sudo newgrp www-data

# 2. 设置默认 ACL，让以后新建的日志文件自动给 www-data 组写权限
sudo apt install acl -y

# 2.1. 确保 logs 目录组是 www-data 并设置 setgid，新文件自动继承组
sudo chown deploy:www-data /var/www/laravel-app/storage/logs
sudo chmod 2775 /var/www/laravel-app/storage/logs

# 2.2. 现有文件组写
sudo chmod 664 /var/www/laravel-app/storage/logs/*.log 2>/dev/null || true

# 2.3. 默认 ACL 保证新文件对 www-data 组可写（双保险）
sudo setfacl -R -d -m g:www-data:rwx /var/www/laravel-app/storage/logs
sudo setfacl -R -m g:www-data:rwx /var/www/laravel-app/storage/logs
```

这样：

- `www-data` 能写日志；
- `deploy` 在 `www-data` 组里，也能写日志；
- 新生成的日志文件通过默认 ACL 自动带组写权限。

验证

``` bash
sudo -u deploy php /var/www/laravel-app/artisan tinker --execute="Log::info('deploy cli test');"
ls -l /var/www/laravel-app/storage/logs/laravel.log
getfacl /var/www/laravel-app/storage/logs/laravel.log
tail -n 5 /var/www/laravel-app/storage/logs/laravel.log
```

如果 `deploy` 能执行 artisan 且日志出现 `deploy cli test`，说明权限正常。

## 定时任务

配置示例：

```
sudo crontab -u www-data -e * * * * * php /path/to/one/artisan schedule:run >> /dev/null 2>&1
```



参考：

https://learnku.com/laravel/t/62112

https://learnku.com/docs/laravel-and-react/9.x/envoy/12687