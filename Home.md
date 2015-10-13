# 营收运营项目CP制作规范 

## 01-命名规范

> 项目命名

项目以英文语义命名，中划线"-"分割。若是手机端项目则另开文件夹并加上后缀"-m"区分，例如：<br>
"qzone-10th-museum" 代表空间十周年博物馆PC项目；<br>
"qzone-10th-museum-m" 代表空间十周年博物馆手机项目。

> 文件命名

首页用"index.html"命名，根样式采用"style.css"命名，入口js采用"index.js"命名。<br>
其他文件也务必遵循英文语义命名，中划线区分。

> 类名命名

类名语义化，连词统一使用英文中划线 "-"，注意不要与下划线"_"一起使用。<br>
另外，请确保都声明能够读懂的类，并注意类型区分。<br>
例如：<br>
按钮类以"btn-"开头，如btn-open打开按钮；<br>
图标类以"icon-"开头，如icon-music音乐图标；<br>
列表以"xxx-list"命名，列表下的结构以"xxx-item"对应收归，如：

```html
<ul class="img-list">
	<li class="img-item"></li>
	<li class="img-item"></li>
	<li class="img-item"></li>
</ul>
```
如果是用作JS处理的钩子类，请加上"J-"开头，例如"J-report-btn"。<br>
其他由此类推。

> 图片命名

PC 的兼容IE6的PNG8图，请以 XXX.ie6.png 来命名（兼容ie6可以用"_"前缀作用于样式，从而实现加载不同图的区分），移动端的2倍图请用 XXX@2x.png 来命名。<br>
例如：

```css
/*
  ie6作用_background-image的图片，否则作用xxx.png。
  2倍图xxx@2x.png需要在媒体查询到高清屏时调用，可以使用生成工具CssGaga或其他Gulp、Grunt组件实现自动化处理。
*/
background-image:url(xxx.png);
_background-image:url(xxx.ie6.png);
@media only screen and (-webkit-min-device-pixel-ratio:1.25),
	   only screen and (min-resolution:120dpi),
	   only screen and (min-resolution:1.25dppx)
{
	background-image:url(xxx@2x.png);
}
```

> 文档署名

在各文档头请加上公司名、项目、作者等，以方便找到对应开发。<br>
例如：

```javascript
/*
 * Copy Right: Tencent ISUX（合作公司或工作室名字）
 * Project: 空间十周年-博物馆
 * Comments: 样式公共组件
 * Authur: tqtan
*/
```

## 02-目录规范

PC 和移动端分文件夹管理，移动端需要在项目加上 "-m" 区分，例如：<br>

- 移动端：http://act.qzone.qq.com/2015/qzone-10th-summary-m/index.html 
- PC 端：http://act.qzone.qq.com/2015/qzone-10th-summary/index.html 

css 文件和 js 文件可分开放在`css/`文件夹和`js/`文件夹。<br>
图片资源务必放在 `css/img/` 文件下，若是碎图（待合成 sprite 图）则放在`css/img/slice/`下。<br>
*发布前需要把碎图合成sprite图，并注意css和js文件压缩。

## 03-编码规范

> 参考模板

注意PC端含顶部导航条和底部版权结构，移动端注意meta标签的命名。
- PC 参考模板地址 http://ui.qzone.com/qz-act/2015/1_pc_framework/index.html
- H5 参考模板地址 http://ui.qzone.com/qz-act/2015/1_mobile_framework/index.html
- 更多参考实例列表 http://act.qzone.qq.com/

> PC页面需要加入以下meta头
该句加在head标签的第一行，目的是让IE浏览器默认以最高模式执行，避免有的用户IE浏览器默认以低版本执行

```html
<meta http-equiv="X-UA-Compatible" content="IE=edge"/>
```

> 确保交互可用性

- 按钮元素：PC 上的按钮元素应该有 normal, hover, active(click) 状态，移动端按钮应该有 normal, active(touch) 状态；记得按标签加上title和alt属性。

- 箭头元素：移动端翻屏箭头向上。保证点击热区足够大（44x44 px）。

- 音乐按钮：若有背景音乐，须有打开/关闭音乐按钮，并且音乐默认不播放，用户点击后才播放。

