# 火箭猫擂台白模 · 动捕数据参考

[当前 Blender 工程](./Tudou_HindLegs_05.blend)使用 [InHAC-2PB 双人拳击动捕](https://github.com/hubertshum/InHAC-Interaction-Based-Human-Activity-Comparison)的第 32 段。动作类别为 **D2.2「A 进攻，B 闪避后反击」**。两名拳手在同一次交手中被同步记录。

| 故事角色 | 原始 BVH 文件 | 本段动作 |
| --- | --- | --- |
| 红方 · 土豆 | [32_C0.bvh](https://github.com/hubertshum/InHAC-Interaction-Based-Human-Activity-Comparison/blob/0df1d5635e0d2aabe6d0d3ce4c06bd6aaa44d242/dataset/2PB/D2.2%20A%20attacks,%20B%20avoids%20and%20counter-attacks/32_C0.bvh) | 先出拳 |
| 蓝方 · 镜像 | [32_C1.bvh](https://github.com/hubertshum/InHAC-Interaction-Based-Human-Activity-Comparison/blob/0df1d5635e0d2aabe6d0d3ce4c06bd6aaa44d242/dataset/2PB/D2.2%20A%20attacks,%20B%20avoids%20and%20counter-attacks/32_C1.bvh) | 闪避后还拳 |

**对照方法**　将两份 BVH 的首帧都对齐到 Blender 第 1 帧，以 60 fps 播放第 1–99 帧（约 1.65 秒）。对照转肩、换重心和还拳时机时，两份数据要一起播放，保留两名拳手的相对位置。

**猫模型的调整**　工程保留了双方出拳与闪避的时序。为适配猫的短前肢和抬起的后脚跟，调整了双方站位与拳套间距。当前后腿版本略微抬高髋部，重新分配膝与跗关节的弯曲，沿用了上一版的脚掌轨迹。

## 来源与引用

Yijun Shen、Longzhi Yang、Edmond S. L. Ho、Hubert P. H. Shum，[*Interaction-Based Human Activity Comparison*](https://doi.org/10.1109/TVCG.2019.2893247)，IEEE Transactions on Visualization and Computer Graphics，2020。[作者项目页](https://www.hubertshum.com/pbl_tvcg2020interaction.htm)

早期单猫试动作与镜前起势另用了 [CMU 14_01 单人拳击 BVH](https://github.com/una-dinosauria/cmu-mocap/blob/master/data/014/14_01.bvh)。该片段只记录一名拳手。原始采集来自 [CMU Graphics Lab Motion Capture Database](https://mocap.cs.cmu.edu/)，由 NSF EIA-0196217 资助。
