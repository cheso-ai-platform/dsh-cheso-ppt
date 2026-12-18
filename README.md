# Cheso PPT × DeepSeek Harness

English | [简体中文](README.zh.md)

Use [Cheso](https://cheso.ai) in DeepSeek Harness to create and edit PowerPoint (PPT) presentations from ideas, documents, and research. Generate slides with AI and collaborate with your team in Cheso.

## Installation and usage

Requires DeepSeek Harness 0.2.1-rc.1 or later with the Web profile.

```sh
dsh plugin --profile web add dsh-cheso-ppt
```

Open **Plugins → Cheso PPT**, connect your Cheso account, and ask for a presentation. For example, attach your notes and ask “Turn these notes into a five-slide project update.” Open the artifact card to preview the slides.

## Example prompts

- **Research briefing.** Attach a paper and ask “Turn this paper into a six-slide presentation covering the research question, methods, key findings, and limitations.”
- **Product demo.** Attach a product brief and ask “Create a five-slide product demo for prospective customers. Cover the problem, the core workflow, and a representative use case.”
- **Employee onboarding.** Attach your onboarding guide and ask “Create a training deck for new hires covering first-week tasks, common tools, and where to get help.”

## Features

- Create tasks, wait for results, and view finished files. When Cheso asks a question, DSH shows the question and options and waits for you to answer or skip it.
- Results appear in an artifact card at the end of the turn. Click a file to preview it in the right sidebar.
- Tasks run entirely on Cheso. DSH stores only the conversation, sign-in authorization, and short-lived preview URLs.

| Tool | Purpose |
| --- | --- |
| `cheso_create` | Create a task and immediately return its `task_id` |
| `cheso_wait` | Wait for a task, pause for your response when Cheso asks a question, and return a card linking to the finished files |
| `cheso_stop` | Stop a running Cheso task |
| `cheso_project_files` | List files in an existing project by project ID or full project URL |
| `cheso_login` / `cheso_login_wait` | Show the authorization card, then check sign-in status |
| `cheso_whoami` | Show the signed-in account and credit balance |
| `cheso_logout` | Clear authorization for the current site and ask Cheso to revoke it |
