# 1. 原型链接
[App原型](https://n4dbft.axshare.com)<br>
[后台原型](https://nlg1mx.axshare.com)

# 2. 开发免邀请码安装功能
## 2.1. 常规落地页新增复制share_code与secret到剪贴板功能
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

## 2.2. iOS与Android端新增初次打开App时读取剪贴板并上报渠道
两端在用户初次安装并打开App时，读取剪贴板内容，若有share_code则将share_code上报服务端；同时将读取到的链接存放在本地。若未读取到share_code则不进行任何处理。后续打开App，也不再自动读取剪贴板<br>
服务端接收到App上报的share_code，判断设备号是否已注册，若已注册则返回UID，忽略share_code字段；若设备号未注册，则创建账号并绑定share_code

**异常情况**<br>
安卓端，剪贴板与渠道包中均有share_code，此时两个share_code都会保存在本地。只是优先使用渠道包share_code，忽略剪贴板share_code<br>

**备注**<br>
马甲包需修改读取剪贴板中密钥的方式，由Luther跟进<br>

# 3. 新增查看包信息功能
* 入口
<div align=center><img src="https://user-images.githubusercontent.com/103997540/165010874-5ff6f0af-881d-40b1-854e-ad92d7e38266.png" width="50%" height="50%" /></div>

长按右上角2s弹出包信息弹窗，可点击黑色遮罩关闭包信息弹窗，包信息展示规则如下：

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

# 4. 短视频新增播放错误提示
<div align=center><img src="https://user-images.githubusercontent.com/103997540/165015607-71526f97-04e4-4491-b328-9c57acac3afc.png" width="50%" height="50%" /></div>
新增短视频播放错误提示，当播放器报错时，提示如上图所示“视频播放错误/上滑看其他视频”与“重试”按钮。点击“重试”按钮，重新请求播放URL播放视频；当播放器未报错且用户非断网状态时，从视频被选中开始，10s后视频首帧画面还未播放出来，则提示如上图所示“视频加载超时/上滑看其他视频”与“重试”按钮。点击“重试”按钮，重新请求播放URL播放视频<br>
点击“重试”按钮需显示点击效果

# 5. 绑定手机号页面提示隐私政策
<div align=center><img src="https://user-images.githubusercontent.com/103997540/165657955-8dd7b875-6d77-44a2-ae92-f45503a327dc.png" width="50%" height="50%" /></div>
点击“隐私政策”，内跳打开隐私政策链接

# 6. 优化非首页(推荐页)短视频底部评论栏
<div align=center><img src="https://user-images.githubusercontent.com/103997540/165036748-37b2c993-f01c-43d7-a038-fd8ad1e27380.png" width="50%" height="50%" /></div>
修改样式与如上图所示，点击评论框，向上弹出评论弹层。点击“@”icon，向上弹出评论弹层，并且打开“@好友”页面<br>
iOS不做@好友功能

# 7. 优化意见反馈模块
## 7.1. App端
### 7.1.1. 优化意见反馈页面&收集反馈信息
<div align=center><img src="https://user-images.githubusercontent.com/103997540/165039600-a288ef6b-ec44-441b-89a3-766189849e0a.png
" width="50%" height="50%" /></div>
根据原型与UI稿优化意见反馈页面交互，反馈类型为单选，非必填。用户填写反馈后，点击“提交”按钮，显示“提交中”loading，样式为toast。若提交成功则显示“提交成功”的页面，若提交失败则toast提示“反馈失败”<br>
点击"提交"按钮后2s内再次点击不再将数据发送到后端（解决线上重复反馈问题）<br>
支持用户上传图片，图片格式：png、jpg、gif、webp、heic。移动端不再对用户上传图片进行裁剪<br>
* 字数过少提示
<div align=center><img src="https://user-images.githubusercontent.com/103997540/165041446-468729c1-b56d-44f8-b6b8-05161860c31d.png
" width="50%" height="50%" /></div>
若用户输入内容少于5个字符，则点击“提交”按钮时，toast提示用户：“請輸入不少於5個字符”，toast展示时长跟位置参照默认规范，若无则居中，展示1.5s<br>
* 反馈成功
<div align=center><img src="https://user-images.githubusercontent.com/103997540/165041957-190175f5-12e7-42b6-85c4-0e0eabe634df.png
" width="50%" height="50%" /></div>
反馈成功后，页面内提示反馈成功。点击“好的”按钮返回到进入“意见反馈”页面之前的页面<br>

* 网络诊断
<div align=center><img src="https://user-images.githubusercontent.com/103997540/165042759-d60b0113-cf73-42c5-93a9-4578ea4fc6e6.png
" width="50%" height="50%" /></div>
点击意见反馈页面右上角更多icon，显示“网络诊断”卡片，再次点击更多icon或黑色遮罩可关闭此卡片。点击“网络诊断”，则内跳打开：https://cdn.dns-detect.alicdn.com/https/doc.html

* 收集信息<br>
移动端需将用户的操作系统&操作系统版本、应用版本、是否WIFI、设备型号、运营商上报给服务端

## 7.2. 后端
### 7.2.1. 优化反馈列表
<div align=center><img src="https://user-images.githubusercontent.com/103997540/165054547-e3c759d4-be57-4456-8bc1-c780c844fa38.png
" width="100%" height="100%" /></div>

* 筛选搜索条件<br>
问题描述（模糊搜索）、问题类型、UID、反馈时间（精确到日）、状态（待处理、已处理、已忽略）<br>
* 列表字段<br>
反馈ID、问题类型、问题描述、UID、操作系统&操作系统版本、设备型号、是否WIFI、运营商、应用版本、IP、反馈时间、处理时间、操作人、状态（待处理、已处理、已忽略）、操作（处理、忽略）<br>
用户反馈的默认状态为“待处理”，点击“处理”按钮，状态变为“已处理”，点击“忽略”按钮，状态变更为“已忽略”<br>
未处理的用户反馈操作中显示“处理、忽略”操作选项，已处理的用户反馈操作中显示“忽略”操作选项，已忽略的用户反馈操作无操作选项<br>

# 8. 播放视频时显示进度条
<div align=center><img src="https://user-images.githubusercontent.com/103997540/167062794-24261167-4f94-4ead-acbb-da50b23cfaae.png
" width="50%" height="50%" /></div>

## 8.1. 视频播放时进度条
视频播放时显示进度条，推荐页跟非推荐页播放短视频，均展示进度条<br>
时长≤20s的视频不显示进度条，但播放预览视频时，即使总时长≤20s仍显示进度条<br>
进度条上剩余进度的视觉弱于已播放进度

## 8.2. 视频暂停时的进度条
视频暂停时，进度条高度与锚点放大；视频开始播放时，进度条变成默认状态

## 8.3. 拖拽进度时的进度条
拖拽进度时，进度条高度与锚点放大，同时进度条上方显示进度时间数字，格式：锚点时间/总时长<br>
拖拽后手指释放离开屏幕，拖拽进度条样式保持1.2s<br>
时间数字使用等宽字体，且固定在页面中间，不随进度条移动而移动<br>
拖拽进度条显示进度时间数字时，隐藏用户昵称、视频标题、开通会员按钮、购买金币按钮、广告标题、广告下载按钮、作品合集

* 操作热区
<div align=center><img src="https://user-images.githubusercontent.com/103997540/167062846-03e99dbe-84e1-4974-962d-a64e2f52d27c.png
" width="50%" height="50%" /></div>

操作热区为进度条上下的一段区域，具体高度由UI稿提供，在进度条操作热区内，屏幕左侧右滑不会返回上一页；屏幕右侧左滑不会打开UP主页面。左滑右滑均只会调整视频进度

* 手势
<div align=center><img src="http://image.woshipm.com/wp-files/2021/06/oG99kuf2oRgtV0pSINhv.gif
" width="50%" height="50%" /></div>
选择“拖拽”手势，手指与锚点位移比率约为1：1，手指释放时判断手指位移距离调整进度，不受手指释放时速度影响<br>
不支持点击手势

## 8.4. 视频预览进度条
预览视频进度条视觉上突出用户无法播放的进度，即总时长-可预览时长的区域<br>
预览视频进度条有2个锚点，描点1：播放锚点；锚点2：可预览时长锚点，二者样式需区分开

## 8.5. 拖拽视频预览进度条
拖拽手势只能拖动视频到可预览时长锚点处，进度时间数字中的当前播放进度不超过可预览时长<br>
拖拽进度条显示进度时间数字时，隐藏用户昵称、视频标题、开通会员按钮、购买金币按钮、广告标题、广告下载按钮、作品合集

# 9. 优化短视频手势交互
<div align=center><img src="https://user-images.githubusercontent.com/103997540/165081370-2e4502d4-d8a5-47f0-b40c-5fb92ea5bca4.png
" width="80%" height="80%" /></div>

* App<br>
App端支持上滑翻页切换下一个视频；下滑翻页切换上一个视频；推荐页左滑切换UP主页面；iOS端非推荐页短视频左侧右滑切换上一页<br>
* H5<br>
App端支持上滑翻页切换下一个视频；下滑翻页切换上一个视频

## 9.1. 视频播放页面手势
选中“**轻扫**”手势，使用手指在屏幕按下后，操控视频沿着某个方向移动。若释放时的速度和手指位移有任意一个达到阈值，视频将稳定在屏幕中并且开始播放。若释放速度和手指位移没有任何一个达到阈值，视频将回到原位置<br>
控制方式：跟手，屏幕跟随手指而移动<br>
稳定化效果：在脱离控制后，受控视频将会被吸附到屏幕中间并开始播放<br>

### 9.1.1. 阈值判断条件
阈值判断条件1：手指位移距离<br>
操作者手指移动 1.屏幕50%的距离； 2.位移阈值16pt后，根据滑动方向翻页<br>
阈值判断条件2：手指释放速度<br>
操作者手指移动，经历按下（down）、移动（move）、抬起（up）三个行为，抬起时判断手指给屏幕的速度是否达到阈值，若达到则根据滑动方向翻页<br>

* App<br>
直接采用系统组件默认参数，若不符合需求处，需进行调整

* H5<br>
由于H5相比App缺少系统组件，或无合适组件，需手动调整，采用本文档中提供的标准

## 9.2. 优化手势滑动角度
<div align=center><img src="https://user-images.githubusercontent.com/103997540/165082926-80ee51a3-5885-4351-b96a-beab3cbd9e2a.png
" width="50%" height="50%" /></div>

* App<br>
上滑时手指滑动方向只要左右偏移不超过 45° 都会被判定为上滑，角度：315°——44°，应用在上滑翻页切换下一个视频场景下<br>
下滑时手指滑动方向只要左右偏移不超过 45° 都会被判定为下滑，角度：135°——224°，应用在下滑翻页切换上一个视频场景下<br>
左滑时手指滑动方向只要上下偏移不超过 45° 都会被判定为左滑，角度：225°——314°，应用在从首页左滑切换UP主详情页<br>
右滑时手指滑动方向只要上下偏移不超过 45° 都会被判定为右滑，角度：45°——134°，暂不处理右滑手势

* H5<br>
上滑时手指滑动方向只要左右偏移不超过 45° 都会被判定为上滑，角度：315°——44°，应用在上滑翻页切换下一个视频场景下<br>
下滑时手指滑动方向只要左右偏移不超过 45° 都会被判定为下滑，角度：135°——224°，应用在下滑翻页切换上一个视频场景下<br>
左滑时手指滑动方向只要上下偏移不超过 45° 都会被判定为左滑，角度：225°——314°，暂不处理左滑手势<br>
右滑时手指滑动方向只要上下偏移不超过 45° 都会被判定为右滑，角度：45°——134°，暂不处理右滑手势

# 10. 新增免费视频提示
<div align=center><img src="https://user-images.githubusercontent.com/103997540/167522964-52ebb36e-11e3-4960-9103-5751163444d3.png
" width="50%" height="50%" /></div>
免费视频的用户昵称上方显示“免费视频”标签，点击此标签不触发任何事件

# 11. 新增网络权限判断逻辑
<div align=center><img src="https://user-images.githubusercontent.com/103997540/167523415-21544800-0587-45c7-ab45-f0540afaaf6f.png
" width="50%" height="50%" /></div>
用户开启飞行模式后，打开OnlyYou，发起请求时弹出如上图所示提示，弹窗出现后2min内不重复出现<br>
点击取消按钮与黑色背景遮罩，则隐藏此提示弹窗；点击“去设置”按钮则打开设备——设置页面

<div align=center><img src="https://user-images.githubusercontent.com/103997540/167523680-09156105-c7df-4e41-8704-2d979ecaedcb.png
" width="50%" height="50%" /></div>
应用有Wi-Fi权限且无无线数据权限，且未连接到Wifi，打开OnlyYou，发起请求时弹出如上图所示提示，弹窗出现后2min内不重复出现<br>
点击取消按钮与黑色背景遮罩，则隐藏此提示弹窗；点击“去设置”按钮则打开设备——设置——App——OnlyYou页面

<div align=center><img src="https://user-images.githubusercontent.com/103997540/167523852-bad0cf09-b0b5-40ee-9d0c-29bdd1b65437.png
" width="50%" height="50%" /></div>
应用无Wi-Fi权限且无无线数据权限，打开OnlyYou**优先唤起申请系统权限弹窗**，若用户未授权，则发起请求时弹出如上图所示提示，弹窗出现后2min内不重复出现<br>
点击取消按钮与黑色背景遮罩，则隐藏此提示弹窗；点击“去设置”按钮则打开设备——设置——App——OnlyYou页面

# 12. 预览视频播放结束后，展示开通会员&购买金币提示
<div align=center><img src="https://user-images.githubusercontent.com/103997540/167524252-b30f10e0-7135-4a1e-8f7c-161c5ae127d0.png
" width="50%" height="50%" /></div>
播放会员视频预览视频结束后，页面内背景添加黑色蒙版，隐藏开通会员提示，展示如上图所示提示。点击重试按钮，重新播放此预览视频，点击“开通会员”跳转打开开通会员页面

<div align=center><img src="https://user-images.githubusercontent.com/103997540/167524509-0c3e71e1-5b26-43da-a8af-1ab544cfa0f8.png
" width="50%" height="50%" /></div>
播放金币视频预览视频结束后，页面内背景添加黑色蒙版，隐藏开通会员提示，展示如上图所示提示<br>
点击重试按钮，重新播放此预览视频，点击“确认支付”直接支付金币，不再进行二次提示；若无可用金币，则展示无金币时的提示（逻辑、UI不变），如下图
<div align=center><img src="https://user-images.githubusercontent.com/103997540/167524709-eae1e152-853c-4477-b96b-6b229ddff64c.png
" width="50%" height="50%" /></div>