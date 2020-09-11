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

