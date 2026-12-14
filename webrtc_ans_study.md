# WebRTC 音频降噪（ANS / Noise Suppression）学习文档

> 面向零音频基础的读者。结构：基础概念 → 算法原理 → 源码文件 → 关键函数 → 学习与验证方法。

## 0. 可信度说明（请先读）

| 内容 | 状态 |
|---|---|
| `modules/audio_processing/ns/` 下的文件清单 | **已验证**。来自 GitHub 镜像 `webrtc-sdk/webrtc` 的 `m137_release` 分支（不是上游仓库，也不是 M140） |
| M140 与 M137 在 ns 目录上是否一致 | **未验证**。镜像中没有 `m140_release` 分支，我只确认了这一点 |
| 各文件的内部实现、函数名、常量、数值 | **按我对源码的记忆**，没有打开文件逐行核对，下文标 `【待核对】` |
| 算法原理（Wiener 滤波、decision-directed 等） | 教科书层面的原理可靠；"WebRTC 具体怎么用它们"这一层属于推断，需对照源码确认 |

我不知道 WebRTC NS 有官方公开论文。不要把下文的公式当作源码逐行翻译。

---

## 1. 先备知识（零基础速成）

### 1.1 数字音频
- **采样率**：每秒采样点数。WebRTC 里常见 16 kHz、32 kHz、48 kHz。
- **帧**：APM 以 **10 ms** 为一帧。16 kHz 下一帧 = 160 个采样点。
- 信号是一串浮点或 int16 数字，降噪就是对这串数字做变换。

### 1.2 时域 → 频域
- 降噪在**频域**做更方便：语音和噪声在不同频率上的能量分布不同。
- **STFT**：把信号切成短帧、加窗、做 FFT，得到每个频点（bin）的复数值。幅度谱表示"这个频率有多少能量"。
- **重叠相加（overlap-add）**：相邻帧有重叠，处理后用合成窗叠加还原，避免帧边界的突变。

### 1.3 噪声抑制的基本思想
对每个频点 k、每一帧 t，估计一个增益 G(t,k) ∈ [0,1]，输出频谱 = G × 输入频谱。
- 该频点以噪声为主 → G 小。
- 该频点以语音为主 → G 接近 1。

所以问题变成：**怎么估计噪声谱，以及怎么由此算出 G**。

### 1.4 几个必须理解的术语
- **后验 SNR（posterior SNR）**：当前帧观测到的能量 / 噪声能量。
- **先验 SNR（a priori SNR）**：真实语音能量 / 噪声能量。无法直接得到，只能估计。
- **Decision-directed（DD）估计**：Ephraim-Malah 1984 提出，用上一帧的增强结果加当前帧的后验 SNR 估计先验 SNR。优点是能抑制 musical noise。
- **Wiener 滤波**：在先验 SNR 已知的前提下，最小均方误差意义下的增益为 `G = ξ / (1 + ξ)`（ξ 为先验 SNR）。
- **Musical noise**：增益在时间和频率上随机起伏，产生类似"鸟叫"的残留噪声。平滑增益、设置增益下限（floor）是常用对策。
- **语音存在概率（SPP）**：当前频点或当前帧有语音的概率，用来决定"此刻能不能更新噪声谱"。

---

## 2. WebRTC NS 的整体算法流程

这是我对 WebRTC NS 的结构性理解，**每一步在源码中的落点见第 4 节**。

```
10ms 输入帧 (160 点 @16k)
   │
   ├─ 拼接上一帧的重叠部分，加分析窗，做 256 点 FFT → 幅度谱 (129 个 bin)
   │
   ├─ 噪声估计：启动阶段 + 分位数（quantile）估计 + 参数化噪声模型
   │
   ├─ 计算后验 SNR / 先验 SNR（decision-directed）
   │
   ├─ 提取特征：LRT、频谱平坦度、频谱差异
   │     └─ 用直方图在线学习特征阈值（先验语音模型）
   │
   ├─ 综合得到每个频点的语音存在概率
   │
   ├─ 用语音概率控制噪声谱更新（有语音时少更新或不更新）
   │
   ├─ Wiener 滤波器：由先验 SNR 得到增益，结合抑制强度参数做调整
   │
   ├─ 增益作用于频谱 → IFFT → 合成窗 → overlap-add → 输出
   │
   └─ 高频带（32k/48k 时）：用低频带的增益推算高频增益
```

可以把它看作三个部分：**噪声估计**、**语音概率估计**、**增益计算与应用**。后两者互相依赖：先验 SNR 依赖噪声估计，噪声更新又依赖语音概率。

---

## 3. 各部分原理

### 3.1 噪声估计

目标：持续估计噪声的幅度谱或功率谱。

