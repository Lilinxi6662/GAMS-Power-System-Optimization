# GAMS 电力系统优化教程 | GAMS Power System Optimization

[English](README.en.md) · [B 站第一课：生产计划调度](https://www.bilibili.com/video/BV1kH4y1i7aW/) · [Gitee 原仓库](https://gitee.com/nanjingsss/GAMS-Power-System-Optimization)

这套入门课程用 GAMS（General Algebraic Modeling System）讲解电力系统优化建模。从生产计划的线性规划开始，逐步学习多目标规划、机组组合、经济调度、共享储能、虚拟电厂和综合能源系统的电热联合调度。仓库包含教学算例、作业、参考资料，以及部分 MATLAB 对照代码。

GAMS tutorials and examples for power system optimization, including unit commitment, economic dispatch, shared energy storage, virtual power plants, and integrated energy systems.

课程源于南京工业大学窦迅课题组的入门培训。视频分享后，我们开放了教学代码和资料，希望有更多初学者能跟着视频做练习。

## 课程与算例

| 主题 | 建模内容 | 入口 |
| --- | --- | --- |
| 1. 生产计划调度（Production Scheduling） | 用线性规划（LP）在资源约束下最大化生产利润 | [GAMS 算例](GAMS系列教学/1：生产调度/第一次作业GAMS程序.txt) |
| 2. 多目标规划（Multi-objective Optimization） | 用非线性规划（NLP）探索两个目标之间的权衡和帕累托前沿 | [GAMS 算例](GAMS系列教学/2：多目标规划/参考答案/第二次作业GAMS程序.txt) · [参考答案](GAMS系列教学/2：多目标规划/参考答案) |
| 3. 机组组合与经济调度（Unit Commitment & Economic Dispatch） | 用混合整数非线性规划（MINLP）优化机组启停和出力 | [GAMS 算例](GAMS系列教学/3：机组组合/参考代码/机组组合GAMS.txt) |
| 4. 共享储能（Shared Energy Storage） | 用混合整数线性规划（MILP）建立工业用户日前经济调度模型 | [GAMS 算例](GAMS系列教学/4：共享储能/参考代码/GAMS程序_完美复现.txt) · [MATLAB 对照代码](GAMS系列教学/4：共享储能/参考代码) |
| 5. 虚拟电厂（Virtual Power Plant, VPP） | 课程作业与参考文献 | [作业资料](GAMS系列教学/5：虚拟电厂/作业) |
| 6. 综合能源系统（Integrated Energy System） | 用 MINLP 建立电热联合优化调度模型 | [GAMS 算例](GAMS系列教学/6：综合能源系统（电热联合调度）/参考代码/参考代码GAMS.txt) · [MATLAB 对照代码](GAMS系列教学/6：综合能源系统（电热联合调度）/参考代码/MATLAB代码) |

## 快速开始

1. 安装 GAMS 和 GAMS Studio。[GAMS 官方下载](https://www.gams.com/download/)
2. 克隆仓库或从 GitHub 的 **Code → Download ZIP** 下载资料。

   ```bash
   git clone https://github.com/Lilinxi6662/GAMS-Power-System-Optimization.git
   ```

3. 将第 1 章的 GAMS `.txt` 算例另存为 `production.gms`，用 GAMS Studio 打开并运行。也可以在文件所在目录执行 `gams production.gms`。[第 1 章算例](GAMS系列教学/1：生产调度/第一次作业GAMS程序.txt)
4. 在求解清单 `.lst` 中查看最优目标值和产品产量。试着修改资源上限，观察结果如何变化。

第 2 章参考模型指定了 CONOPT4。第 4、6 章的 MATLAB 对照代码使用 YALMIP 和 CPLEX。运行其他 GAMS 算例时，请按 `solve` 语句中的模型类型选择可用的求解器。[GAMS 官方文档](https://www.gams.com/latest/docs/)

## 反馈与贡献

欢迎通过 GitHub Issues 报告算例或文档问题。提交时请注明课程章节、GAMS 或 MATLAB 版本，以及遇到的报错。修正和补充示例也欢迎提交 Pull Request。

## 许可证

仓库附有木兰宽松许可证第 2 版（MulanPSL-2.0）。[许可证全文](LICENSE)

原仓库使用说明为「本项目仅供学习交流使用，请勿用于商业目的。」
