### 📚 **[Getting Started](en-Getting-Started)** | **[FAQ](en-FAQ)** | **[Changelog](en-Changelog)**

***[Home](Home)*** | ***[中文文档](zh-Core-Features-Guide)***

---
# Core Features Guide

### Description
This plugin is designed to simplify the learning and application of Unreal Engine's GAS. It offers a visual tool to automatically generate AttributeSet, and includes built-in quick templates that can quickly create the corresponding core blueprints such as Character and PlayerController, helping you quickly start and build GAS projects.

### Features
* **Visual AttributeSet Generator**
> Intuitively define and manage character attributes (e.g., Health, Mana, Attack Power) without writing any C++ code, which greatly streamlines the data layer configuration of the Gameplay Ability System (GAS).

* **AttributeSet Management Component**
> This component automatically attaches the AttributeSet instances it manages to the Actor (e.g., characters, NPCs, and other game objects) to which it is attached, eliminating the need for developers to manually write any C++ binding code throughout the process. This automated workflow not only avoids attachment errors that are prone to occur with manual coding but also significantly reduces the operational cost of integrating AttributeSets with game objects, forming an efficient complement to the Visual AttributeSet Generator.

* **Input Mapping & Ability Management**
> You can configure Input Mappings and Abilities in the dedicated configuration panel of PlayerController.

* **Blueprint-only Project to C++ Project Conversion**
> The plugin’s core feature—the AttributeSet Generator—is built on C++ modules, a native characteristic of AttributeSet that delivers enhanced performance and scalability for your project. For ease of use, the plugin can assist you in quickly converting your existing blueprint-only project to a C++ project (**subject to your confirmation**). Please ensure a C++ compiler (e.g., Visual Studio) is installed before conversion to unlock all features.

* **Out-of-the-Box Blueprint Template**
> Incorporates preconfigured maps and characters, and provides a fully functional GAS-based base project that is ready for immediate run and testing—ideal for rapid project bootstrapping, learning and prototyping.

* **One-Click GAS Framework Generation**
> Generate fully functional core blueprint classes (including Character, PlayerController and GameMode) with pre-integrated GAS components in one click, accessible via shortcut menus or dedicated buttons.


---

**Next Step:** ***[Getting Started](en-Getting-Started)***