1. **启动阶段**：算法刚开始时没有任何噪声知识，通常假设开头一小段时间主要是噪声，用它来初始化。
2. **分位数噪声估计**：在对数谱域，对每个频点取"较低分位数"作为噪声估计。直觉：语音是间歇性的，噪声底噪是信号能量的下包络。
3. **参数化噪声模型**：用白噪声、粉红噪声之类的简单谱形去约束估计，防止启动阶段估计不稳。
4. **后续更新**：当语音概率低时，用较大权重向当前观测靠拢。有语音时更新很慢或不更新，避免把语音误当噪声。

`【待核对】` 分位数估计中并行估计器个数、分位数取值、启动阶段的块数（我记得与 50 块、200 块相关），请看 `quantile_noise_estimator.cc` 和 `ns_common.h`。

### 3.2 语音存在概率

单一的 SNR 不够可靠，所以 WebRTC 用了多个特征：

| 特征 | 直觉 |
|---|---|
| LRT（似然比检验） | 综合各频点后验/先验 SNR，判断整体像语音还是像噪声 |
| 频谱平坦度 | 噪声谱较平坦，语音（尤其浊音）有谐波峰，较不平坦 |
| 频谱差异 | 当前谱与噪声谱形状的差异 |

这些特征的判决阈值**不是写死的**，而是在线用直方图统计学习（对应 `histograms` 和 `prior_signal_model_estimator`）。这样可以适应不同的说话人和噪声环境。

`【待核对】` 特征更新窗口长度（我记得 `kFeatureUpdateWindowSize` 约 500 块）。

### 3.3 增益计算（Wiener 滤波）

- 由先验 SNR 得到 Wiener 增益 `ξ/(1+ξ)`。
- 通过**抑制强度参数**调整：
  - 过减因子（over-subtraction factor）：越大，对噪声减得越狠。
  - 最小增益（minimum attenuating gain）：增益下限，同时限制了最大衰减量，并抑制 musical noise。
- 与前一帧增益做平滑。

抑制强度对应 `NsConfig::SuppressionLevel`，四档，名称为 `k6dB / k12dB / k18dB / k21dB`。`【待核对】` 具体档位对应的参数值请直接读 `suppression_params.cc`。最小增益与 dB 的换算是数学关系：衰减 6 dB 对应增益约 0.5，12 dB 约 0.25，18 dB 约 0.126，21 dB 约 0.089。注意这只是 dB 与线性增益的换算，不代表源码中的实际取值。

### 3.4 高频带处理

APM 在 32 kHz 或 48 kHz 下会把信号拆成多个 16 kHz 子带（`splitting_filter` / `three_band_filter_bank`）。NS 完整处理低频带，高频带的增益由低频带的滤波结果推算。`【待核对】` 对应函数我记得叫 `ComputeUpperBandsGain`，请确认。

---

## 4. 源码文件对照

### 4.1 `modules/audio_processing/ns/` 文件清单（已验证，m137_release）

| 文件 | 我的理解（职责） |
|---|---|
| `noise_suppressor.h/.cc` | 主类 `NoiseSuppressor`，串联整个流程（22 KB，最大的文件，优先读） |
| `ns_config.h` | `NsConfig`：抑制强度枚举 |
| `ns_common.h` | 常量：FFT 大小、帧长、启动块数等 |
| `ns_fft.h/.cc` | FFT 封装 |
| `fast_math.h/.cc` | 近似的 log/sqrt/exp 等，用于加速 |
| `noise_estimator.h/.cc` | 噪声谱估计，管理启动阶段和后续更新 |
| `quantile_noise_estimator.h/.cc` | 对数谱分位数估计 |
| `speech_probability_estimator.h/.cc` | 综合各特征，计算语音存在概率 |
| `signal_model.h/.cc` | 保存特征与阈值（信号模型） |
| `signal_model_estimator.h/.cc` | 提取 LRT、平坦度、差异等特征 |
| `prior_signal_model.h/.cc` | 先验信号模型的参数 |
| `prior_signal_model_estimator.h/.cc` | 用直方图在线估计先验模型 |
| `histograms.h/.cc` | 特征直方图 |
| `wiener_filter.h/.cc` | 先验 SNR 估计与 Wiener 增益 |
| `suppression_params.h/.cc` | 各抑制档位对应的参数 |
| `noise_suppressor_unittest.cc` | 单元测试，可用来了解调用方式 |
| `BUILD.gn` | 构建依赖，用来看模块间的依赖关系 |

### 4.2 与 ns 目录之外的衔接点

