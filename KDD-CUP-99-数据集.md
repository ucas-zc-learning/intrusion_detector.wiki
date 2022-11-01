**KDD**是数据挖掘与知识发现（Data Mining and Knowledge Discovery）的简称，**KDD CUP**是由ACM（Association for Computing Machiner）的 SIGKDD（Special Interest Group on Knowledge Discovery and Data Mining）组织的年度竞赛。   
**KDD CUP 99 数据集**就是KDD竞赛在1999年举行时采用的数据集。下载链接：http://kdd.ics.uci.edu/databases/kddcup99/kddcup99.html  
1998年美国国防部高级规划署（DARPA）在MIT林肯实验室进行了一项入侵检测评估项目。林肯实验室建立了模拟美国空军局域网的一个网络环境，收集了9周时间的TCPdump(*)网络连接和系统审计数据，仿真各种用户类型、各种不同的网络流量和攻击手段，使它就像一个真实的网络环境。这些TCPdump采集的原始数据被分为两个部分：7周时间的训练数据大概包含5,000,000多个网络连接记录，剩下的2周时间的测试数据大概包含2,000,000个网络连接记录。  
一个网络连接定义为在某个时间内从开始到结束的TCP数据包序列，并且在这段时间内，数据在预定义的协议下（如TCP、UDP）从源IP地址到目的IP地址的传递。每个网络连接被标记为正常（normal）或异常（attack），**异常类型被细分为4大类共39种攻击类型**，其中**22种攻击类型出现在训练集**中，另有**17种未知攻击类型出现在测试集中**。  
**4种异常类型**分别：  
```
-> DOS拒绝服务攻击，例如ping-of-death, syn flood, smurf等；  
-> R2L来自远程主机的未授权访问，例如guessing password；  
-> U2R未授权的本地超级用户特权访问，例如buffer overflow attacks；  
-> PROBING端口监视或扫描，例如port-scan, ping-sweep等。  
```
随后来自哥伦比亚大学的Sal Stolfo教授和来自北卡罗莱纳州立大学的Wenke Lee教授采用数据挖掘等技术对以上的数据集进行特征分析和数据预处理，形成了一个新的数据集。该数据集用于1999年举行的KDD CUP竞赛中，成为著名的KDD99数据集。  
KDD99数据集中每个连接用41个特征来描述：  
```
2, tcp, smtp, SF, 1684, 363, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 1, 0.00, 0.00, 0.00, 0.00, 1.00, 
0.00, 0.00, 104, 66, 0.63, 0.03, 0.01, 0.00, 0.00, 0.00, 0.00, 0.00, normal.
```  
