---
category: productivity
type: checklist
status: seedling
tags:
  - productivity/todo
---

# Basic TODO List

待办事项列表。

## 消息队列 / 分布式事务
- [x] pg消息队列river
- [x] River实战
- [x] DTM的examples上手
- [x] Dtm文档阅读
- [x] dtm现实场景例子
- [ ] DTM的微服务框架集成
- [ ] dtm实战
- [ ] Asynq的具体了解
- [ ] 轻量化消息队列NATS
- [ ] watermill 的redis stream封装使用方法
- [ ] Kafka教程
- [ ] redis stream了解
- [ ] 微信支付相关的 MQ

## 数据库 / ORM / 迁移
- [x] sqlc文档
- [x] sqlc实战
- [x] ent复习
- [ ] ent实战
- [ ] atlas基础使用方法
- [ ] golang-migrate library

## Go 框架 / 可观测性 / 限流
- [x] Go-kratos中singleflight使用
- [x] Go-kratos中expiration jitter使用
- [x] redsync在kratos
- [x] go-kratos基础流程跑通
- [x] go-kratos的k8s部署
- [x] grafana loki 在go-kratos
- [ ] otel 文档
- [x] jaeger 基础用法
- [x] 令牌桶限流
- [x] 限流中间件
- [x] 限流服务降级策略
- [ ] grafana k6教程
- [ ] 深入剖析Kubernetes
- [ ] go reqwest了解

## 算法
- [x] 代码随想录算法图论
- [x] 代码随想录算法额外题目
- [x] 代码随想录 hot100
- [ ] codeforces入门
- [ ] 寻找线段树、BIT等进阶算法的学习资料
- [ ] 建立进阶算法的知识库

## Redis / 缓存
- [x] Redis实现数据一致性的标记删除方案
- [x] Redis内置数据结构深入

## 支付 / OSS
- [x] 微信支付开发流程
- [ ] 微信支付 prepay
- [ ] 微信支付 jsapi
- [ ] 微信支付 回调(callback)
- [ ] OSS 全链路流程
- [ ] 阿里云OSS SDK的使用
- [x] minIO的使用
- [x] gopay 文档

## 业务框架 / 项目
- [x] go zero的sqlx with cache的用法
- [x] gozerodtm 项目阅读
- [x] go-zero-mall 项目阅读

## 云原生 / DevOps
- [ ] Github Actions CD
- [ ] helm

## 语言 / 工程能力
- [x] Effective Modern C++
- [ ] C++ 并发API深入
- [ ] C++17 的回调写法
- [ ] C++ templates
- [ ] cpp 项目管理
- [ ] cpp真实HTTP服务器
- [ ] c4 compiler
- [x] mini-redis源码回顾
- [ ] Effective Typescript

## 团队项目
 - [x] 华师匣子BFF 阅读
 - [x] BFF 各部分路由
 - [x] JWT封装
 - [x] BFF 自制中间件
 - [x] 华师匣子配置读取部分
 - [x] 项目中 gRPC 写法与注册

## Agent
- [ ] LLM-master项目阅读
- [ ] RAG优化检索方法
- [ ] 看`DeepSeek-Harness`源码

## Deep Learning + AI Infra
 - [ ] Build a LLM from scratch阅读
 - [ ] 对照d2l.ai 补充细节
 - [ ] 了解部署相关事情
 - [ ] LLM推理优化，了解量化

不切实际的想法
- [ ] 
模仿3B1B[这个视频](https://www.bilibili.com/video/BV1yVNU6xERx) 29:19-29:31这个部分。
不借助AI，只使用文档，来检验自己的学习。
流程：
- 先训练一个超小LLM
- 输出实际推理的采样情况，并可以调整Temperature
- 学习使用manim，复刻这部分视频

细节，关于sampling的对象，其实概率过小的部分，字母直接被隐藏了。实际实现需要做截断。
然后因为token和英文字幕并非一一对应，所以我们需要根据真实的生成情况来构造视频，而不是直接用生成字母的过程混过去。

## 相关链接
- [[Index]]
