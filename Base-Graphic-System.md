Welcome to the R-graphic- wiki!
#Standard plot 
1.简单的plot函数操作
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
2.标题 图例 注释等





