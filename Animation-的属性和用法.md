# Animation

## 属性
* animation-name
* animation-duration
* animation-timing-function
* animation-delay
* animation-direction
* animation-iteration-count
* animation-fill-mode
* animation-play-state

用法：
animation: animation-name animation-duration animation-timing-function animation-delay animation-direction animation-iteration-count animation-fill-mode animation-paly-state

## animation-name
该属性用于指定 @keyframes 动画的名称。定义关键帧需要使用 @keyframes 规则。样式语句中可一使用 form...to... 或者百分比来定义
 
例子：
```css
.heart {
  animation: heartbeat linear infinite;
}
@keyframes heartbeat {
0% {
transform: scale(1.1)
}
50% {
tramsform:scale(0.8)
}
100% {
transform: scale(1.1)
}
}
```
## animation-duration:
持续时间 s/ms

## animation-function
动画的速度曲线，linear ease ease-in-out ease-out ease-in step()

## animation-delay
延迟时间，常与 css  变量一起进行设置 s/ms

## animation-direction
动画进行的方向 normal正常 reverse反转 alternate交替 alternate-reverse交替反转

## animation-iteration-count:
动画重复次数（int） infinite 表示无限次

## animation-fill-mode :
定义动画的停留位置 
none
forward:当动画完成时保持最后一个属性 
backwards： 在动画显示之前，应用来时属性 
both

## animation-play-state:
paused running

## 例子
```html
<div class = "box">
  <div class = "object"></div>
</div>

<style>
body {
  background: #000;
  height: 100vh;
}

.box {
  position: relative;
  height: 100%;
  width: 100%;
  display: flex;
  justify-content: center;
}

.object {
  width: 100px;
  height:100px;
  background: #4dd5f76c;
  transform: scale(0.1);
  animation: myAnimation 5s ease-out infinite;
}

@keyframes myAnimation {
  0% {
    transform: translateY(0) scale(0.1);
    border-radius: 0px;
  }
  50% {
    transform: translateY(200px) scale(1);
    border-radius: 50px;
    background: #ffa6008f;
  }
  100% {
    transform: translateY(0) scale(0.1);
    border-radius: 100px;
    background: #ff0000;
  }
}
</style>
```
![animation](images/animation.gif)
