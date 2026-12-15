# 基于Django+Vue的个性化阅读推荐与可视化分析系统

**项目编号** `A-003`  
**技术栈** Django / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-003，基于Django+Vue的个性化阅读推荐与可视化分析系统」。具体材料以回复为准。

## 项目简介

为管理员提供图书、用户、分类、Chapter、商品、记录等后台管理能力，保证基础数据可维护、业务记录可追溯。

**功能范围覆盖**　图书信息维护、阅读记录与评分、兴趣标签画像、个性化书单推荐、阅读时长统计、偏好分布图表。

在部署上只依赖 Python 运行环境与 MySQL，不引入 Redis、消息队列等中间件，保证在单机上可完整运行。

#### 适用角色

- **管理员**　系统最高权限，负责全局监管、用户管理、数据维护、统计分析。
- **普通用户**　注册登录后使用系统的核心业务功能。

#### 核心功能

**系统特点**

- **单端集中**　Vue 管理后台，所有功能在同一入口内完成，交互路径短。
- **角色划分**　admin / user，权限通过用户表的角色字段控制。
- **数据规模**　11 张业务表、45 个接口、17 个功能模块，表与表之间通过主外键与业务字段关联。
- **状态驱动**　1 个字段使用枚举值表达业务状态（如 tb_category.status），状态流转在服务层集中处理，前端只做展示。
- **轻依赖部署**　仅需运行环境 + MySQL，导入 SQL 即可启动，无第三方服务依赖。

本系统未使用前端框架，界面由静态页面组成，页面之间通过超链接跳转，见本章第三节。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **配色**　主色统一，状态用色区分（成功绿 / 警告橙 / 危险红），避免大面积高饱和色。
- **表单**　必填项标星，失去焦点即校验，错误信息就近显示。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

其余 3 个接口的路径与处理方法命名规律相同，可在 路由文件 中检索。

约定 code=200 表示成功，非 200 时 message 携带可直接展示给用户的错误文案。分页数据统一放在 data.records（或 data.list）+ data.total 中，前端表格组件直接消费。

**安全设计**

- **认证机制**　登录成功后签发 Token，后续请求在请求头携带。服务端拦截器统一校验。
- **密码存储**　密码不以明文形式返回给前端，登录校验在服务端完成。
- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **索引**　主键与常用查询字段（如 tb_book、tb_bookshelf、tb_category）建立索引，11 张表带显式索引定义。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。
- **连接池**　数据库连接由框架连接池统一管理（Django 持久连接），避免每次请求新建连接。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:02](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-003/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-003/01.jpg)
[![演示视频 00:13](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-003/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-003/02.jpg)

[![演示视频 00:27](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-003/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-003/03.jpg)
[![演示视频 00:34](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-003/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-003/04.jpg)

[![演示视频 00:46](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-003/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-003/05.jpg)
[![演示视频 00:50](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-003/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-003/06.jpg)

[![演示视频 01:04](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-003/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-003/07.jpg)
[![演示视频 01:09](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-003/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-003/08.jpg)

[![演示视频 01:11](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-003/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-003/09.jpg)
[![演示视频 01:25](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-003/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-003/10.jpg)

图片来自演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-003」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
