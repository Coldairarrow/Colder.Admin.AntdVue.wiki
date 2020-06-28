<center> <font  size=5 > .NET Core前后端分离快速开发框架(Core.3.1+AntdVue)</font></center>

- [引言](#%e5%bc%95%e8%a8%80)
- [简介](#%e7%ae%80%e4%bb%8b)
- [环境搭建](#%e7%8e%af%e5%a2%83%e6%90%ad%e5%bb%ba)
  - [开发环境要求：](#%e5%bc%80%e5%8f%91%e7%8e%af%e5%a2%83%e8%a6%81%e6%b1%82)
  - [基础数据库构建：](#%e5%9f%ba%e7%a1%80%e6%95%b0%e6%8d%ae%e5%ba%93%e6%9e%84%e5%bb%ba)
  - [数据库设计规范](#%e6%95%b0%e6%8d%ae%e5%ba%93%e8%ae%be%e8%ae%a1%e8%a7%84%e8%8c%83)
  - [运行](#%e8%bf%90%e8%a1%8c)
- [使用教程](#%e4%bd%bf%e7%94%a8%e6%95%99%e7%a8%8b)
  - [系统配置](#%e7%b3%bb%e7%bb%9f%e9%85%8d%e7%bd%ae)
  - [快速开发](#%e5%bf%ab%e9%80%9f%e5%bc%80%e5%8f%91)
  - [管理员登录](#%e7%ae%a1%e7%90%86%e5%91%98%e7%99%bb%e5%bd%95)
  - [系统用户管理](#%e7%b3%bb%e7%bb%9f%e7%94%a8%e6%88%b7%e7%ae%a1%e7%90%86)
  - [系统角色管理](#%e7%b3%bb%e7%bb%9f%e8%a7%92%e8%89%b2%e7%ae%a1%e7%90%86)
  - [权限管理](#%e6%9d%83%e9%99%90%e7%ae%a1%e7%90%86)
  - [接口秘钥管理](#%e6%8e%a5%e5%8f%a3%e7%a7%98%e9%92%a5%e7%ae%a1%e7%90%86)
  - [系统日志](#%e7%b3%bb%e7%bb%9f%e6%97%a5%e5%bf%97)
  - [操作日志](#%e6%93%8d%e4%bd%9c%e6%97%a5%e5%bf%97)
  - [事务使用](#%e4%ba%8b%e5%8a%a1%e4%bd%bf%e7%94%a8)
  - [读写分离分库分表](#%e8%af%bb%e5%86%99%e5%88%86%e7%a6%bb%e5%88%86%e5%ba%93%e5%88%86%e8%a1%a8)
- [常见疑问](#%e5%b8%b8%e8%a7%81%e7%96%91%e9%97%ae)
  - [如何进行联表查询](#%e5%a6%82%e4%bd%95%e8%bf%9b%e8%a1%8c%e8%81%94%e8%a1%a8%e6%9f%a5%e8%af%a2)
  - [如何切换数据库类型](#%e5%a6%82%e4%bd%95%e5%88%87%e6%8d%a2%e6%95%b0%e6%8d%ae%e5%ba%93%e7%b1%bb%e5%9e%8b)
  - [如何使用多个数据库](#%e5%a6%82%e4%bd%95%e4%bd%bf%e7%94%a8%e5%a4%9a%e4%b8%aa%e6%95%b0%e6%8d%ae%e5%ba%93)
  - [启动报500.3错误](#%e5%90%af%e5%8a%a8%e6%8a%a55003%e9%94%99%e8%af%af)
- [结语](#%e7%bb%93%e8%af%ad)
# 引言
时间真快，转眼今年又要过去了。回想今年，依次开源发布了**Colder.Fx.Net.AdminLTE(254Star)**、**Colder.Fx.Core.AdminLTE(335Star)**、**DotNettySocket(82Star)**、**IdHelper(47Star)**，这些框架及组件都是本着以实际出发，实事求是的态度，力求提高开发效率（我自己都是第一个使用者），目前来看反响不错。但是随着前端和后端技术的不断变革，尤其是前端，目前大环境已经是前后端完全分离为主的开发模式，在这样的大环境和必然趋势之下，传统的MVC就显得有些落伍了。在这样的背景下，一款前后端分离的.NET开发框架就显得尤为必要，由此便定了框架的升级目标：**前后端分离**。  

首先后端技术的选择，从目前的数据来看，.NET Core的发展远远快于.NET Framework，最简单的分析就是Colder.Fx.Core.AdminLTE发布比Colder.Fx.Net.AdminLTE晚，但是星星却后来居上而且比前者多30%，并且这个差距在不断扩大，由点及面的分析可以看出我们广大.NET开发人员学习的热情和积极向上的态度，并不是某些人所认为的那么不堪（**走自己的路，让别人说去吧**）。大环境上微软积极拥抱开源，大力发展.NET Core， 可以说前途一片光明。因此后端决定采用 **.NET Core3.1** ，不再浪费精力去支持.NET Framework。  

然后是前端技术选择，首选是三大js框架选择，也是从实际出发，Vue相对其它而言更加容易上手，并且功能也毫不逊色，深得各种大小公司喜欢，如果偏要说缺点的话，那就是对TS支持不行，但是即将发布Vue3.0肯定会改变这一缺陷。选择了Vue之后，然后就是UI框架的选择了，这里的选择更多了，我选择了Ant Design Vue，理由便是简洁方便，十分符合我的设计理念。  

技术选型完毕之后便进入研发，由于鄙人前端比较菜，因此需要从头学Vue2.x全家桶，从开始到现在差不多经历3个月，在预期之内。其实学习并使用前端的Vue2.x全家桶并不难，还是比较容易上手的，所以在此给没有前后端分离开发经验的老哥打一记预防针，不要退缩，要知难而上，学习永无止境。

**某些老哥可能比较直接粗暴，嫌我BBB唠叨，下面直接上地址**  
**代码(GitHub)：**<https://github.com/Coldairarrow/Colder.Admin.AntdVue>  
**文档(GitHub)：**<https://github.com/Coldairarrow/Colder.Admin.AntdVue/wiki>  
**代码(码云镜像)：**<https://gitee.com/Coldairarrow/Colder.Admin.AntdVue>  
**文档(码云镜像)：**<https://gitee.com/Coldairarrow/Colder.Admin.AntdVue/wikis>  
**在线预览地址**：<http://coldairarrow.gitee.io/coler.antdvue.preview>  
由于服务器是阿里云的86服务器，带宽1M小水管，因此将前端部署到码云上了，在此多谢**码云**，后端部署在阿里云86服务器CentOS7上。整个技术栈使用**.NET Core + PostggreSQL+ Ant Design Vue + CentOS7+Nginx+Dokcer+jenkins**，囊括了从快速开发到自动化部署一条龙，开源免费并具有高性能、高移植性、高拓展性（**小公司创业选型+个人接单利器**）

# 简介
本框架为.NET Core3.1+Ant Design Vue版

本框架旨在极大的提高开发效率

使用技术栈：
后端：采用.NET Core平台，ASP.NET Core3.1，C#语言（使用反射等高级技术），Entity FrameworkCore（数据库ORM框架）。
使用数据仓储模式，抽象化数据库操作(CRUD等)、支持事务处理以及分布式事务处理（跨库）
支持数据库读写分离、分库分表及事务(仅支持单表操作,不支持多表) 全面采用Autofac作为IOC容器,面向接口编程,全面解耦
集成多种工具类库以及操作拓展
数据库：支持SqlServer,PostgreSQL,MySQL,Oracle（框架使用简单工厂，工厂方法，抽象工厂，可轻松更换数据库）,Redis作为分布式缓存
前端：Vue2.x全家桶+Ant Design Vue，其中集成常用组件，力求方便项目开发。

具体技术实施：
项目采用前后端完全分离模式，并采用严格分层模式，极大的增加聚合度，降低耦合度，
提高代码的健壮性，可维护性。
前后端通过JWT进行身份验证,通过数据接口操作数据，统一使用JSON作为数据格式，并使用默认接口签名算法保证接口的安全性。

功能架构部分详解：
快速开发：此功能为框架的核心，通过选择数据库中的表，就能自动生成对应的实体层、业务逻辑层、控制器、前端页面Vue文件，无需编写代码即可生成基本的CRUD操作。
接口密钥管理：管理接口的密钥，若开启接口签名的规则，则前端需要通过给接口签名才能够正常访问后台接口。
权限管理：使用基本的RBAC权限控制，支持操作权限、接口权限以及数据权限  

框架主要功能及特色如下  

| **功能**             | **详细描述**                                                                                 |
| -------------------- | -------------------------------------------------------------------------------------------- |
| 用户登录             | 用户登录、密码修改                                                                           |
| 系统用户管理         | 系统用户管理                                                                                 |
| 角1色管理            | 角色管理                                                                                     |
| 部门管理             | 部门管理、天然多级                                                                           |
| 权限管理             | 使用RBAC权限体系，基于角色的权限管理，支持菜单权限、操作权限（按钮权限）、接口权限、数据权限 |
| 系统日志             | 支持多彩控制台、文件、数据库和ElasticSearch记录日志，框架全局异常自动捕捉，多级别记录        |
| **快速开发**         | **通过数据库直接生成实体层、业务逻辑层、控制器层以及前端页面Vue代码，无需编码即可实现CURD**  |
| 数据库操作封装       | 使用基于EF的仓储模式、封装常用的CURD，支持单库事物和分布式事物                               |
| 多数据库支持         | 使用基于EF的仓储模式，支持各大主流关系型数据库（SQLServer、MySQL、PostgreSQL和Oracle）       |
| 超强移植性           | 使用抽象工厂封装数据库操作层，切换数据库**0**代码修改                                        |
| 支持**软删除**       | 一键切换删除模式，支持物理删除和软删除，对业务操作透明                                       |
| 缓存支持             | 支持系统自带缓存和Redis缓存、封装操作接口、简单易用                                          |
| 前后端完全分离       | 前端使用Vue2.x全家桶+Ant Design Vue，界面简洁美观，组件化开发                                |
| 集成JWT验证          | 框架使用JWT作为身份验证，摆脱Cookie苦海，分布式拓展毫无压力                                  |
| 集成对外接口签名算法 | 框架对外接口可以开启超强严格签名校验（防抵赖、防伪造、防重复调用）,保障系统安全性            |
| 页面响应式           | 前端为单页应用，无iframe，各大主流浏览器支持友好                                             |
| 拓展                 | 其它各种帮助类库及插件                                                                       |

其相关版本请看下表：

| **.NET版本** | **前端UI**     | **地址**                                                              |
| ------------ | -------------- | --------------------------------------------------------------------- |
| Core3.1      | Ant Design Vue | <https://github.com/Coldairarrow/Colder.Admin.AntdVue>                |
| Core2.2      | AdminLTE       | <https://github.com/Coldairarrow/Colder.Fx.Core.AdminLTE>             |
| .NET4.72     | AdminLTE       | <https://github.com/Coldairarrow/Colder.Fx.Net.AdminLTE>              |
| .NET4.52     | Easyui         | <https://github.com/Coldairarrow/Coldairarrow.Fx.Net.Easyui.GitHub>   |
| Core2.1      | Easyui         | <https://github.com/Coldairarrow/Coldairarrow.Fx.Core.Easyui.GitHub>  |
| .NET4.0      | Easyui         | <https://github.com/Coldairarrow/Coldairarrow.Fx.Net40.Easyui.GitHub> |

后台效果展示如下：
![MG22Bd.png](https://s2.ax1x.com/2019/11/13/MG22Bd.png)

# 环境搭建

## 开发环境要求：

操作系统：Windows 10  
后端开发工具：Visual Studio 2019+  
前端开发工具：Visual Studio Code,安装**nodejs**,**yarn**  
SDK：安装.NET Core SKD 3.0 及以上  
数据库：SQLServer2008 R2及以上  

## 基础数据库构建：
- 数据库创建
目录"/docs/初始化文件"中有所需的数据库资料
![MGo70U.png](https://s2.ax1x.com/2019/11/13/MGo70U.png)
先手动创建数据库，然后执行对应的SQL脚本即可

- 连接字符串配置
打开src目录下Colder.Admin.AntdVue的解决方案，如下图

![MGTuB8.png](https://s2.ax1x.com/2019/11/13/MGTuB8.png)

如下图所示依次展开05.Coldairarrow.Api/appsettings.json，配置数据库连接字符串，name不用修改，connectionString改为上述创建的数据库（若不清楚数据库连接字符串请自行百度搜索教程）
![JKgHRf.png](https://s1.ax1x.com/2020/04/19/JKgHRf.png)

## 数据库设计规范

由于本框架支持自动生成代码的核心功能，此功能是根据数据库的表结构来生成代码的
因此规定每张表都有一个主键，列名为Id，类型为字符串，实际添加数据时默认使用SnowflakeId(雪花Id,Twitter设计的分布式趋势自增Id,若不清楚请自行百度相关资料)，表中的每个列都需要有描述信息（建议这样操作，若不按照这个标准则需要一些额外的改动才能够成功运行）。每张表都需要**Id、CreateTime、CreatorId**这几个必带字段

![MG7p2n.png](https://s2.ax1x.com/2019/11/13/MG7p2n.png)

## 运行

后端：打开解决方案=>还原nuget包=>配置数据库=>运行（05.Coldairarrow.Api设为启动项目）  
后台成功运行后会自动打开swagger
![MGHcTO.png](https://s2.ax1x.com/2019/11/13/MGHcTO.png)
前端：  确保已安装**nodejs**和**yarn**  
用VS Code 打开文件夹src\Coldairarrow.Web  
![MGHEOP.png](https://s2.ax1x.com/2019/11/13/MGHEOP.png)
输入命令：**yarn**  
输入命令：**yarn run serve**  
成功运行后即可打开登录页面
![MGH56I.png](https://s2.ax1x.com/2019/11/13/MGH56I.png)
输入账号：Admin，密码：123456进入后台主页
![MG22Bd.png](https://s2.ax1x.com/2019/11/13/MG22Bd.png)

# 使用教程

## 系统配置

在**05.Coldairarrow.Api/appsettings.json**中配置了系统的必要参数，其中包括数据库类型、连接字符串、日志配置等，具体配置参考注释

## 快速开发

此功能为本框架的核心功能，能够自动生产完整的可运行代码，具体使用如下：

- 配置数据源

首选需要有数据库源，因为代码生成是根据数据库表来生成的。
菜单：开发=>数据库连接
![MYpg8P.png](https://s2.ax1x.com/2019/11/13/MYpg8P.png)
若列表中没有目标数据源，则添加数据库连接
![MYphDg.png](https://s2.ax1x.com/2019/11/13/MYphDg.png)
数据连接名、连接字符串、数据库类型即可。添加完成后即可看到连接字符串信息。

- 生成代码

有了数据库连接之后，即可进行代码生成。
菜单：开发=>代码生成

![MYpb80.png](https://s2.ax1x.com/2019/11/13/MYpb80.png)

选择数据库，然后勾选需要生成代码的数据库表，点击生成代码会弹出生成选项（这里演示勾选	Base_BuildTest，其余表全是系统基础表，不要勾选，否则会被覆盖，导致异常，请勾选自己的业务表进行生成）：

![MYi3M6.png](https://s2.ax1x.com/2019/11/13/MYi3M6.png)

生成选项中可以选择需要生成的类型，默认生成全部：实体层、业务层、接口层（即控制器）和页面（Vue前端页面代码）。  
生成区域请输入业务模块名（例如系统叫Base_Manage），请按具体业务填入（必填）
这里示例填写TestManage，点击生成按钮，即可完成代码生成。生成后的代码在项目解决方案中，将代码文件包括进入项目

默认生成后的文件会被自动包括到解决方案中，若没有则需要点击显示所有文件按钮，即可看到生成后的新文件

生成的实体层、业务逻辑层、控制器层代码：
![JKRu7j.png](https://s1.ax1x.com/2020/04/19/JKRu7j.png)
前端生成的代码：
![MYiXWR.png](https://s2.ax1x.com/2019/11/13/MYiXWR.png)

后端代码添加后需要重新编译下（F7），编译后好可以看到有新的接口
![MYQYcD.png](https://s2.ax1x.com/2019/11/13/MYQYcD.png)
前端生成代码后会自动保存并编译（别的文件修改保存也会自动编译，毕竟编译一次挺慢的），不放心可以Ctrl+C停止，然后再yarn run serve重新运行

代码生成完毕，但是要展示到菜单上需要进行配置，并且所有业务菜单都是动态的（权限控制）  
打开菜单：系统管理=>权限管理=>新建
![MYPsUJ.png](https://s2.ax1x.com/2019/11/13/MYPsUJ.png)
![MYFUmT.png](https://s2.ax1x.com/2019/11/13/MYFUmT.png)
菜单名：即需要显示的菜单名  
上级菜单：菜单是多级树状的，可以放在某个菜单下面  
类型：可以选择菜单或页面，这里是具体的页面，所以选页面  
路径：页面的路径，菜单可以不配置，这里配置为/TestManage/Base_BuildTest/List，这里设置规则为：views文件夹为根路径（即"/"），向下展开依次为/TestManage/Base_BuildTest/List，最后真正的列表页为List.vue文件，表单页为EditForm.vue文件  
是否需要权限：若为“否”，则此页面不限制权限，即所有人都能看  
图标：菜单显示图标，具体到开发=>图标选择页进行选择  
排序：若需要需要对菜单进行排序则设置，默认0，类型为int  
页面权限：页面拥有的权限（权限值唯一，作为操作权限即接口权限的依据），详见**权限管理**  

确认保存，然后刷新整个页面（F5），即可看到全新生成的菜单“生成测试”
![MYkvqK.png](https://s2.ax1x.com/2019/11/13/MYkvqK.png)
![MYAFxI.png](https://s2.ax1x.com/2019/11/13/MYAFxI.png)
![MYAVqf.png](https://s2.ax1x.com/2019/11/13/MYAVqf.png)

 整个代码生成过程，无需编写代码即可完成一张表的CRUD，当然需要根据具体业务中进行相应的修改，本次示例中字段比较少，但是当一张表的字段很多时，那么此功能能够将开发效率提高几个档次。

## 管理员登录

![MGH56I.png](https://s2.ax1x.com/2019/11/13/MGH56I.png)
默认超级管理员账号为：Admin  
密码为：123456  

## 系统用户管理

管理系统登录的用户
菜单：系统=>用户管理
点击右侧设置权限

## 系统角色管理

管理系统角色，角色是权限的载体，合理分配角色有利于权限管理
菜单：系统=>角色管理
操作中可以设置角色的权限，详情见<权限管理>模块

## 权限管理

一般情况下，后台管理系统多少会涉及权限管理，因此本框架提供了一个灵活、高效、简洁的权限管理系统。

首先，权限分为两种，即**操作权限**和**数据权限**，其中操作权限主要包括菜单权限和按钮权限，在角色编辑表单中，给角色勾选需要的权限即可，用户可以分配多个角色，继承所有角色的权限。
![MYET39.png](https://s2.ax1x.com/2019/11/13/MYET39.png)
如上图，按需勾选，有人会疑问为什么只有增、改和删的权限而没有查的权限，其实这里考虑到了当勾选“用户管理”时，就已经默认拥有“查”的权限了，这里再设置“查”权限岂不是多此一举，可以根据实际业务需求添加诸如申请、审核等权限，灵活应用。  
这里的树状是和菜单一一对应的，勾选哪些菜单就拥有哪些菜单  

下面介绍下最常用的**按钮权限**
![MYVTIS.png](https://s2.ax1x.com/2019/11/13/MYVTIS.png)

如上图，在需要控制权限的按钮使用**v-if="hasPerm('Base_User.Add')"**，表示只有当用户拥有权限值**Base_User.Add**才显示此按钮，权限值就是权限表单中配置的权限值  

这里的按钮级权限控制只能够在前端控制操作入口，若系统对安全性要求较高，则需要控制接口权限
![MYZNo8.png](https://s2.ax1x.com/2019/11/13/MYZNo8.png)

如上图，在需要权限控制的接口加上**ApiPermission**特性即可，参数也为权限值，只有拥有此权限才能访问此接口

**数据权限**比较复杂，若采用纯SQL方式，那么会更加复杂，本框架全程采用EF作为ORM框架，通过对IQueryable< T >进行过滤，即可完成数据权限控制，详细使用方式见**用户管理**。

更详细的使用方式，请参考**源代码**中的**用户管理模块(菜单权限、操作权限、数据权限、联表查询、业务层AOP等使用方式均可参考此模块)**。

## 接口秘钥管理

作为对外接口签名的AppId和AppSecret管理  
菜单：系统=>接口秘钥管理  

## 系统日志

菜单：系统=>系统日志

## 操作日志

菜单：系统=>操作日志

## 事务使用

系统采用AOP管理事务，使用十分简单，只需要在需要事务包裹的方法中添加**Transactional**特性,无需任何其他处理，系统会自动捕捉异常并回滚，而且支持多库事务(即使用多个不同的IDbAccessor也会在同一个事务中处理)
![JKWm26.png](https://s1.ax1x.com/2020/04/19/JKWm26.png)

## 读写分离分库分表

系统采用**EFCore.Sharding**组件,具体使用方式请移步[EFCore.Sharding](https://github.com/Coldairarrow/EFCore.Sharding)

# 常见疑问

## 如何进行联表查询

框架使用EF+LINQ进行联表操作，核心在于对IQueryable< T >的使用，另可网上搜EF+LINQ的相关教程。

示例如下：  
Base_User表左连接Base_Department表获取DepartmentName属性  
```c#
//定义数据模型类
public class Base_UserTestDTO : Base_User
{
    public string DepartmentName { get; set; }
}

//即BaseBusiness中的Service
var db = DbFactory.GetRepository();
Expression<Func<Base_User, Base_Department, Base_UserTestDTO>> select = (a, b) => new Base_UserTestDTO
{
    DepartmentName = b.Name
};
select = select.BuildExtendSelectExpre();
var q = from a in db.GetIQueryable<Base_User>().AsExpandable()
        join b in db.GetIQueryable<Base_Department>() on a.DepartmentId equals b.Id into ab
        from b in ab.DefaultIfEmpty()
        select @select.Invoke(a, b);
//筛选
var where = LinqHelper.True<Base_UserTestDTO>();
where = where.And(x => x.UserName == "Admin");

//获取筛选数据
var list = q.Where(where).ToList();
```

源码可参考**Base_UserBusiness.GetDataList**

## 如何切换数据库类型

修改05.Coldairarrow.Api/appsettings.json中的**DatabaseType**  
修改相应的数据库连接字符串  
安装相应的数据库Nuget包  
**注意:若使用Oracle,只能使用2.x版本的包(EFCore.Sharding也要降级为2.x),因为EF Core3.x版本暂不支持Oracle,其余版本数据库使用最新版即可**

![JK4tR1.png](https://s1.ax1x.com/2020/04/19/JK4tR1.png)
![JK4rIH.png](https://s1.ax1x.com/2020/04/19/JK4rIH.png)

## 如何使用多个数据库

默认框架会自动注入IDbAccessor作为数据库访问接口,在需要的时候注入即可,若系统需要操作多个数据库,那么需要定义额外的接口继承IDbAccessor然后配置注入进去即可访问

- 先定义新的接口IMyRepository
![](https://coldairarrow.gitee.io/cdn/Colder.Admin.AntdVue.Wiki/f1aac72f-e0c5-4f98-b046-edd794175d83.png)

- 然后配置数据库类型和连接字符串
![](https://coldairarrow.gitee.io/cdn/Colder.Admin.AntdVue.Wiki/f0df4f57-a6fa-4a35-9015-648d65261ed9.png)

- 使用IMyRepository
![](https://coldairarrow.gitee.io/cdn/Colder.Admin.AntdVue.Wiki/19ebcded-158f-4bbc-ab36-f7af765c6af9.png)

这样就可以在任何地方注入并使用IMyRepository,更多数据库同理配置即可  

## 启动报500.3错误
解决方法：
1：不要选择IIS启动，选择控制台启动
![JUEVlq.png](https://s1.ax1x.com/2020/04/22/JUEVlq.png)

2:IIS托管模型改为进程外
![JUENnK.png](https://s1.ax1x.com/2020/04/22/JUENnK.png)

# 结语

欢迎使用本框架，若觉得不错，请比心

![](https://raw.githubusercontent.com/Coldairarrow/UploadFiles/master/Colder.Fx.Net.AdminLTE/04abaa3d37fa01b4c4058c8163aab6a8.jpg)

Github欢迎星星:<https://github.com/Coldairarrow>

博客园欢迎点赞：<https://www.cnblogs.com/coldairarrow/>

QQ群3:940069478  
个人QQ:862520575（**需要技术支持服务请联系我**）    

技术支持服务包括但不限于以下内容：

- 全套框架系列问题解答（包括所有版本以及EFCore.Sharding等组件）
- ELK分布式日志系统搭建，快速监控系统，排查问题
- 技术相关问题咨询
- .NET Core + Linux + Nginx+ jenkins + git整套持续集成快速开发平台
- 性能调优，代码Review
- 数据库读写分离分库分表详细落地方案实施（支持PostgreSQL读写分离集群、MySQL读写分离集群）
  
  
<center> 本人将会对这个快速开发框架不断完善与维护，希望能够帮助到各位<center/>
<center> 若遇到任何问题或需要技术支持，请联系我<center/>
<center> ------学习永无止境，技术永无上限，代码就是艺术------<center/>
