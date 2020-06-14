# 初步使用步骤:
1. 在default authenticator 新建 user 'dh', 所属 group 'Monitor'
2. 部署 domainhealth.war 到 AdminServer。
(也可以部署到任何server 实例, 但需要先修改 war 文件里面 web.xml 的参数 dh_mode_central 为 false)

* 无需其它配置,它收集JVMRuntime, ThreadPoolRuntime, EJB, Webapp, JMS destination (queue/topic) 等 Mbean 的数据保存到文件.
目录: <domain_home>/logs/domainhealth 
数据采集间隔120s. (web.xml 里面参数 dh_query_interval_secs )
* 可以访问 web 界面 http://<AdminServerIP:Port/domainhealth 查看数据. 
web界面通过REST调用获得json格式数据并进行展示。
rest 数据接口还需改造以可以被其它性能监视工具如 zabbix, prometheus 使用。
可通过 fildder4 (https://www.telerik.com/download/fiddler/fiddler4) 记录 http 报文并查看 rest 请求和响应数据。