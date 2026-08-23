# AussieEcoLens-Portfolio
AussieEcoLens 跨云 AI 野生动物识别项目作品展示，包含系统架构、个人职责、关键实现与测试结果。

## AussieEcoLens 跨云 AI 野生动物识别平台

## 项目概览

AussieEcoLens 是一个基于 AWS 与 GCP 构建的跨云 AI 野生动物识别平台，支持图片上传、识别结果查询、标签管理、图片删除及邮件通知等功能。

本项目为 Monash University 课程团队项目。本仓库仅用于展示项目背景、系统架构、本人负责内容与测试结果，不公开完整课程源码、原始作业材料及完整报告。

## 项目展示

### 产品首页
AussieEcoLens 支持媒体上传、识别结果查询、标签管理、文件删除及提醒等功能。

![AussieEcoLens Product Overview](images/AussieEcoLens_01_Product_Overview.png.png)

### 媒体上传
支持图片和视频上传，并生成 Media ID，用于后续查询、标签管理及删除操作。

![AussieEcoLens Media Upload](images/AussieEcoLens_02_Media_Upload.png.png)

### AWS CloudWatch 运行日志
使用 AWS CloudWatch 查看 Lambda 执行日志，用于验证服务运行状态和辅助问题排查。

![AussieEcoLens CloudWatch](images/AussieEcoLens_03_AWS_CloudWatch.png.png)
## 技术栈

- AWS Cognito
- API Gateway
- Lambda
- S3
- DynamoDB
- SNS
- CloudWatch
- FastAPI
- GCP Cloud Run
- REST API

## 本人职责

本人主要负责以下内容：

- 配置 AWS Cognito 用户注册、登录与 Token 验证流程
- 配置 API Gateway Authorizer 与受保护 API 访问控制
- 集成 API Gateway、Lambda、S3、DynamoDB、SNS 与 CloudWatch
- 参与 6 类核心 REST API 的联调与功能验证
- 设计有效期 900 秒的 S3 Presigned URL 跨云文件访问方案
- 排查 CORS、鉴权、执行角色、资源权限及跨云调用问题
- 参与端到端测试、日志分析与最终交付验证

## 核心功能

- 用户注册与登录
- JWT / Token 验证
- 图片上传
- AI 图像识别
- 识别结果查询
- 标签更新
- 图片删除
- 邮件订阅与通知

## 测试与结果

项目完成了核心业务链路的端到端验证，上传、查询、标签管理、删除及通知等主要接口均成功返回 HTTP 200。

后续将在本仓库补充：

- 系统架构图
- 用户登录与认证流程截图
- 核心 REST API 测试结果
- CloudWatch 日志排查记录
- S3 与 DynamoDB 数据验证
- S3 Presigned URL 跨云数据流说明

## 学术诚信与版权说明

本仓库仅用于个人求职作品展示。

由于该项目属于 Monash University 课程团队项目，并涉及学术诚信、团队共同成果与代码归属问题，完整源代码、原始作业要求、完整报告及其他成员代码不对外公开。

如进入后续面试，可进一步介绍本人负责模块、设计思路、测试过程及问题解决方法。
