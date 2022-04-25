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

# 优化关于我们页面，新增查看包信息功能
* 入口
<div align=center><img src="https://user-images.githubusercontent.com/103997540/165010874-5ff6f0af-881d-40b1-854e-ad92d7e38266.png" width="40%" height="40%" /></div>
根据UI稿调整关于我们页面UI样式，官网字段改为获取后台官网字段，点击后外跳打开官网</div>
长按右上角弹出包信息弹窗，可点击黑色遮罩关闭包信息弹窗，包信息展示规则如下：

|  信息   | 展示规则  | 示例  |
|  ----  | ----  | ----  |
| 友盟key  | 展示末4位 | U:“1234” |
| 友盟渠道  | 直接展示 | U channel:“MDM” |
| 用户所属渠道 | 直接展示 | 用户所属渠道:“xxxxxx” |
| 渠道包渠道  | 直接展示 | 渠道包渠道:“xxxxxx” |
| 剪贴板传参渠道  | 直接展示 | 剪贴板传参渠道:“xxxxxx” |
| 账号注册时间  | 精确到秒直接展示 | 账号注册时间:“2020/02/23 15:42:42” |
| 后台版本号  | 直接展示 | 后台版本号:“xxxxx” |
| 服务端版本号  | 直接展示 | 服务端版本号:“xxxxxx” |

# 短视频新增播放错误提示
<div align=center><img src="https://user-images.githubusercontent.com/103997540/165015607-71526f97-04e4-4491-b328-9c57acac3afc.png" width="20%" height="20%" /></div>
新增短视频播放错误提示，当播放器报错时，提示如上图所示“视频播放错误/上滑看其他视频”与“重试”按钮。点击“重试”按钮，重新请求播放URL播放视频；当播放器未报错且用户非断网状态时，从视频被选中开始，10s后视频首帧画面还未播放出来，则提示如上图所示“视频加载超时/上滑看其他视频”与“重试”按钮。点击“重试”按钮，重新请求播放URL播放视频<br>
点击“重试”按钮需显示点击效果

# 绑定手机号页面提示证书与隐私政策
<div align=center><img src="https://user-images.githubusercontent.com/103997540/165017320-4a4bde76-07b8-4230-9b3b-a33de452b0d9.png" width="20%" height="20%" /></div>
点击“隐私政策”，内跳打开写死的隐私政策链接；点击“安装证书”，则弹出安装证书图片，点击关闭icon与黑色遮罩均可关闭安全证书，若后台未配置安全证书，则App端不显示“和安全证书”
<div align=center><img src="https://user-images.githubusercontent.com/103997540/165032285-7c84f480-481f-4000-8ca0-15cb4d06e8da.png" width="20%" height="20%" /></div>
安装证书为后台——公共设置——其他配置中“上传安全证书”字段配置（非必填）

# 优化开屏广告展示间隔逻辑
安卓端开屏广告新增关闭方式：上滑关闭，逻辑与1.1.0版本中此需求相同
<div align=center><img src="https://user-images.githubusercontent.com/103997540/165025767-f9c0b61f-968d-49ab-980a-6e39298c9b61.png" width="20%" height="20%" /></div>
iOS与安卓端，新增开屏广告展示间隔时间，间隔时间内，启动App不显示开屏广告。间隔时间为公共配置中配置，移动端默认值为：2分钟。计算规则为启动应用时计时，后续应用再次启动时，时间相比于前一次启动低于间隔时间，则不展示开屏广告，若高于间隔时间则展示开屏广告。每次有限使用缓存中的间隔时间，并且请求开屏广告的时候，获取最新更新时间并且更新到本地缓存，若无缓存则使用移动端默认值
间隔时间配置数据来自于后台——广告管理——开屏广告列表——编辑页面——间隔时间字段（新增，非必填）

# 优化非首页(推荐页)短视频底部评论栏
<div align=center><img src="https://user-images.githubusercontent.com/103997540/165036748-37b2c993-f01c-43d7-a038-fd8ad1e27380.png" width="40%" height="40%" /></div>
修改样式与如上图所示，点击评论框，向上弹出评论弹层。点击“@”icon，向上弹出评论弹层，并且打开“@好友”页面

# 优化意见反馈模块
## App端
### 优化意见反馈页面&收集反馈信息
<div align=center><img src="https://user-images.githubusercontent.com/103997540/165039600-a288ef6b-ec44-441b-89a3-766189849e0a.png
" width="40%" height="40%" /></div>
根据原型与UI稿优化意见反馈页面交互，反馈类型为单选，非必填。用户填写反馈后，点击“提交”按钮，显示“提交中”loading，样式为toast。超时时间8s，若提交成功则显示“提交成功”的页面，若提交失败则toast提示“反馈失败”
显示“提交中”toast提示时，点击"提交"按钮不再次将数据发送到后端（解决线上重复反馈问题）
支持用户上传图片与视频，图片格式：png、jpg、gif、webp、heic；视频格式：avi、mp4、mov、3gp。移动端不再对用户上传图片进行裁剪
* 字数过少提示
<div align=center><img src="https://user-images.githubusercontent.com/103997540/165041446-468729c1-b56d-44f8-b6b8-05161860c31d.png
" width="40%" height="40%" /></div>
若用户输入内容少于2个字符，则点击“提交”按钮时，toast提示用户：“請輸入不少於2個字符”，toast展示时长跟位置参照默认规范，若无则居中，展示1.5s
* 反馈成功
<div align=center><img src="https://user-images.githubusercontent.com/103997540/165041957-190175f5-12e7-42b6-85c4-0e0eabe634df.png
" width="40%" height="40%" /></div>
反馈成功后，页面内提示反馈成功。点击“好的”按钮返回到进入“意见反馈”页面之前的页面
* 网络诊断
<div align=center><img src="https://user-images.githubusercontent.com/103997540/165042759-d60b0113-cf73-42c5-93a9-4578ea4fc6e6.png
" width="40%" height="40%" /></div>
点击意见反馈页面右上角更多icon，显示“网络诊断”卡片，再次点击更多icon或黑色遮罩可关闭此卡片。点击“网络诊断”，则内跳打开：https://cdn.dns-detect.alicdn.com/https/doc.html
* 收集信息
移动端需将用户的操作系统&操作系统版本、应用版本、是否WIFI、设备型号、运营商上报给服务端
## 后端
### 优化反馈列表
<div align=center><img src="https://user-images.githubusercontent.com/103997540/165054547-e3c759d4-be57-4456-8bc1-c780c844fa38.png
" width="80%" height="80%" /></div>
* 筛选搜索条件</div>
问题描述（模糊搜索）、问题类型、UID、反馈时间（精确到日）、状态（待处理、已处理、已忽略）</div>
* 列表字段</div>
反馈ID、问题类型、问题描述、UID、操作系统&操作系统版本、设备型号、是否WIFI、运营商、应用版本、IP、反馈时间、处理时间、操作人、状态（待处理、已处理、已忽略）、操作（处理、忽略）</div>
用户反馈的默认状态为“待处理”，点击“处理”按钮，状态变为“已处理”，点击“忽略”按钮，状态变更为“已忽略”</div>
未处理的用户反馈操作中显示“处理、忽略”操作选项，已处理的用户反馈操作中显示“忽略”操作选项，已忽略的用户反馈操作无操作选项</div>

