#Transform

## transform 属性 
* translate() 位移
* rotate() 旋转
* scale() 缩放
* skew() 斜切

## translate 位移
对象进行 2D 或者 3D 位移

语法：

```
translate():第一个参数指定 x 轴的位移【必填】，第二个参数指定 Y 轴的位移量，不填写时默认为0）
translateX(): X 轴上的位移
translateY(): Y 轴上的位移
translate3D(): 第一个参数指定 X 轴的位移，第二个参数指定 Y 轴方向的位移，第三个参数指定Z 轴的位移，3 个参数都不可省略
translateZ(): Z 轴上的位移
```

注意：

translate 设置位移量的百分比是相对元素自身宽高来计算的

例子：
当元素宽度高度不固定时 实现水平垂直居中

``` html
<head>
/*样式*/
     <style type="text/css">
      .box {
        min-height: 50vh;
        width: 50%;
        background: #091921;
        position: relative;
      }
      .item {
        padding: 50px;
        background: #BECEEB;
        position: absolute;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%)
      }
    </style>
  </head>
  <body>
  /* DOM  结构*/
    <section class = "box">
      <div class = "item">center</div>
    </section>
  </body>
```
效果：

![translate](images/translate.png)

## rotate 旋转
对象进行 2D 或者 3D 空间旋转。常与 transform-origin 使用

使用规则：
```
rotate(deg):2D 旋转
rotate3D(): 3D 旋转，前 3 个参数分别表示旋转的方向 x y z ,第四个参数表示旋转的角度
rotateX():指定 X 轴旋转角度
rotateY(): 指定 Y 轴旋转角度
rotateZ(): 指定 Z 轴旋转角度
```
注意：
1. 旋转角度必须有单位 （deg） 
2. 正值顺时针，负值逆时针

例子：
```html
/* DOM 结构 */
<section class = "box">
      <div class = "item center">origin</div>
      <div class = "item rotate">rotate</div>
      <div class = "item rotateX">rotateX</div>
      <div class = "item rotateY">rotateY</div>
      <div class = "item rotateZ">rotateZ</div>
      <div class = "item rotate3D">rotate3D</div>
    </section>
/* 样式 */
<style type="text/css">
      .box {
        min-height: 50vh;
        width: 50%;
        background: #091921;
        position: relative;
        display: flex;
        justify-content: space-between;
        align-items: center;
        flex-wrap: wrap;
      }
      .item {
        width: 100px;
        height: 100px;
        background: #BECEEB;
        text-align: center;
        line-height: 100px;
      }
      .rotateX {
        transform: rotateX(45deg);
      }
      .rotateY {
        transform: rotateY(45deg)
      }
      .rotateZ {
        transform: rotateZ(45deg)
      }
      .rotate3D {
        transform: rotate3D(0.2, 0.2, 0.2,45deg)
      }
      .rotate {
        transform: rotate(-45deg)
      }
    </style>
```
效果图

![rotate](images/ratate.png)

## scale 缩放

对想进行 2D 或者 3D 空间缩放。常与 transform-origin 使用

使用规则：
```html
scale():第一个参数指定 X 轴的缩放倍数（必须），第二个参数指定 Y 轴的缩放倍数，默认取第一个参数的值
scaleX(): 指定 X 轴的缩放倍速
scaleY(): 指定 Y  轴缩放的倍数
scale3D(): X Y Z 轴缩放的倍数，三个参数缺一不可
scaleZ(): 指定 Z 轴的缩放倍数
```
注意：
1. 参数值是分别相对于宽和高进行计算的，即使 scale 只设置了一个值，那也是分别计算的
2. 参数值大于 1 表示放大， 0 的时候元素显示不变
3. 参数为复数时，X 轴反转 ，其他不变

例子：
```html
<section class = "box">
      <div class = "item">origin</div>
      <div class = "item scale">scale</div>
      <div class = "item negScale">negScale</div>
      <div class = "item scale3D">scale3D</div>
    </section>
/* 样式 */
.scale {
        transform: scale(0.5)
      }
      .negScale {
        transform: scale(-1);
      }
      .scale3D {
        transform: scale3D(0.5, 0.5, 0.5)
      }

```
效果图：

![scale](images/scale.png)

## skew 斜切
对象进行 2D 空间的斜切，常与 transform-origin 一起使用

使用规则:
```html
skew(): 第一个参数对应 X 轴，第二个参数对应 Y 轴默认为 0
skewX(): 对应 X 轴的斜切
skew(): 对应 Y 轴的斜切
```

例子 ：

```html
<section class = "box">
      <div class = "item skew">skew</div>
    </section>
/* 样式 */
.skew {
        transform: skew(-45deg)
      }

```
![skew](images/skew.png)

## transform-origin

参数：
1. X 轴： left|center|right|lengh|%
2. Y 轴： top|center|bottom|lengh|%
3. Z 轴： length

注意：
1. transform-origin 一般用在动画效果中 和 transition 或者 animation 一起使用
2. CSS3 新增角度参数： deg|grad|rad|turn(圈)

不同浏览器上使用：
```html
transform: rotate(45deg);
-ms-transform: rotate(45deg);/* IE */
-ms-transform-origin: 0 0;  
-moz-transform: rotate(45deg);/* FireFox */
-moz-transform-origin: 0 0;  
-webkit-transform: rotate(45deg); /* Safari Opera and Chrome */ 
-webkit-transform-origin: 0 0;  
```