| 位置 | 内容 |
|---|---|
| `api/audio/audio_processing.h` | `AudioProcessing::Config::NoiseSuppression`：`enabled` 与 `level`。`【待核对】` 我记得 level 为 `kLow/kModerate/kHigh/kVeryHigh`，分别映射到 `k6dB/k12dB/k18dB/k21dB` |
| `modules/audio_processing/audio_processing_impl.cc` | 创建 NS 子模块，并在捕获流程中调用。`【待核对】` 我记得 `Analyze` 与 `Process` 分开调用，且 `Analyze` 在回声处理之前、`Process` 在之后。这个顺序请务必亲自读 `ProcessCaptureStreamLocked` 确认 |
| `media/engine/webrtc_voice_engine.cc` | 应用层 `AudioOptions.noise_suppression` 映射到 APM 配置 |

---

## 5. 关键函数与类（全部 `【待核对】`）

以下是我记忆中的名字，**打开文件前不要当作事实**。

### 5.1 `NoiseSuppressor`
- 构造：接收 `NsConfig`、采样率、声道数。
- `Analyze(const AudioBuffer&)`：只做分析，不改音频。`【待核对】` 我记得用于更新噪声估计。
- `Process(AudioBuffer*)`：完整的 STFT → 增益 → 重建流程。
- `SetCaptureOutputUsage(bool)`：`【待核对】` 我记得用于在输出不被使用时跳过部分计算。
- 每个声道有独立状态（我记得是内部的 `ChannelState`），包含噪声估计器、语音概率估计器、Wiener 滤波器和 STFT 的历史缓冲。

### 5.2 `noise_suppressor.cc` 中的辅助函数
我记得有这些，用来拼成完整流程：
`FormExtendedFrame`（拼接重叠部分）、`ApplyFilterBankWindow`（加窗）、`ComputeMagnitudeSpectrum`、`ComputeEnergyOfExtendedFrame`、`ComputeSnr`、`ComputeUpperBandsGain`、`DelaySignal`。

阅读建议：先看 `Process()` 的整体骨架，再逐个跳进这些函数。

### 5.3 其他类
- `NoiseEstimator`：我记得有 `PrepareAnalysis / PreUpdate / PostUpdate / GetNoiseSpectrum` 这类阶段性接口，对应"分析前、语音概率算出后"的两阶段更新。
- `QuantileNoiseEstimator::Estimate`
- `SpeechProbabilityEstimator::Update`
- `SignalModelEstimator`：特征更新。
- `PriorSignalModelEstimator`：基于 `Histograms` 估计阈值。
- `WienerFilter::Update`：算增益。
- `SuppressionParams`：由 `NsConfig::SuppressionLevel` 得到参数。

---

## 6. 建议的学习路径

1. **先通读第 1、2 节**，能自己讲清楚"为什么降噪是估计每个频点的增益"。
2. **读 `ns_common.h`、`ns_config.h`、`suppression_params.cc`**：文件小，先建立常量和配置的概念。
3. **读 `noise_suppressor.cc` 的 `Process()`**：不管细节，只画出数据流图，并与第 2 节的流程图对照。
4. **读 `noise_estimator.cc` + `quantile_noise_estimator.cc`**：理解噪声怎么估。
5. **读 `wiener_filter.cc`**：理解先验 SNR 与增益。
6. **读 `speech_probability_estimator.cc`、`signal_model_estimator.cc`、`prior_signal_model_estimator.cc`、`histograms.cc`**：最难的部分，放最后。
7. **读 `noise_suppressor_unittest.cc`**，看如何独立驱动 NS。
8. **回到 `audio_processing_impl.cc`**，确认 NS 在整个 APM 流程中的位置。

## 7. 实验方法（建议）

- 用 `modules/audio_processing/test/` 下的离线工具 `audioproc_f`，对同一段带噪语音分别开关 NS、切换不同档位，对比频谱图。具体命令行参数我不确定，请以 `--help` 输出为准。
- 用 Python（`scipy.signal.stft`）自己实现"一个最小的 Wiener 降噪"，把第 1、3 节的概念跑一遍，再回来读 WebRTC 源码，理解会快很多。
- 在 `Process()` 里临时打印某帧的增益数组和语音概率，观察其随时间的变化。

## 8. 待核对清单（读源码时逐条打勾）

- [ ] M140 的 `ns/` 目录与本文第 4.1 节的清单是否一致
- [ ] `ns_common.h` 中的 FFT 大小、帧长、启动块数
- [ ] `Analyze` 与 `Process` 在 `ProcessCaptureStreamLocked` 中的调用顺序
- [ ] `SuppressionLevel` 与 `AudioProcessing::Config::NoiseSuppression::Level` 的映射
- [ ] `suppression_params.cc` 中各档位的具体参数
- [ ] 先验 SNR 的 decision-directed 平滑系数
- [ ] 高频带增益如何由低频带推算
- [ ] 本文第 5 节所有函数名是否存在、职责是否与描述一致
