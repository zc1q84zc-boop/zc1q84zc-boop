# 灵巧操作与机器人学习

我研究机器人如何从少量示范中学习动作，以及手指如何利用接触反馈，边转动物体边保持抓握。我也做双臂分拣和四足运动控制。

**[全部 20 个研究项目](https://github.com/zc1q84zc-boop/research-showcase)**　·　[B2 六场景回放](https://github.com/zc1q84zc-boop/research-showcase#b2-六场景仿真录像)　·　[离线交互演示](https://github.com/zc1q84zc-boop/research-showcase/raw/refs/heads/main/demos/december/sorting-flow.html)

## 仿真 Demo

<table>
<tr>
<td width="25%" align="center"><a href="https://github.com/zc1q84zc-boop/research-showcase/blob/main/demos/december/sharpa-handoff.mp4"><img width="100%" src="media/sharpa.gif" alt="Sharpa 软瓶转动仿真，中指和无名指交替驱动"><br><b>Sharpa</b></a><br>换指接力</td>
<td width="25%" align="center"><a href="https://github.com/zc1q84zc-boop/research-showcase/blob/main/demos/december/wuji-starts.mp4"><img width="100%" src="media/wuji.gif" alt="Wuji2 从基准侧握起点转动圆柱"><br><b>Wuji2</b></a><br>手内转瓶</td>
<td width="25%" align="center"><a href="https://github.com/zc1q84zc-boop/research-showcase/blob/main/projects/kuavo-rgbd.md"><img width="100%" src="media/kuavo.gif" alt="Kuavo 固定工位相机记录五件物料逐一取出，最后确认空箱"><br><b>Kuavo × YUBI</b></a><br>逐件复扫</td>
<td width="25%" align="center"><a href="https://github.com/zc1q84zc-boop/research-showcase/blob/main/demos/stairs_up_12.mp4"><img width="100%" src="media/b2.gif" alt="Unitree B2 在 MuJoCo 中走上 12 厘米台阶"><br><b>Unitree B2</b></a><br>楼梯行走</td>
</tr>
</table>

点击动图查看完整视频或项目说明。Sharpa 为 0.25 倍速慢放，Wuji2 为 4 倍速回放。Kuavo 动图由六次扫描组成，B2 展示一次 12 厘米台阶测试。

## 一条示范能帮到哪些动作？

我在 Wuji2 固定腕双轴夹具仿真中比较了两种条件。面对同一组任务，策略分别使用零条或一条标称仿真示范。**576 个配对场景中，成功数从 256 增至 314，总体提高 10.07 个百分点。** 负向横移多完成 31 个，正向斜移却少完成 7 个。

[![四个动作方向的成功率。两种横移和反轴旋转提高，正向斜移下降 4.86 个百分点。](media/wuji-results.png)](https://github.com/zc1q84zc-boop/research-showcase/blob/main/projects/wuji-one-demo.md)

示范也会改变试探路线。四个方向共享 144 组物理条件，统计时按组配对。详见[实验设计与对照](https://github.com/zc1q84zc-boop/research-showcase/blob/main/projects/wuji-one-demo.md)和[汇总数据](https://github.com/zc1q84zc-boop/research-showcase/blob/main/evidence/wuji-one-demo.json)。

## 从演示到测量

| 研究问题 | 观察结果 |
| --- | --- |
| [转够两圈，握姿还稳吗？](https://github.com/zc1q84zc-boop/research-showcase/blob/main/projects/wuji-starts.md) | Wuji2 六条侧握仿真轨迹中，五条转够两圈，两条同时满足倾角和接触要求。每种起点仅运行一次。 |
| [换指时，软瓶会跟着上移吗？](https://github.com/zc1q84zc-boop/research-showcase/blob/main/projects/sharpa-rotation.md) | Sharpa 两次实机试验中，27 次可测食指复位有 25 次伴随瓶标上移。单目观察尚不能确定实际位移和原因。 |
| [每次抓取后重新看一眼，有什么用？](https://github.com/zc1q84zc-boop/research-showcase/blob/main/projects/kuavo-rgbd.md) | Kuavo 在 B 台复扫剩余物料，确认箱内数量变化后再抓下一件。在固定工位、理想深度的仿真中完成 20 箱、102 件。 |
| [遥操作指令能还原指尖轨迹吗？](https://github.com/zc1q84zc-boop/research-showcase/blob/main/projects/nero-response.md) | 在 70 条成功遥操记录上，用一条支持轨迹拟合延迟和一阶响应，留出轨迹的指尖平均重建误差从 5.16 mm 降至 2.06 mm。 |

## 公开代码

[四足控制台](https://github.com/zc1q84zc-boop/b2-control-center)　·　[双 Franka 与 YUBI 仿真环境](https://github.com/zc1q84zc-boop/dual-franka-yubi-isaac-sim)　·　[UMI 杯子任务数据筛选](https://github.com/zc1q84zc-boop/umi-arena-cup-screening-methods)
