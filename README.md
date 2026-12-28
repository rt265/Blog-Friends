# Blog-Friends

Make friends ^-^

看看效果？请访问我的博客: [Watermelonabc的Blog](https://blog.watermelonabc.top/friends/)

## 申请前须知

1. 本站友链均为动态友链，页面加载后通过请求接口得到友链数据。
2. 本站友链按最新一篇文章发布时间倒序排序，越活跃的博主就越靠前。没有 feed 链接/ feed 链接无法解析的会排后。
3. 本站友链仅低频爬取提供的地址，不会涉及其它地址。

## 申请条件

1. **合法的、非营利性、无商业广告**站点。
2. 有原创内容的个人或组织博客。发布过至少 5 篇文章，内容题材不限。
3. 启用 HTTPS。

## 如何申请

按照 [Issue 模板](https://github.com/rt265/Blog-Friends/issues/new?template=template_friend.yaml) 内容填写并提交。

审核通过后一段时间内博客即可看到你的友链。Vercel 部署只需要数分钟，如果发现未更新，请刷新博客处的缓存数据（刷新按钮在友链搜索栏右侧）

审核通过后，**请不要关闭** issue，因为本项目仅抓取 open issue 的友链信息。~~当然你想撤回可以 close，但我希望不要有那一天 www~~

如果在一定时间后（5 天左右）博主仍未通过审核或者说明拒绝审核理由，请 @ TA ;)

## 关于可访问性和 Feed 源

本项目利用 GitHub Actions 实现自动化可访问性检测和 Feed 源抓取，一日一次，频率并不高。

如你设置了较为严格的防护措施，你的博客可能会被误判为“失联”，此时友链标签会显示不正常的 HTTP 响应码：

- 如果显示“403”，则表示你的博客拦截了我的自动化请求。
- 如果显示“404”，则表示你的博客不在线，请检查服务部署情况。

对于显示“403”的博友，你需要在你的防火墙/WAF/安全规则里放行用户代理 `User-Agent` 特征：**包含** (contain) `(link-checker/1.0; +https://github.com/xaoxuu/links-checker)`（可访问性检测）和 `(feed-post-parser/1.0; +https://github.com/xaoxuu/feed-posts-parser)`（Feed 源抓取），并且将其优先于其他阻拦规则。这参考了 [Allowlisting Instatus checks](https://instatus.com/help/monitoring) 的实践。

[订阅源一定要能订阅](https://blog.zhilu.site/2025/unpopular-blog-tech#twikoo)

## 本站信息

你也可以直接添加我为你的友链而不需要事先联系！当然，如果你愿意告知我一声（在提 issue 前后都行！）自然是更好的 :)

当你添加本站为友链时，建议使用以下信息：

```yaml
title: "Watermelonabc的Blog"
url: "https://blog.watermelonabc.top/"
icon: "https://blog.watermelonabc.top/assets/icon/Avatar.webp"
description: "追寻各色世界"
feed: "https://blog.watermelonabc.top/rss.xml"
```

## Credits

原始项目由 [XAOXUU](https://github.com/xaoxuu) 创建，适用于 [Stellar 1.30.0](https://github.com/xaoxuu/hexo-theme-stellar/tree/1.30.0) 及后续版本。相关博客: [感谢 AI，动态友链获重磅升级！](https://xaoxuu.com/blog/20250602/)
