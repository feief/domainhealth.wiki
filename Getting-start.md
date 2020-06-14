初步使用步骤:
1在default authenticator 新建 user 'dh', 所属 group 'Monitor'
2部署 domainhealth.war 到 AdminServer。
(也可以部署到任何server 实例, 但需要先修改 war 文件里面 web.xml 的参数 dh_mode_central 为 false)

无需其它配置,它收集JVMRuntime, ThreadPoolRuntime, EJB, Webapp, JMS destination (queue/topic) 等 Mbean 的数据保存到文件.
目录: <domain_home>/logs/domainhealth
可以访问 web 界面 http://<AdminServerIP:Port/domainhealth 查看数据. web界面通过REST调用获得json格式数据并进行展示。