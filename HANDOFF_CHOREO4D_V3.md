# Choreo4D v3 实验与工程交接文档（跨机恢复指南）

> **交接时间**：2026-12-27  
> **适用对象**：在另一台电脑上恢复 Choreo4D 工程与剩余实验的开发者 / AI Agent  
> **当前总进度**：Block 0（样片验收）、Block 1（DyCheck 全 5 场景）、Block 2（CO3D 8 辆户外全车）、Chunk 3.1（`motorcycle` + `bicycle` Ours）已 100% 完成并落盘；剩余任务已拆分为 **≤1 小时断点续跑单元**，所有推理脚本均原生支持“已有 `out.mp4` 自动跳过”。

---

## 1. 项目概览与双论文稿件

本项目位于 `/home/congying/PycharmProjects/GenEdit4D`，同时支撑两份 CVPR/ICCV 投稿草稿（共享完全一致的 41 场景真实配对评测基准与所有基线结果）：

| 论文路线 | LaTeX 主文件 | 核心方法 | 共享实验块 |
| :--- | :--- | :--- | :--- |
| **Path A (Training-Free 14B)** | `GenEdit4D/main_v3_draft.tex` | `Choreo4D-TF 14B`（OnePose 3D 网格 + 2.5D 深度对齐 + Stage-1B EX-4D + VACE 14B） | Block 0 – Block 5A |
| **Path B (Unified 1.3B 4D DiT)** | `GenEdit4D/main_pathB_draft.tex` | `Choreo4D-Unified 1.3B`（端到端统一 4D DiT，消除两阶段接缝） | Block 0 – Block 4 + Block 6B–7B |

---

## 2. 跨机迁移清单（目录、体积与环境）

### 2.1 必须拷贝的核心目录与文件
| 类别 | 原机路径 | 约占体积 | 说明（是否必需） |
| :--- | :--- | :---: | :--- |
| **主工程代码与论文** | `/home/congying/PycharmProjects/GenEdit4D` | 含 `third_party` | **必需**（含 `code/v3_*.py`、`choreo4d_v3_geom.py`、`GenEdit4D/*.tex`、`third_party/{DiffSynth-Studio-VACE,TrajectoryCrafter,ReCamMaster,gcd}`） |
| **已准备好的 41 场景基准 + 全部已完成视频** | `/var/tmp/choreo4d_v3_benchmarks/prepared` | **1.9 GB** | **必需**（含 E1-A 50 条、E1-B 8 车 104 条 + Chunk 3.1 6 条全部 `out.mp4` 及 `masks.npz/meta.json`） |
| **已完成评测 JSON 与样片网格图** | `/var/tmp/choreo4d_v3_benchmarks/*.json` 与 `*.jpg` | ~5 MB | **必需**（`e1a_table1_results.json`、`e1b_cars_table1_results.json`、`pilot_nvs_metrics.json` 等） |
| **OnePose 3D 网格缓存** | `/var/tmp/choreo4d_v3_benchmarks/onepose_sessions` | **11 GB** | **强烈建议拷贝**（已缓存所有已跑场景的 3D 网格与位姿；未拷也可自动重跑但费时） |
| **Wan2.1-VACE-14B 权重** | `/var/tmp/wan21_vace_14b` | **59 GB** | **必需**（阶段 2 VACE 14B 推理；若从头下请走国内魔搭 ModelScope） |
| **EX-4D 仓库与权重** | `/home/congying/PycharmProjects/ex4d/EX-4D` | ~30 GB | **必需**（`Stage-1B` 及 `EX-4D` 基线） |
| **OnePoseviaGen 仓库** | `/home/congying/PycharmProjects/oneposeviagen/OnePoseviaGen` | ~5 GB | **必需**（尚未跑过的 CO3D 刚体/DAVIS 场景需生成 3D 网格） |
| **原始数据集压缩缓存（可选）** | `/var/tmp/choreo4d_v3_benchmarks/{co3d_v2,dycheck_iphone}` | 957 MB | 可选（`prepared/` 已打包完毕，仅重做预处理时需要） |
| **E3 car-shadow 干净背景缓存** | `/var/tmp/carshadow_vace_24fps/clean_bg_0deg_49f_24fps.mp4` | ~5 MB | 仅重跑 E3 `car-shadow` 时需要 |

