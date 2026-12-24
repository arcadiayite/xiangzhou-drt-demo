# 香洲主城区动态公交拼单演示
- index.html 总入口；principle.html 原理分步示意；benchmark.html 同场景运营效率比较。均可离线打开。
- 地图数据 © OpenStreetMap contributors，ODbL 1.0 (https://www.openstreetmap.org/copyright)；2026-12-24公开路网快照。
- V5：50个合成订单按代表站间公交OD分布抽取；两个运力场景共用OD与人数。常规12辆9座车、90分钟发单；运力紧张6辆、60分钟发单。
- 候车上限 min(15,max(6,5+1.25d)) 分钟，d为直达道路里程(km)。同场景各算法采用相同约束、同一订单序列。
