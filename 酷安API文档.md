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
<details><summary>数码</summary></details>
<li><a href=#酷安Api获取方法>酷安Api获取方法</a></li>

## 头条
请求URL:`https://api.coolapk.com/v6/main/indexV8
`  
请求方法：`GET`
## 酷安Api获取方法
简单粗暴--抓包
### 已Root抓包
将抓包软件的CA证书安装为系统证书，如已安装为用户证书：将/data/misc/user/0/cacerts-added/下的证书移至/system/etc/security/cacerts/
### 无Root抓包
使用虚拟姬安装可使用Root权限的ROM  
虚拟姬外部使用抓包软件安装用户证书，将抓包软件的CA证书从外部/data/misc/user/0/cacerts-added/
移至虚拟姬内/system/etc/security/cacerts/  
虚拟姬内部运行酷安，在外部抓取虚拟姬数据
|功能|API|请求方法|请求头|请求主体|响应头|应答主体|
|---|---|---|---|---|---|---|
|登录|<https://account.coolapk.com/auth/loginByCoolapk?submit=1&requestHash={}&login={账号}&password={密码}&captcha={验证码}&randomNumber={}>|POST|||||
|个人主页|<https://api.coolapk.com/v6/user/space?uid={UID}>|GET|||||
|关注列表|<https://api.coolapk.com/v6/user/followList?uid={UID}>|GET|||||
|粉丝列表|<https://api.coolapk.com/v6/user/fansList?uid={UID}>|GET|||||
|发贴|<https://api.coolapk.com/v6/feed/createFeed?message={内容}&type=feed&is_html_article=0&pic=&status=1&location=&long_location=&latitude=0.0&longitude=0.0&media_url=&media_type=0&media_pic=&message_title=&message_brief=&extra_title=&extra_url=&extra_key=&extra_pic=&extra_info=&message_cover=&disallow_repost=0&is_anonymous={是否匿名}&is_editInDyh=0&forwardid=&fid=&dyhId={看看号ID}&targetType=&productId=&province=&city_code=&province=&city_code=&targetId=&location_city=&location_country=&disallow_reply=0&vote_score=0&replyWithForward=0&media_info=&insert_product_media=0>|POST|User-Agent: {UA}<br>X-Requested-With: XMLHttpRequest<br>X-Sdk-Int: 22<br>X-Sdk-Locale: zh-CN<br>X-App-Id: com.coolapk.market<br>X-App-Token: {酷安Token}<br>X-App-Version: {酷安版本}<br>X-App-Code: {酷安内部版本号}<br>X-Api-Version: {酷安大版本}<br>X-App-Device: {}<br>X-Dark-Mode: 0<br>Content-Type: application/x-www-form-urlencoded<br>Content-Length: {主体字符串长度}<br>Host: api.coolapk.com<br>Connection: Keep-Alive<br>Accept-Encoding: gzip<br>Cookie: uid={UID}; username={UserName}; token={Token}||||
|赞|点赞 <https://api.coolapk.com/v6/feed/like?id={动态ID}><br>取消点赞 <https://api.coolapk.com/v6/feed/unlike?id={动态ID}>|POST|User-Agent: {UA}<br>X-Requested-With: XMLHttpRequest<br>X-Sdk-Int: 22<br>X-Sdk-Locale: zh-CN<br>X-App-Id: com.coolapk.market<br>X-App-Token: {酷安Token}<br>X-App-Version: {酷安版本}<br>X-App-Code: {酷安内部版本号}<br>X-Api-Version: {酷安大版本}<br>X-App-Device: {设备ID}<br>X-Dark-Mode: 0<br>Content-Length: 0<br>Host: api.coolapk.com<br>Connection: Keep-Alive<br>Accept-Encoding: gzip<br>Cookie: uid={UID}; username={UserName}; token={Token}|||{<br>"data": {<br>"count": 赞数,<br>"recentLikeList": [<br>"点赞者用户名",<br>"..."<br>]<br>}}|
|评论|<https://api.coolapk.com/v6/feed/reply?id={动态id}&type=feed>|POST|User-Agent: {UA}<br>X-Requested-With: XMLHttpRequest<br>X-Sdk-Int: 22<br>X-Sdk-Locale: zh-CN<br>X-App-Id: com.coolapk.market<br>X-App-Token: {酷安Token}<br>X-App-Version: {酷安版本}<br>X-App-Code: {酷安内部版本号}<br>X-Api-Version: {酷安大版本}<br>X-App-Device: {设备ID}<br>X-Dark-Mode: 0<br>Content-Type: multipart/form-data; boundary={boundary}<br>Content-Length: {主体字符串长度}<br>Host: api.coolapk.com<br>Connection: Keep-Alive<br>Accept-Encoding: gzip<br>Cookie: uid={UID}; username={UserName}; token={Token}<br>|--{boundary}<br>Content-Disposition: form-data; name="message"<br>Content-Length: {评论内容字符串长度}<br><br>评论内容<br>--{boundary}--|||
|用户图文|<https://api.coolapk.com/v6/user/htmlFeedList?uid={UID}>|GET|||||
|信息编辑|<https://api.coolapk.com/v6/account/changeProfile>|GET|||||
|背景封面编辑|<http://coolapk-oss-avatar.oss-cn-hangzhou.aliyuncs.com/cover/{时间戳前1-2位}/{时间戳前3-4位}/{时间戳前5-6位}/{UID}_{秒时间戳}.jpg>|PUT|||||
|检查更新|<https:/api.coolapk.com/v6/apk/checkUpdate?coolmarket_beta={0,1}>|POST|User-Agent: {UA}<br>X-Requested-With: XMLHttpRequest<br>X-Sdk-Int: 22<br>X-Sdk-Locale: zh-CN<br>X-App-Id: com.coolapk.market<br>X-App-Token: {酷安Token}<br>X-App-Version: {酷安版本}<br>X-App-Code: {酷安内部版本号}<br>X-Api-Version: {酷安大版本}<br>X-App-Device: {设备ID}<br>X-Dark-Mode: 0<br>Content-Type: multipart/form-data; boundary={boundary}<br>Content-Length: {主体字符串长度}<br>Host: api.coolapk.com<br>Connection: Keep-Alive<br>Accept-Encoding: gzip<br>Cookie: uid={UID}; username={UserName}; token={Token}<br>||||