# Cheso PPT × DeepSeek Harness

[English](README.md) | 简体中文

使用腾讯 [Cheso](https://cheso.ai) 创意平台，将创意、文档或研究资料做成 PPT，从智能生成到团队协作，一站式搞定。

## 安装与使用

需要 DeepSeek Harness 0.2.1-rc.1 或更新版本，使用 Web profile。

```sh
dsh plugin --profile web add dsh-cheso-ppt
```

在「插件 → Cheso PPT」里连接 Cheso 账号，然后发出创作需求。例如，附上笔记并说「用这些笔记做一份五页的项目汇报 PPT」。打开产物卡即可预览。

## 使用示例

- **研究汇报**。附上论文，输入「把这篇论文做成六页 PPT，介绍研究问题、研究方法、主要发现和局限」。
- **产品演示**。附上产品介绍，输入「做一份面向潜在客户的五页产品演示 PPT，介绍用户痛点、核心操作流程和一个典型使用场景」。
- **新人培训**。附上入职手册，输入「做一份新人培训 PPT，介绍第一周要办的事项、常用工具和遇到问题时的求助渠道」。

## 功能

- 支持创建任务、等待结果和展示成品。Cheso 提问时，DSH 会展示问题和选项，等你回答或明确跳过。
- 每个结果在回合末尾显示为产物卡，点击文件即可在右侧栏预览。
- 任务全程在 Cheso 上执行，DSH 侧只保存对话、登录授权和短期预览地址。

| 工具 | 用途 |
| --- | --- |
| `cheso_create` | 创建任务，立即返回 `task_id` |
| `cheso_wait` | 等待任务；有提问时先等用户操作，完成后返回在线产物卡 |
| `cheso_stop` | 停止正在运行的 Cheso 任务 |
| `cheso_project_files` | 按项目 ID 或完整项目链接查询已有项目的文件 |
| `cheso_login` / `cheso_login_wait` | 显示授权卡，然后检查登录状态 |
| `cheso_whoami` | 查看已登录账号和积分 |
| `cheso_logout` | 清除当前站点的授权，并请求 Cheso 撤销 |
