# 纸牌游戏程序设计文档

## 1. 项目概述
本项目是基于 **Cocos2d-x-3.17 (C++)** 引擎开发的 TriPeaks 玩法纸牌游戏。项目采用严格的工程化标准开发，实现了金字塔布局、点击消除、自动补牌、无限回退（Undo）及胜负判定等核心功能。

---

## 2. 系统架构设计 (MVC模式)
本项目遵循 **MVC (Model-View-Controller)** 架构设计原则，确保逻辑与显示分离，提升代码的可维护性。

### 2.1 模块职责
* **Model (数据层): `CardModel`**
    * 负责存储单张卡牌的核心数据（花色、点数、正反面状态）。
    * 纯数据类，不包含任何渲染逻辑，支持序列化。

* **View (视图层): `GameView`, `CardView`**
    * `CardView`: 负责单张卡牌的渲染（拼图显示）、触摸事件处理及飞行动画。
    * `GameView`: 负责整体游戏场景的布局（金字塔结构、手牌堆）及 UI 显示（回退按钮、结算文字）。

* **Controller (控制层): `GameController`**
    * 负责游戏的初始化逻辑，生成 52 张洗好的扑克牌数据，管理数据的生命周期。
    * 

---

## 3. 核心算法逻辑

### 3.1 消除规则
点击桌面牌时，计算其与当前底牌（Active Card）的点数差：
* **基本规则**: `abs(Target - Active) == 1`
* **特殊规则**: `abs(Target - Active) == 12` (支持 K 与 A 的首尾互连)
* **花色规则**: 无视花色，只看点数。

### 3.2 历史记录与回退 (Undo Stack)
使用 `std::stack<HistoryRecord>` 结构记录每一步的操作。结构体包含：
* `movedCard`: 被移动的卡牌对象。
* `originalCover`: 移动前被覆盖的底牌。
* `startPos` / `startZOrder`: 用于 UI 恢复原始位置和层级。
* `MoveType`: 枚举类型（`FromDrawPile` 或 `FromBoard`），用于区分操作来源。

**回退流程**:
1. 弹栈获取最近一次 `HistoryRecord`。
2. 将当前的 Active Card 飞回 `startPos` 并恢复 `startZOrder`。
3. 恢复 `originalCover` 的显示状态。
4. 根据 `MoveType` 将牌归还给桌面列表或手牌堆列表。

---

## 4. 系统扩展性指南 (加分项)
本系统的代码结构经过模块化设计，具备极强的扩展性。以下演示如何在现有架构下添加新功能。

### 4.1 扩展场景一：添加新类型卡牌（如“赖子牌/Joker”）
**需求**: 添加一张可以匹配任何点数的“赖子牌”。

**实现步骤**:
1.  **定义类型**: 在 `GameTypes.h` 的 `CardFace` 枚举中添加 `Joker = 99`。
2.  **数据生成**: 在 `GameManager` 生成牌组时，额外插入 `Joker` 类型的 `CardModel`。
3.  **逻辑判定 (Service层)**: 
    修改 `GameRuleService::canMatch` 方法，无需修改 Controller 或 UI 代码：
    ```cpp
    static bool canMatch(const CardModel* a, const CardModel* b) {
        // 扩展逻辑：如果是 Joker，直接返回 true
        if (a->getFace() == Joker || b->getFace() == Joker) return true;
        
        // 原有逻辑
        int diff = std::abs(a->getFace() - b->getFace());
        return (diff == 1 || diff == 12);
    }
    ```
4.  **资源渲染**: 在 `CardView` 中为 Joker 返回特定的图片路径。

### 4.2 扩展场景二：添加新类型回退（如“撤销道具”）
**需求**: 游戏新增“炸弹道具”可直接消除一张牌，Undo 功能需要支持撤销此操作。

**实现步骤**:
1.  **扩展数据结构**: 在 `MoveType` 枚举中增加 `UseBomb`。
    ```cpp
    enum class MoveType { FromDrawPile, FromBoard, UseBomb };
    ```
2.  **记录操作**: 当使用道具时，记录被炸毁的牌 ID 和 `UseBomb` 类型到历史栈。
3.  **多态回退**: 修改 `GameManager::tryUndo`，增加 `switch` 分支处理：
    ```cpp
    switch (record.type) {
        case MoveType::FromBoard:
            // ... 现有逻辑
            break;
        case MoveType::UseBomb:
            // 新增逻辑：
            // 1. 将被炸毁的牌恢复到 boardCards 列表
            // 2. 增加玩家的炸弹道具数量 (+1)
            // 3. 通知 View 播放“时光倒流”特效
            break;
    }
    ```

---

## 5. 项目总结
本项目不仅实现了一个完整的 TriPeaks 纸牌游戏，更展示了清晰的软件工程思维。项目具备了良好的可测试性和可扩展性，能够轻松适应未来复杂的玩法变更（如新增卡牌、新增道具等）。