# 青少年体能动作库 - 技术规格文档

## 1. Concept & Vision

专业级青少年体能动作库，遵循NSCA-CSCS体系，融合趣味与科学性。界面简洁直观，动作演示清晰，帮助教练快速筛选适配6-18岁青少年的训练动作。

## 2. Design Language

**Aesthetic Direction:** 专业运动科技风格，绿色主调，圆角卡片，轻盈阴影

**Color Palette:**
- Primary: #10b981 (翠绿)
- Secondary: #059669 (深绿)
- Accent: #f59e0b (橙黄强调)
- Background: #f8fafc
- Card: #ffffff
- Text Primary: #1e293b
- Text Secondary: #64748b
- Border: #e2e8f0

**Typography:**
- Font: Inter, system-ui, sans-serif
- Headings: 700 weight
- Body: 400-500 weight
- Size scale: 12/14/16/20/24/32px

**Spatial System:**
- Base unit: 8px
- Card padding: 24px
- Grid gap: 20px
- Border radius: 16-24px

**Motion Philosophy:**
- 卡片悬浮: translateY(-6px), 300ms ease
- 筛选切换: opacity transition, 200ms
- 模态弹出: scale + fade, 300ms

## 3. Layout & Structure

**Header:** 固定顶部，Logo + 搜索 + 年龄筛选快捷入口

**主内容区:**
1. 分类导航栏 - 八大素质 + 部位筛选
2. 动作卡片网格 - 响应式 3-4 列
3. 分页/加载更多

**动作卡片结构:**
- SVG动作示意（顶部）
- 动作名称 + 难度星级
- 适配年龄标签
- 素质类别标签
- 重点/难点标签
- 展开详情按钮

**详情模态框:**
- 大图动作演示
- 动作名称（中英）
- 素质分类
- 适配年龄与性别
- 动作要点（详细描述）
- 重难点标注
- 禁忌与注意事项
- 进阶/退阶变体

## 4. Features & Interactions

### 核心功能
- **分类筛选:** 按八大素质/身体部位/年龄段多维筛选
- **搜索:** 实时搜索动作名称
- **难度选择:** 1-5星难度筛选
- **动作详情:** 点击卡片展开完整说明
- **年龄适配:** 自动高亮适龄动作

### 交互细节
- 筛选器: 点击即时响应，无延迟
- 卡片hover: 轻微上浮 + 阴影加深
- 详情展开: 模态框居中弹出
- 年龄标签: 不同年龄段不同颜色

### 空状态
- 筛选无结果: 显示"暂无匹配动作"提示

## 5. Component Inventory

### FilterTab 筛选标签
- Default: 白底灰字
- Hover: 浅绿背景
- Active: 渐变绿底白字

### ActionCard 动作卡片
- Default: 白底圆角，轻阴影
- Hover: 上浮6px，阴影加深
- Contains: SVG图、名称、标签

### AgeTag 年龄标签
- 6-9岁: 蓝色 #3b82f6
- 10-12岁: 绿色 #10b981
- 13-15岁: 橙色 #f59e0b
- 16-18岁: 紫色 #8b5cf6

### DifficultyStar 难度星级
- 1星: 入门
- 2-3星: 基础
- 4-5星: 进阶级

### Modal 详情模态框
- 全屏遮罩 rgba(15,23,42,0.6)
- 白色内容框，最大宽度600px
- 关闭按钮右上角

## 6. Technical Approach

- **Framework:** Vue 3 CDN
- **Styling:** Vanilla CSS with CSS Variables
- **Icons:** SVG inline
- **动作图:** 纯SVG绘制（简洁人形图标）
- **Data:** 内嵌JSON动作数据库
- **响应式:** CSS Grid + Flexbox

## 7. 动作数据库结构

### CSCS八大核心素质
1. 力量 Strength
2. 力量耐力 Strength Endurance
3. 爆发力 Power
4. 速度 Speed
5. 敏捷性 Agility
6. 协调性 Coordination
7. 平衡性 Balance
8. 柔韧性 Flexibility

### 身体部位
- 上肢推 Upper Push
- 上肢拉 Upper Pull
- 下肢蹲 Lower Squat
- 下肢跳 Lower Jump
- 核心稳定 Core Stability
- 核心旋转 Core Rotation

### 年龄分组
- 儿童早期: 6-9岁
- 儿童中期: 10-12岁
- 青春期早期: 13-15岁
- 青春期后期: 16-18岁

### 动作元数据
```
{
  id: number,
  name: string (中文名),
  nameEn: string (英文名),
  category: string[],
  bodyPart: string[],
  ageRange: [min, max],
  difficulty: 1-5,
  equipment: string[],
  keyPoints: string[],     // 动作要点
  focusPoints: string[],   // 重点
  difficulties: string[],  // 难点
  cautions: string[],      // 注意事项
  regression: string,      // 退阶动作
  progression: string      // 进阶动作
}
```
