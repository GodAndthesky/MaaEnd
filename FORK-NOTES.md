# MaaEnd Fork — 静态 640×320 W8A16 QDQ 战斗检测模型

基于 `MaaEnd/MaaEnd@v2` 的 fork，把 AutoFight 战斗检测从 `autofightv13.onnx`（640×640 FP32，36.2 MB）切换到 `autofightv13_640x320_qnn_w8a16.onnx`（640×320 W8A16 QDQ，9.4 MB）。

## 改动

| 文件 | 变更 |
| --- | --- |
| `.gitmodules` | 模型子模块 `assets/resource/model` 指向 `GodAndthesky/MaaEnd-AI` |
| `assets/resource/model` | 子模块指针 `a1a675c` → `11770f4` |
| `assets/resource/pipeline/AutoFight/Recognition.json` | `__AutoFightRecognitionScreen.model` 指向新模型 |
| `assets/resource/pipeline/AutoFight/Test.json` | `__AutoFightRecognitionScreenTest.model` 指向新模型 |

新模型在 `GodAndthesky/MaaEnd-AI` 的 `detect/AutoFight/autofightv13_640x320_qnn_w8a16.onnx`：Sudongzai 官方 W8A16 QDQ 权重，补齐了原版 14 项 ONNX metadata（含 `names` 22 类标签，与 `autofightv13.onnx` 逐字一致）。输入 `1×3×320×640`、输出 `1×26×4200`，已通过 `onnx.checker` 与 ORT CPU 推理校验。

## 为什么只改 pipeline 与模型就够了

`MaaFramework` 的 `NeuralNetworkDetector::detect()` 从 `session_->input_shape()` 动态读取 `input_shape[2]/[3]` 做 letterbox（pad=114），从 `output_opt->shape` 动态读取 `output_shape[1]/[2]` 解 YOLO 框，再按 `scale` 与 `pad_left/pad_top` 还原到 1280×720 坐标。没有硬编码 640 或 8400。因此 640×320 输入 / 4200 anchor 与 MaaEnd 当前的 1280×720 ROI、Go 侧坐标分析完全兼容。

## 当前局限与下一步

- 本 fork 仅完成模型替换与 pipeline 指向；MaaFramework 默认 Android 后端仍是 NCNN CPU（无 QNN EP），因此端侧 NPU 加速需另行在 MaaFramework/QNN 侧落地，或配合 Sudongzai 的 QNN APK。
- 功能与实机战斗稳定性未在游戏内验证（缺游戏截图/测试集）。
- 编译按项目约定全部走 GitHub Actions：推送到 `v2` 后由 `.github/workflows/check.yml` 做资源/格式校验，Android APK 由 `android.yml` 构建。

## 复现

```bash
git clone --recurse-submodules https://github.com/GodAndthesky/MaaEnd.git
cd MaaEnd && git submodule update --init --depth 1 assets/resource/model
python3 -c "import onnx; onnx.checker.check_model('assets/resource/model/detect/AutoFight/autofightv13_640x320_qnn_w8a16.onnx')"
```
