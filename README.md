# JA Solar 出海调研报告

晶澳太阳能（www.jasolar.com）出海调研报告的静态托管仓库，部署于 GitHub Pages。

- 自定义域名：`jasolar.zhaoguoxing.com`
- 默认 Pages 地址：`https://iguoxing.github.io/jasolar/`
- 内容：自包含单页 HTML 报告（无外部依赖），含 10 个章节 + 「资质认证体系与匹配市场」专题模块。

## DNS 配置

在 DNSPod（zhaoguoxing.com）添加：

| 主机记录 | 记录类型 | 记录值 |
| --- | --- | --- |
| `jasolar` | CNAME | `iguoxing.github.io` |

## 本地更新

```bash
cp ../晶澳太阳能出海调研报告.html index.html
git add index.html && git commit -m "update report" && git push
```
