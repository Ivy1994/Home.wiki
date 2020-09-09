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


