[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextPerson

英文是文档的规范版本和默认语言。翻译不改动命令和路径。

> 本页面概述英文规范 README。命令、操作说明及其他技术细节保留在英文文档中。 [详细文档及链接（英文）](README.md).

## 用途

NextPerson 是 NextLife 的独立模块，用来从授权来源汇总并统一访问与个人有关的信息。它不只是个人档案，也不替代各来源系统。

## 范围与边界

NextID 验证请求者身份，NextRole 确定可访问的字段和操作。NextPerson 按已验证的签发者或机构标识匹配记录，提供包含来源、时间、核验状态及冲突说明的统一视图。优先采用按需联邦查询和数据最小化，不假定全局身份，不按姓名或邮箱推定身份。

## 状态

当前为架构和范围设计。尚未实现生产接口、适配器或数据存储。
