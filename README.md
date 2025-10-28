# 3X-ui 项目

<br>

## 一、3x-ui源作者项目地址（伊朗作者）：

https://github.com/MHSanaei/3x-ui



### 1.1 介绍3x-xui

**基于x-ui后续魔改版本**，和其余的x-ui魔改项目类似的是后续也更新了内核，并且支持了新的协议，支持多用户。不过3x-ui后续更新的实用功能是可以对xray核心进行修改，这点后续会讲。3x-ui在**美观程度**和**动画流畅程度**上和其余的搭建代理面板**拉开了一个维度**。




### 1.2 3x-ui的特色：

* 系统状态监控
* 在所有入口和客户端中搜索
* 深度/浅色主题
* 支持多用户和多协议
* 支持多种协议，包括VMess、VLESS、Trojan、小火舰、Dokodemo-door、Socks、HTTP、wireguard
* 支持XTLS协议，包括RPRX-Direct、Vision、REALITY
* 流量统计、流量限制、超时时间限制
* 可自定义的 Xray 配置模板
* 支持HTTPS访问面板（自建域名+SSL证书）
* 支持一键式SSL证书申请和自动续费
* 更多高级配置项目请参考面板
* 修复了API路由（用户设置将使用API创建）
* 支持通过面板中提供的不同项目更改配置。
* 支持从面板导出/导入数据库

