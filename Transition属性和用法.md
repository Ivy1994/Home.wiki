# Transition

平滑的改变 CSS 值，一般需要 hover 等进行触发
## 属性：

* transition-property: 过度的属性值
* transition-duration: 过渡的时间
* transtion-delay: 过渡延迟的时间
* transtion-timing-function: ease|ease-in|ease-out|ease-in-out|linear|cubiz-bezir()
* transition: property duration delat timing-function

## transition-property

指定应用过渡属性的名字

```html
transition-property: all;//默认为 all,Z所有可被动画的属性都变现出过渡动画
transition-property: width, opacity;
```
## transition-duration

过渡动画所需的时间，默认为 0 不出现动画效果

```html
transition-duration: 1s;
transition-duration 10ms;
transition-duration: 1s, 2s;//可多值，用逗号隔开对应  property 的值
```
## transition-timing-function 
表示过渡动画的运动曲线
```html
transition-timing-function: ease;//默认值 慢速开始 中间变快 慢速结束
transition-timing-function : linear;//匀速
transition-timing-function: ease-in; //慢速开始
transition-timing-function: ease-out; //慢速结束
transition-timing-function：ease-in-out; //慢速开始慢速结束
```

## 例子
```html
<section>
    <div class = "trans-box">
      <div class="trans-list ease">ease</div>
      <div class="trans-list ease-in">ease-in</div>
      <div class="trans-list ease-out">ease-out</div>
      <div class="trans-list ease-in-out">ease-in-out</div>
      <div class="trans-list linear">linear</div>
    </div>
  </section>
/* 样式 */
<style>
.trans-list {
  width:8%;
  height: 64px;
  margin: 10px 0;
  background-color: #486AAA;
  color: #fff;
  text-align: center;
}
.ease {
  transition: all 4s ease;
}

.ease-in {
  transition: all 4s ease-in;
}
.ease-out {
  transition: all 4s ease-out;
}
.ease-in-out {
  transition: all 4s ease-in-out;
}
.linear {
  transition: all 4s linear;
}
.trans-box:hover .trans-list{
  margin-left: 89%;
  background-color: #BECEEB;
  color:#333;
  border-radius: 25px;
  transform: rotate(360deg);
}
</style>

```
[查看效果](http://htmlpreview.github.io/?https://github.com/Ivy1994/Home/blob/master/demo/transition.html)