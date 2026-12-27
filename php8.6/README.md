# php8.6 — PHP 8.6

PHP 8.6 FPM 服务（试验版，必须使用 Alpine edge）。当前组件包来自 edge/testing，不用于生产默认镜像。支持 PostgreSQL 数据库（pdo_pgsql, pgsql），新增 calendar、intl、posix、soap、tidy 扩展。

## 安装

```bash
sh install php8.6
```

## 扩展

phar, bcmath, bz2, calendar, curl, ctype, dom, exif, fileinfo, ftp, gd,
gettext, intl, mbstring, mysqli, mysqlnd, openssl, pecl-redis, pdo_mysql,
pdo_pgsql, pdo_sqlite, pgsql, posix, session, shmop, simplexml, soap,
sockets, sqlite3, tidy, tokenizer, xml, xmlreader, xmlwriter, xsl, zip

## Nginx 适配

安装时自动将 Nginx 配置中的 `php/` 前缀替换为 `php86/`。

## CLI 适配

```bash
ln -sf php86 /usr/bin/php
ln -sf phar86.phar /usr/bin/phar
```

## 管理

```bash
# 启动
wkit php86 start

# 停止
wkit php86 stop
```
