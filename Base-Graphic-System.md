Welcome to the R-graphic- wiki!
#基础了解
##1.1 简单的plot函数操作
```{r}
N <- 10^2
x1 <- rnorm(N) 
x2 <- 1 + x1 + rnorm(N)

plot(0) #0是纵坐标，默认横坐标位1。

plot(0,1) #画出坐标系上(0,1)的点

plot(x1) #x1向量值作为纵坐标，默认横坐标为序号

plot(x1,x2) # x1是横坐标 x2是纵坐标

plot(x2 ~ x1) # 和上图一样 只是利用方程式的形式

methods(plot) #展示所有可能的plot的method 取决于当前空间所加载的包 

```
##1.2 标题 图例 注释等
###1.2.1 标题
```{r}
plot(x1,x2, main = "Main title", sub = "sub title" , ylab = "Y axis", xlab = "X axis")
##main 主标题 sub副标题 ylab Y轴标题 xlab X轴标题 这些参数既可以传给plot()也可以传给title()
plot(x1,x2 ,  ylab = "Y axis", xlab = "X axis")
title(main = "Main title", sub = "sub title" )
```
###1.2.2图例 
```{r}
plot(x1, type = "l", col = 1, lty = 1) 
lines(x2, col = 2, lty = 2) 
legend("bottomleft", legend = c("x1","x2"), col = 1:2, lty = 1:2)
```
图例的位置选择有"bottomleft", "bottomright", "topleft", "topright" 或者确切指出位置的坐标。

###1.2.3 注释
在图形的边缘注释  `mtext` 
常用的参数如
`line`  距离轴的距离 
`side`选择哪个边界？ x轴的顺时针顺序 由1，2，3，4表示

在图形内部注释`text`  接收具体x,y 坐标 以及文本

特殊的数学公式注释 `?plotmath`查看帮助文档及实例 结合`text`可以实现特殊数学符号的打印。

一些实例
```{r}
x1<-1:10
plot(x1, type = "l", col = 1, lty = 1) ; 
text(6,2,"some text") 
mtext(side=1,line=-1,"some text")
text(3, 8, expression(symbol("\306")))##数学符号的打印
```

