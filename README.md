# Goldy Magic World｜金耀魔法世界

**收藏世界，点亮人生 · Collect the world, light up your life.**

正式发布版本：20261220-1139（Australia/Hobart）。地点收藏、文件夹、备注、历史打开记录；地图搜索与导航交给 Google Maps / Apple Maps。历史打开不代表实际到访，不读取第三方私有历史。

## 通用母版
- [通用规则本](https://github.com/goldy-apps/goldy-apps.github.io/blob/main/GOLDY-APPS-COMMON-RULES.md)
- [通用代码本](https://github.com/goldy-apps/goldy-apps.github.io/blob/main/GOLDY-APPS-COMMON-CODE.md)
- [中央清单](https://github.com/goldy-apps/goldy-apps.github.io/blob/main/common-code/integration/module-registry.json)
- [唯一共享加载入口](https://github.com/goldy-apps/english/blob/main/shared/chrome/current/INTEGRATION.md)：`/english/shared/chrome/current/goldy-loader.js`；不复制母版。

## 20261216-0726 发布记录

- 基准提交：`19f6e39f6abbec8c772f1c9ae7f04d1a290d60af`。
- 原样接入定稿 Logo，覆盖品牌表头、首页、浏览器及桌面安装图标；更新双语安装清单及静态资源缓存版本。
- 保留共享加载入口、账号接入、主题与语言配置、原业务代码及 `goldy.world.data.v1`。地点数据仅保存在本机；账号登录不代表地址已同步。
- 正式入口：[金耀魔法世界](https://goldy-apps.github.io/world/)。

## 20261216-0844 图标更新

- 原样使用用户确认的地球 Logo 用于表头和首页；浏览器和桌面安装图标只按比例缩放。
- 业务代码和存储键不变，保留安装身份。

## 20261220-1139 图标更新

- 使用用户确认的城堡定位针原图（保留完整构图和星空背景），统一网页表头、首页、浏览器及中英文桌面安装图标。
- 保留应用功能、账号、本地数据和安装身份；不修改其他应用。
- 回滚基准：a157dbdfcb9fb711976ad879cfc182df9dfe10b5。
