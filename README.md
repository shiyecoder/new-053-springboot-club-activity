# 基于SpringBoot+Vue的飞盘俱乐部活动组织与组队系统

**项目编号** `NEW-053`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-053，基于SpringBoot+Vue的飞盘俱乐部活动组织与组队系统」。具体材料以回复为准。

## 项目简介

活动发布与报名、水平分级、自动分队、费用 AA 与场地分摊，新人可报名新手场，活动后互评形成水平标签。

飞盘局靠微信群接龙，人数不够临时取消、人多了又得踢人。新人不知道怎么入门，老手觉得水平不匹配，组队全靠喊。

#### 适用角色

- **球员**　报名活动、查看分队、AA 付费、互评。
- **组织者**　发布活动、分队、收费与结算。
- **俱乐部**　场地合作、活动审核、成员管理。

#### 核心功能

**活动与报名**

- **发布活动**　时间、场地、人数、水平要求。
- **取消**　开始前 6 小时可免费取消。

- **按水平分组**　蛇形分配，两队总分接近。

- **AA 收费**　线上支付或现场收。

#### 业务流程与规则

**核心业务流程**

球员报名并支付 AA 费用，满员后可候补。截止后系统按水平均衡自动分队。费用结算，场地费与器材费分摊明细公示。

**关键业务规则**

水平要求不匹配的报名需组织者确认。同一球员对同一球员每场只能评一次。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **活动**　相关记录包括活动名、组织者、场地、开始、人数上限、新手、进阶、不限、人均费用。
- **球员**　相关记录包括关联账号、昵称、水平分、擅长位置、参与次数。
- **报名**　相关记录包括活动、球员、报名时间、分队、未付、已付、已报名、已签到、已取消、候补。
- **互评**　相关记录包括活动、评价人、被评人、标签。
- **费用明细**　相关记录包括活动、费用项、金额、垫付人、分摊人数。

#### 技术栈与数据关联

案例采用 Spring Boot、MyBatis-Plus、Vue 3、Element Plus 和 MySQL。前端按角色提供操作页面、详情和查询入口，后端集中处理数据校验和业务状态，数据库保存流程各阶段产生的记录。阅读项目时可以先用活动、球员、报名定位核心数据，再对照页面操作前后的记录变化。查看业务页面时，可以把当前状态、提交人和处理结果放在一起核对。同一条记录从办理页面进入汇总查询之后，可以继续按对应业务条件回查详情，便于解释统计结果来自哪些操作。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-053/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-053/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-053/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-053/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-053/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-053/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-053/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-053/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-053/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-053/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-053/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-053/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-053/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-053/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-053/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-053/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-053/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-053/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-053/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-053/10.jpg)

### 功能要点

- 活动与报名

- 自动分队

- 费用与互评

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-053」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
