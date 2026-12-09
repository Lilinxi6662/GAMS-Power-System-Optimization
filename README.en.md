# GAMS Power System Optimization

[中文](README.md) · [Lesson 1 on Bilibili](https://www.bilibili.com/video/BV1kH4y1i7aW/) · [Original repository on Gitee](https://gitee.com/nanjingsss/GAMS-Power-System-Optimization)

An introductory course in power system optimization using GAMS (General Algebraic Modeling System). Start with a linear production planning model, then explore multi-objective optimization, unit commitment, economic dispatch, shared energy storage, virtual power plants (VPPs), and integrated electricity and heat scheduling. The repository includes reference models, assignments, and selected MATLAB implementations.

The course grew out of introductory training in Xun Dou’s research group at Nanjing Tech University. The videos and most course materials are in Chinese.

## Lessons and examples

| Lesson | What you model | Materials |
| --- | --- | --- |
| 1. Production scheduling | Maximize production profit under resource limits with linear programming (LP) | [GAMS example](GAMS系列教学/1：生产调度/第一次作业GAMS程序.txt) |
| 2. Multi-objective optimization | Explore trade-offs and the Pareto front with nonlinear programming (NLP) | [GAMS example](GAMS系列教学/2：多目标规划/参考答案/第二次作业GAMS程序.txt) · [Reference solutions](GAMS系列教学/2：多目标规划/参考答案) |
| 3. Unit commitment and economic dispatch | Schedule generator start-ups, shut-downs, and power output with mixed-integer nonlinear programming (MINLP) | [GAMS example](GAMS系列教学/3：机组组合/参考代码/机组组合GAMS.txt) |
| 4. Shared energy storage | Optimize day-ahead dispatch for industrial users with mixed-integer linear programming (MILP) | [GAMS example](GAMS系列教学/4：共享储能/参考代码/GAMS程序_完美复现.txt) · [MATLAB examples](GAMS系列教学/4：共享储能/参考代码) |
| 5. Virtual power plants | Course assignment and reading materials | [Assignment materials](GAMS系列教学/5：虚拟电厂/作业) |
| 6. Integrated energy systems | Coordinate electricity and heat dispatch with MINLP | [GAMS example](GAMS系列教学/6：综合能源系统（电热联合调度）/参考代码/参考代码GAMS.txt) · [MATLAB examples](GAMS系列教学/6：综合能源系统（电热联合调度）/参考代码/MATLAB代码) |

## Quick start

1. Install GAMS and GAMS Studio. [Official GAMS downloads](https://www.gams.com/download/)
2. Clone the repository or select **Code → Download ZIP** on GitHub.

   ```bash
   git clone https://github.com/Lilinxi6662/GAMS-Power-System-Optimization.git
   ```

3. Save the first lesson’s `.txt` model as `production.gms`. Open it in GAMS Studio and run it, or run `gams production.gms` in the directory where you saved the file. [Lesson 1 model](GAMS系列教学/1：生产调度/第一次作业GAMS程序.txt)
4. Open the `.lst` listing to inspect the objective value and production quantities. Change a resource limit and compare the results.

Lesson 2 specifies CONOPT4. The MATLAB examples in lessons 4 and 6 use YALMIP and CPLEX. For the other GAMS examples, check the `solve` statement for the required model type. [Official GAMS documentation](https://www.gams.com/latest/docs/)

## Feedback and contributions

Report problems through GitHub Issues and include the lesson number, your GAMS or MATLAB version, and the error message. Pull requests for corrections and additional examples are welcome.

## License

The repository includes the Mulan Permissive Software License, Version 2 (MulanPSL-2.0). [License text](LICENSE)

The original project describes the materials as intended for study and exchange and asks readers to refrain from commercial use.