### 1.3  更新操作(Debian/Ubuntu) 
(若没有root权限，输入代码获取管理员权限sudo -i

Debian/Ubuntu系统输入指令更更新系统及相关组件： 

apt update -y && apt install -y curl socat wget
或
sudo apt update -y && apt install -y curl socat wget  # 更新系统并安装常用网络工具

#### （拓展：突发情况时使用）
```
sudo apt update -y && apt install -y curl socat wget # 更新软件包列表，并安装常用网络工具（curl、socat、wget
```
```
sudo apt install -y ufw  # 安装防火墙管理工具 UFW（Uncomplicated Firewall）
```
```
sudo ufw allow 37702/tcp  # 允许 TCP 协议的 37702 端口通过防火墙
```
```
sudo ufw enable  # 启用防火墙（会自动保存设置）
```
```
sudo ufw status verbose  # 查看当前防火墙状态及已开放的端口
```
<br>

## 二、安装3x-ui



### 2.1 安装BBR

**安装3x-ui前记得安装bbr加速**，看这里：[BBR新版脚本以及优化](https://www.duangvps.com/archives/1778)

“Enable BBR” 是一种**优化网络性能**的操作，通常用于**加速数据传输**。

**BBR** (Bottleneck Bandwidth and Round-trip propagation time) 是**由 Google 开发**的一个拥塞控制算法，用于提高 TCP 网络传输速度，尤其在高延迟和高丢包环境下显著提升网络吞吐量。BBR 通过优化带宽和延迟的控制逻辑，使得数据传输更高效、延迟更低，因此在网络加速和 VPS 等应用中非常受欢迎。

开启 BBR 的操作步骤

在支持 BBR 的 Linux 系统，可以通过以下步骤来启用：

- 检查内核版本：BBR 支持 Linux 内核版本 4.9 及以上。可以通过以下命令查看当前内核版本：

```
uname -r
```

- 启用 BBR：在`终端`中执行以下命令来启用 BBR：

```
echo "net.core.default_qdisc=fq" | sudo tee -a /etc/sysctl.conf

echo "net.ipv4.tcp_congestion_control=bbr" | sudo tee -a /etc/sysctl.conf

sudo sysctl -p
```

- 验证 `BBR` 是否成功启用：执行以下命令，确认 BBR 已被启用：

```
sysctl net.ipv4.tcp_available_congestion_control
```

- 输出结果应包含 `bbr`，表示 BBR 已成功启用。可以再运行以下命令进一步确认：

```
lsmod | grep bbr
```

- 如果输出包含 `tcp_bbr` 模块，则说明 BBR 已经在系统中启用。

启用 BBR 后，x-ui 项目的**网络连接稳定性和速度**通常会得到**明显提升**。



### 2.2 安装3x-ui

Linux/macOS安装脚本：

```
bash <(curl -Ls https://raw.githubusercontent.com/mhsanaei/3x-ui/master/install.sh)
```

在运行脚本以后，会提示你

`Do you want to continue with the modification y/n?`

这里的意思是**是否要进行自定义配置**，可以进行用户名和密码的自定义设置等，建议输入y进行自定义配置。

- Please set up your username: 后面输入要设置的面板用户名
- Please set up your password: 后面输入要设置的面板密码
- Please set up the panel port: 后面输入你要设置的面板端口然后就安装完成了，

以后想要在ssh连接里面进行3x-ui的设置，只需要输入x-ui然后回车就会出现3x-ui的管理面板，如下：

<img width="1378" height="714" alt="image-20251012154031174" src="https://github.com/user-attachments/assets/510099aa-a6b0-4158-9729-3b5bace4224a" />


```
[root@hcss-ecs-9fd1 local]# x-ui

The OS release is: centos



 3X-UI Panel Management Script

0. Exit Script

————————————————

1. Install
2. Update
3. Update Menu
4. Custom Version
5. Uninstall

————————————————

6. Reset Username & Password & Secret Token
7. Reset Web Base Path
8. Reset Settings
9. Change Port
10. View Current Settings

————————————————

11. Start
12. Stop
13. Restart
14. Check Status
15. Logs Management

————————————————

16. Enable Autostart
17. Disable Autostart

————————————————

18. SSL Certificate Management
19. Cloudflare SSL Certificate
20. IP Limit Management
21. Firewall Management

————————————————

22. Enable BBR 
23. Update Geo Files
24. Speedtest by Ookla



Panel state: Running

Start automatically: Yes

xray state: Running
```



Press enter to return to the main menu: 

- 输入数字9以重置端口号，1～65535（Linux端口范围）
- 输入数字6以重置用户名密码， 6. Reset Username & Password & Secret Token

接下来我们就可以结束令人头疼的ssh设置，到简单容易操作的ui界面里面进行设置。



### 2.3 x-ui网页端

在浏览器输入你vps的IP，后面加上**英文冒号**，然后跟上你设置的端口和面板后缀，按回车介入3x-ui面板：
<img width="1684" height="876" alt="image-20251012160059405" src="https://github.com/user-attachments/assets/be303205-ff2f-40a0-a6b3-77222c13357e" />





**如果你忘记了设置的端口**或者**没有/忘记修改面板地址的后缀**；我们可以先输入`x-ui`，再输入`10`，查看面板登录地址：
<img width="995" height="778" alt="image-20251012155641645" src="https://github.com/user-attachments/assets/5d359840-dc28-4eef-b9d8-8c346e8a07d6" />



最上方会**提示你此连接不安全**。在**激活 TLS 进行数据保护之前，请勿输入敏感信息**。这里不用管，后续到了配置代理的时候在选择。主界面会显示一些信息：x-ui版本/IP地址/xray版本切换/瞬时网络流量/总共用了多少流量/连接数等等，方便查看。

<br>

## 三、使用

### 3.1 简单搭建reality

在所有的FQ协议里面，我最喜欢的就是reality协议，**足够安全并且不需要自己的域名**。如果需要自己的域名那么还得申请ssl，这里我们就简单示意一下reality的搭建点击左侧的入站列表，然后点击**添加入站**

<img width="629" height="1197" alt="20251012B" src="https://github.com/user-attachments/assets/535f8980-eecb-4c6f-aa5f-40d1fb7ef353" />


很多默认配置不需要修改，需要修改的几个栏目

- 备注，这个随便写，就是节点名字。

- 协议，默认就是vless，如果搭建reality协议就选vless。

- 端口，最好是443，当然**随便一个也行**。修改为其它端口时，需确保这个端口已经允许访问。

  - 防火墙打开端口指令代码

    ```
    ufw allow 端口号
    ```

- 传输，选tcp。

- 安全，选中reality。

- 然后关于私钥和公钥，点一下下面的 Get New Cert按钮就可以随机获取私钥和公钥。然后点击右下角的添加，就完成了一个reality节点的搭建。

### 3.2 入站列表 栏目



在入站列表栏目里面，上面是显示流量和用户等信息，下方是节点信息。可以看到我们已经搭建好了一个节点，节点的类型是**vless tcp Reality这三个标签**，关于如何导出节点链接，可以点击节点前方的三个点，然后点击导出链接，然后点击复制即可。

<img width="2231" height="926" alt="20251012C" src="https://github.com/user-attachments/assets/06bd175b-d7b7-4e06-8f96-cba9af9bb9a8" />




### 3.3 客3户端：

Windows（v2rayN）：https://github.com/2dust/v2rayN

Android（v2rayNG）：https://github.com/2dust/v2rayNG

IOS（shadowrocket）：https://apps.apple.com/app/shadowrocket/id932747118

<br>

## 四、3x-ui特色

下面就是说一下为什么我要在写一篇博客介绍和x-ui类似的3x-ui项目，3x-ui有自己的xray设置，可以设置的东西很多。常规可以设置的东西如下：

<img width="1186" height="589" alt="20251012D" src="https://github.com/user-attachments/assets/f6e421ac-446e-447c-84f2-aae3fe23d27d" />


简单讲一下可以设置什么

- 屏蔽BT协议/私有IP/广告/黄色网站/测速网站
- 屏蔽连接到伊朗/中国/俄罗斯/越南的IP或者域名
- 直连伊朗/中国/俄罗斯/越南的IP或者域名
- 通过 IPv4 将流量路由到谷歌或者netflix
- 自动配置warp，流量出站将通过cloudflare的warp进行代理。
- 设置路由规则。
- 设置出站规则，这里可以配置链式代理。
- 负载均衡等。

<br>

## 五、关于ssl证书

3x-ui和其余的x-ui魔改类似，都可以很简单的申请证书，包括cloudflare自动申请证书，不过我们这里基本都是手动申请。开启面板ssl和节点开启ssl都需要证书，所以我们再讲一下如何申请证书。在ssh界面输入x-ui，弹出的列表里面，找到SSL Certificate Management对应的编号，我这个版本是16，那就输入16，然后回车。

- get ssl 代表申请证书。
- revoke 是撤销
- Force Renew 定时任务续签我们输入1，然后回车。提示Please enter your domain name: 后面输入你的域名提示please choose which port do you use,default will be 80 port:直接默认回车然后等待证书申请完成完成后会输出一些信息，包括如下
- Your cert is in:
- Your cert key is in:
- The intermediate CA cert is in:
- And the full chain certs is there:其中我们需要注意的是Your cert is in和Your cert key is in。Your cert is in:后面显示的内容是你的证书，Your cert key is in: 后面的显示内容是你的密钥，一般后面的有效内容会高亮显示。

### 5.1 配置面板ssl

我们回到面板，点击面板设置，在面板证书公钥文件路径里面粘贴你的公钥路径，在面板证书密钥文件路径里面填写你的私钥路径，然后在面板 url 根路径里面随便写一个路径，比如我这里写的是/panel

<img width="1684" height="303" alt="20251012E" src="https://github.com/user-attachments/assets/f1972091-e984-4916-bb23-ff27aa3cb5de" />


然后点击上方的保存，然后点击重启面板。后续我们会发现通过IP直接访问进不去面板了，这很正常。现在我们需要通过https://你的域名:你设置的端口/你设置的路径 进入，这样可以有效提高面板的安全性。

### 5.3 节点配置ssl

接下来就很简单了，假如说我们需要一个带tls的节点，比如vmess+ws+tls，我们去入站列表新建一个配置，需要修改的是协议选择vmess，传输选择websocket，安全选择tls，然后点击下面的从面板设置证书，再点击下面的添加。就完成了一个vmess+ws+tls节点的创建。
