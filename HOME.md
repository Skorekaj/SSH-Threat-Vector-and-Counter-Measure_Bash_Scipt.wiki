### Welcome to this project that attempts to reduce the threat vector of opening SSH and password authentication wiki!
![](https://github.com/Skorekaj/SSH-Threat-Vector-and-Counter-Measure_Bash_Scipt/blob/main/Screenshot%202024-06-25%20at%2008.36.27.png?raw=true)
I wanted to understand the threat frequency for ssh and what to expect if you had to open it up with password authentication. What kind of hammering could you expect on the back of my previous project about leaving a web server port 80 open on the internet for 2 years: (https://github.com/Skorekaj/Project-IP_Location_WebApp_Php_MySQL_HTML/wiki) 

So I setup a Linux machine with all defaults and opened port 22 on my IGW and forwarded that to my newly setup linux system. Some things have changed since I made this script and some changes have to be made for it to work but below is a demo of how it works.

### Demo Video: 
https://youtu.be/cBMevRiag8w

## Further Details:
Port 22 opened 10.39 29th March 2024...
First unauthorised logon attempt: 10:59 as root.<br>
Leave port 22 open for 24 hrs...
Port 22 closed 10:39 30th March 2024.

journalctl | grep '**authentication failure;**' | wc -l => 1030 <br>
That give you the count of “first authentication failure” attempts

journalctl | grep '**authentication failures**' | wc -l => 597 <br>
That gives you the PAS 2 more authentication failures entries so we have to times this number by 2

## Results: 
In 24 hrs there was **2224** login attempts from **28** IP addresses, the majority from China. This was contradictory to my previous results in project to gather web site access (https://github.com/Skorekaj/Project-IP_Location_WebApp_Php_MySQL_HTML/wiki), where the US by far is leading the stats.

List of offenders:<br>
city='Changwon',country='South Korea',org='Korea Telecom',IP='112.185.18.150'
city='Nagoya',country='Japan',org='SoftBank Corp.',IP='126.27.67.198'
city='Zurich',country='Switzerland',org='Private Layer INC',IP='179.43.180.106'
city='Nanjing',country='China',org='Chinanet',IP='180.101.88.196'
city='Nanjing',country='China',org='Chinanet',IP='180.101.88.197'
city='Nanjing',country='China',org='Chinanet',IP='180.101.88.205'
city='Amsterdam',country='The Netherlands',org='Amarutu Technology Ltd',IP='183.81.169.238'
city='Chisinau',country='Moldova',org='Skynet Hosting Srl',IP='185.226.106.138'
city='Habikino',country='Japan',org='OPTAGE Inc.',IP='218.251.10.138'
city='Nanjing',country='China',org='Chinanet',IP='218.92.0.107'
city='Nanjing',country='China',org='Chinanet',IP='218.92.0.112'
city='Nanjing',country='China',org='Chinanet',IP='218.92.0.113'
city='Nanjing',country='China',org='Chinanet',IP='218.92.0.118'
city='Nanjing',country='China',org='Chinanet',IP='218.92.0.22'
city='Nanjing',country='China',org='Chinanet',IP='218.92.0.24'
city='Nanjing',country='China',org='Chinanet',IP='218.92.0.27'
city='Nanjing',country='China',org='Chinanet',IP='218.92.0.29'
city='Nanjing',country='China',org='Chinanet',IP='218.92.0.31'
city='Nanjing',country='China',org='Chinanet',IP='218.92.0.34'
city='Nanjing',country='China',org='Chinanet',IP='218.92.0.56'
city='Nanjing',country='China',org='Chinanet',IP='218.92.0.76'
city='Wuxi',country='China',org='Chinanet',IP='61.177.172.136'
city='Wuxi',country='China',org='Chinanet',IP='61.177.172.140'
city='Wuxi',country='China',org='Chinanet',IP='61.177.172.160'
city='Wuxi',country='China',org='Chinanet',IP='61.177.172.179'
city='Katy',country='United States',org='CCI-TEXAS',IP='64.92.26.194'
city='Tiong Guan Estate',country='Singapore',org='Alibaba US Technology Co., Ltd.',IP='8.222.139.63'
city='Chelyabinsk',country='Russia',org='JSC ER-Telecom Holding',IP='95.78.163.55' , _**Is that you Boris Grishenko from GoldenEye :):):)**_

<br>Now lets see what effect my detection and ban program i have come up with (shown below) will have in the next 24 hrs...
## Port 22 opened 11:56 30th march 2024...
The first attempted login was 11:57 30th March 2024
Port 22 closed 11:56 31th march 2024...

