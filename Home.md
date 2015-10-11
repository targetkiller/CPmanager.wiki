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
其他有此类推。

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

## 02-结构规范

PC 含顶部导航条和底部版权：

- PC 参考模板地址 http://ui.qzone.com/qz-act/2015/1_pc_framework/index.html
- H5 参考模板地址 http://ui.qzone.com/qz-act/2015/1_mobile_framework/index.html

## 03-目录规范

PC 和移动端最好分文件夹管理，移动端需要在项目加上 "-m" 区分，例如：

- 移动端：http://act.qzone.qq.com/2015/qzone-10th-summary-m/index.html
- PC 端：http://act.qzone.qq.com/2015/qzone-10th-summary/index.html

css 文件和 js 文件同级，不需要压缩和合并。图片也不需要合并，图片资源放在 img/ 下，若是碎图（待合成 sprite 图）则放在img/slice下。 例如：

## 04-元素规范

- 按钮元素：PC 上的按钮元素应该有 normal, hover, active(click) 状态，移动端按钮应该有 normal, active(touch) 状态；记得加上 title 标签。

- 箭头元素：移动端翻屏箭头向上。保证点击热区足够大（44x44）。

- 音乐按钮：若有背景音乐，须有关闭背景音乐按钮，并且背景音乐默认不播放。

- 文字规范：文字最小不能小于 12px（ CHROME 也不支持 12px）。

## 05-资源规范

图片

- 尽量并且适当地使用雪碧图，小 icon 可选择雪碧图定位或者 base64 文件。

- 移动端记得使用 2 倍图兼容 retina屏。

PS：任何图片的宽高尺寸值请使用偶数（为了2倍图生成1倍图后兼容），不够则增加 1px 留白。图片资源发布前要进行压缩，同时尽量保持不失真。

加载：页面资源体积超过3M的话，请使用 loading 动画预加载。

## 06-兼容规范

- PC兼容：PC 需要兼容到 IE7 及 IE7以上（可降级处理），IE6 保证可用即可。
- H5兼容：移动端兼容到 370px 高保证可用（IPhone4s 下的 手Q 带上下导航栏时的高度），兼容各类机型的时候考虑顶部导航条的高度，必须兼容 iPhone 的手机机型。安卓的手机尺寸比较复杂，务必兼容主流手机。系统兼容 2.3 及以上。

## 07-分享规范

分享必须保证分享到微信，手Q，手机QQ空间的时候拉取信息正确。 确保以下信息产品和设计给到： 1.分享标题 2.分享描述 3.分享缩略图（250x250）

有以下分享策略：

1.meta 属性 写好title，keywords和description无论对 SEO 还是对分享成功率都有帮助。

2.手Q meta属性

手Q 自定义属性，可以在手Q上拉取信息。

```html
  <meta itemprop="name" content="分享标题"/>
  <meta itemprop="description" name="description"  content="分享描述"/>
  <meta itemprop="image" content="图片url" />
```

3.引入微信jssdk

详情请见这个链接。

4.兼容性策略

若以上分享都失败，默认在各平台都会自动拉取 <title> 的内容为分享标题，其次，缩略图会拉取第一张大于 250x250 的图片，因此以防上述措施都拉取图片失败的情况，可以把缩略图放在 body 下第一个 DOM 结构上，并且隐藏掉。

例如：

```html
<div style="position: absolute; opacity: 0; z-index: -1;"><img src=""/></div>
```

## 08-管理规范

关于规范
(1)书面传达：尽量可视化，看上去比较简洁、清晰、让人轻松的展示形式
(2)书面+口头：在书面传达的基础上，口头再和CP负责人强调(比较重要的规范，电话的形式)
(3)沟通中强调：审核的时候，具体到CP个人强调(死办法吧，不过也是最直接的)

关于时间管理
1.要分时间段审核内容，例如每天有三个时间段；
2.产品提出的意见需要如非核心逻辑问题可以每天收集起来，一次反馈；
3.任何事情处理好优先级，例如先留意核心功能，再处理UI的问题。

关于沟通
务必要拿到CP联系方式，关键时候电话联系！例如规范不到位，直接口头强调。
(1)避免帮CP做事。可能小问题你觉得很快可以解决，但是对于之后的代码包同步会出现问题，而且也会有问题再现的可能性在；
(2)适当给批评和鼓励;
(3)反馈问题以文档记录+问题截图+必要视频重现的形式最好，理解不到位的地方马上电话沟通，避免理解不对称造成返工。