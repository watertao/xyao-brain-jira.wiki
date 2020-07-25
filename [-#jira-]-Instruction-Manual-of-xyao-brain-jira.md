**xyao-brain-jira** 是 [wechaty-plugin-xyao](https://github.com/watertao/wechaty-plugin-xyao) 的 brain 模块，用于处理 atlassian JIRA 及 Confluence 相关的事务，包括查询版本或冲刺的进度，查询项目组成员的工时登录情况，校验不合格的审计项，设置定时提醒工时登录，临期告警等功能。
> 注意：由于不同企业的 JIRA 和 Confluence 版本及二次开发不同，会导致本模块的部分指令执行失败，可自行 clone 本项目源码做改造。 

# brain identifier
`jira`

> 注意：在使用本模块所支持的指令时需要加上此前缀，比如 `jira:bind-project`

# Supported Instructions

### _bind-project_
`room` `masterOnly`

绑定或解绑一个微信群组和 JIRA 项目。
在群组中执行此 brain 模块中的绝大部分指令，都需要实现绑定群组与 JIRA 项目的关系。

``` bash
# 将当前的群组与 ID 为 FZJGITKH239 的 JIRA 项目绑定起来
bind-project FZJGITKH239

# 解绑当前群组与 JIRA 项目之间的关联
bind-project -u

```
