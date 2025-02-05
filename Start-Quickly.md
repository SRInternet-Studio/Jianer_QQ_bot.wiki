# 快速开始
理论上全平台通用, 安装了 Python >= **3.9** 即可 (建议: **3.10+**)
## 部署
1. Clone 本仓库 (建议先 Fork / Use this template)

```shell
git clone https://github.com/SRInternet-Studio/Jianer_QQ_bot.git
```
2. 安装依赖  [requirements.txt](https://github.com/SRInternet-Studio/Jianer_QQ_bot/blob/main/requirements.txt)

```shell
pip install -r requirements.txt
```
国内服务器可使用清华源或者其他源，例如
```shell
pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
```
3. **配置设置**
启动设置向导
```shell
python SetupWizard.pyw
```
然后，打开 **核对并应用设置** 页面，点击 **应用** ，看到页面标题显示 “已成功保存” 即表面设置核验无问题，并已经保存。

若出现错误，请浏览下方的设置内容文本框找到报错详细信息，并根据报错提示修改您的配置。

**建议完成其中的每一个条目以确保程序能正常运行。**

> [!TIP]
> 
> Linux (没有桌面) 的用户可先在 Windows 上启动配置程序,保存配置后将根目录下的 ```appsettings.json``` ```config.json``` 和 ```prerequisites.py``` 复制到服务器即可

> [!NOTE]
> 
> 本仓库有两个分支 "main" 与 "no＿wizard" , 两个分支的更新频率可能不同。请注意在 "no＿wizard" 分支中没有设置向导，用户可以从 "main" 分支下拉取 ```wizardWindowz``` 和 ```UI``` 文件夹以及 ```SetupWizard.pyw``` ，这些是设置向导及其必要文件。设置向导的更新规则为向后兼容，因此旧版设置向导在新版中同样适用。


## 使用
1. 启动协议端

如果您是 Windows 用户，请双击 ```Lagrange.OneBot.exe```；

如果您是 Linux 用户，请在程序根目录处打开终端，运行
```shell
chmod +x ./Lagrange.OneBot
./Lagrange.OneBot
```
2. 启动主程序

在 ```SetupWizard.pyw``` 中打开 **核对并应用设置** 页面，点击 **启动吧，我的简儿！** 即可启动主程序。**注意不要关闭主程序和协议端的命令提示符窗口**

或者，您也可以在程序根目录打开终端，并执行：
```shell
python main.py
```
看到 ℹ️ INFO 成功建立连接 的日志，即表明与协议端对接成功。

ℰ𝓃𝒿ℴ𝓎 It!