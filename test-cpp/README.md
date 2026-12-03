# ImageWatchPro OpenCV 调试示例

这套 C++ 程序生成两款 ImageWatchPro 扩展可用的调试变量。各扩展显示的变量类型以各自文档为准。

## 构建并查看第一张图

准备 CMake 3.21+、OpenCV C++ 开发库，以及 Visual Studio 的“使用 C++ 的桌面开发”组件。将下面的路径改为包含 `OpenCVConfig.cmake` 的目录。使用 Visual Studio 2026 时，选择生成器 `Visual Studio 18 2026` 和支持它的 CMake。

```powershell
cd test-cpp
$env:OpenCV_DIR = "C:/opencv/build/x64/vc16/lib"
cmake -S . -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Debug
```

1. 在 `createGrayscaleImage()` 的 `return gray;` 设置断点。
2. **Visual Studio** 打开生成的解决方案并按 F5，在 **调试 > 窗口** 中打开 ImageWatchPro。
3. **VS Code** 安装 Microsoft C/C++ 扩展，用设置了 `OpenCV_DIR` 的终端启动 VS Code。若装了多个 Visual Studio 版本，也可在该终端设置 `CMAKE_GENERATOR` 选择生成器，打开 `test-cpp` 文件夹，选择 **Debug ImageWatchPro Test (MSVC)** 并按 F5。在 ImageWatchPro 的变量面板选择 `gray`。
4. 在 `main()` 尾部再设一个断点，可以一起查看创建的多种变量。Debug 配置保留更多局部变量，Release 仍会优化部分变量。

程序构建后会把示例图片复制到可执行文件旁。使用 OpenCV 的共享 `opencv_world` 时，CMake 也会复制对应 DLL。其他动态链接的 OpenCV 安装如果需要额外 DLL，请将其 `bin` 目录加入 `PATH`。

为 OpenCV 4 和 5 同时保留不同构建目录时，可以使用现有预设（CMake 3.21+）：

```powershell
cmake --preset cv4.6 "-DOpenCV_DIR=C:/opencv4/build/x64/vc16/lib"
cmake --build --preset cv4.6-debug
cmake --preset cv5.0 "-DOpenCV_DIR=C:/opencv5/build/x64/vc16/lib"
cmake --build --preset cv5.0-debug
```

## 示例覆盖

| 场景 | 可观察的变量 |
| --- | --- |
| 基础图像 | 灰度、BGR、BGRA、16 位、浮点和 `cv::Mat_<T>` |
| 图像运算 | 高斯模糊、Canny 边缘、绘图、通道拆分与合并、非连续 ROI、克隆和类型转换 |
| 实际图片 | `smarties.png` 灰度、`defect.png` 与 `tf-card.png` Mask、`circles.png` 圆形轮廓 |
| 几何和轮廓 | 整数及亚像素点、矩形、旋转矩形、单轮廓和多轮廓 |
| 曲线与直方图 | `vector`、`std::array`、原生数组和一维 `cv::Mat` |

## 大数据手动回归

- 设置启动参数 `--image-stress 30000`，在 `runImageRefreshStress()` 的输出行停住。大图约占 900 MB。只观察 `smallImage` 后连续单步，比较小图刷新和大图按需加载。再打开大图，单步后检查过期标记、刷新、换栈帧和导出行为。
- 用 `--image-stress 45311 30399` 复测特别大的图像。机器内存有限时，可以指定更小的宽高，例如 `--image-stress 4096 2160`。
- 用 `--contour-stress 1000000` 查看一个大轮廓，在输出行设断点，检查采样预览、加载和取消。默认运行也包含大型多轮廓变量 `multiContourIntLarge` 和 `multiContourFloat`。
