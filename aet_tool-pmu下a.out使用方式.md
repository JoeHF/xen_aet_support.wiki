a.out接受四个参数CMD_OP, arg1, arg2, arg3

##第一个参数是CMD_OP

&emsp;&emsp;目前有两个合法值:PMU_CMD和AET_CMD 分别操作PMU以及AET相关操作

###选择PMU_CMD时

&emsp;&emsp;arg1表示监控的cpu id

&emsp;&emsp;arg2表示开启或者关闭pmu

&emsp;&emsp;arg3表示是否清空pmu寄存器

###选择AET_CMD时

&emsp;&emsp;arg1表示细分的AET操作，目前接受三个参数AET_CMD_OP，arg1，arg2

&emsp;&emsp;AET_CMD_OP支持OPEN（开启或者关闭监控，默认是关闭）、SET_TRACK（设置两种监控方式，一是监控PTE，二是从L4开始监控（未实现），三是统计shadow page fault个数，默认将是l1监控）

例：

设置aet track模式为pte监控：
```
./a.out 2 2 0 0
```
设置aet track模式为l4监控
```
./a.out 2 2 1 0
```
获取page_fault数目
```
./a.out 2 2 2 0
```
打开aet监控
```
./a.out 2 1 1 0 （最后一个参数如果是开启的话指的跟踪方式0是l1跟踪，1是l4跟踪，2只是统计sh_page_fault次数，如果是关闭的话track会恢复到默认的l1跟踪）
```
关闭aet监控
```
./a.out 2 1 0 0
```

