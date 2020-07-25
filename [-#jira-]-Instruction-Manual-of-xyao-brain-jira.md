**xyao-brain-jira** is a brain module of [wechaty-plugin-xyao](https://github.com/watertao/wechaty-plugin-xyao), it works for Atlassian JIRA and Confluence related affairs, including querying progress of specified version or sprint, querying work log of project members, checking unqualified items which PPQA interested in, setting notification of work logging, alerting for issues becoming due, etc...

> note: As different firms may use different version of JIRA(or Confluence), some instructions in this module may not work properly. You can clone this module, and modify for fitting your needs.

# brain identifier
`jira`

> note：A prefix should be append add before instruction, e.g.  `jira:bind-project`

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
