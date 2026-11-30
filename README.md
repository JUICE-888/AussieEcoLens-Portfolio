
# AussieEcoLens | Cross-Cloud AI Wildlife Recognition Platform
# 跨云 AI 野生动物识别平台

**Monash University | University Team Project | Personal Portfolio**

AussieEcoLens is a university team project developed using AWS and GCP cloud services. This portfolio highlights the system architecture, application features, my individual contributions, and functional testing.

AussieEcoLens 是蒙纳士大学团队开发的跨云 AI 野生动物识别项目。本作品集展示项目系统架构、应用功能、个人贡献及功能测试结果。

---

## 1. Project Overview | 项目概览

**English**

AussieEcoLens is a cloud-based platform for wildlife species recognition. Users can upload images or videos, view AI-generated recognition results, search uploaded media, manage tags, delete files, and receive email notifications.

The system combines cloud services from AWS and GCP to support media processing, data management, authentication, and API-based communication.

**中文**

AussieEcoLens 是一个基于 AWS 与 GCP 构建的跨云 AI 野生动物识别平台，支持图片及视频上传、AI 识别结果查询、媒体搜索、标签管理、文件删除及邮件通知。

该系统通过云服务集成，实现媒体处理、数据管理、用户身份认证及 API 通信。

---

## 2. Application Showcase | 项目展示

### Application Home | 产品首页

The application provides access to media uploads, recognition result queries, tag management, file deletion, and notifications.

应用首页提供媒体上传、识别结果查询、标签管理、文件删除及通知等主要功能入口。

![AussieEcoLens Product Overview](images/AussieEcoLens_01_Product_Overview.png.png)

### Media Upload | 媒体上传

Users can upload images and videos for wildlife recognition. The system generates a Media ID that can be used for subsequent queries, tag updates, and file deletion.

用户可以上传图片和视频进行野生动物识别。系统生成 Media ID，用于后续查询、标签更新及文件删除操作。

![AussieEcoLens Media Upload](images/AussieEcoLens_02_Media_Upload.png.png)

### AWS CloudWatch Logs | AWS CloudWatch 运行日志

AWS CloudWatch was used to monitor Lambda execution logs, check service behaviour, and troubleshoot issues during development and testing.

使用 AWS CloudWatch 查看 Lambda 执行日志，验证服务运行状态，并辅助开发及测试期间的问题排查。

![AussieEcoLens CloudWatch](images/AussieEcoLens_03_AWS_CloudWatch.png.png)

---

## 3. Technology Stack | 技术栈

The project used the following technologies:

本项目使用的主要技术包括：

**AWS Cloud Services**
- Amazon Cognito
- Amazon API Gateway
- AWS Lambda
- Amazon S3
- Amazon DynamoDB
- Amazon SNS
- Amazon CloudWatch

**Backend and Cloud Integration**
- Python / FastAPI
- GCP Cloud Run
- REST APIs
- JWT / Token-based Authentication
- S3 Presigned URLs

---

## 4. My Contributions | 个人贡献

**English**

I served as the project lead and participated in technical implementation and integration. My main responsibilities included:

1. **Authentication:** Configured AWS Cognito registration, login, and token verification workflows.

2. **API Security:** Integrated API Gateway Authorizer to control access to protected endpoints.

3. **Cloud Integration:** Connected and tested AWS services including API Gateway, Lambda, S3, DynamoDB, SNS, and CloudWatch.

4. **REST API Testing:** Participated in the integration and functional verification of six core REST API endpoints.

5. **Secure File Access:** Designed and implemented an S3 Presigned URL approach with a 900-second expiration period for cross-cloud file access.

6. **Troubleshooting:** Investigated CORS, authentication, execution-role, resource-permission, and cross-cloud communication issues.

7. **End-to-End Validation:** Participated in functional testing, log analysis, and final integration checks.

**中文**

本人担任项目负责人并参与技术开发与系统集成，主要负责：

1. **用户身份认证：** 配置 AWS Cognito 用户注册、登录及 Token 验证流程。

2. **API 访问控制：** 集成 API Gateway Authorizer，实现受保护接口的身份验证与访问控制。

3. **云服务集成：** 参与 API Gateway、Lambda、S3、DynamoDB、SNS 与 CloudWatch 的集成及验证。

4. **REST API 联调：** 参与六个核心 REST API 的联调与功能验证。

5. **安全文件访问：** 设计并实现有效期为 900 秒的 S3 Presigned URL 跨云文件访问方案。

6. **问题排查：** 排查 CORS、身份认证、执行角色、资源权限及跨云通信问题。

7. **端到端验证：** 参与系统功能测试、日志分析及最终交付验证。

---

## 5. Key Features | 核心功能

| Feature | Description / 功能说明 |
|---|---|
| User Authentication | Registration, login, and token verification / 用户注册、登录及 Token 验证 |
| Media Upload | Upload images and videos / 图片及视频上传 |
| AI Recognition | Wildlife species recognition / AI 野生动物识别 |
| Media Query | Search and retrieve recognition results / 查询识别结果 |
| Tag Management | Update media tags / 更新媒体标签 |
| File Deletion | Delete uploaded media / 删除上传文件 |
| Notifications | Email subscriptions and notifications / 邮件订阅与通知 |

---

## 6. Testing and Results | 测试与结果

**English**

The team completed end-to-end functional testing of the application's main workflows, including authentication, media uploads, queries, tag updates, file deletion, and notifications.

The tested core API operations successfully returned HTTP 200 responses during functional verification.

AWS CloudWatch logs were used to investigate Lambda execution and support troubleshooting.

These results demonstrate successful integration of the tested components within the university project environment. They do not represent a commercial production deployment.

**中文**

项目完成了用户认证、媒体上传、数据查询、标签更新、文件删除及通知等主要业务流程的端到端测试。

经过功能验证，测试涉及的核心 API 操作均成功返回 HTTP 200 响应。

项目通过 AWS CloudWatch 日志检查 Lambda 执行状态，并辅助定位和解决系统问题。

以上结果反映的是大学课程项目环境中的功能集成与测试情况，不代表商业生产环境部署。

---

## 7. Academic Integrity and Copyright | 学术诚信与版权说明

**English**

This repository is intended solely for my personal professional portfolio and job applications.

AussieEcoLens was developed as a team project at Monash University. The complete original source code, assignment instructions, full reports, and other team members' code are not publicly shared.

This portfolio contains selected project descriptions, screenshots, my individual contributions, and testing evidence.

Additional details about my own implementation, design decisions, testing, and troubleshooting can be discussed during an interview.

**中文**

本仓库仅用于个人求职及专业作品展示。

AussieEcoLens 属于蒙纳士大学课程团队项目，涉及学术诚信、团队共同成果和代码归属问题，因此不公开完整课程源码、原始作业要求、完整报告及其他成员代码。

本作品集仅展示项目介绍、部分截图、个人负责的技术模块及相关测试证据。

如进入后续面试，可进一步介绍本人负责模块的技术实现、设计思路、测试过程及问题解决方法。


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

本人担任项目负责人并参与技术执行，主要负责以下内容：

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

## 学术诚信与版权说明

本仓库仅用于个人求职作品展示。

由于该项目属于 Monash University 课程团队项目，并涉及学术诚信、团队共同成果与代码归属问题，完整源代码、原始作业要求、完整报告及其他成员代码不对外公开。

如进入后续面试，可进一步介绍本人负责模块、设计思路、测试过程及问题解决方法。
