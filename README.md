# 联锁区身份准入与清场交接

装样与维修门端、设施培训及两轮线站交班的本地资料以 JSON 保存，全部身份、系统与输入均为合成。资料服务只回放各参与方提供的事实。

需要 Python 3.11。运行 `python3 -m unittest discover -s tests -v` 核对项目资料和本地接入。运行 `python3 replay.py` 启动回放服务，默认监听 `127.0.0.1:8765`。访问 `/streams` 查看资料名称，`/streams/名称` 读取相应资料，`/timeline?through=60` 读取截至演练时刻 60 收到的事件。也可直接读取 `data/` 中的原始文件。

## 资料约定

培训站、工单台和门端各独立填报。people 中的人员号为设施内稳定编号。certifications.until 是资格失效时刻。assignments 是按工单、区域、班次列出的陪同和进场范围，starts 含端点、ends 不含。doors 是门端名录。
timeline.at 是工作台收到记录的时刻，门端 facts.observed 是门端实际记录的时刻，二者使用同一演练时钟。进场 receipt 是门端的回执编号，request 是入场办理号。门端没有回执时不能由资料流推断开门与否。维修门退出观测可直接带人员号，不需要进门办理号。班次和现场核查记录由值班系统提供。
