# 开源神器！只需 3 分钟，打造你的 24 小时服务器状态监控大屏 - 《docker 项目分享第1期》

在运维工作中，最怕的就是服务悄无声息地“挂了”。如果有一个漂亮的监控大屏，能实时显示你的服务器、网站、API 是否在线，并在宕机第一时间通过微信或邮件提醒你，那该多好？

今天为大家推荐一款目前 GitHub 上最火的监控工具 —— **Uptime Kuma**。它颜值高、部署简单，是每一位服务器玩家的必备神器。

项目地址在文章末尾！！！



## [🛠️] 为什么选择 Uptime Kuma？

- **极简部署：** 原生支持 Docker，一条命令搞定。
- **漂亮 UI：** 告别枯燥的数字表格，它是现代化的监控仪表盘。
- **多渠道告警：** 支持 Telegram, Discord, 邮件, 企业微信, Bark 等 70 多种通知方式。
- **功能全面：** 支持 HTTP(s)、Ping、TCP、DNS 等多种监控类型。

## [🚀] “保姆级”部署指南

请准备好你的 Docker 环境，按照以下步骤操作：

### 第一步：创建目录

登录你的服务器，执行以下命令创建存放数据的目录：

Bash

```text-x-trilium-auto
mkdir -p /opt/uptime-kuma && cd /opt/uptime-kuma
```

### 第二步：编写配置文件

新建 `docker-compose.yml` 文件：

Bash

```text-x-trilium-auto
nano docker-compose.yml
```

将以下内容粘贴进去：

YA

```text-x-trilium-auto
version: '3.8'
services:
  uptime-kuma:
    image: louislam/uptime-kuma:latest
    container_name: uptime-kuma
    restart: always
    ports:
      - "3001:3001"  # 左侧端口可改为你服务器未占用的端口
    volumes:
      - ./data:/app/data
    environment:
      - TZ=Asia/Shanghai
```

### 第三步：一键启动

在当前目录下执行：

Bash

```text-x-trilium-auto
docker-compose up -d
```

现在，打开浏览器访问 `http://你的服务器IP:3001`，即可进入安装界面！

## [⚙️] 进阶：如何配置微信/钉钉告警？

部署完成后，点击左上角“设置” -> “通知”。

1. **选择类型：** Uptime Kuma 内置了非常丰富的通知模板。
2. **配置参数：** 以“企业微信”或“Bark”为例，只需填入对应的 Webhook 地址或 Token。
3. **测试一下：** 设置好后，点击“测试”按钮，如果手机立刻收到通知，说明配置成功！

## [💡] 避坑指南 (运维心得)

- **HTTPS 访问：** 如果你想通过域名安全访问，建议配合 **Nginx Proxy Manager** 配置反向代理，并开启 SSL。
- **数据安全：** 记得定期备份 `/opt/uptime-kuma/data` 目录，这是你所有监控配置的“核心资产”。
- **端口映射：** 如果 3001 端口被占用，只需修改 `docker-compose.yml` 中的左侧端口号，然后运行 `docker-compose up -d` 即可重载。

## [📝] 结语

Uptime Kuma 的强大之处在于它极大地降低了监控服务的门槛，让你不再为服务的“猝死”而焦虑。

项目地址：https://github.com/louislam/uptime-kuma

如果你在部署过程中遇到任何报错（如拉取镜像失败等），欢迎在评论区留言。如果你觉得这篇教程有用，**记得点个“在看”，分享给更多技术朋友！**
