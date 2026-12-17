# Podway 多服务工具箱

一个 Podway Small Pod（2 核 / 2G / 12G）里跑三个服务，Caddy 按路径分流：

| 路径 | 服务 | 内部端口 | 内存上限 |
| :--- | :--- | :--- | :--- |
| `/memos/` | Memos 随手记 | 5230 | 256M |
| `/pdf/` | Stirling PDF 工具箱 | 8080 | 768M |
| `/nodered/` | Node-RED 流程编排 | 1880 | 512M |
| `/` | 导航页 | - | - |

常驻内存合计约 1G 以内，2G 有余量；PDF 处理大文件时冲高属正常。

## 部署步骤

1. Podway 面板 → Create a pod → Workspaces → Your own project，选这个 GitHub 仓库。
2. 规格选 Small（2 核 / 2G / 12G）。
3. 部署完成后打开 Podway 给的域名，根路径是导航页，三个服务按上表路径访问。
4. 首次进入 Memos 注册管理员账号；Node-RED 默认无密码，务必设 adminAuth 或不要把地址外传。

## 注意事项

- 子路径静态资源：Caddy 用 handle_path strip 前缀转发。Memos、Node-RED 对子路径支持一般，可能出现 JS/CSS 404、WebSocket 断连。若出现优先改子域名分流。
- 数据卷：Memos 数据在 memos_data 卷，Node-RED 流程在 nodered_data 卷。重要数据定期导出。
- Stirling PDF 已设 DOCKER_ENABLE_SECURITY=false 免登录，地址不要公开分享。
- 更新：改配置后推 GitHub，Podway 重新部署，数据卷不受影响。
