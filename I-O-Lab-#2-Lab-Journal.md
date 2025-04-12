# In this journal, explain how each test might help troubleshoot system performance.
## Iotop: 
Iotop can help troubleshoot system performance because it shows what processes are utilizing the most of your IO. The top two lines of the output of iotop show whether the computer can’t keep up with what’s being asked of it. Using iotop can help you figure out why you’re having a performance problem on a computer. An administrator can also see which users are utilizing the IO the most on a server. </br>

## Iostat: 
Iostat is used to monitor the Input/Output statistics for different devices/partitions. It monitors by observing the time the devices are active versus their average transfer rates. This can help you troubleshoot system performance by showing where you might be having a large amount of input/output activity and that could help you narrow down where your system performance issue is coming from. </br>

## Ioping: 
Ioping is used to show Input/Output latency. It works similar to pinging a network. You could use this to troubleshoot system performance because high latency results could indicate that you have a bottleneck in your system and help you determine if the issue is slow disk access. You could also ping different devices/drives and see if your latency results are different. This also helps you narrow down WHERE your system performance issues are coming from. </br>

