# 电力负荷计算与功率因数分析

基于 Qt6 的电力负荷计算工具，实现需要系数法负荷计算、无功补偿容量计算。

## 功能

- 需要系数法负荷计算（有功/无功/视在功率）
- 平均功率因数分析
- 无功补偿容量建议
- 计算电流（三相380V）

## 构建

```bash
cmake -B build -DCMAKE_PREFIX_PATH=/path/to/Qt6
cmake --build build
```

## 技术栈

- Qt 6 (Widgets + Charts)
- CMake 3.16+
- C++17
