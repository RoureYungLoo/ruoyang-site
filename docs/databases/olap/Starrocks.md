
# 架构

## 系统组件

### FE

frontend, 前端节点

### BE

backend, 后端节点

#### BE

适用于本地存储

#### CE

Compute Node 计算节点, 适用于OSS/HDFS等

## 架构选择

### 存算一体

FE + BE

FE:
- Leader: 写元数据
- Follower: 读元数据
- Observer: 读元数据

BE:
- 数据存储
- SQL执行

### 存算分离

FE + CN, 必须配置后端存储

CN:
- 数据计算任务
- 缓存热数据 

