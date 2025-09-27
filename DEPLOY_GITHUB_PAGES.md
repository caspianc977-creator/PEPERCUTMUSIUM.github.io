# GitHub Pages 部署说明

1. 确保已安装 gh-pages 工具：
   npm install --save-dev gh-pages

2. 在 package.json 已添加如下脚本：
   - npm run build      # 构建 Next.js 项目
   - npm run export     # 导出静态文件到 out 目录
   - npm run deploy     # 推送 out 目录到 gh-pages 分支

3. 仓库设置：
   - 仓库 Settings > Pages，选择 gh-pages 分支作为发布源
   - 访问 https://你的用户名.github.io/仓库名 预览网站

4. 如需自定义域名或仓库名，需在 next.config.ts 设置 basePath/publicPath

5. 可选：添加 .github/workflows 自动化部署

如需自动化部署或遇到问题，请联系开发协助。
