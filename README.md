# GP-based MPC ISWEC Controller

**English** | [中文版](#zh-cn)

This project is a collaboration among **Nanjing University of Science and Technology**, **Southern University of Science and Technology**, and **Sichuan University**. Our ISWEC prototype won **First Prize** in the **2023 National College Student Competition on Energy Conservation and Emission Reduction** in China.

Following the competition, we focused on refining the control strategy, conducting additional experimental validation, and systematically analyzing the experimental data to ensure the rigor and reproducibility of our findings.

This repository brings together design files, simulation footage, and experimental materials for the GP-based model predictive control (MPC) project for the ISWEC prototype.

## Wave-tank experiment

<p align="center">
  <img src="assets/iswec-wave-tank-245b18f.gif" alt="ISWEC prototype pitching in waves during a wave tank test" width="448">
  <br>
  <em>The ISWEC prototype pitches in response to incoming waves.</em>
</p>

The full-length wave tank videos are too large to include in this repository. To request them, email [tfr0427@njust.edu.cn](mailto:tfr0427@njust.edu.cn).

## Mechanical design

<p align="center">
  <img src="assets/iswec-engineering-drawing.png" alt="ISWEC engineering drawing" width="444">
</p>

- [2D engineering drawing (DWG)](./2D%20drawing%20of%20the%20ISWEC.dwg)
- [3D model files (SOLIDWORKS 2021)](./ISWEC%203D%20drawing%20in%20SolidWorks%202021/)

## ADAMS simulation

[View the ADAMS animation (MP4)](./ADAMS%20simulation%20animation%20of%20the%20ISWEC.mp4) to see the simulated motion of the ISWEC.

## Ground simulation experiments

<p align="center">
  <img src="assets/iswec-bench-test-11fc67d.gif" alt="ISWEC prototype rocking on the laboratory test bench beside measurement instruments" width="448">
  <br>
  <em>Laboratory test bench with the ISWEC prototype and measurement instruments.</em>
</p>

The recordings show the ground simulation experiment under three load conditions.

| Load condition | Experiment recording |
| --- | --- |
| Load 1 | [View Load 1 video (MP4)](./Load%201%20for%20ground%20simulation%20experiment.mp4) |
| Load 2 | [View Load 2 video (MP4)](./Load%202%20for%20ground%20simulation%20experiment.mp4) |
| Load 3 | [View Load 3 video (MP4)](./Load%203%20for%20ground%20simulation%20experiment.mp4) |

## Experimental data

The [experimental data folder](./Acquired%20experimental%20data-part_only/) contains a **subset of the recorded measurements**. Check which test conditions are represented before comparing results across loads.

## Publication status

This is the first research project our team has shared publicly. We are currently submitting the following manuscript to *Ocean Engineering*.

**Gaussian process-enhanced model predictive control for electrical power maximization of gyroscopic wave energy converters**

## Contact

To request additional wave tank test videos, ground simulation experiment videos, experimental data, or other supporting materials, please contact us at [tfr0427@njust.edu.cn](mailto:tfr0427@njust.edu.cn).

---

<a name="zh-cn"></a>

# 基于 GP 的 ISWEC 模型预测控制器

[English](#gp-based-mpc-iswec-controller) | **中文**

本项目由**南京理工大学**、**南方科技大学**和**四川大学**联合开展。团队研制的 ISWEC 原型机荣获 **2023 年全国大学生节能减排社会实践与科技竞赛一等奖**。

赛后，我们进一步完善了控制策略，开展了补充实验，并系统分析了实验数据，以提高研究的严谨性和结果的可重复性。

本仓库收录了团队在 ISWEC 原型机上开展基于 GP 的模型预测控制（MPC）研究所用的设计文件、仿真动画和实验资料。

## 水池实验

<p align="center">
  <img src="assets/iswec-wave-tank-245b18f.gif" alt="水池实验中，ISWEC 原型机在波浪作用下做纵摇运动" width="448">
  <br>
  <em>ISWEC 原型机在波浪作用下做纵摇运动。</em>
</p>

完整的水池实验视频因文件过大未上传至本仓库。如需获取，请发邮件至 [tfr0427@njust.edu.cn](mailto:tfr0427@njust.edu.cn)。

## 机械设计

<p align="center">
  <img src="assets/iswec-engineering-drawing.png" alt="ISWEC 机械工程图" width="444">
</p>

- [二维工程图（DWG）](./2D%20drawing%20of%20the%20ISWEC.dwg)
- [三维模型（SOLIDWORKS 2021）](./ISWEC%203D%20drawing%20in%20SolidWorks%202021/)

## ADAMS 仿真

[观看 ADAMS 仿真动画（MP4）](./ADAMS%20simulation%20animation%20of%20the%20ISWEC.mp4)，了解 ISWEC 的模拟运动过程。

## 陆地模拟实验

<p align="center">
  <img src="assets/iswec-bench-test-11fc67d.gif" alt="ISWEC 原型机在实验台上摇摆，旁边放置着测量仪器" width="448">
  <br>
  <em>陆地实验台上的 ISWEC 原型机及测量仪器。</em>
</p>

以下视频分别记录了三种负载工况下的陆地模拟实验。

| 负载工况 | 实验视频 |
| --- | --- |
| 负载 1 | [观看负载 1 实验视频（MP4）](./Load%201%20for%20ground%20simulation%20experiment.mp4) |
| 负载 2 | [观看负载 2 实验视频（MP4）](./Load%202%20for%20ground%20simulation%20experiment.mp4) |
| 负载 3 | [观看负载 3 实验视频（MP4）](./Load%203%20for%20ground%20simulation%20experiment.mp4) |

## 实验数据

[实验数据文件夹](./Acquired%20experimental%20data-part_only/)仅收录了**部分实测数据**。比较不同负载下的实验结果前，请先确认数据涵盖哪些工况。

## 论文进展

这是我们团队首次公开的研究成果。我们正在向 *Ocean Engineering* 投稿，论文题目如下。

**Gaussian process-enhanced model predictive control for electrical power maximization of gyroscopic wave energy converters**

## 联系方式

如需更多水池实验视频、陆地模拟实验视频、实验数据或其他相关资料，欢迎通过 [tfr0427@njust.edu.cn](mailto:tfr0427@njust.edu.cn) 联系我们。
