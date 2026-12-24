# AstrBot Windows 免 Docker 一键部署：解决镜像拉取超时与 Python 环境报错

> 面向 Windows 10/11 的独立部署笔记。AstrBot 名称及商标归其权利人所有，本页不是官方发布页。

为了运行一个机器人框架，先装 Docker Desktop、再折腾镜像加速，最后还要处理 Python 虚拟环境和依赖冲突，往往还没进入正题就被劝退。下面整理了 Windows 用户最常遇到的 3 类报错，以及不依赖 Docker、无需手动配置 Python 的一键运行思路。

## 一、痛点与报错日志

> 以下为常见报错日志示例，用户名、镜像层 ID、进程号等会因环境而异。

### 1. 拉取镜像超时：反复 Retrying，最后 i/o timeout

在 PowerShell 中执行 `docker pull` 时，镜像层长时间停在 Waiting 或反复重试，随后出现网络超时：

```text
PS C:\Users\me> docker pull soulter/astrbot:latest
latest: Pulling from soulter/astrbot
3f4d1c2a7b9e: Retrying in 5 seconds
...
Error response from daemon: Get "https://registry-1.docker.io/v2/": dial tcp: lookup registry-1.docker.io: i/o timeout
```

**常见原因：** Docker Hub 在当前网络下连接不稳定、DNS 解析失败、代理没有配置到 Docker Desktop，或本地时钟偏差导致 TLS 握手失败。继续重复拉取通常无济于事。

### 2. 端口被占用：6185 启动失败

容器已经下载完成，却卡在启动阶段并提示端口无法绑定：

```text
PS C:\Users\me> docker run -d --name astrbot -p 6185:6185 soulter/astrbot:latest
docker: Error response from daemon: Ports are not available: exposing port TCP 0.0.0.0:6185 -> 0.0.0.0:0: listen tcp 0.0.0.0:6185: bind: Only one usage of each socket address (protocol/network address/port) is normally permitted.
```

**常见原因：** 上一个 AstrBot 实例没有退出、其他 Web 服务占用了 6185，或 Windows 的动态端口保留区间覆盖了该端口。可以运行 `netstat -ano | findstr :6185` 查看监听进程；确认归属后再处理，不要随意结束不认识的系统进程。

### 3. Python 环境报错：依赖构建失败，随后 ModuleNotFoundError

绕过 Docker 手动部署，又可能遇到编译器缺失或装错解释器：

```text
PS C:\Users\me\AstrBot> pip install -r requirements.txt
...
error: Microsoft Visual C++ 14.0 or greater is required. Get it with "Microsoft C++ Build Tools": https://visualstudio.microsoft.com/visual-cpp-build-tools/
...
ERROR: Could not build wheels for aiohttp, which is required to install pyproject.toml-based projects

PS C:\Users\me\AstrBot> python main.py
Traceback (most recent call last):
  File "C:\Users\me\AstrBot\main.py", line 10, in <module>
    import aiohttp
ModuleNotFoundError: No module named 'aiohttp'
```

**常见原因：** Python 版本与依赖不匹配、电脑存在多个 Python 而 pip 和 python 并非同一环境、虚拟环境未激活，或缺少 C++ 编译工具导致源码包无法构建。

## 二、解决方案：Windows 免环境一键运行

Windows 一键整合包把运行时和常用依赖统一封装，不需要安装 Docker Desktop，也不用手动配置 Python、venv 或 pip。推荐按下面的顺序操作：

1. **清理旧实例**：先停止之前启动的容器或 Python 进程；若提示 6185 被占用，按实际说明释放端口，或在整合包允许的范围内改用未占用的端口。
2. **下载并完整解压**：从下方统一下载入口获取整合包，解压到纯英文、可写的目录，例如 `D:\Apps\AstrBot-Win`。不要在压缩包预览窗口中直接双击运行。
3. **双击一键启动**：运行包内的启动脚本或启动器，按需允许 Windows 防火墙的“专用网络”访问，并保持启动窗口开启。首次启动需要多等片刻。
4. **进入管理面板**：按启动窗口显示的地址打开浏览器，常见为 `http://127.0.0.1:6185`；端口以实际提示为准。随后在面板里配置模型服务、消息平台等。
5. **以后照常启动**：再次使用仍从同一个启动器进入，不依赖全局 Python，也不必重新拉取镜像。

### 使用前需要知道

- 一键包适合想先在单台 Windows 电脑上快速体验的用户；需要长期在线或多人协作时，可再评估官方部署方案。
- 本整合包属于独立整理，不是官方安装器。请只从可信入口下载，不要把 API Key、机器人 Token 发到公开 Issue 或群聊。
- 若安全软件拦截，先核对文件来源和校验信息，再按组织允许的方式处理，不建议直接关闭全部防护。
- 仍想手动部署时：Docker 路线要检查代理、DNS、镜像源和端口；Python 路线要确认版本要求，并保证 `pip` 与 `python` 来自同一个已激活的虚拟环境。

更多同类问题可查看配套的 [issues-qa.md](./issues-qa.md)。

## 三、统一下载入口

**AstrBot Windows 免 Docker 一键包：** 【替换为你的Cloudflare中转页网址】

> 入口为 Cloudflare 中转页，文件版本与使用说明以页面展示为准。