### 2.2 Conda 环境要求
1. **主环境**：`/home/congying/anaconda3/envs/OnePoseviaGen`（Python 3.11，PyTorch 2.4.1+cu121，DiffSynth-Studio，LPIPS，timm，OpenCV，trimesh/pyrender 等），运行 `Ours`、`EX-4D`、`TrajectoryCrafter`、`ReCamMaster`、`OnePoseviaGen` 和所有离线评测脚本。
2. **GCD 隔离环境**：`/home/congying/anaconda3/envs/gcd`（仅用于运行 `GCD` 基线）。
3. **离线缓存**：`timm` 的 `vit_base_patch16_224.dino` 与 `lpips` 的 `alex.pth` 需在本地缓存中（离线评测脚本已设 `HF_HUB_OFFLINE=1` / `TIMM_OFFLINE=1`）。

> **新电脑用户名不同时的零改动迁移技巧**：  
> 代码中多处硬编码了 `/home/congying/PycharmProjects/...` 与 `/home/congying/anaconda3/envs/...`。若新电脑用户名不是 `congying`，推荐直接建一条软链接：  
> `sudo ln -s /home/<新用户名> /home/congying`  
> 即可 **0 修改代码** 直接恢复所有路径！

---

## 3. 当前精确实验进度总览（2026-12-27 实盘核对）

### 3.1 已完成模块（100% 落盘，无需重跑）

1. **Block 0 — Pilot 样片验收**（✓ 100% 完成）
   - `car_194_20955_44449`（CO3D）、`apple`（DyCheck）、`DAVIS/car-shadow`（E3 非连续片段 6D 重排 + 真实 DiffuEraser 干净背景）。
   - 结果文件：`/var/tmp/choreo4d_v3_benchmarks/pilot_nvs_metrics.json`。