<br>journalctl | grep "authentication failure;" | wc -l => 31 <br>
journalctl | grep "authentication failures" | wc -l = 0 <br>
No more second or third logon attempts 

## Results: 
In 24 hrs there was now only 31 login attempts from 31 ip addresses, the majority again from China. So my detection and countermeasure program seem to have been quite effective as an attacker will have to change ip address every time they try and logon unsuccessfully and have reduced login attempts with 98.6%. 


city = 'Yangju',country = 'South Korea',org = 'Korea Telecom' ip = '121.164.71.235'<br>
city = 'New York City',country = ‘United States’,org = 'DigitalOcean LLC' ip = '170.64.224.70’<br>
city = 'Yerevan',country = ‘Armenia’,org = 'Telecom Armenia OJSC' ip = '178.160.195.113’<br>
city = 'Nanjing',country = 'China',org = 'Chinanet' ip = '180.101.88.196'<br>
city = 'Suzhou',country = 'China',org = 'ChinaNet Jiangsu Province Network' ip = '180.101.88.197’<br>
city = 'Suzhou',country = 'China',org = 'ChinaNet Jiangsu Province Network' ip = '180.101.88.205<br>
city = 'Nanjing',country = 'China',org = 'Chinanet' ip = '180.101.88.224'<br>
city = 'Hong Kong',country = 'Hong Kong',org = 'marutu Technology Ltd.' ip = '183.81.169.238<br>
city = ‘Amsterdam’,country = ‘Holland’,org = 'Alsycon B.V.' ip = '185.224.128.34<br>
city = ‘moscow’,country = ‘russia’,org = 'Infolink LLC' ip = '193.201.9.156<br>
city = ‘Paris’,country = ‘France’,org = 'Constant Moulin' ip = '193.222.96.178<br>
city = ‘Gwangju’,country = ‘South Korea’,org = 'Korea Telecom' ip = '218.149.19.39<br>
city = 'Nanjing',country = 'China',org = 'Chinanet' ip = '218.92.0.107'<br>
city = 'Nanjing',country = 'China',org = 'Chinanet' ip = '218.92.0.112'<br>
city = 'Nanjing',country = 'China',org = 'Chinanet' ip = '218.92.0.113'<br>
city = 'Nanjing',country = 'China',org = 'Chinanet' ip = '218.92.0.118'<br>
city = 'Nanjing',country = 'China',org = 'Chinanet' ip = '218.92.0.22'<br>
city = 'Nanjing',country = 'China',org = 'Chinanet' ip = '218.92.0.24'<br>
city = 'Nanjing',country = 'China',org = 'Chinanet' ip = '218.92.0.27’<br>
city = 'Nanjing',country = 'China',org = 'Chinanet' ip = '218.92.0.29'<br>
city = 'Nanjing',country = 'China',org = 'Chinanet' ip = '218.92.0.31'<br>
city = 'Nanjing',country = 'China',org = 'Chinanet' ip = '218.92.0.34<br>
city = 'Nanjing',country = 'China',org = 'Chinanet' ip = '218.92.0.56<br>
city = 'Nanjing',country = 'China',org = 'Chinanet' ip = '218.92.0.76'<br>
city = 'Wuxi',country = 'China',org = 'Chinanet' ip = '61.177.172.136'<br>
city = 'Wuxi',country = 'China',org = 'Chinanet' ip = '61.177.172.140<br>
city = 'Wuxi',country = 'China',org = 'Chinanet' ip = '61.177.172.160'<br>
city = 'Wuxi',country = 'China',org = 'Chinanet' ip = '61.177.172.179'v
city = 'Zurich',country = 'Switzerland',org = 'Private Layer INC' ip = '81.17.29.217'<br>
city = ‘Moscow’,country = ‘Russia’,org = 'FreeNet L.L.C-FZ' ip = '85.209.11.227<br>
city = ‘Roubaix’,country = ‘France’,org = 'OVH SAS' ip = '87.98.128.18 <br><br>

How did I make and implement the countermeasure? <br>
1 line and 1 Bash Script...<br>


## Countermeasure Command:
$ journalctl -f -n 1 | grep --line-buffer "Failed password for" | while read line; do ./addIPtoIpTables.sh "\"$line"\"; done<br>

This command monitors the journactl file for failed password entries. If it finds one it send the line to the bash script. The bash script checks the line for the two possible outcomes that could be returned and extract the IP address and then update the iptables, to drop the Ip address going forward.

## addIPtoIpTables.sh 
https://github.com/Skorekaj/SSH-password-Authentication-24-hrs/blob/main/addIPtoIpTables.sh