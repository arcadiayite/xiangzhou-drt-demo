# 香洲主城区动态公交拼单演示
- index.html 为总入口；principle.html 为原理分步示意；benchmark.html 为同场景效率比较。解压后可以离线双击打开，或上传至静态网站根目录。
- 仅含公开OpenStreetMap路网与地图地名、合成订单和教学算法。没有私有客流数据、API密钥、实时订单或用户账号信息。
- 地图数据 © OpenStreetMap contributors，ODbL 1.0（https://www.openstreetmap.org/copyright），2026-12-24 UTC公开数据快照，通过Overpass API取得。道路速度按道路等级设定，未标定实时拥堵或转向限制，站点为示例定位，不代表核准上下客点。原始公开网路经方向与可达性过滤，路线上下车约束用于模拟。
- 场景依据：珠海市政府公开调研（https://www.zhuhai.gov.cn/zw/sczc/sh/wdhd/content/post_3931723.html）提及城轨珠海站、华发新城、前山、香洲公交总站等换乘节点。客流权重、订单、时刻及人数均为合成。
- 图优化是候选集合上的组合匹配，非所有未来订单的全局最优。仿真结果并非真实运营收益预测。

V2: 9 seats/vehicle. Added 6324 road geometries. Vehicle-specific colors; pickup and onboard destination markers.

V4: 常规为10辆9座车、90分钟50单的社区接驳订单，六个公开枢纽加权，约80%为0.65至3.8km接驳、约20%为3.8至6.5km接驳，起终方向按60/40模拟；仍是合成数据。全域压力保持原6辆车、60分钟50单。各算法对同一场景使用相同订单及统一12分钟候车上限；固定种子20261224。两种场景均可切换，保留原指标与地图。
