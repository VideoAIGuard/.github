<div align="center">
  <img src="https://raw.githubusercontent.com/VideoAIGuard/plugin/main/icons/icon128.png" alt="VideoAIGuard" width="88" />
  <h1>VideoAIGuard</h1>
  <p><strong>面向 B 站、抖音与小红书的开源 AI 内容治理项目</strong></p>
  <p>
    <a href="https://vag.xiaobaozi.cn/">项目官网</a> ·
    <a href="https://vag.xiaobaozi.cn/guide/">使用教程</a> ·
    <a href="https://vag-api.xiaobaozi.cn/reviews">实时审核看板</a> ·
    <a href="https://github.com/VideoAIGuard/plugin/discussions">社区讨论</a>
  </p>
  <p>
    <a href="https://chromewebstore.google.com/detail/videoaiguard/nmkkpflniidbbodhjhjaijadbccidbgi/">
      <img src="https://img.shields.io/badge/Chrome-Web%20Store-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Chrome 扩展" />
    </a>
    <a href="https://microsoftedge.microsoft.com/addons/detail/videoaiguard/mpfelbgplaolpbjmdbjjajonkmmgekgo/">
      <img src="https://img.shields.io/badge/Edge-Add--ons-0078D4?style=for-the-badge&logo=microsoftedge&logoColor=white" alt="Edge 扩展" />
    </a>
    <a href="https://addons.mozilla.org/zh-CN/firefox/addon/videoaiguard/">
      <img src="https://img.shields.io/badge/Firefox-Add--ons-FF7139?style=for-the-badge&logo=firefoxbrowser&logoColor=white" alt="Firefox 扩展" />
    </a>
  </p>
</div>

## 开源仓库

| 仓库 | 说明 | 技术栈 |
| --- | --- | --- |
| [**VideoAIGuard/plugin**](https://github.com/VideoAIGuard/plugin) | 浏览器扩展主程序：B 站 AI 文案评分标注、三平台十万级外部黑名单与社区共享评论屏蔽 | TypeScript · Webpack · Manifest V3 |
| [**VideoAIGuard/server**](https://github.com/VideoAIGuard/server) | 共享缓存网关、AI 评论复核服务与实时审核看板，支持 Docker 一键自建多源节点 | Node.js · LMDB · Docker · Cloudflare Workers |

## 三平台能力

| 平台 | 支持能力 | 快捷入口 |
| --- | --- | --- |
| **B 站** | 视频 AI 文案评分与标注 · 评论区与个人主页三分类屏蔽 · 外部黑名单 | 评论右侧「⋯」/ 主页右上角「⋯」 |
| **抖音** | 评论区与个人主页三分类屏蔽 · 外部黑名单 | 评论右侧「⋯」/ 主页右上角「⋯」 |
| **小红书** | 评论区与个人主页三分类屏蔽 · 外部黑名单 | 评论右侧「⋯」/ 主页右上角「⋯」 |

## 参与社区

- **使用反馈与 Bug 上报**：前往对应仓库提交 [Issue](https://github.com/VideoAIGuard/plugin/issues) 或参与 [Discussions](https://github.com/VideoAIGuard/plugin/discussions)。
- **代码贡献**：查看 [CONTRIBUTING.md](https://github.com/VideoAIGuard/.github/blob/main/CONTRIBUTING.md)，欢迎提交 Pull Request。
- **自建共享节点**：基于 [VideoAIGuard/server](https://github.com/VideoAIGuard/server) 一键部署，并在扩展高级设置页添加为自建主用或备用节点。
