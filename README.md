# 青海高考报考教练 · Gaokao Assistant

用对话筛选院校和专业的志愿参考工具。现有查询逻辑面向 **2025 年青海省招生计划**，可按地区、专业、学费等条件查询。招生计划不是历年录取分数线，也不能预测个人录取结果。实际填报以相关机构公布的当年资料为准。

## 无密钥本地预览

使用 Node.js 22（与 [CI](.github/workflows/build.yml) 一致）和 npm。依赖包含原生模块 `better-sqlite3`，需安装适配当前平台和 Node 版本的二进制。

```bash
npm ci
npm run dev -- --hostname 127.0.0.1
```

在浏览器访问 `http://127.0.0.1:3000`。在未配置真实服务和 API 密钥的干净副本中，这一步只用于查看界面。不要把示例问题或能打开页面当成模型和招生数据库已经可用的证据。

## 数据准备与限制

- [SQLite 模块](src/lib/db.ts)在首次创建 `data/gaokao.db` 时，尝试读取 `data/data_raw.json` 和 `data/schools_raw.json`。公开仓没有这两个输入，首次建库可能为空。请在首次初始化前提供有权使用且符合该模块字段结构的本地数据，并用独立副本验证。仅把 JSON 加到已存在的空数据库旁边不会触发重新导入。
- [扩展数据脚本](scripts/import-external.ts)只更新已有数据库。随仓附带的 [laosheng.top 标签](data/laosheng_tags.json)等扩展材料不能代替原始招生数据。站内口碑与生活信息仅作辅助参考，不是招生计划。
- 不要把原始数据、数据库或包含考生信息的聊天记录提交到公开仓库。公开样例用合成数据。

## 对话与密钥

[设置](src/components/SettingsModal.tsx)可选模型提供方。浏览器会把对话和设置保存在当前浏览器的本地存储里，设置包括用户填写的 API 密钥。发送后，浏览器把对话及所选模型设置交给本应用的聊天端点，服务端再调用所选提供方，并可能把本地查询结果放入后续模型上下文。

默认 GLM 可由维护者为服务端配置 `GLM_API_KEY`，该服务端密钥只用于受支持的 GLM 模型。其他提供方需要用户自己的密钥。真实对话可能产生用量或费用。不要在不信任的站点或共享浏览器里保存密钥，不要把考生身份信息写入测试或反馈。

## 项目入口与验证

| 入口 | 作用 |
| --- | --- |
| [页面](src/app/page.tsx) | 聊天、示例问题与浏览器本地状态 |
| [聊天接口](src/app/api/chat/route.ts)和[查询工具](src/lib/chatTools.ts) | 服务端模型调用和 SQLite 查询 |
| [测试](tests/) | 模拟模型请求、用量限制、临时 SQLite 与设置验证 |

在无真实模型密钥的副本运行：

```bash
npm run lint
npm test
npm run build
```

测试使用模拟请求和临时数据库。不验证真实服务、完整招生数据或浏览器操作。

如果 `npm run build` 因 Next.js 依赖安全提醒退出，即使已经生成文件，也不算构建通过。先核对锁定版本与 [Next.js 官方安全公告](https://github.com/vercel/next.js/security/advisories)，在单独的依赖维护改动中完成修复并重新验证。构建未通过前，不要启动或部署这些产物。

维护者 [Tony Sheng](https://github.com/shengdabai)。参见[安全说明](SECURITY.md)和 [MIT 许可证](LICENSE)。
