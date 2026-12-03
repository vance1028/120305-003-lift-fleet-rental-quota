# 移动作业设备租赁的双表用量与借调额度

## 现场资料

fleet 列观测能力。counters 用 boot 区分累计量归零，kind 为自检、运输或作业证据。vouchers 支持 dock 现场签发和已使用量，scope 只授权所在工地。handoffs 的 sent 是实际移出，arrived 是现场接收。packages 的 reserved 是允许已经开始的使用保有的份额。

mode 的 span 为值班机实见的工况区间。回库接收和额度交回是两种来件。freeze 是本地已关闭签发的凭据，未冻结就报告当时已用不代表可以把全部余额挪走。

## 本地终端

使用 Node.js 24，所有设备、工位及订单标识均为合成数据。启动将监听回环地址的临时端口，并输出含 port 的 JSON。需要固定本地端口时使用第二个参数。多个终端可以分别启动，可从下列现场资料拆分出各自所需的数据流。

    node tools/station.mjs inputs.json
    npm test

本地通讯使用 TCP 和逐行 UTF-8 JSON。按流名读取的请求包含 op=read、stream、cursor、size。游标是从 0 开始的数组位置，页长取 1 至 100。替身回复 kind=page、stream、next、end、records。一页读取未推进其他连接，游标不是业务时间。

送入替身的指令包含 op=submit、id 和 data。终端把收到的内容写到自己的标准输出，并回 kind=receipt 及原 id。收讫仅表示消息抵达终端，业务行为及设备结果由对应来件证明。
