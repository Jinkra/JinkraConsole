# JinkraConsole

让本机程序能给 Velocity 代理发命令。

## 要求

Velocity 4.4.1，Java 25 以上。

## 说明

Velocity 没有 RCON，外部程序没法给它发命令。装上它以后，把命令写成 `plugins/jinkra-console/in/随便起名.cmd`（UTF-8 文本），插件会先删掉文件，再以控制台身份执行，回复在代理日志里。

- 建议先写成 `.tmp` 再改名为 `.cmd`，免得读到写了一半的命令。
- 文件消失就表示已经被取走。代理没运行时留下的命令不会补执行。
- `slatt-kick 玩家名 原因` 会把玩家直接请出整个代理。

不开任何端口。能写这个文件夹的人就能控制代理，请管好文件夹权限。服务器部署器和网页面板 [JMSL](https://github.com/Jinkra/JMSL) 自带它。

## 安装

从 [Releases](https://github.com/Jinkra/JinkraConsole/releases) 下载 `JinkraConsole.jar`，放进代理的 `plugins` 文件夹，重启。

旧名 SlattConsole。换的时候删掉旧 jar，**不要两个一起装**。收件文件夹从 `slatt-console` 改成了 `jinkra-console`，配合它的程序要一起更新。

## 编译

需要 JDK 25 以上。把依赖放进 `libs` 文件夹：

- `velocity-4.4.1-*.jar`

```powershell
powershell -ExecutionPolicy Bypass -File build.ps1 -Jdk "JDK 所在的文件夹"
```

成品是 `dist\JinkraConsole.jar`。

## 其他插件

[JinkraLittleSkin](https://github.com/Jinkra/JinkraLittleSkin)、[JinkraTune](https://github.com/Jinkra/JinkraTune)、[JinkraTabSlim](https://github.com/Jinkra/JinkraTabSlim)、烟花秀 [JinkraFireworks](https://github.com/Jinkra/jinkra-firework)

© Made by [Jinkra](https://jinkra.slatt.cn)
