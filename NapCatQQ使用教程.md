# NapCatQQ使用教程
##  **第一步!下载NapCatQQ！**

如果你是Windows/Windows Server用户：

前往[NapCatQQ Releases](https://github.com/NapNeko/NapCatQQ/releases)并下载最新版Windows一键包[NapCat.Framework.Windows.OneKey.zip](https://github.com/NapNeko/NapCatQQ/releases/download/v4.7.78/NapCat.Framework.Windows.OneKey.zip)并解压

***
如果你是有桌面Linux用户：

请在终端中执行（注意在Linux桌面环境下开终端，不要使用ssh）
```
curl -o napcat.sh https://nclatest.znin.net/NapNeko/NapCat-Installer/main/script/install.framework.sh && sudo bash napcat.sh
```

***

如果你是无桌面Linux用户（Linux Server）：

请在终端中执行
```
curl -o napcat.sh https://github.moeyy.xyz/https://raw.githubusercontent.com/NapNeko/napcat-linux-installer/refs/heads/main/install.sh && sudo bash napcat.sh
```

***

## **第二步! 开启NapCatQQ！**

如果你是Windows/Windows Server用户：
1. 点击 NapCatInstaller.exe 等待自动化配置
2. 进去 NapCat.XXXX.Framework 目录
3. 启动 NapCatWinBootMain.exe
如果频繁提示 QQ出现损坏请安装一个插件 [LiteLoaderQQNT-Kill-Update](https://github.com/xh321/LiteLoaderQQNT-Kill-Update)

***

如果你是有桌面Linux用户(在执行安装脚本时可能会自动开启)：

执行

```
sudo .\launcher.sh(或按照安装脚本提示操作)
```

如果你是无桌面Linux用户（Linux Server）：

请在终端中执行

```
sudo .\launcher.sh(或按照安装脚本提示操作)
```

***

## **最后一步! 配置NapCatQQ！**

打开http://localhost:6099 (如在服务器上部署请把localhost更换成你的ip地址)

输入**napcat**登录NapCat的WebUI（如图）

![image](https://github.com/user-attachments/assets/ca6824ef-8d40-4908-b932-639bd68594dd)


找到_***网络配置***_（如图）
![image](https://github.com/user-attachments/assets/7b207237-c159-45cf-81f1-c0c1c4490c57)

添加一个_**`Websocket服务器`**_（配置如图所示，名称可自行更改）
![image](https://github.com/user-attachments/assets/2c285fb3-a414-4ffd-be8c-c3e9fa62c979)

(如果你是Windows服务器请在host填入127.0.0.1这个地址)


***


## 最后，启动你的简儿
如果启动之后提示连接成功，那么恭喜你，成功配置了NapCatQQ！


如果这样子来一遍之后还是不行，那么请看[NapCatQQ官方文档](https://napneko.github.io/)


