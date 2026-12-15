# 基于SpringBoot+Vue的学生宿舍管理系统的安全设计与实现

**项目编号** `A-110`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-110，基于SpringBoot+Vue的学生宿舍管理系统的安全设计与实现」。具体材料以回复为准。

## 项目简介

为管理员提供用户、角色、报修、菜单、记录、Building等后台管理能力，保证基础数据可维护、业务记录可追溯。

为普通用户提供用户、角色、报修、菜单、记录等前台功能，覆盖从进入到办结的完整链路。

**功能范围覆盖**　门禁刷卡记录、晚归未归统计、访客登记签退、超时离场提醒、安全检查上报、整改跟踪。

后端由 RoomAllocationController 承载，对应前端页面 1 个。

#### 适用角色

- **管理员(admin)**　系统管理、宿舍管理、学生管理、宿管管理、报修处理、缺勤管理、角色权限管理。
- **宿管(dorm_manager)**　缺勤记录、报修处理、学生查看。
- **学生(student)**　在线选宿舍、报修申请、个人信息管理。

#### 核心功能

基于国密算法的学生宿舍管理系统的安全设计与实现。

**SM2 非对称加密 - 身份认证**

用户登录时使用SM2算法进行身份认证与数字签名。前后端数据传输使用SM2加密。

**SM4 对称加密 - 数据加密存储**

学生敏感信息（手机号、身份证号等）使用SM4加密存储。报修详情等敏感数据SM4加密。

学生注册（学号、姓名、密码、手机号、性别、学院、班级）。

**个人信息管理**

上传/更换头像（文件上传组件）。头像实时同步显示在右上角。

新增楼栋（楼栋名称、楼栋编号、楼层数、性别限制、宿管分配）。

**房间管理（管理员）**

房间列表（分页、搜索、按楼栋筛选）。新增房间（房间号、所属楼栋、楼层、床位数、房间状态）。

**在线选宿舍（学生）**

查看可选宿舍列表（按楼栋、楼层筛选）。查看宿舍详情（已入住人员、剩余床位）。

提交报修申请（报修类型、报修描述、上传图片）。

报修列表（分页、按状态/类型筛选）。

新增缺勤记录（学生、日期、原因）。

学生列表（分页、搜索、按学院/班级筛选）。

注：菜单管理和分配菜单中隐藏"菜单管理"选项。

**动态菜单**

根据用户角色动态获取菜单。前端根据权限动态渲染侧边栏。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **展示列**　学生ID / 房间ID / 报修类型 / 问题描述(SM4加密) / 图片路径 / 状态 0:待处理 1:处理中 2:已完成 3:已驳回 / 处理人ID / 处理结果。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。

#### 系统设计

**SM3 哈希算法 - 密码加密**

用户注册时密码使用SM3哈希加密存储。用户登录时密码验证使用SM3。数据完整性校验使用SM3。

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:02](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-110/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-110/01.jpg)
[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-110/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-110/02.jpg)

[![演示视频 00:36](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-110/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-110/03.jpg)
[![演示视频 01:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-110/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-110/04.jpg)

[![演示视频 01:49](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-110/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-110/05.jpg)
[![演示视频 02:25](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-110/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-110/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-110/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-110/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-110/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-110/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-110/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-110/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-110/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-110/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-110」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
