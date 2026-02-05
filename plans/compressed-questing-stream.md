# AI 食品卡路里分析应用 - 实现计划

## 产品概述

一款通过拍照或上传食物图片，AI自动识别食物并估算卡路里和营养成分的健康饮食助手。

## 设计灵感

- 健康类应用如 MyFitnessPal、薄荷健康的清新风格
- 简洁的卡片式布局
- 翠绿色主色调，象征健康与自然

## 第一版核心功能

### 1. 主页 - 今日摄入概览
- 圆环进度图显示卡路里摄入进度
- 营养素（蛋白质/碳水/脂肪）进度条
- 今日餐食记录列表
- 快速添加按钮

### 2. 图片上传功能
- 支持拍照/相册上传
- 图片预览确认
- 拖拽上传（桌面端）

### 3. AI 分析结果展示
- 加载动画
- 识别的食物列表
- 份量调节
- 营养成分网格

### 4. 历史记录
- 简单列表展示已记录的餐食

## 设计系统

### 配色方案
```
Primary: #22C55E (翠绿色)
Secondary: #F97316 (活力橙 - 卡路里)
Protein: #3B82F6 (蓝色)
Carbs: #EAB308 (黄色)
Fat: #EF4444 (红色)
Background: #FAFAF9
```

### 动画效果
- 页面过渡: fade + slide
- 分析加载: 脉冲扫描动画
- 数字变化: 滚动动画
- 进度条: 填充动画

## 需创建的文件

### 页面
- `src/pages/Index.tsx` - 主页（改造）
- `src/pages/Capture.tsx` - 拍照/上传页
- `src/pages/Result.tsx` - 分析结果页

### 组件
- `src/components/layout/BottomNav.tsx` - 底部导航
- `src/components/home/CalorieRing.tsx` - 卡路里圆环
- `src/components/home/NutrientBars.tsx` - 营养素进度条
- `src/components/home/MealCard.tsx` - 餐食卡片
- `src/components/capture/ImageUploader.tsx` - 图片上传
- `src/components/result/AnalysisLoading.tsx` - 分析加载
- `src/components/result/FoodItem.tsx` - 食物项
- `src/components/result/NutritionGrid.tsx` - 营养网格

### 状态管理
- `src/stores/mealStore.ts` - 餐食记录 (Zustand)

### 类型定义
- `src/types/food.ts` - 食物和营养类型

## 需修改的文件

- `src/index.css` - 设计系统颜色变量
- `tailwind.config.ts` - 扩展颜色配置
- `src/App.tsx` - 添加路由

## AI 集成

使用 `ai-integration` skill 集成图像识别能力，用于：
- 识别图片中的食物种类
- 估算食物份量
- 计算营养成分

## 验证方式

1. 运行开发服务器 `pnpm run dev`
2. 测试图片上传功能
3. 验证 AI 分析返回结果
4. 检查响应式布局（移动端/桌面端）
5. 确认所有页面路由正常
