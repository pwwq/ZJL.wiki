Welcome to the ZJL wiki!

百度tiny直连

```
listen_port=65080;
daemon=on;
worker_proc=0;
uid=0;

http_ip=157.255.78.51;
http_port=443;
http_del="";
http_first="[M] http://[H][U] [V]\r\nX-T5-Auth: ZjQxNDIh\r\nUser-Agent: Mozilla/5.0 (Linux; Android 10; EML-AL00 Build/HUAWEIEML-AL00; wv) AppleWebKit/537.36 (KHTML, like Gecko) Version/4.0 Chrome/76.0.3809.89 Mobile Safari/537.36 T7/13.6 BDOS/1.0 (HarmonyOS 2.2.0) SP-engine/2.44.0 baiduboxapp/13.6.0.10 (Baidu; P1 10) NABar/1.0\r\n";

https_connect=on;
https_ip=157.255.78.51;
https_port=443;
https_del="";
https_first="[M] [H] [V]\r\nX-T5-Auth: ZjQxNDIh\r\nUser-Agent: Mozilla/5.0 (Linux; Android 10; EML-AL00 Build/HUAWEIEML-AL00; wv) AppleWebKit/537.36 (KHTML, like Gecko) Version/4.0 Chrome/76.0.3809.89 Mobile Safari/537.36 T7/13.6 BDOS/1.0 (HarmonyOS 2.2.0) SP-engine/2.44.0 baiduboxapp/13.6.0.10 (Baidu; P1 10) NABar/1.0\r\n";

dns_tcp=http; 
dns_listen_port=65053; 
dns_url="119.29.29.29";
```

百度直连模式

```
listen_port=65080;
worker_proc=0;
uid=3004;
daemon=on;

http_ip=157.0.148.53;
http_port=443;
http_del="Host,X-Online-Host";
http_first="[M] http://[H][U] [V]\r\nHost: [H]\r\nX-T5-Auth: 1275025872\r\nUser-Agent:baiduboxapp\r\n";
https_connect=on;

https_ip=157.0.148.53;
https_port=443;
https_del="X-Online-Host,Host";
https_first="[M] [H]/ [V]\r\n Host: [H]\r\n X-T5-Auth: 9818692\r\nUser-Agent:baiduboxapp\r\n";

dns_tcp=http;
dns_listen_port=65053;
dns_url="119.29.29.29";
```

UC直连.conf

```
listen_port=65080;
worker_proc=0;
uid=3004;
mode=wap;
daemon=on;
http_ip=101.71.140.5;
http_port=8128;
http_del="Host,X-Online-Host"; http_first="[M] http://[H][U] [V]\r\nProxy-Authorization: Basic dWMxMC4yMjcuMjUzLjU0OjFmNDdkM2VmNTNiMDM1NDQzNDUxYzdlZTc4NzNmZjM4\r\n";

https_connect=on;
https_ip=101.71.140.5;
https_port=8128;
https_del="Host,X-Online-Host";
https_first="[M] [H]/ [V]\r\nProxy-Authorization: Basic dWMxMC4yMjcuMjUzLjU0OjFmNDdkM2VmNTNiMDM1NDQzNDUxYzdlZTc4NzNmZjM4\r\n";

dns_tcp=http;
dns_listen_port=65053;
dns_url="119.29.29.29";
```
