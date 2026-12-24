# AstrBot Windows 常见报错问答：免 Docker 一键部署排错速查

> 与 README 配套的 3 组高频问答。内容为独立整理，非 AstrBot 官方支持渠道；AstrBot 名称及商标归其权利人所有。

## Q1：`docker pull` 一直 Retrying，最后报 i/o timeout 怎么办？

**常见报错**

```text
Error response from daemon: Get "https://registry-1.docker.io/v2/": dial tcp: lookup registry-1.docker.io: i/o timeout
```

**报错原因：** 当前网络无法稳定访问 Docker 镜像仓库，问题可能出在 DNS、系统代理、公司防火墙或 Docker Desktop 没有继承代理设置；少数情况是系统时间不准导致证书校验失败。

**简短解决思路：** 手动路线可先检查 `docker info` 中的代理配置，确认 Docker Desktop 已重启，再排查 DNS 和网络；若只是想在 Windows 上使用 AstrBot，可直接改用免 Docker 的一键整合包，绕开镜像拉取环节。

**统一下载入口：** 【替换为你的Cloudflare中转页网址】

## Q2：启动时提示 6185 端口被占用怎么处理？

**常见报错**

```text
listen tcp 0.0.0.0:6185: bind: Only one usage of each socket address (protocol/network address/port) is normally permitted.
```

**报错原因：** 6185 已被旧 AstrBot 实例或其他程序监听，也可能是 Windows 保留了该端口。反复点击启动不会自动释放端口。

**简短解决思路：** 用 `netstat -ano | findstr :6185` 找到 PID，再在任务管理器的“详细信息”中确认对应程序；关闭自己确认的旧实例，或按整合包说明修改监听端口后重启。不确定 PID 归属时不要强行结束进程。

**统一下载入口：** 【替换为你的Cloudflare中转页网址】

## Q3：Windows 报 `ModuleNotFoundError: No module named 'aiohttp'`，pip 还提示缺少 C++ 编译工具？

**常见报错**

```text
ERROR: Could not build wheels for aiohttp, which is required to install pyproject.toml-based projects
ModuleNotFoundError: No module named 'aiohttp'
```

**报错原因：** Python 版本过新或过旧，依赖没有预编译安装包；也可能是多个 Python、全局环境与虚拟环境混用，导致 `pip install` 成功装到了另一个解释器里。

**简短解决思路：** 手动部署时先统一 Python 版本，并在同一个已激活的虚拟环境中安装依赖；源码包构建失败可按提示安装 Microsoft C++ Build Tools。想跳过环境配置，可直接使用已封装运行时的 Windows 一键包。

**统一下载入口：** 【替换为你的Cloudflare中转页网址】
