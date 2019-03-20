# 神翼 启航战斗模拟器设计
## 此篇为随笔，最终内容可能将会有改动。

### 精灵播放动画
启航精灵动画有多个细节，虽然我感觉很多都是没有卵用而且还可能导致卡屏。
首先启航精灵动画用的是dragonbones引擎（一个横版2D动画用骨架结构好像没啥问题？）
它把精灵全身上下分成了人体部分（有时候是神奇的结构比如依卢这种……）
![骨龙结构](https://github.com/Peterseer/SEERQihang/blob/master/%E4%B8%B4%E6%97%B6%E6%96%87%E4%BB%B6%E5%A4%B9/pet_dragonbones.png)
于是启航的精灵衍生出了很多动画细节，我在这里逐步讲解一下【由于我做的精灵战斗模拟器是flash引擎，而官方用的是H5，所以动画会有很多不同，但尽量会往游戏中的效果中靠拢，不能保证完全和游戏中的一样！！！】
flash实现骨龙引擎：官方的精灵动画控制文件中有详细的部位分析
官方的精灵动画分三个文件（精灵动画图片，动画控制文件，骨架分割文件）
![两个控制文件](https://github.com/Peterseer/SEERQihang/blob/master/%E4%B8%B4%E6%97%B6%E6%96%87%E4%BB%B6%E5%A4%B9/%E4%B8%A4%E4%B8%AA%E6%96%87%E4%BB%B6.png)
以魔焰猩猩为例【当初美化包的操作项目之一】

![魔焰猩猩](https://github.com/Peterseer/SEERQihang/blob/master/%E4%B8%B4%E6%97%B6%E6%96%87%E4%BB%B6%E5%A4%B9/%E9%AD%94%E7%84%B0%E7%8C%A9%E7%8C%A9.png)
魔焰猩猩的所有部位都被分开了，官方的骨龙引擎即可将所有部位重新组合起来。

* 骨架分割文件
骨架分割文件中我们一层一层的翻，即可找到对应的裁剪名称和裁剪内容
![裁剪方式](https://github.com/Peterseer/SEERQihang/blob/master/%E4%B8%B4%E6%97%B6%E6%96%87%E4%BB%B6%E5%A4%B9/%E8%A3%81%E5%89%AA%E6%96%B9%E5%BC%8F.png)

打开Photoshop使用固定尺寸和固定坐标位置裁剪对应的部位并命名

![PS裁剪](https://github.com/Peterseer/SEERQihang/blob/master/%E4%B8%B4%E6%97%B6%E6%96%87%E4%BB%B6%E5%A4%B9/%E5%8A%A8%E7%94%BB%E4%BD%8D%E7%BD%AE.png)
全部裁剪后将所有素材放入到flash中

* 动画控制文件
由于动画过程过于复杂，我就先做了一个静止状态的精灵拼合图
在动画控制文件的skin项目栏中找到对应部位的具体x，y位置以及其变化量
![定位图](https://github.com/Peterseer/SEERQihang/blob/master/%E4%B8%B4%E6%97%B6%E6%96%87%E4%BB%B6%E5%A4%B9/%E5%AE%9A%E4%BD%8D%E9%83%A8%E4%BD%8D%E5%90%8D%E7%A7%B0.png)

逐步拼合后得到最终动画
![flash拼合](https://github.com/Peterseer/SEERQihang/blob/master/%E4%B8%B4%E6%97%B6%E6%96%87%E4%BB%B6%E5%A4%B9/flash%E6%8B%BC%E5%90%88.png)

放在游戏中查看效果
![最终效果](https://github.com/Peterseer/SEERQihang/blob/master/%E4%B8%B4%E6%97%B6%E6%96%87%E4%BB%B6%E5%A4%B9/%E6%9C%80%E7%BB%88%E6%95%88%E6%9E%9C.png)

###  目前将官方的动画文件转译至flash手工步骤实在过于繁琐，以后也期待出转译成flash的插件。Dragonbones引擎出自Egret项目，据官方说是他们自制的一款动画播放形式。反正我觉得要是想把启航精灵动画原模原样搬到flash中工程量简直太复杂了。