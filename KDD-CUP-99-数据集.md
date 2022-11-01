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
记录以csv格式写成，加上最后的标记（label），一共有42项，其中前41项特征分为4大类，下面按顺序解释各个特征的含义：  
**1.TCP连接基本特征（9种）**  
特征 | 特征解释 | 数据类型 | 备注 
 :-- | :-- | :-- | :-- 
duration | 连接持续时间 | 连续类型 | 以秒为单位，范围是[0, 58329]。它的定义是从TCP连接以3次握手建立算起，到FIN/ACK连接结束为止的时间；若为UDP协议类型，则将每个UDP数据包作为一条连接。数据集中出现大量的duration = 0的情况，是因为该条连接的持续时间不足1秒。
protocol_type | 协议类型 | 离散类型 | 共有3种：TCP, UDP, ICMP。
service | 目标主机的网络服务类型 | 离散类型 | 共有70种。’aol’, ‘auth’, ‘bgp’, ‘courier’, ‘csnet_ns’, ‘ctf’, ‘daytime’, ‘discard’, ‘domain’, ‘domain_u’, ‘echo’, ‘eco_i’, ‘ecr_i’, ‘efs’, ‘exec’, ‘finger’, ‘ftp’, ‘ftp_data’, ‘gopher’, ‘harvest’, ‘hostnames’, ‘http’, ‘http_2784′, ‘http_443′, ‘http_8001′, ‘imap4′, ‘IRC’, ‘iso_tsap’, ‘klogin’, ‘kshell’, ‘ldap’, ‘link’, ‘login’, ‘mtp’, ‘name’, ‘netbios_dgm’, ‘netbios_ns’, ‘netbios_ssn’, ‘netstat’, ‘nnsp’, ‘nntp’, ‘ntp_u’, ‘other’, ‘pm_dump’, ‘pop_2′, ‘pop_3′, ‘printer’, ‘private’, ‘red_i’, ‘remote_job’, ‘rje’, ‘shell’, ‘smtp’, ‘sql_net’, ‘ssh’, ‘sunrpc’, ‘supdup’, ‘systat’, ‘telnet’, ‘tftp_u’, ‘tim_i’, ‘time’, ‘urh_i’, ‘urp_i’, ‘uucp’, ‘uucp_path’, ‘vmnet’, ‘whois’, ‘X11′, ‘Z39_50′。
flag | 连接正常或错误的状态 | 离散类型 | 共11种。’OTH’, ‘REJ’, ‘RSTO’, ‘RSTOS0′, ‘RSTR’, ‘S0′, ‘S1′, ‘S2′, ‘S3′, ‘SF’, ‘SH’。它表示该连接是否按照协议要求开始或完成。例如SF表示连接正常建立并终止；S0表示只接到了SYN请求数据包，而没有后面的SYN/ACK。其中SF表示正常，其他10种都是error。
src_bytes | 从源主机到目标主机的数据的字节数 | 连续类型 | 范围是 [0, 1379963888]。
dst_bytes | 从目标主机到源主机的数据的字节数 | 连续类型 | 范围是 [0. 1309937401]。
land | 若连接来自/送达同一个主机/端口则为1，否则为0 | 离散类型| 
wrong_fragment | 错误分段的数量 | 连续类型 | 范围是 [0, 3]。
urgent | 加急包的个数 | 连续类型 | 范围是[0, 14]。

**2.TCP连接的内容特征（13种）**  
特征 | 特征解释 | 数据类型 | 备注
:-- | :-- | :-- | :-- 
hot | 访问系统敏感文件和目录的次数 | 连续类型 | 范围是 [0, 101]。例如访问系统目录，建立或执行程序等。
num_failed_logins | 登录尝试失败的次数 | 连续类型 | [0, 5]。





