# 开发免邀请码安装功能
## 常规落地页新增复制share_code与secret到剪贴板功能
* 常规落地页URL情况<br>
1. https://`url`?/`appid=1`&share_code=`abcdef`
1. https://`url`?/share_code=`abcdef`
1. https://`url`

`url`为落地页域名；`appid=1`为OY前身项目区分不同App而设置的参数，appid=1、appid=12与无appid字段均不影响功能实现，可忽略appid字段；share_code=`abcdef`为邀请人的邀请码（在OY项目中也被用作渠道码）

**Android设备打开落地页**<br>
若落地页URL中包含share_code字段（1.2），则打开落地页后将落地页完整URL复制到剪贴板，触发时机：①进入落地页；②点击下载按钮<br>
若落地页URL未包含share_code字段（3），则打开落地页后不进行复制操作<br>
**iOS设备打开落地页**<br>
无论落地页URL中是否包含share_code字段，用户点击时将后台配置secret字段拼接到落地页域名上（若无secret字段则不拼接），再将完整下载链接复制到剪贴板，触发时机：①点击马甲包“复制密钥”按钮；②点击马甲包“立即下载”按钮；③点击MDM下载按钮

**备注**<br>
复制share_code与secret到剪贴板不会影响落地页的下载&跳转任务<br>
部分安卓机写入剪贴板可能需要申请权限,不针对此情况做特殊处理<br>
马甲包需修改读取剪贴板中密钥的方式，由Luther跟进

## iOS与Android端新增初次打开App时读取剪贴板并上报渠道
两端在用户初次安装并打开App时，读取剪贴板内容，若有share_code则将share_code上报服务端；同时将读取到的链接存放在本地。若未读取到share_code则不进行任何处理。后续打开App，也不再自动读取剪贴板<br>
服务端接收到App上报的share_code，判断设备号是否已注册，若已注册则返回UID，忽略share_code字段；若设备号未注册，则创建账号并绑定share_code

**异常情况**<br>
安卓端，剪贴板与渠道包中均有share_code，此时两个share_code都会保存在本地。只是优先使用渠道包share_code，忽略剪贴板share_code<br>
针对初次打开App未成功将share_code上报服务端的情况，两端每次打开App都将调接口上报share_code

**备注**<br>
马甲包需修改读取剪贴板中密钥的方式，由Luther跟进<br>