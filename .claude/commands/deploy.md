# /deploy — 团队统一部署流程

执行部署流程：
1. 运行 `npm test` 确认所有测试通过
2. 运行 `npm run build` 构建生产版本
3. 通过 MCP 工具触发 CI/CD pipeline
4. 部署完成后在团队频道发送通知

## 前置条件
- 本地测试全部通过
- 已合并到主分支
- 环境变量 `DEPLOY_TOKEN` 已配置

## 使用方式
输入 `/deploy` 即可执行统一部署流程。
