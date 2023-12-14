
```bash
Usage: bkm alarm-strategy-check [OPTIONS]

  返回数据分为以下几类：
      - Basic info on strategy
      - access pull
      - access handle
      - detect pull
      - detect handle
  Basic info on strategy
      - 展示策略的基本信息，包括该策略当前的 group_key，拉取数据执行的查询语句
  access pull
      - 经过传参的 filter 过滤维度数据之后，拉取的总数据，以及其中的一条示例
  access handle
      - 对拉取的数据进行丰富和过滤，展示过滤后保留的数据记录，其中展示的示例是处理过后的数据内容
  detect pull
      - 检测数据的拉取，数据与 access 输出的相似
  detect handle
      - 检测出的异常点数量，注意的是，在 detect pull 和 detect handle 之间输出的是检测异常点过程中输出的内容
      
  
  使用例子:
      ./bkm-sage alarm-strategy-check -s=123 --from=1653056280 --until=1653056280 --filter=bk_host_id:2,bk_cloud_id=0 --max=5

Options:
  --max INTEGER  「选填」 最大显示 detect debug 数据的数量，不填默认显示 10条
  --filter TEXT  「选填」 输入过滤数据条件格式： k:v,k1:v1, 暂不支持过滤值中带有逗号的情况
  --until TEXT   「选填」 数据拉取时间范围结束点，不填默认最近五分钟，例子：1653056280
  --from TEXT    「选填」 数据拉取时间范围起始点，不填默认最近五分钟，例子：1653056040
  -s TEXT        「必填」 需要检查的策略ID  [required]
  -kube          「选填」 是否为 kubernetes 环境
  --help         Show this message and exit.
```
