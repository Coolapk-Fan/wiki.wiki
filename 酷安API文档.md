# 索引
<details><summary>首页</summary>
<li><a href=#关注>关注</a></li>
<li><a href=#头条>头条</a></li>
<li><a href=#热榜>热榜</a></li>
<li><a href=#话题>话题</a></li>
<li><a href=#酷图>酷图</a></li>
<li><a href=#视频>视频</a></li>
<li><a href=#问题>问题</a></li>
<li><a href=#看看号>看看号</a></li>
<li><a href=#直播>直播</a></li>
<li><a href=#酷品>酷品</a></li>
</details>
<details><summary>数码</summary></details>
<details><summary>发布</summary></details>
<details><summary>应用游戏</summary></details>
<details><summary>我</summary></details>
<li><a href=#酷安Api获取方法>酷安Api获取方法</a></li>

## 头条
请求URL:`https://api.coolapk.com/v6/main/indexV8
`  
请求方法：`GET`
## 酷安Api获取方法
简单粗暴--抓包(另外一种,看酷安日志)
### 已Root抓包
将抓包软件的CA证书安装为系统证书，如已安装为用户证书：将/data/misc/user/0/cacerts-added/下的证书移至/system/etc/security/cacerts/
### 无Root抓包
使用虚拟姬安装可使用Root权限的ROM  
虚拟姬外部使用抓包软件安装用户证书，将抓包软件的CA证书从外部/data/misc/user/0/cacerts-added/
移至虚拟姬内/system/etc/security/cacerts/  
虚拟姬内部运行酷安，在外部抓取虚拟姬数据