- 文字规范：文字最小不能小于 12px（ CHROME 也不支持 12px）。

> 资源处理

（1）CSS样式<br>
CSS样式文件尽量合并且压缩，注意避免合并后冲突，且样式文件都放在head标签内。<br>
<br>
（2）JS<br>
JS资源文件请放在页面底部，body结束标签前（不阻塞页面渲染）。<br>
跟CSS一样，尽量合并且混淆压缩，注意命名空间的冲突。<br>
可使用AMD或CMD规范管理依赖问题。<br>
<br>
（3）图片<br>
图片是资源大头，请务必压缩图片！有以下工具可供参考选择：
- [智图](http://zhitu.isux.us/)
- [TinyPng](https://tinypng.com/)
- [JPEGmini](http://www.jpegmini.com/)

`Retina两倍图`<br>
移动端记得使用2倍图兼容retina高清屏，安卓低端不支持高清屏采用1倍图。<br>
切图时，任何图片的宽高尺寸值请使用`偶数`（为了2倍图生成1倍图后生成雪碧图的定位兼容），不够偶数增加1px。<br>

`雪碧图合成`<br>
碎图如icon类请尽量使用雪碧图合成，个别小图不能合在雪碧图中的可以根据体积选择转换成base64格式。<br>
可选用工具合成雪碧图：
- [GOPNG](http://alloyteam.github.io/gopng/###)
- [CssSPRITE](http://www.cn.spritegen.website-performance.org/)

注意：合成雪碧图后要回归检查样式表现，雪碧图合成后元素是否溢出显示了其他元素？background-position是否覆盖了值导致错误？等等。

最佳实践是使用流程化工具[CssGAGA](http://www.99css.com/cssgaga/)、[Gulp](https://www.npmjs.com/package/gulp)、[Grunt](https://www.npmjs.com/package/grunt)等工具来完成以上所有操作，确保万无一失。<br>

PS：加载页面资源体积超过3M的话，一定要有 loading 页面，避免用户等待太久缺少提示。

## 04-兼容规范

- PC兼容：PC 需要兼容到 IE7 及 IE7以上（可降级处理），IE6 保证可用即可。
- 手机兼容：移动端需要兼顾到370px高度的效果，保证可用（IPhone4s下手机QQ带上下导航栏时的高度）。兼容各类机型的时候考虑顶部导航条的高度，必须兼容iPhone全系列手机机型。安卓的手机尺寸比较复杂，务必兼容主流手机。系统兼容 2.3 及以上。

 > 活动需有对应的pc页和手机页

- 如果是仅手机打开可查看的活动，那么要求使用pc打开时，能看到一个带二维码的pc活动页，扫二维码进入手机页面
- 如果是仅pc打开可查看的活动，那么要求手机打开时，提示手机侧不支持

## 05-分享规范

分享必须保证分享到微信，手Q，手机QQ空间的时候拉取信息正确。<br>
确保以下信息产品和设计给到： 
- 分享标题 
- 分享描述 
- 分享缩略图（120x120尺寸，用于api调用）
- 分享缩略图（250x250尺寸，用于api调用失败，放在第一个dom结点默认拉取，见下文）

有以下分享策略：

> meta属性

写好title，keywords和description无论对 SEO 还是对分享成功率都有帮助。

```html
  <title>标题</title>
  <meta name="keywords" content="XXX关键词">
  <meta itemprop="name" content="分享标题"/>
  <meta itemprop="description" name="description"  content="分享描述"/>
  <meta itemprop="image" content="图片url" />
```

> 引入分享组件

我们提供写好的分享组件，可以分享到微信、QQ、空间。<br>
地址：[http://qzonestyle.gtimg.cn/qzone/qzact/common/share/share.js](http://qzonestyle.gtimg.cn/qzone/qzact/common/share/share.js)

调用方法如下：
```javascript
/** 
 * 定制接口 
 * @param opts 定制内容 
 */
setShareInfo({
	title: '父爱，在你看不到的地方', // 分享标题
	summary: '父爱如山，感觉不到只因身在此山中', // 分享内容
	pic: 'http://qzonestyle.gtimg.cn/aoi/sola/20150617094556_OvfOpoRKRB.png', // 分享图片（120x120）
	url: 'http://qzs.qzone.qq.com/qzone/qzact/act/2015/father-day-m/index.html', // 分享链接

	// 微信权限验证配置信息，若不在微信传播，可忽略 
	WXconfig: { 
		swapTitleInWX: true, // 是否标题内容互换（仅朋友圈，因朋友圈内只显示标题）
		appId: appId, // 公众号的唯一标识 
		timestamp: timestamp, // 生成签名的时间戳 
		nonceStr: nonceStr, // 生成签名的随机串 
		signature: signature // 签名 
	} 
});
```

> 若调用API失败的默认分享策略

若以上分享都失败，默认在各平台都会自动拉取`title标签`的内容为分享标题。其次，缩略图会拉取第一张大于 250x250 的图片，因此以防上述措施都拉取图片失败的情况，可以把250x250缩略图放在 body 下第一个 DOM 结构上，并且隐藏掉。

例如：

```html
<div style="position: absolute; opacity: 0; z-index: -1;"><img src="250x250.png"/></div>
```

## 06-安全规范

用户可输入的文本，输出到页面时需要做xss过滤

> 对插入到html之间的用户数据

例如
```html
<body>...ESCAPE UNTRUSTED DATA BEFORE PUTTING HERE...</body>
 
 <div>...ESCAPE UNTRUSTED DATA BEFORE PUTTING HERE...</div>
```
需要进行htmlEncode的处理，具体为：
```html
& --> &amp;
< --> &lt;
> --> &gt;
" --> &quot;
' --> &#x27;     
/ --> &#x2F;  
```
> 对插入到html元素的属性的用户数据

- 一定要用双引号把属性的值括起来，例如
```html
<div attr="$var"></div>
```
- 对于安全的属性，进行htmlencode即可
- 对于事件属性，例如onclick onmouseover等，需要按照情况3）的方式处理
补充：安全的html属性包括 align, alink, alt, bgcolor, border, cellpadding, cellspacing, class, color, cols, colspan, coords, dir, face, height, hspace, ismap, lang, marginheight, marginwidth, multiple, nohref, noresize, noshade, nowrap, ref, rel, rev, rows, rowspan, scrolling, shape, span, summary, tabindex, title, usemap, valign, value, vlink, vspace, width

>对插入到javascript上下文的用户数据，需要

- 将用户数据用引号括起来，例如 var a = "$var" 或者 var a = '$var';
- 对用户数据进行javascriptEncode，需要处理的字符包括

```html
" --> \"
' --> \'
\n --> \\n
\r --> \\r
\ --> \\     
/ --> \/  
```

## 07-沟通及管理规范

> 正确的工作流程

- 外包审核人每天总结产品、设计、代码的修改意见，整理成当天的修改文档，例如"鬼吹灯0912修改意见.doc"<br>

- 外包制作人每天根据修改意见修改，并反馈修改文件包，例如"鬼吹灯0912修改结果.zip"

> 规范传达

- 书面传达：规范尽量可视化，看上去比较简洁、清晰、让人轻松的展示形式

- 书面+口头：在书面传达的基础上，口头再和外包负责人强调(比较重要的规范，电话的形式)

- 沟通中强调：审核的时候，具体到外包个人强调(死办法吧，不过也是最直接的)

*务必在开工之前外包团队了解此规范，不懂先咨询清楚。

> 时间管理

- 要分时间段审核内容，例如每天有三个时间段，具体跟外包方开工前制定；

- 产品提出的意见需要如非核心逻辑问题当天结束前收集起来，一次反馈，一天出一次修改意见及结果反馈；

- 任何事情处理好优先级，例如先留意核心功能，再处理UI的问题。

> 关于沟通

务必外包制作方和外包管理人互相拿到联系方式，关键时候电话联系！若规范和制作不到位，请直接口头强调。

- 外包审核人不参与代码修改。可能小问题很快可以解决，但是对于之后的代码包同步会出现问题，而且也会有问题再现的可能性

- 相互理解，并能接受实现不足的批评意见;

- 反馈问题以文档记录+问题截图+必要视频重现的形式最好，理解不到位的地方马上电话沟通，避免理解不对称造成返工。
