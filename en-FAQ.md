### 📚 **[Getting Started](en-Getting-Started)** | **[Core Features Guide](en-Core-Features-Guide)** | **[Changelog](en-Changelog)**

***[Home](Home)*** | ***[中文文档](zh-FAQ)***

---
# FAQ

1. #### Q: What should I do if the attributes created with the Visual AttributeSet Generator cannot be modified during game runtime?
   1. First, confirm that the AttributeSet Management Component is attached to the corresponding Actor and the component is enabled (enabled by default) — this component is the core support for instantiating and adding the AttributeSet to the Actor;
   2. Ensure that the AttributeSet has been added to the AttributeSet Management Component;
   3. Check if the GameplayEffect parameter settings are correct.
2. #### Q: Why can't I find the AttributeSet Management Component in the player's attribute panel?
   1. By default, the player's AttributeSet Management Component, AbilitySystemComponent, and other related components are all attached to the PlayerState.
3. #### Q: What core classes are included in the one-click generated GAS framework, and can they be customized and extended?
   1. The core classes generated with one click include: GAS-integrated Character, Player, NPC, PlayerController, GameModeBase, PlayerState, etc.;
   2. Custom extension is supported: All generated classes are blueprint-inheritable C++ base classes. You can create subclasses in Blueprints to add custom logic, or directly modify the generated C++ code (the plugin will not overwrite user-defined extended content);
   3. It is recommended to retain the core logic of the AttributeSet Management Component during extension to avoid damaging the automatic attachment and synchronization mechanism of attributes.
4. #### Q: What to do if the prompt "C++ compiler not found" appears when converting a Blueprint-only project to a C++ project?
   1. Confirm that Visual Studio is installed, and the components such as "Game Development with C++" and "Unreal Engine Installation Tools" are checked. *[UE Official Documentation](https://dev.epicgames.com/documentation/zh-cn/unreal-engine/setting-up-visual-studio-development-environment-for-cplusplus-projects-in-unreal-engine)*;
   2. Close the compilation tools before conversion, and ensure that there are no unsaved changes in the project to avoid compiler call failures caused by file locking during the conversion process.

5. #### Q: Failed to convert a blueprint-only project to a C++ project?
   1. Please manually compile the project and restart the UE Editor.
---

**Last Step:** ***[Getting Started](en-Getting-Started)*** **Next Step:** ***[Changelog](en-Changelog)***