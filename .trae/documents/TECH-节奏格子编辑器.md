## 1. 架构设计

```mermaid
graph TD
    A["浏览器(index.html)"] --> B["HTML结构层"]
    A --> C["CSS样式层"]
    A --> D["JavaScript逻辑层"]
    D --> D1["Canvas绘制模块"]
    D --> D2["Audio合成模块"]
    D --> D3["播放控制模块"]
    D --> D4["预设存储模块"]
    D --> D5["导出模块"]
    E["localStorage"] --> D4
    F["JSON文件下载"] --> D5
```

纯前端单页应用，无后端服务。单HTML文件内嵌CSS和JavaScript，打开即用。

## 2. 技术描述

- **前端**：纯原生 HTML5 + CSS3 + JavaScript (ES6+)
- **绘图**：HTML5 Canvas 2D API
- **音频**：Web Audio API (AudioContext + Oscillator + GainNode)
- **存储**：浏览器 localStorage
- **导出**：Blob API + URL.createObjectURL
- **无任何外部库**，无构建工具

## 3. 文件结构

| 文件 | 作用 |
|-------|---------|
| /index.html | 唯一入口文件，包含所有HTML结构、CSS样式和JavaScript逻辑 |

## 4. 数据结构

### 4.1 节奏型数据定义

```javascript
// 节奏型数据结构
const pattern = {
  name: "My Pattern",
  bpm: 120,
  tracks: {
    kick:  [1,0,0,0, 1,0,0,0, 1,0,0,0, 1,0,0,0], // 16步，1=触发，0=不触发
    snare: [0,0,0,0, 1,0,0,0, 0,0,0,0, 1,0,0,0],
    hihat: [1,0,1,0, 1,0,1,0, 1,0,1,0, 1,0,1,0],
    tom:   [0,0,0,0, 0,0,0,0, 1,0,0,0, 0,0,0,0]
  },
  createdAt: 1234567890
};

// 预设存储结构（localStorage）
const presets = [
  { id: 1, name: "预设1", ...pattern },
  { id: 2, name: "预设2", ...pattern },
  // ... 最多5个
];
```

### 4.2 轨道配置

| 轨道 | 颜色 | 音色合成方式 |
|------|------|-------------|
| Kick(大鼓) | #ff6b6b | 正弦波 + 快速频率包络(60Hz→40Hz) + 音量包络 |
| Snare(军鼓) | #4ecdc4 | 白噪声 + 带通滤波器 + 快速衰减 |
| HiHat(踩镲) | #ffe66d | 高频方波/三角波 + 带通滤波 + 极快衰减 |
| Tom(低音鼓) | #a06cd5 | 正弦波 + 频率包络(150Hz→80Hz) + 中等衰减 |

## 5. 核心模块设计

### 5.1 Canvas绘制模块
- **尺寸**：960×240像素（每格60×60，16×4布局）
- **绘制内容**：网格线、格子填充（激活/未激活/当前步）、步编号、轨道分隔
- **交互**：监听click事件，计算点击坐标对应格子索引，切换状态

### 5.2 Audio合成模块
- 单例AudioContext，用户首次交互时初始化
- 每种鼓组独立的合成函数
- 调度器：setTimeout提前调度，按BPM计算每步时间间隔

### 5.3 播放控制模块
- 状态机：stopped / playing
- 当前步索引：0-15循环
- 每步触发：检查各轨道状态，激活则调用对应音色函数
- BPM转换：60000 / (BPM × 4) = 每步毫秒数（16分音符）

### 5.4 预设存储模块
- localStorage key: `rhythm_editor_presets`
- 最多保存5个，超出提示覆盖
- 支持：保存、加载、删除、命名

### 5.5 导出模块
- 生成JSON字符串
- 创建Blob对象
- 触发a标签download属性下载

## 6. 关键技术要点

1. **Web Audio 调度精度**：使用AudioContext.currentTime进行精确时序调度，而非单纯setTimeout
2. **用户交互触发Audio**：浏览器策略要求用户交互后才能创建AudioContext
3. **Canvas重绘优化**：仅在状态变化时重绘，播放时仅重绘当前步高亮
4. **localStorage容错**：读写时包裹try-catch，处理存储满/禁用情况
5. **移动端触摸兼容**：同时监听click和touchstart事件
