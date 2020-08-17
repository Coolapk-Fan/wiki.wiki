|API站点|请求表头|
|---|---|
|<account.coolapk.com>||

|功能|API|请求方法|
|---|---|---|
|登录|<https://account.coolapk.com/auth/loginByCoolapk？submit=1&requestHash={}&login={账号}&password={密码}&captcha={验证码}&randomNumber={}>|POST|
|个人主页|<https://api.coolapk.com/v6/user/space?uid={UID}>|GET|
|关注列表|<https://api.coolapk.com/v6/user/followList?uid={UID}>|GET|
|粉丝列表|<https://api.coolapk.com/v6/user/fansList?uid={UID}>|GET|
|点赞|<https://api.coolapk.com/v6/feed/like?id={动态ID}>|POST|
|用户图文|<https://api.coolapk.com/v6/user/htmlFeedList?uid={UID}>|GET|
|信息编辑|<https://api.coolapk.com/v6/account/changeProfile>|GET|
|背景封面编辑|<http://coolapk-oss-avatar.oss-cn-hangzhou.aliyuncs.com/cover/{时间戳前1-2位}/{时间戳前3-4位}/{时间戳前5-6位}/{UID}_{秒时间戳}.jpg>|PUT|