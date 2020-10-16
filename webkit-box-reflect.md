# -webkit-box-reflect

实现倒影
## 属性
1. direction： above below left right 
2. offset:可以是数值也可以是百分比
3. mask-box-image：设置倒影的遮罩。url|linear-gradient 线性渐变创建遮罩图像

```html
 <div class = "box">
   <div class = "object-reflect"></div>
 </div>
  <style>
   .object-reflect {
    width: 100px;
    height:100px;
    background: #4dd5f76c;
    -webkit-box-reflect: below 4px linear-gradient(transparent, rgba(0, 0, 0, 0.6));
  }

  </style>
```
![-webkit-box-reflect](images/box-reflect.png)