2. **Block 1 — E1-A DyCheck iPhone 全 5 场景 × 5 方法 = 50 条视频**（✓ 100% 完成）
   - 场景：`apple, block, paper-windmill, spin, teddy`（每场景 `cam1` + `cam2`）。
   - 方法：`ours:2, ex4d:2, trajcrafter:2, recammaster:2, gcd:2` 全部齐备。
   - 结果文件：`/var/tmp/choreo4d_v3_benchmarks/e1a_table1_results.json`、网格图 `e1a_dycheck_5scenes_grid.jpg`。
   - **核心指标**：
     - 全 10 视角均值：`EX-4D 14.10 dB` > **`Ours 13.90 dB` (LPIPS 0.5059)** > `TrajCrafter 13.36` > `GCD 11.76` > `ReCamMaster 10.94`。
     - 主大基线 `cam1` ($33^\circ\text{--}48^\circ$, 5 场景均值)：**`Ours 13.79 dB` (#1)** > `EX-4D 13.70` > `TrajCrafter 13.09` > `GCD 12.00` > `ReCamMaster 11.11`（`Ours` 赢下 `apple / spin / teddy`）。

3. **Block 2 — E1-B CO3D 8 辆真实户外全车 × $+30^\circ/+60^\circ/+90^\circ$ × 5 方法 = 104 条视频**（✓ 100% 完成）
   - 8 辆车：`car_185_19981_37675`, `car_194_20955_44449`, `car_206_21801_45762`, `car_244_25989_51644`, `car_336_34852_64130`, `car_336_34860_64267`, `car_336_34863_64261`, `car_336_34867_64274`。
   - 结果文件：`/var/tmp/choreo4d_v3_benchmarks/e1b_cars_table1_results.json`、Figure 5 网格图 `e1b_cars_fig5_grid.jpg`。
   - **核心分层指标（$n=8$ 均值，严格区分 Full-Frame 与 Object-Masked）**：
     - **`+30°`**：`Ours` **Full `13.21 / 0.4950 / 0.5291` (#1)** | **Obj `mPSNR 13.06` (+1.25 vs EX-4D, +1.66 vs TC) / `mSSIM 0.4140` (#1) / `mLPIPS 0.3923` (#1) / `DINO 0.7698`**。
     - **`+60°`**：`Ours` **Full `10.93` (#1)** | **Obj `mPSNR 11.17` (#1, +1.53 vs TC) / `mLPIPS 0.4984` (#1) / `DINO 0.6295` (+0.096 vs EX-4D)**。
     - **`+90°`**：`Ours` **Full `10.35` (#1)** | **Obj `mPSNR 11.20` (#1, +0.88 vs EX-4D, +1.21 vs TC) / `mLPIPS 0.4980` (#1) / `DINO 0.5762` (+0.056 vs EX-4D)**。
   - **论断 C1 斜率证明**：从 $+60^\circ \to +90^\circ$，`EX-4D` 主体 `mPSNR` 掉 `-0.61 dB`（`10.93 -> 10.32`），`GCD` 掉 `-0.56 dB`，而 **`Ours` 稳住不掉（`11.17 -> 11.20 dB`）**。

4. **Chunk 3.1 — E1-B 刚体前 2 场景 `Ours`（6 条视频）**（✓ 100% 完成）
   - `motorcycle_613_98146_195503`（`ours:3`）：**主图级效果**，Full `16.17 / 11.25 / 11.79 dB`，Obj `mPSNR 14.34 / 11.12 / 10.69 dB`，**`DINO 0.9486 / 0.9138 / 0.8690`**。
   - `bicycle_463_65614_128477`（`ours:3`）：Full `13.09 / 12.52 / 8.83 dB`，Obj `mPSNR 11.12 / 10.42 / 10.43 dB`，`DINO 0.7679 / 0.7268 / 0.6014`（细管共线 0° 后视存在 Stage-1B 悬浮碎片，属诚实 Limitation 案例）。

---

### 3.2 待完成任务清单（按 ≤1 小时/块拆分，RTX 4090 实测基准）

> **实测 RTX 4090 耗时参考**：  
> - `Ours`（含 Stage-1B EX-4D ~6.4 min/条 + Stage-2 VACE 14B ~10.6 min/条）≈ **55 分钟 / 场景（3 角度）**  
> - `EX-4D` 基线 ≈ **17 分钟 / 场景（3 角度）**  
> - `TrajectoryCrafter` ≈ **6.4 分钟 / 场景（3 角度）**  
> - `ReCamMaster`（仅 `+30°`）≈ **8.4 分钟 / 场景**  
> - `GCD` ≈ **1 分钟 / 场景**

| 块编号 | 目标任务 | 预计耗时 | 执行命令 / 要点 |
| :--- | :--- | :---: | :--- |
| **Chunk 3.2a** | `Ours` 跑 `chair_555_79602_154353` | ~55 min | `python code/v3_run_nvs_block.py --block e1b_rigid --scenes chair_555_79602_154353 --wait_for_gpu` |
| **Chunk 3.2b** | `Ours` 跑 `hydrant_194_20953_43984` | ~55 min | `python code/v3_run_nvs_block.py --block e1b_rigid --scenes hydrant_194_20953_43984 --wait_for_gpu` |
| **Chunk 3.3** | `EX-4D` 基线跑完上述 4 刚体（`motorcycle, bicycle, chair, hydrant`） | ~65 min | 给 `v3_run_nvs_baselines.py` 加上 `--scenes` 后跑 `--methods ex4d` |
| **Chunk 3.4** | `TrajCrafter` + `ReCamMaster (+30°)` + `GCD` 跑完上述 4 刚体 + 汇总 Table 1 右半表（8 车 + 4 刚体 = 12 序列） | ~60 min | `--methods trajcrafter recammaster gcd` + 扩展 `v3_eval_e1b_cars.py` 汇总 12 序列 |
| **Chunk 4.1** | E3 DAVIS 通用批处理：`bus, car-turn, car-roundabout` | ~55 min | 基于 `v3_run_e3_pilot.py` 推广为批处理（DiffuEraser 干净背景 + Ours 6D 重排 + 基线） |
| **Chunk 4.2** | E3 DAVIS：`scooter-gray, tractor-sand, drift-chicane` | ~55 min | 同上 |
| **Chunk 4.3** | E3 DAVIS：`blackswan, bear, camel` | ~55 min | 同上（非刚体动物） |
| **Chunk 4.4** | E3 DAVIS：`goat, rhino, stroller` + E3 全 13 场景表与对比图 | ~55 min | 加上已完成的 `car-shadow` 汇总 Table 2（腾退阴影区 PSNR & 前景 mPSNR） |
| **Chunk 5.1** | E5 消融实验（3 代表场景 × `w/o 3D Mesh`, `w/o 1/Z Culling`, `w/o Stage-1B`） | ~55 min | 量化三大模块边际贡献 |
| **Chunk 5.2** | Path A 论文填表与 LaTeX 编译（纯 CPU） | ~30 min | 将所有实测 JSON 填入 `GenEdit4D/main_v3_draft.tex`，编译 PDF 并逐页视觉核验 |
| **Block 6B–7B** | （可选 Path B）`Choreo4D-Unified 1.3B` 零 UE5 80/20 训练与评测 | 另计 | 对应 `GenEdit4D/main_pathB_draft.tex` |

---

## 4. 核心代码索引与已修复的 6 大技术坑（严防回退）

### 4.1 关键脚本（全部位于 `/home/congying/PycharmProjects/GenEdit4D/code/`）
- `choreo4d_v3_geom.py`：核心几何模块（反深度 $1/Z$ 拉普拉斯边缘剔除、`vis_25d_fg` 互遮挡 Z-buffer、3D 网格前表面深度对齐、纯 VACE 原生深度条件 + 孤立前景鬼影清除 + Stage-1B 未观测晕影清除）。
- `v3_onepose_headless.py`：OnePoseviaGen 无头 3D 网格与位姿提取器。
- `v3_run_nvs_block.py`：`Ours` 批处理推理主脚本（已支持 `--block`、`--scenes`、`--wait_for_gpu`、断点续跑及 CO3D SIFT 双视图三角化精确尺度对齐）。
- `v3_run_nvs_baselines.py`：`EX-4D`、`TrajectoryCrafter`、`ReCamMaster`、`GCD` 统一标定相机基线脚本（待顺手加上 `--scenes` 参数）。
- `v3_eval_metrics.py` & `v3_eval_e1b_cars.py`：离线全图 + 前景掩码 + DINO 评测脚本。
- `v3_run_e3_pilot.py`：E3 `DAVIS/car-shadow` 6D 重排真值样板脚本（Chunk 4.1 以此为模板扩展为多场景批处理）。
- `stress_test_v3_cpu.py`：纯 CPU 97/97 几何与管线压力测试脚本（新电脑装好环境后第一时间跑它验机）。

### 4.2 已解决的关键 Bug（切勿回退）
1. **CO3D 黑帧与裁剪车**：`prepared/e1b_co3d` 已过滤 `im.mean() >= 2.5` 并剔除 4 辆残缺/重复车，保留 20 个干净完整 $360^\circ$ 序列。
2. **CO3D 尺度偏差（24% 误差）**：已在 `v3_run_nvs_block.py` 中用 SIFT 双视图三角化（`cv2.triangulatePoints`）替代旧的 `cam_dist` 启发式，重投影精度 `0.24–0.42 px`。
3. **非刚体双颈鬼影与边缘外溢**：已在 `choreo4d_v3_geom.py` 中通过 `raw_fg25_masks` 解锁与 `vis_clean = ... & h_3d` 修复。
4. **40% Lambertian 法线着色导致“灰泥车”**：已彻底移除法线着色，恢复纯 VACE 原生归一化深度 + 自动类别提示词 + `Stage-1B` 未观测区晕影清理（`dilate(h_3d, 39) & unseen25`）。
5. **E3 重排重复车辆伪影**：`v3_run_e3_pilot.py` 已改用真实 Stage-1 `DiffuEraser` 干净背景替代 OpenCV Telea 糊底，彻底消除重复车幻觉。
6. **DyCheck 25 帧 OnePose 子采样越界**：已在 `v3_run_nvs_block.py` 中修复为平滑重采样到 `T=49`。

---

## 5. 新电脑恢复后的 3 步快速自检

```bash
# 1. 验证 GPU 与主环境
nvidia-smi
/home/congying/anaconda3/envs/OnePoseviaGen/bin/python -c "import torch, lpips, timm; print(torch.cuda.is_available(), torch.cuda.get_device_name(0))"

# 2. 运行纯 CPU 97/97 压力测试（~15 秒，验证全部路径与几何代码完好）
/home/congying/anaconda3/envs/OnePoseviaGen/bin/python /home/congying/PycharmProjects/GenEdit4D/code/stress_test_v3_cpu.py

# 3. 校验已完成的评测 JSON 与断点视频数量
ls -lh /var/tmp/choreo4d_v3_benchmarks/e1a_table1_results.json /var/tmp/choreo4d_v3_benchmarks/e1b_cars_table1_results.json
```

---

## 6. 给新电脑 AI Agent 的一键接续提示词（直接复制使用）

```text
请先完整阅读 /home/congying/PycharmProjects/GenEdit4D/HANDOFF_CHOREO4D_V3.md，了解 Choreo4D v3 项目的当前进度与已完成结果（Block 0、Block 1、Block 2、Chunk 3.1 均已完成，严禁重跑已存在的 out.mp4）。
然后请先执行第 5 节的 3 步快速自检；确认环境无误后，按第 3.2 节清单继续执行 Chunk 3.2a（仅运行 chair_555_79602_154353 的 Ours），完成后生成带 GT 对照的样片图并目检汇报。
```
