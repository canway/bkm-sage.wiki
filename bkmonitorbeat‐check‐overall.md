```
Usage: ./bkm-sage bkmonitorbeat-check-overall [OPTIONS]

  bkmonitorbeat-check-overall 指令将会对现网的 bkmonitorbeat
  进行快速检测，检测内容包括进程、通信文件以及现网日志内容。

  使用例子:
      bkmonitorbeat-check-overall --conf /usr/local/gse/plugings/etc/bkmonitorbeat.conf --filter "cpu"
      此命令将会对 bkmonitorbeat 进行快速检测，并且过滤日志，只输出有 cpu 的内容

      bkmonitorbeat-check-overall --conf /usr/local/gse/plugings/etc/bkmonitorbeat.conf --filter "cpu,basereport"  --filter_type "and"
      此命令将会对 bkmonitorbeat 进行快速检测，并且过滤日志，只输出既包含"cpu"又包含"basereport"的内容。

Options:
  --count TEXT        「选填」  扫描的日志文件数量 1-7 (default 3)
  --filter_type TEXT  「选填」  过滤类型，可选值为 and、or、not、close，分别代表与 或 非 以及 关闭过滤
                      (default "or")
  --filter TEXT       「选填」  用于过滤现网 bkmonitorbeat 日志的 key，支持多个用','进行分割，严格区分大小写
                      (default "ERROR")
  --conf TEXT         「选填」  现网机器 bkmonitorbeat 配置文件路径 (default "/usr/local/gse
                      2_paas3_dev/plugins/etc/bkmonitorbeat.conf")
  --help              Show this message and exit.
```