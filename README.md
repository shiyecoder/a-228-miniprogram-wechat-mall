# 基于SpringBoot+微信小程序的服饰商城系统的设计与实现

**项目编号** `A-228`  
**技术栈** SpringBoot

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-228，基于SpringBoot+微信小程序的服饰商城系统的设计与实现」。具体材料以回复为准。

## 项目简介

**管理后台（Web端）**　基于 Vue3 + Element Plus，供管理员和商家使用。

**微信小程序端**　基于原生微信小程序语法，供消费者使用。

**构建完整的服饰电商平台**　实现从商品展示、用户浏览、加入购物车、下单购买到订单管理的完整购物闭环，满足服饰商城的核心业务需求。

**保障系统安全与稳定**　采用JWT令牌认证、BCrypt密码加密、RBAC权限控制等安全机制，确保用户数据安全和系统稳定运行。

#### 适用角色

- **超级管理员**　系统最高权限，管理所有功能。
- **商家管理员**　管理商品、订单、营销活动。
- **普通用户（小程序端）**　浏览商品、下单购买、个人中心。
- **角色列表**　展示所有角色，包含角色名称、角色标识、描述等。
- **分配菜单**　为角色分配可访问的菜单权限，使用树形复选框选择。
- 菜单分配使用树形复选框组件，层级关系清晰。
- 菜单权限修改后实时生效，无需重新登录。

#### 核心功能

- **小程序用户管理**　管理小程序注册用户，支持查看、禁用/启用、搜索。

**商品管理模块**

- **商品分类管理**　管理商品分类（支持二级分类），支持新增、编辑、删除、排序、上传分类图片。
- **商品管理**　商品的增删改查，包含商品名称、分类、价格、库存、尺码、颜色、材质、商品图片（多图上传）、商品描述、上架/下架状态。
- **商品SKU管理**　管理商品的多规格（尺码+颜色组合），每个SKU有独立的价格和库存。

**订单管理模块**

- **订单列表**　查看所有订单，支持按订单状态、订单号、用户、时间等条件搜索筛选。
- **订单详情**　查看订单详细信息（商品信息、收货地址、支付信息、物流信息）。
- **订单处理**　发货操作（填写物流单号）、退款审核（同意/拒绝）。
- **订单状态**　待付款、待发货、待收货、已完成、已取消、退款中、已退款。

**营销管理模块**

- **优惠券管理**　创建/编辑/删除优惠券，设置优惠券类型（满减/折扣）、使用条件、有效期、发放数量。
- **轮播图管理**　管理首页轮播图，支持图片上传、链接设置、排序、启用/禁用。

- **评价管理**　查看用户评价，支持删除不当评价。

**数据统计模块（首页仪表盘，5-7个图表，一屏显示）**

- **图表2 - 订单统计图**　近7天订单数量柱状图。
- **图表3 - 商品分类销售占比**　饼图展示各分类销售占比。
- **图表5 - 订单状态分布**　环形图展示各状态订单占比。
- **图表6 - 热销商品TOP10**　横向柱状图展示热销商品。

- **商品列表**　商品列表展示，支持按价格、销量排序。

**订单模块**

- **订单列表**　按状态筛选（全部、待付款、待发货、待收货、已完成）。
- **订单操作**　取消订单、确认收货、申请退款、评价。

- **收货地址管理**　新增/编辑/删除收货地址，设置默认地址。

#### 业务流程与规则

**用户购物流程**

付款后订单变为"待发货"，管理员发货后变为"待收货"。用户确认收货后订单变为"已完成"，可对商品进行评价。待付款状态下用户可取消订单。

**订单处理流程**

用户在小程序端提交订单，系统自动生成订单记录，状态为"待付款"。管理员在后台查看待发货订单，确认商品信息后进行发货操作。用户收到商品后确认收货，订单状态变为"已完成"。

**商品管理流程**

在商品列表页面可按名称、分类、状态进行筛选查询。新增商品时需填写商品基本信息（名称、价格、分类、描述、图片），并配置SKU规格（尺码、颜色、价格、库存）。商品支持上架/下架状态切换，上架商品在小程序端可见，下架商品不展示。

#### 系统设计

- **用户端**　基于微信原生语法开发的小程序应用，运行在微信客户端，通过wx.request与后端API交互。

## 界面截图

[![演示视频 00:37](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-228/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-228/01.jpg)
[![演示视频 00:53](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-228/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-228/02.jpg)

[![演示视频 01:08](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-228/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-228/03.jpg)
[![演示视频 01:23](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-228/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-228/04.jpg)

[![演示视频 01:53](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-228/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-228/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-228/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-228/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-228/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-228/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-228/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-228/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-228/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-228/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-228/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-228/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-228」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
