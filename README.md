# 妙手草稿助手

Windows x64 桌面工具，用来整理妙手 TikTok 采集箱里的现有未发布商品。

## 功能

- **查 1688 货源**。用妙手商品主图找同款，逐条显示同款、原货源、候选链接或搜索入口。没有主图时，可以按商品标题搜索。
- **定位妙手商品**。使用妙手返回的商品直达链接。缺少直达链接时，打开 TikTok 采集箱并复制该商品的货源 ID 或标题，便于粘贴搜索。
- **核对并保存修改**。预览标题去品牌、类目、采购价、毛重和包装尺寸等字段。对于有可用开关及关联站点配置的商品，会预览多国售卖设置。选中确认的商品后，把修改保存到原草稿并读回核对。

## 配置和使用

1. 下载并安装 Windows x64 版。 [下载安装包](https://github.com/Dreamer777hhw/miaoshou-draft-assistant/releases/latest)
2. 在「API 设置」里填写妙手开放平台的 **App ID** 和 **App Secret**。应用需要 TikTok 采集箱的列表、详情、类目及保存相关权限。需要自动看图核对同款和推荐类目时，再填写 **MiMo API Key**。两项服务都可分别测试连接。 [妙手开放平台配置说明](https://erp.91miaoshou.com/blog/article_5077.html)
3. 在「工作台」选站点和条数，点「读取并预览」。打开每条商品的妙手和 1688 链接核对，勾选后点「保存选中的草稿」。
4. 应用会在启动时检查更新，也可以使用右上角的「检查更新」。

灰阶配色使用了 T3 Code 的 MIT 主题变量。商品处理部分复用了 Miaoshou-Auto-Tool 的核心逻辑。 [T3 Code 主题源码](https://github.com/pingdotgg/t3code/blob/7380d2a73eebe36260fc05053d2bb97bc3b14c9e/packages/shared/src/themePalettes.ts) · [Miaoshou-Auto-Tool](https://github.com/XManner/Miaoshou-Auto-Tool)
