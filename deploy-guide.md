# 部署说明

本文适合第一次部署的买家使用。下面命令以 Windows 路径 `D:\Tools\xianyu` 为例，路径不同就把命令里的路径换成你自己的。

建议使用 Windows 的“命令提示符（cmd）”执行下面命令；不要直接在 PowerShell 里复制 `cd /d` 和 SQL 导入命令。

## 1. 环境要求

请先安装好这些软件：

| 软件 | 建议版本 | 说明 |
| --- | --- | --- |
| JDK | JDK 8 | 后端项目是 JDK 8 + Spring Boot 2.7.18 |
| Maven | 3.8+ | 用来下载后端依赖、打包后端 |
| Node.js | 18 或 20 | 用来运行商城前端、小程序构建 |
| MySQL | 8.0 | 建议字符集使用 `utf8mb4` |
| Redis | 6.x 或 7.x | 默认端口 `6379` |

检查是否安装成功：

```bat
java -version
mvn -version
node -v
npm -v
mysql --version
redis-server --version
```

## 2. 数据库初始化

1. 打开 MySQL，新建数据库：

```sql
CREATE DATABASE `ruoyi-vue-pro` DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

2. 导入主 SQL：

```bat
mysql -uroot -p ruoyi-vue-pro < D:\Tools\xianyu\ruoyi-vue-pro\sql\mysql\ruoyi-vue-pro.sql
```

3. 如需使用定时任务，再导入 Quartz SQL：

```bat
mysql -uroot -p ruoyi-vue-pro < D:\Tools\xianyu\ruoyi-vue-pro\sql\mysql\quartz.sql
```

说明：执行命令后会提示输入 MySQL 密码，输入时看不见字符是正常的。

## 3. 修改后端配置

配置文件位置：

```text
D:\Tools\xianyu\ruoyi-vue-pro\yudao-server\src\main\resources\application-local.yaml
```

把里面的数据库和 Redis 改成自己的，例如：

```yaml
spring:
  datasource:
    dynamic:
      datasource:
        master:
          url: jdbc:mysql://127.0.0.1:3306/ruoyi-vue-pro?useSSL=false&serverTimezone=Asia/Shanghai&allowPublicKeyRetrieval=true
          username: root
          password: 你的MySQL密码
  redis:
    host: 127.0.0.1
    port: 6379
    database: 0
    password:
```

如果 Redis 没有密码，`password:` 后面留空即可。

## 4. 后端启动方式

进入后端目录：

```bat
cd /d D:\Tools\xianyu\ruoyi-vue-pro
```

打包后端：

```bat
mvn -pl yudao-server -am -DskipTests package
```

启动后端：

```bat
java -jar D:\Tools\xianyu\ruoyi-vue-pro\yudao-server\target\yudao-server.jar --spring.profiles.active=local
```

启动成功后，后端地址一般是：

```text
http://127.0.0.1:48080
```

## 5. 前端启动方式

本交付包主要提供商城 uni-app 前端，目录是：

```text
D:\Tools\xianyu\yudao-mall-uniapp
```

先修改商城接口地址：

```text
D:\Tools\xianyu\yudao-mall-uniapp\.env
```

本地运行可改成：

```env
SHOPRO_BASE_URL=http://127.0.0.1:48080
SHOPRO_DEV_BASE_URL=http://127.0.0.1:48080
SHOPRO_API_PATH=/app-api
SHOPRO_WEBSOCKET_PATH=/infra/ws
SHOPRO_DEV_PORT=3000
SHOPRO_TENANT_ID=1
```

安装依赖并启动 H5：

```bat
cd /d D:\Tools\xianyu\yudao-mall-uniapp
npm install
npm run dev:h5
```

启动成功后，浏览器访问：

```text
http://127.0.0.1:3000
```

打包 H5：

```bat
npm run build:h5
```

打包后的文件在：

```text
D:\Tools\xianyu\yudao-mall-uniapp\dist\build\h5
```

## 6. 小程序配置方式

1. 打开文件：

```text
D:\Tools\xianyu\yudao-mall-uniapp\manifest.json
```

2. 找到 `mp-weixin`，把小程序 AppID 改成你自己的：

```json
"mp-weixin": {
  "appid": "你的小程序AppID"
}
```

3. 后端也要填写同一个小程序信息，位置：

```text
D:\Tools\xianyu\ruoyi-vue-pro\yudao-server\src\main\resources\application-local.yaml
```

找到 `wx.miniapp`：

```yaml
wx:
  miniapp:
    appid: 你的小程序AppID
    secret: 你的小程序Secret
```

4. 构建微信小程序：

```bat
cd /d D:\Tools\xianyu\yudao-mall-uniapp
npm run build:mp-weixin
```

5. 用微信开发者工具导入这个目录：

```text
D:\Tools\xianyu\yudao-mall-uniapp\dist\build\mp-weixin
```

本地调试时，微信开发者工具里可以先勾选“不校验合法域名”。正式发布时，需要在微信公众平台配置后端接口域名。

## 7. 默认登录账号

| 端 | 账号 | 密码 |
| --- | --- | --- |
| 后台管理端 | `admin` | `Test@123456` |
| 移动端 / 小程序演示账号 | `test` | `test123` |

说明：账号来自初始化 SQL，导入 SQL 后才可以登录。

## 8. 常见问题排查

### 端口冲突

后端默认端口是 `48080`。如果提示端口被占用，可以：

1. 关闭占用端口的软件；
2. 或修改 `application-local.yaml`：

```yaml
server:
  port: 48081
```

前端默认端口是 `3000`。如果被占用，修改 `.env`：

```env
SHOPRO_DEV_PORT=3001
```

### 后端依赖下载失败

先确认网络正常，再重新执行：

```bat
cd /d D:\Tools\xianyu\ruoyi-vue-pro
mvn -pl yudao-server -am -DskipTests package
```

本项目已配置 Maven 本地仓库：

```text
D:\Tools\xianyu\maven\repository
```

如果还是失败，通常是 Maven 镜像或网络问题，换网络后再试。

### 前端依赖安装失败

进入商城目录后重新安装：

```bat
cd /d D:\Tools\xianyu\yudao-mall-uniapp
npm install
```

如果还是失败，可以清理后再装：

```bat
npm cache clean --force
npm install
```

### 后端连不上 MySQL

重点检查 4 个地方：

- MySQL 是否已启动；
- 数据库名是否是 `ruoyi-vue-pro`；
- `application-local.yaml` 里的账号密码是否正确；
- MySQL 端口是否是 `3306`。

### 后端连不上 Redis

重点检查：

- Redis 是否已启动；
- Redis 地址是否是 `127.0.0.1`；
- Redis 端口是否是 `6379`；
- 如果 Redis 设置了密码，配置文件里也要填写密码。

### 小程序请求后端失败

先检查 `.env`：

```env
SHOPRO_BASE_URL=http://你的后端地址:48080
SHOPRO_DEV_BASE_URL=http://你的后端地址:48080
```

再检查微信开发者工具：

- 本地调试可勾选“不校验合法域名”；
- 正式发布必须在微信公众平台配置合法请求域名；
- 正式域名必须是 HTTPS。
