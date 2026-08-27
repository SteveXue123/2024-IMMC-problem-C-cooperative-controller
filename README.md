# IMMC24454960｜控制论合作者 —— 永远的赢家
> 2024上海地区数学建模联校活动 C题 | Team Control Number: IMMC24454960
> 竞赛论文因篇幅行数限制，完整源码无法放入附录，全部仿真与AI玩家代码开源在此仓库。

[![Python 3.12](https://img.shields.io/static/v1?label=Python&message=3.12&color=3776AB&logo=python&logoColor=ffdd54&cache=1)](https://www.python.org/downloads/release/python-3120/)


> 参赛题目：C题 控制论合作者
> 参赛队伍：上外附属外国语学校松江云间中学
> 组员：翟子墨、胡宸睿、张赣（薛曜奇）

## 📖 项目简介
本项目针对一款**三人不完全信息合作纸牌游戏**开展数学建模与AI仿真研究。游戏特点：玩家看不到自己手牌，但其他玩家可以看到；仅能依靠提示指示物传递有限信息；目标最大化合作总得分。

本项目融合**博弈论、控制论、贪心算法、分治思想、局部动态规划**，迭代实现7种不同策略的电子玩家（Agent），完成三大任务：
1. 寻找同策略三电子玩家合作下的最优策略；
2. 测试不同策略混合组队时的合作表现；
3. 适配彩虹牌变体规则，对算法进行权重调优，得到变体下最优策略。

> 论文正文只保留关键代码片段、博弈树与统计图表；**完整可复现代码以本仓库为准**，运行上千局蒙特卡洛模拟，用箱形图、柱状图统计各策略得分中位数、分布，对比模型性能。

## ✨ 模型与Agent介绍
一共实现7代玩家，从简单到复杂迭代演进：

| Agent名称 | 模型说明 | 关键参数 |
|---|---|---|
| `gambler()` | 赌徒模型，只固定打出第一张牌，无弃牌、提示逻辑 | 无参数，基准对照组 |
| `shuffler(playP)` | 洗牌者模型，增加出牌/弃牌随机概率 | `playP ∈ [0,1]`，推荐0.5 |
| `businessman()` | 商人模型，增加确定牌识别、优先提示数字1逻辑 | 无参数 |
| `elderly(hintP)` | 长者模型，增加废牌识别与废牌提示策略 | `hintP ∈ [0,1]`，推荐0.9 |
| `venturer(playP)` | 冒险者，融合shuffler与elderly | `playP ∈ [0,1]`，推荐0.5 |
| `programmer(tolerance, weight)` | 局部最优赋分模型，综合贪心+分治+动态规划，对出牌、弃牌、提示全部做价值打分，选择价值最大操作 | `tolerance=10000, weight=0.625` |
| `chemist(tolerance, weight)` | 在programmer内核之上，将操作价值转为采样概率做随机选择，进一步提升高分概率与稳定性 | `tolerance=10000, weight=0` |

**最优结论：**
- 标准规则：`chemist`综合表现最优；
- 彩虹变体规则：调低彩虹牌提示权重后，`chemist`依旧取得最高中位数得分。


## 🛠️环境依赖
开发环境 Python 3.12
需要第三方库：
- `numpy`
- `matplotlib`
- `scipy`
- `asyncio`
- `websockets`

一键安装依赖：
```bash
pip install numpy matplotlib scipy websockets asyncio


## 📂 仓库文件目录
