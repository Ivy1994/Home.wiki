# Github Wiki 添加图片的方法

1. clone wiki 到本地

> git clone https://github.com/xx/xx.wiki.git


2. 创建一个 images　目录

> cd xx.wiki

> mkdir images

3. 把文件添加到图片目录

> git add -A

> git commit -m ''

> git push


4. 在 wiki 中引用文件

> ![新图片]（images/a.png）