## 1.3 图形类型
```{r}
par(mfrow = c(2,4))
plot(x1, type = "p", main = "points", ylab = "", xlab = "") #点
plot(x1, type = "l", main = "lines", ylab = "", xlab = "") #线
plot(x1, type = "b", main = "both", ylab = "", xlab = "") #点线结合
plot(x1, type = "o", main = "both overplot", ylab = "", xlab = "") #点嵌入在线里
plot(x1, type = "c", main = "the lines part alone of b ", ylab = "", xlab = "") #在上面图基础上挖掉点剩下的线
plot(x1, type = "h", main = "histogram", ylab = "", xlab = "") #垂直图，宽度大时就和常规barplot，hist类似了
plot(x1, type = "s", main = "stair steps", ylab = "", xlab = "")#阶梯型的
plot(x1, type = "S", main = "other steps", ylab = "", xlab = "")#感觉和上一条除头尾没太大区别
#plot(x1, type = "n", main = "none", ylab = "", xlab = "") #只画出坐标轴
```
![点击查看](http://ww1.sinaimg.cn/mw1024/69217018gw1f985c6qsyzj215o0m8gpi.jpg)

##1.4 轴
默认print函数是添加轴的，我们可以通过`axes=FALSE`移除轴，也可以直接在axis函数里操作。
```{r}
x1<-1:50
x2<- rnorm(50) 
par(mfrow=c(1,2))
plot(x1,x2,axes=FALSE) #绘制无坐标轴图1
plot(x1,x2,axes=FALSE) #绘制无坐标轴图2
axis(1,col="red",col.axis="blue",font.axis=3) #在图2基础上添加下X轴坐标（由第一个数值参数1~4控制） font.axis是字体
axis(2,col="red",col.axis="blue",font.axis=2,las=2)  #在图2基础上添加左Y轴（由第一个数值参数1~4控制）las 是确定label的位置，水平？垂直还是其他
```
![点击查看](http://ww4.sinaimg.cn/mw1024/69217018gw1f9bfan29idj218g0qodhg.jpg)
![las不同样式](https://upload.wikimedia.org/wikipedia/commons/c/c8/Rplotaxisstyle.png)

##1.5 边距
```{r}
par(mfrow=c(1,2))
par(mar = c(10,10,5,5))
plot(x1,x2)
par(mai = c(2,2,1,1))
plot(x1,x2)
```
`mar`是以line为单位，`mai`是以inch为单位。
##1.6 颜色
`col`参数改变颜色 `fg` 改变轴、外框颜色 `bg` 改变背景颜色。
R里支持的character表示的颜色如下
[Rcolor表](http://www.stat.columbia.edu/~tzheng/files/Rcolor.pdf)
R里支持的numeric表示的颜色如下
```{r}
library(Hmisc)
show.col(object=NULL)
```
```{r}
plot(x2, col = "red", 
     col.axis = "dodgerblue", 
     col.lab = "firebrick", 
     col.main = "darkgreen", 
     col.sub = "cyan4", 
     main = "Testing colors", 
     sub = "sub titles", 
     ylab = "y axis", 
     xlab = "x axis")
```
![](http://ww3.sinaimg.cn/mw1024/69217018gw1f9bj50a0nxj218g18g0v1.jpg)

我们也可以自定义一些颜色，使用`rgb`函数可以做到。

rgb(red,green,blue) 默认这三个参数范围为0~1，但也可以设置`max `,比如`max=255`。

`col2rgb()`，`col2hex()` 可以把颜色转化成对应的rgb表示和hex(十六进制）表示。

`col2grey()`，`col2gray()`则可以把颜色转化为灰色尺度。
##1.7 点
```{r}
plot(x1, type = "p", pch = 0)
plot(x1, type = "p", pch = 10)
plot(x1, type = "p", pch = 25)
plot(x1, type = "p", pch = "a")
plot(x1, type = "p", pch = "*")
plot(x1[1:26], type = "p", pch = 0:25)
plot(x1[1:26], type = "p", pch = letters)
```
这里的`pch`是控制点的形状，数值范围在0~25，可接收字符变量。既可以是单个变量，也可以是向量。
```{r}
plot(x1, pch = 0) # 绘制x1散点图 
points(x2, pch = 1, col = "red") # 在现有的图形基础上添加x2
```
##1.8线
```{r}
x1<-runif(50)
plot(x1, type = "l", lty = "blank")
plot(x1, type = "l", lty = "solid")
plot(x1, type = "l", lty = "dashed")
plot(x1, type = "l", lty = "dotted")
plot(x1, type = "l", lty = "dotdash")
plot(x1, type = "l", lty = "longdash")
plot(x1, type = "l", lty = "twodash")
```
`lty`参数改变线的形状

同`points()`一样，`lines()`可以在现有的图形里添加线。
```{r}
lines(x2, type = "l", lty = "dashed", col = "red")
```
`abline()`添加特殊线
```{r}
plot(x1, type = "l", lty = "solid")
abline(h= -3, lty = "dashed", col = "gray") ##水平 h 
abline(v = 0, lty = "dashed", col = "gray") ##垂直 v
abline(a = -3 , b = .06, lty = "dotted", col = "red") ##回归线 a截距 b斜率
```
##1.9 盒子
我们画的图都是大多数时候是封在盒子里的，但是也可以通过`bty`参数改变box type。（不过我不怎么常用）
```{r}
plot(x1, bty = "o") # the default
plot(x1, bty = "n") # no box
plot(x1, bty = "l")
plot(x1, bty = "7")
plot(x1, bty = "u")
plot(x1, bty = "c")
plot(x1, bty = "]")
```
##1.10 网格
`grid()`函数可以在现有的图上添加网格线。
```{r}
x1<-1:100
plot(x1)
grid()
abline(v=(seq(0,100,5)), col="lightgray", lty="dotted")
abline(h=(seq(0,100,5)), col="lightgray", lty="dotted")
```
**注意**，虽然`grid`函数里自带`nx` `ny` 参数可以设置网格的层数，但是无法明确分界线的位置。所以另一种替代办法是用`abline()`函数明确网格线的位置。
##1.11 箭头和连线
```{r}
arrows(x1, y1, x2, y2, col = 1,angle=30)
segments(x1, y1, x2, y2)
```
x1,y1是起始点坐标，x2,y2是终止点坐标，angle是箭**头**的角度
##1.12 多边形
```{r}
x <- c(1:9, 8:1)
y<-c(rep(5,9),rep(8,8))
polygon(x, y, col = "orange", lty = 2, lwd = 2, border = "red")
```
默认是按照逆时针顺序填充颜色？
##1.13其他图形
`calibrate`包里的`circle()`函数
`matplot()`同时画多列数据
```{r}
N <- 100
x1 <- rnorm(N)
x2 <- rnorm(N) + x1 + 1
y <- 1 + x1 + x2 + rnorm(N)
mydat <- data.frame(y,x1,x2)
matplot(mydat[,1],mydat[,2:3], pch = 1:2)
```
`curve()`可以绘制给定表达式的函数曲线图
##1.14 par() 图形参数
`？par()`可以看到完整的支持改变的图形参数。
上述一些图形代码已经展示了一部分`par()`参数。



















































