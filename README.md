# 第五组参数 + 全硬约束论文实验原始数据

本目录按论文实验类型整理，不移动或修改原始实验目录。除参数敏感性分析外，本文主方法数据均使用第五组权重与全硬约束：

- `w_net = 0.35`
- `w_track = 0.65`
- `w_smooth = 0.80`
- `w_drv = 0.020`

根目录共 6 个条目：5 个实验目录和本说明文件。

1. `01_weight_sensitivity`：参数组 1、3、5、7、9。第 3 组为原 R4 全硬约束基准数据。
2. `02_random_seed_validation`：seed 0、1、2、3、6、7、8、16、11、12；每个种子包含本文方法、IDM、PECC、CLAC、ADCS。
3. `03_ablation`：按要求暂时为空。
4. `04_string_stability`：`+1.0 m/s` 与 `-1.0 m/s`、2 s ramp、60--70 s 脉冲、160 s 实验。
5. `05_fleet_scale`：5、7、9 辆跟驰车。

## 文件说明

- `*_timeseries.csv`：逐时刻原始日志，是绘图和重算指标的主要数据源。
- `*_config.json`：该次实验实际生效参数。
- `*_summary.csv/json`：由逐时刻日志得到的原实验汇总。
- `SOURCE_MANIFEST.csv`：原始路径、归档路径、文件大小和 SHA-256 校验值。
- `*_validation.csv`：整理时从原始日志重新计算或提取的关键指标，用于核对所选实验是否正确。

## 地图来源

- 参数敏感性、随机种子和稳定性：`18507692/2017-04-04_Testfeld_A9_Nord_irregular_strong_0_10km.xodr`
- 规模实验 5 辆车：上述 irregular strong 地图。
- 规模实验 7、9 辆车：`18507692/2017-04-04_Testfeld_A9_Nord_irregular_strong_flat_prefix150m_0_10km.xodr`，用于统一车队起点。

随机实验中的 IDM、PECC、CLAC 和 ADCS 使用各自控制方法，不涉及第五组 DMPC 权重；它们与本文方法共享相同种子的随机参数和道路工况。
