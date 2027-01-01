<p><h1 align="center">190.影院电影管理系统</h1></p>

###  获取完整源码和sql数据库文件（完全免费）: 微信: littlepinia88 qq：1104515926
###  所有项目以及源代码本人均调试运行无问题 可支持远程安装部署调试、定制修改、代码讲解

## 项目介绍

基于ssm+vue2的影院电影管理系统：前端 vue、elementui，后端 maven、springboot、springmvc、spring、mybatis；角色分为管理员、用户、客服；集成电影在线选座、在线购票，在线提交订单等功能于一体的系统。

### 访问与账号

- vue-admin 目录下为网站管理后台代码 http://localhost:8080/ admin1 123456
- vue-app 目录下为网站前台代码  http://localhost:8081/ 11111111  1111111
- vue-worker 目录下为网站客服代码  http://localhost:8082/  lmk123  123456

### 技术实现

- 前端：Vue.js + Element UI
- 后端：Spring Boot
- 数据访问：MyBatis
- 项目类型：Spring Boot Web 应用

### 核心代码模块

- 核心类：ActivityController、AdminController、ArrangementController、CartController、DailyWorkController、FilmController、FilmEvaluateController、LeavingMessageController、OrderController、OrderExceptionController、PosterController、RegistrationController
- 页面文件：index.html、App.vue、Aside.vue、Header.vue、Layout.vue、Api.vue、Login.vue、Setting.vue、403.vue、404.vue

### 主要功能

#### 用户

- 基本功能：登录，退出，注册
- 网站首页：全局搜索，主导航栏，轮播图，正在热播，热门榜单Top10
- 电影票购买：电影列表展示，分类导航，电影详情，电影评分，在线选座，购物车，在线结算
- 活动：活动列表查询，活动详情，报名参加，已经结束的活动不可以参加
- 留言：给客服评价，留言

#### 管理员

- 电影列表：电影列表查询，关键词搜索，新增，修改，删除，排片
- 院线排片：排片信息列表查询，关键词搜索，统计票房，修改，删除
- 轮播图海报管理：前台首页轮播图设置，图片上传，上架，下架，删除
- 用户管理：用户自行注册，管理员查看用户数据，可以给用户重置密码
- 订单管理：查询用户的订单数据，撤销订单，上报订单异常
- 员工管理：员工信息的增删改查，每日工作内容记录

#### 客服

- 基本功能：登录，退出
- 影院留言：留言信息查看，留言回复
- 电话回访：电话回访的活跃度排行
- 活动安排：活动列表查询，添加影院活动
- 信息统计：订单信息数据统计
- 我的评价：我的评价信息列表查询
- 个人设置：个人信息查看与修改

## 环境

- <b>IntelliJ IDEA 2021.3</b>

- <b>Mysql 5.7.26</b>

- <b>Node 14.14.0</b>

- <b>JDK 1.8</b>

## 运行截图

![](screenshot/1.png)

![](screenshot/2.png)

![](screenshot/3.png)

![](screenshot/4.png)

![](screenshot/5.png)

![](screenshot/6.png)

![](screenshot/7.png)

![](screenshot/8.png)

![](screenshot/9.png)