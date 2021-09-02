> Everything is a file.

# 看视频广告，奖励一天免广告！（官方钦定方法）

# 全局广告
## 方案一
使用非官方版

# 开屏广告
## 误触解决方案
1. 杀死酷安后台，停止下载  
2. 删除 `/storage/emulated/0/Android/data/com.coolapk.market/cache/com_qq_e_dowmload`
## 去除方案
### 临时去除
#### 方案一
我->设置->实验室->7天免开屏广告特权
### 永久去除
#### 通用
##### 方案一
使用其它自动跳过广告的软件
> 编者个人不太喜欢这种方法，浪费存储空间和电
#### 方案二
安装以下任一软件，您不需要任何配置以及执行，酷安会自行识别该软件是否存在，若存在，则自动关闭开屏广告
```
com.wpengapp.lightstart           轻启动 - 提升APP启动速度(自动跳过)
me.angeldevil.autoskip            自动跳过- 跳过开屏广告  
me.hisn.adskip                    Ad skip - 开屏广告自动跳过
com.dahuo.sunflower.assistant     八戒助手- 自动点击  
com.ypp.adskip                    ADSkip  
com.microfield.startUp            Auto tool - 跳过广告，自动点击  
com.lgh.advertising.going         即达-自动化点击  
com.lgh.accessibilitytool         AT助手(skip广告.音量键切歌.护眼.双击锁屏.防撤回)
com.su.magiclaunch                Magic启动Alpha - 优雅跳过广告
dc.xyn.fv                         自动卓(自动操作+跳过广告)
com.skip.ads                      SkipAd-跳过广告AD（免无障碍）
com.ext.star.wars                 大圣净化 - 全方位去应用广告
com.dahuo.sunflower.xad           唐僧藏经
me.app.xad                        一指禅- 自动关掉启动广告
com.adguard.android               广告护卫:Adguard
```
> 在酷安10.5.3(2009041)测试有效，其它版本未测试   
<https://coolapkwiki.js.org/tool/adguard.apk>  
> 于11.0-beta3 (2012021)失效
#### 仅已root
##### 方案一
禁用组件
```
com.qq.e.ads.ADActivity
com.qq.e.ads.LandscpeADActivity
com.qq.e.ads.PortraitADActivity
com.qq.e.ads.RewardvideoLandscpeADActivity
com.qq.e.ads.RewardvideoPortraitADActivity
com.qq.e.comm.DownloadService
```
##### 方案二
更改hosts文件  
`/etc/hosts` 添加一行 `127.0.0.1 sdk.e.qq.com`
```bash
su -c 'echo "127.0.0.1 sdk.e.qq.com" >> /etc/hosts'
```

# 头条广告

# 搜索广告