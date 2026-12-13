# kugou-music-spider

基于 Scrapy 的酷狗音乐爬虫学习示例。

## 状态

历史学习项目，主要代码来自 2021 年，已停止维护并归档。目标站点接口和依赖兼容性未经当前运行验证，不承诺开箱可用。

相关版本：[kugou-music-spider-redis](https://github.com/silence4allen/kugou-music-spider-redis)。

## 结构与配置

- `KugouMusicSpider/`：爬虫、数据结构、处理管道与配置。
- `main.py`、`scrapy.cfg`：历史运行入口与 Scrapy 项目设置。
- MySQL 连接读取 `MYSQL_HOST`、`MYSQL_DBNAME`、`MYSQL_USER`、`MYSQL_PASSWORD` 环境变量。

历史代码未提供经过验证的依赖锁定文件，运行前需自行检查 Scrapy、数据库驱动和相关管道依赖。

## 提交约定

不提交实际密码、连接凭据、IDE 配置、运行日志或下载结果。配置文件不自动加载 `.env`，需由运行环境注入变量。

本次整理仅将当前配置改为读取环境变量，旧提交记录仍然保留；曾经提交过的凭据如果仍有效，应在对应服务更换。

本仓库未新增统一开源许可证，第三方内容保留原有权利说明。
