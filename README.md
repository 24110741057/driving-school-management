# 驾校学员预约与成绩管理系统

## 一、项目简介

本系统面向驾校日常管理场景，围绕 **学员、教练、预约、成绩** 四类核心对象，实现登录鉴权与分角色业务操作：

- **管理员**：查看全部用户（管理员 / 教练 / 学员），登记并查看考试成绩；
- **教练**：查看收到的练车预约，确认或拒绝预约；
- **学员**：查看本人预约记录，选择教练、日期与时段提交练车预约。

## 二、技术基线

| 项目 | 选型 |
| --- | --- |
| 语言 | Java（源码保持 Java 8 兼容写法） |
| Web 规范 | JavaEE 8，`javax.servlet.*`（**未使用** `jakarta.*`） |
| 视图 | JSP + JSTL 1.2 |
| 持久层 | JDBC + `PreparedStatement` |
| 数据库 | MySQL 8 |
| 容器 | Tomcat 9 |
| 构建 | Maven 3.8+，WAR 包部署 |

> 分层结构：`entity`（实体）→ `dao`（数据访问）→ `service`（业务规则）→ `servlet`（控制器），视图位于 `src/main/webapp`。

## 三、目录结构

```
driving-school/
├── pom.xml                         # Maven 依赖与 war 打包配置
├── sql/
│   └── schema.sql                  # 建库、建表与测试数据
└── src/main/
    ├── java/com/drivingschool/
    │   ├── entity/                 # User / Coach / Student / Appointment / Score
    │   ├── util/DBUtil.java        # JDBC 连接与资源关闭工具
    │   ├── dao/                    # 各表 JDBC 数据访问对象
    │   ├── service/                # 业务规则校验
    │   └── servlet/                # 登录 / 学员 / 教练 / 管理员 / 退出
    └── webapp/
        ├── login.jsp
        ├── student_home.jsp
        ├── coach_home.jsp
        ├── admin_home.jsp
        └── WEB-INF/web.xml
```

## 四、数据库初始化

1. 启动 MySQL 8；
2. 执行 `sql/schema.sql`（脚本会自动创建数据库 `driving_school`、五张表并写入测试数据）；
3. 如需修改连接地址 / 账号 / 密码，集中在 `util/DBUtil.java` 中调整。

## 五、测试账号

| 角色 | 账号 | 密码 |
| --- | --- | --- |
| 管理员 | admin | 123456 |
| 教练 | coach1 | 123456 |
| 学员 | student1 | 123456 |
| 学员 | student2 | 123456 |

## 六、业务规则

1. 登录：账号或密码为空、与数据库记录不匹配时拒绝登录；登录成功后按角色进入对应主页；
2. 预约：预约日期不能为空，且**不能早于当前日期**；时段不能为空；新预约状态为 `PENDING（待确认）`；
3. 审批：教练仅可对待确认预约执行确认（`CONFIRMED`）或拒绝（`REJECTED`）；
4. 成绩：成绩必须在 **0–100** 之间；**60 分及以上判定 `PASS`（通过）**，否则判定 `FAIL（未通过）`。

## 七、部署方式

1. 执行 `mvn clean package` 生成 WAR 包（`target/driving-school.war`）；
2. 将 WAR 包放入 Tomcat 9 的 `webapps` 目录并启动容器；
3. 浏览器访问 `http://localhost:8080/driving-school/login`。
