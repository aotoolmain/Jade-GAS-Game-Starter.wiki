
### 📚 **[快速入门](zh-Getting-Started)** | **[核心功能指南](zh-Core-Features-Guide)** | **[更新日志](zh-Changelog)**

***[主页](Home)*** | ***[English Documentation](en-FAQ)***

---
# 常见问题

1. #### Q：使用可视化 AttributeSet 生成器创建的属性，游戏运行时无法修改数值怎么办？
   1. 首先确认已为对应 Actor 挂载AttributeSet管理组件，且组件已启用（默认启用）—— 该组件是AttributeSet实例化并添加到Actor的核心支撑；
   2. 确保为AttributeSet管理组件添加了AttributeSet；
   3. 检查 GameplayEffect参数设置是否正确。
   
2. #### Q：玩家属性面板中找不到AttributeSet管理组件？
   1. 默认情况下, 玩家的AttributeSet管理组件, AbilitySystemComponent等均挂载在PlayerState上。
   
3. #### Q：一键生成的 GAS 框架包含哪些核心类，能否自定义扩展？
   1. 一键生成的核心类包括：集成 GAS 的Character、Player、NPC、PlayerController、GameModeBase、PlayerState等；
   2. 支持自定义扩展：所有生成的类均为 “蓝图可继承” 的 C++ 基类，你可在蓝图中创建子类并添加自定义逻辑，或直接修改生成的 C++ 代码（插件不会覆盖用户自定义的扩展内容）；
   3. 扩展时建议保留 AttributeSet 管理组件的核心逻辑，避免破坏属性的自动附加和同步机制。

4. #### Q：纯蓝图项目转换为 C++ 项目时，提示 “未找到 C++ 编译器” 该如何处理？
   1. 确认已安装 Visual Studio，且勾选了 “游戏开发与 C++”、“Unreal Engine 安装工具” 等组件。 *[UE官方文档](https://dev.epicgames.com/documentation/zh-cn/unreal-engine/setting-up-visual-studio-development-environment-for-cplusplus-projects-in-unreal-engine)*；
   2. 转换前关闭编译工具，确保项目无未保存的修改，避免转换过程中文件锁定导致的编译器调用失败。

5. #### Q：纯蓝图项目转换为 C++ 项目时，转换失败？
   1. 请手动编译项目并重启UE编辑器；
---

**上一页:** ***[快速入门](zh-Getting-Started)*** **下一页:** ***[更新日志](zh-Changelog)***