a.out接受四个参数CMD_OP, arg1, arg2, arg3

##第一个参数是CMD_OP

目前有两个合法值:PMU_CMD和AET_CMD 分别操作PMU以及AET相关操作

###选择PMU_CMD时

* arg1表示监控的cpu id

* arg2表示开启或者关闭pmu

* arg3表示是否清空pmu寄存器

###选择AET_CMD时

arg1是AET_CMD_OP，arg2，arg3是对应的参数

AET_CMD_OP支持下面几个操作
* OPEN（开启或者关闭监控，默认是关闭）
* SET_TRACK（设置两种监控方式，一是监控PTE，二是从L4开始监控（未实现）
* 三是统计shadow page fault个数，默认将是l1监控）

例：

开始pmu计数
```
./a.out 1 1 1 0
```
（第二个1表示监控的cpu，第三个1表示开启监控）
关闭pmu计数
```
./a.out 1 1 2 1
```
（第二个1表示监控的cpu，第三个1表示关闭监控，第四个1表示清空计数器值）
获取page_fault数目
```
./a.out 2 1 1 2
```
打开aet监控
```
./a.out 2 1 1 0
```
(最后一个参数如果是开启的话指的跟踪方式0是l1跟踪，1是l4跟踪，2只是统计sh_page_fault次数，如果是关闭的话track会恢复到默认的l1跟踪）

关闭aet监控
```
./a.out 2 1 0 0
```

