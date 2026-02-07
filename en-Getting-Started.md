### 📚 **[Core Features Guide](en-Core-Features-Guide)** | **[FAQ](en-FAQ)** | **[Changelog](en-Changelog)**

***[Home](Home)*** | ***[中文文档](zh-Getting-Started)***

---
# Getting Started

This guide will walk you through creating a character with basic attributes (Health) and movement capabilities using this plugin in 5 minutes.

## Prerequisites
The **Jade GAS Game Starter** plugin is installed. Download from [Fab]() (to be updated after the plugin is listed).

## Started

* ### Step 1: Create Your First AttributeSet
1.  Open the **Attribute Generator** window (after installing and enabling the plugin, a dedicated icon for the plugin will appear in the UE Editor toolbar; click it to open the window).
2.  After the window pops up, the **Source File** panel on the left will display all AttributeSets created by the plugin for the current project, where you can manage these AttributeSets uniformly.

* ### Step 2: Configure Your First AttributeSet
1. Double-click any AttributeSet entry in the **Source File** panel on the left to enter edit mode. Note: Creating a new file in this panel will not generate physical files on the disk; files will only be generated on the disk when you click the **Generate** button in the Details panel on the right.
2. The middle panel is a code preview window and does not support manual modification.
3. The **Details** panel on the right is the detailed configuration panel for the selected AttributeSet entry, with the following configuration items:
    * File

      | Name        | Description                                                                                                                                           |
      |-------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
      | Name        | File name, which determines the name of the finally generated AttributeSet code file                                                                  |
      | Modular     | List of all C++ modules in the project, representing the module to which the current AttributeSet belongs (set to "None" for blueprint-only projects) |
      | Authority   | Access level of the AttributeSet, optional values: Public, Private, Root                                                                              |
      | Module Path | Project module path, used to determine the main storage directory for AttributeSet code files                                                         |
      | Header Path | Path of the finally generated AttributeSet header file (.h), automatically determined by Access Level and Module Path (non-editable)                  |
      | Source Path | Path of the finally generated AttributeSet source file (.cpp), automatically determined by Access Level and Module Path (non-editable)                |

    * Attribute

      | Name          | Description                                                                                                                                                                                                                                                        |
      |---------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
      | AttributeName | Attribute name, e.g.: Health                                                                                                                                                                                                                                       |
      | IsNotify      | *[Beta]* Whether to trigger a notification when the attribute value changes (true if checked)                                                                                                                                                                      |
      | IsReplicated  | Whether to enable network replication for this attribute                                                                                                                                                                                                           |
      | IsGenerateMax | Whether to automatically generate the corresponding "max attribute" (e.g., MaxHealth will be automatically generated when Health is configured if set to true)                                                                                                     |
      | IsClampValue  | *[bate]* Whether to limit the range of maximum/minimum values for this attribute                                                                                                                                                                                   |
      | ClampModel    | *[bate]* Only takes effect when Clamp Value Range is true: Select the way to limit the attribute value (Max/Custom). If IsGenerateMax is false, only Custom is available; otherwise, the auto-generated max attribute (e.g., MaxHealth) is used as the upper limit |  
      | MinValue      | *[bate]* Only takes effect when Clamp Value Range is true: Set the minimum value limit for this attribute                                                                                                                                                          |
      | MaxValue      | *[bate]* Only takes effect when Clamp Value Range is true and Clamping Mode is Custom: Set the maximum value limit for this attribute                                                                                                                              |

* ### Step 3: Convert to a C++ Project or Generate AttributeSet Files
1. Convert to a C++ Project
    * If your project is a blueprint-only project, the Convert To C++ Project button will be displayed in the Details panel; clicking it will automatically generate the Sources directory, .Build.cs, and other necessary files in the project directory, and add the required dependent modules automatically. Conversion failed? Refer to *[FAQ](en-FAQ)*
    * You can also convert manually in the following ways:
        * Select the **C++ Project** type directly when creating the project;
        * Complete the conversion from a blueprint-only project to a C++ project via the **New C++ Class** function in the UE Editor.
2. Generate AttributeSet Files
    * Click the **Generate** button in the Details panel, and the plugin will automatically generate the header and source files for the AttributeSet;
    * After code generation is complete, you need to manually compile the project and restart the UE Editor to make the newly generated AttributeSet take effect.

* ### Step 4: Bind an AttributeSet to an Actor
    * Right-click in the UE Content Browser, select the **JadeGame** category, then choose **PlayerState** or **NPC** (these two types of Actors have AbilitySystemComponent and AttributeSetComponent attached by default);
    * In the Details panel of the newly created Actor's editor, find the **Jade** category and directly add the generated AttributeSet (you can also add AttributeSets created in other ways);
    * To add an AttributeSet to other types of Actors:
        * First, manually attach AbilitySystemComponent and AttributeSetComponent to the Actor;
        * Then add the AttributeSet to be bound to the Actor in AttributeSetComponent;
    * If you do not need to use AttributeSetComponent, you can directly bind the AttributeSet to the Actor manually in the C++ editor.

* ### Step 5: Create a PlayerController and Configure Input Mappings
    * Right-click in the UE Content Browser, select the **JadeGame** category, and click **PlayerController** to create a new player controller;
    * In the Details panel of the newly created PlayerController's editor, find the **Jade | Input** category, and add input mapping rules and corresponding Abilities here;
    * ***Note***：The name of the callback function assigned to the input mapping must start with **Actor_** (e.g.: Actor_Move).

* ### Step 6: Apply Actors and Run the Game
    * Create a new GameModeBase, and specify the core classes such as the created PlayerState and PlayerController in its configuration panel;
    * Launch the game after completing the configuration. At this point, you have completed the basic application of the plugin and can test the character's Health attribute and movement capabilities.

---

**Last Step:** ***[Core Features Guide](en-Core-Features-Guide)*** **Next Step:** **[FAQ](en-FAQ)**
