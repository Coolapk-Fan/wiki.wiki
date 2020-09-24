> Everything is a file.
# 全局广告
## 方案一
使用非官方版

# 开屏广告
## 误触解决方案
1. 杀死酷安后台，停止下载  
2. 删除 `/sdcard/Android/data/com.coolapk.market/cache/com_qq_e_dowmload`
## 去除方案
### 临时去除
#### 方案一
我->设置->实验室->7天免开屏广告特权
### 永久去除
#### 通用
##### 方案一
使用自动跳过广告的软件
> 编者个人不太喜欢这种方法，浪费存储空间和电
#### 方案二
安装[com.adguard.android](https://github.com/AdguardTeam/AdguardForAndroid/releases)，您不需要任何配置以及执行，酷安会自行识别该软件是否存在，若存在，则自动关闭开屏广告
> 在酷安10.5.3(2009041)测试有效，其它版本未测试  
> 如果觉得几十M太大且不需要使用Adguard,完全可以自行创建包名为`com.adguard.android`的“空包”，它不需要任何内容，体积可为50k以下  
<https://coolapkwiki.js.org/tool/adguard.apk>
#### 仅已root
##### 方案一
更改hosts文件  
`/etc/hosts` 添加一行 `127.0.0.1 sdk.e.qq.com`
```bash
su -c 'echo "127.0.0.1 sdk.e.qq.com" >> /etc/hosts'
```
##### 方案二
禁用组件


# 头条广告

# 搜索广告