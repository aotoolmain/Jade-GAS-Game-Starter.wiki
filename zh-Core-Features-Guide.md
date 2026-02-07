### 📚 **[快速入门](zh-Getting-Started)** | **[常见问题](zh-FAQ)** | **[更新日志](zh-Changelog)**

***[主页](Home)*** | ***[English Documentation](en-Core-Features-Guide)***

---

# 核心功能指南

### 描述
本插件旨在简化虚幻引擎GAS的学习与应用。它提供可视化工具一键生成AttributeSet，并内置快捷模板，可迅速创建配套的Character、PlayerController等核心蓝图，助您快速启动和构建GAS项目。

### 功能
* **可视化AttributeSet生成器**
> 通过内置的编辑器工具，无需编写C++代码，即可直观地定义和管理角色属性（如生命值、魔法值、攻击力等），极大简化了GAS的数据层配置。

* **AttributeSet管理组件**
> 该组件可自动将其管理的 AttributeSet 实例附加至挂载了此组件的 Actor（如角色、NPC 等游戏对象）上，全程无需开发者手动编写任何 C++ 绑定代码。这一自动化流程既规避了手动编码易出现的附加错误，也大幅降低了 AttributeSet 与游戏对象集成的操作成本，与可视化生成器形成高效互补。

* **输入映射与Ability管理**
> 你可在 PlayerController 的专属配置面板中，配置输入映射与Ability。

* **纯蓝图项目转C++项目**
> 本插件的核心功能AttributeSet生成器基于C++模块实现，这是AttributeSet的特性，能为您的项目提供更强大的性能和扩展性。为方便使用，插件可协助您将现有的纯蓝图项目快速转换为C++项目（需您确认），以解锁全部特性。并确保在转换前你已安装了c++编译器, 如Visual Studio。

* **开箱即用的项目模板**
> 包含预先配置好的地图与角色，提供一个可立即运行和测试的GAS基础项目，用于快速启动、学习和原型开发。

* **一键式GAS框架生成**
> 通过快捷菜单或按钮，一键生成已集成GAS组件的、功能完整的 Character、PlayerController、GameMode 等核心蓝图类。

---

**下一页:** ***[快速入门](zh-Getting-Started)***