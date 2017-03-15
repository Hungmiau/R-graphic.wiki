# Use R!Lattice

(为什么我要学lattice呢...最近看到一个openair包就是用lattice系统的。鉴于里面的图例已经很符合要求了，但是要定制化修改还是要学习啊！)

## 序言

### 1.简介
lattice是啥？
>lattice包着重于展现**多元变量**的统计图形。
基于S语言的Trellis（网格）发展起来的。

lattice的优势在哪呢？
>灵活性和系统性的兼容。自定义化，代码能简单实现。

期望从这本书里学到什么呢？
>lattice入门简单，但是要搞清楚里面不同的成分是如何互相联系构成整个图是需要练习和经验的。

“trellis” 对象
>trellis对象可以被print函数显式打印出来。
    
    tp2 <- 
    densityplot(~ gcsescore, data = Chem97, groups = score, plot.points = FALSE, 
    auto.key = list(space = "right", title = "score")) 
    plot(tp2, split = c(1, 2, 1, 2), newpage = FALSE) 
## 第一章 基础部分
### 2.一篇lattice技术概览
虽然有些东西很技术化了，新接触lattice的也可以选择适当跳过一些部分。不过大概浏览了解一下咯。

严格说来，trellis的高级函数都是通用（generic）函数，涉及到method什么的，暂时还不太清楚呢。。

    y~x|a*b
一个典型的formula形式 ~ | 很典型的formula特征 condition variables结合的符号可以用* +但是在lattice中是一样的。
