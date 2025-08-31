# Qmini机器人配置说明

## 概述

Qmini机器人已成功配置为支持Placo步态生成系统。该机器人具有10个关节，包括左右腿各5个关节。

## 关节配置

### 左腿关节
- `hip_yaw_l` - 左髋关节偏航
- `hip_roll_l` - 左髋关节横滚  
- `hip_pitch_l` - 左髋关节俯仰
- `knee_pitch_l` - 左膝关节俯仰
- `ankle_pitch_l` - 左踝关节俯仰

### 右腿关节
- `hip_yaw_r` - 右髋关节偏航
- `hip_roll_r` - 右髋关节横滚
- `hip_pitch_r` - 右髋关节俯仰
- `knee_pitch_r` - 右膝关节俯仰
- `ankle_pitch_r` - 右踝关节俯仰

## 关键参数

### 几何参数
- **重心高度**: 0.22m
- **双脚间距**: 0.11m
- **脚长**: 0.08m
- **抬脚高度**: 0.025m

### 运动参数
- **默认前进速度**: 0.03m/s
- **单支撑持续时间**: 0.2s
- **双支撑比例**: 0.25
- **躯干俯仰角**: -6度

### 关节限制
- **膝关节限制**: [-2.0, -0.1] 弧度
- **髋关节限制**: 根据URDF文件中的定义

## 预设配置

### 快速模式 (fast.json)
- 前进速度: 0.06m/s
- 单支撑时间: 0.15s
- 抬脚高度: 0.035m

### 中等模式 (medium.json)
- 前进速度: 0.03m/s
- 单支撑时间: 0.2s
- 抬脚高度: 0.025m

### 慢速模式 (slow.json)
- 前进速度: 0.015m/s
- 单支撑时间: 0.3s
- 抬脚高度: 0.02m
- 双支撑比例: 0.3

## 使用方法

### 基本步态生成
```bash
python gait_generator.py --duck qmini --name test_walk --length 10
```

### 使用预设
```bash
python gait_generator.py --duck qmini --name fast_walk --length 10 --preset fast
```

### 自定义参数
```bash
python gait_generator.py --duck qmini --name custom_walk --length 10 --dx 0.05 --walk_foot_height 0.03
```

## 文件结构

```
qmini/
├── assets/                    # STL模型文件
│   ├── base_link.STL
│   ├── hip_yaw_l.STL
│   ├── hip_roll_l.STL
│   ├── hip_pitch_l.STL
│   ├── knee_pitch_l.STL
│   ├── ankle_pitch_l.STL
│   ├── hip_yaw_r.STL
│   ├── hip_roll_r.STL
│   ├── hip_pitch_r.STL
│   ├── knee_pitch_r.STL
│   └── ankle_pitch_r.STL
├── qmini.urdf                 # 机器人URDF文件
├── placo_defaults.json        # 默认参数配置
├── placo_presets/            # 预设参数
│   ├── fast.json
│   ├── medium.json
│   └── slow.json
└── README.md                 # 本说明文件
```

## 调试建议

1. **首次测试**: 建议使用慢速模式进行初始测试
2. **参数调整**: 根据实际机器人尺寸调整几何参数
3. **稳定性**: 如果机器人不稳定，可以增加双支撑比例
4. **速度**: 逐步增加速度，观察稳定性变化

## 注意事项

- 确保所有STL文件都在assets目录中
- 关节限制已在代码中配置，无需额外设置
- 如果机器人尺寸与默认参数不匹配，请相应调整几何参数
