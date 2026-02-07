### 📚 ***[核心功能指南](zh-Core-Features-Guide)*** | ***[常见问题](zh-FAQ)*** | ***[更新日志](zh-Changelog)***

***[主页](Home)*** | ***[English Documentation](en-Getting-Started)***

---

# 快速入门

本指南将引导您在5分钟内，使用本插件创建一个拥有基础属性（生命值）和移动能力的角色。

## 前提条件
已安装 **Jade GAS Game Starter** 插件。  *从[Fab]()下载*(插件上架成功后更新)。

## 开始

* ### 步骤 1：新建你的第一个AttributeSet
1.  打开「Attribute Generator」窗口（插件安装并启用后，UE 编辑器工具栏会显示该插件专属图标，点击即可打开）；打开「Attribute Generator」窗口（插件安装并启用后，UE 编辑器工具栏会显示该插件专属图标，点击即可打开）；
2.  弹出窗口后，左侧的「Source File」面板会展示该插件为当前项目创建的所有 AttributeSet，你可在此面板中统一管理这些 AttributeSet。

* ### 步骤 2：设置你的第一个AttributeSet
1. 双击左侧「Source File」面板中的任意一条 AttributeSet 条目，即可进入编辑模式。注意：在此面板新建文件后，不会立即在磁盘生成物理文件，仅当你在右侧「Detail」面板点击 “Generate” 按钮后，文件才会实际生成到项目磁盘中；
2. 中间面板为代码预览窗口，仅用于查看生成后的代码效果，不支持手动修改；
3. 右侧「Detail」面板是当前选中 AttributeSet 条目的详细配置面板，具体配置项如下：
   * File

        | 名称          | 说明                                                                     |
        |-------------|------------------------------------------------------------------------|
        | Name        | 文件名，决定最终生成的 AttributeSet 代码文件的名称                                       |
        | Modular     | 项目中所有 C++ 模块列表，代表当前 AttributeSet 所属模块；纯蓝图项目需设为「None」                   |
        | Authority   | AttributeSet 权限等级，可选值：Public、Private、Root                              |
        | Module Path | 项目模块路径，用于确定 AttributeSet 代码文件的主存储目录                                    |
        | Header Path | 最终生成的 AttributeSet 头文件（.h）路径，由 Authority 和 Modular Path 自动决定，不可手动修改    |
        | Source Path | 最终生成的 AttributeSet 源文件（.cpp）路径，由 Authority 和 Modular Path 自动决定，不可手动修改  |

   * Attribute
   
     | 名称            | 说明                                                                                                                                       |
     |---------------|------------------------------------------------------------------------------------------------------------------------------------------|
     | AttributeName | 属性名称，示例：Health（生命值）                                                                                                                      |
     | IsNotify      | *[Beta]* 属性值变更时是否触发通知（勾选为 true）                                                                                                          |
     | IsReplicated  | 是否开启该属性的网络复制功能                                                                                                                           |
     | IsGenerateMax | 是否自动生成对应的 “最大属性”（勾选为 true 时，如配置 Health 会自动生成 MaxHealth）                                                                                  |
     | IsClampValue  | *[bate]* 是否限制该属性值的最大 / 最小值范围                                                                                                             |
     | ClampModel    | *[bate]* 仅当 IsClampValue 为 true 时生效：选择属性值限制方式（Max/Custom）；若 IsGenerateMax 为 false，仅可选择 Custom；若为 true，默认以自动生成的最大属性（如 MaxHealth）作为该属性的上限值 |  
     | MinValue      | *[bate]* 仅当 IsClampValue 为 true 时生效：设置该属性的最小值限制                                                                                          |
     | MaxValue      | *[bate]* 仅当 IsClampValue 为 true 且 ClampModel 为 Custom 时生效：设置该属性的最大值限制                                                                    |

* ### 步骤 3：转为c++项目或生成AttributeSet文件
1. 转为c++项目
   * 若你的项目是纯蓝图项目，「Detail」面板会显示「Convert To C++ Project」按钮；点击后插件会自动在项目目录下生成 Sources 目录、.Build.cs 等必要文件，并自动添加所需的依赖模块。转换失败？参考*[常见问题](zh-FAQ)*
   * 你也可通过以下方式手动转换:
     * 创建项目时直接选择「C++ 项目」类型;
     * 在 UE 编辑器中通过「新建 C++ 类」功能完成纯蓝图项目到 C++ 项目的转换。
2. 生成AttributeSet文件
   * 点击「Detail」面板中的「Generate」按钮，插件会自动生成 AttributeSet 的头文件和源文件；
   * 代码生成完成后，需手动编译项目并重启 UE 编辑器，使新生成的 AttributeSet 生效。

* ### 步骤 4：为Actor绑定AttributeSet
  * 在 UE 资源浏览器中右键，选择「JadeGame」分类，再选择「PlayerState」或「NPC」（这两类 Actor 已默认挂载 AbilitySystemComponent 和 AttributeSetComponent）；
  * 在新建 Actor 的编辑器「细节」面板中，找到「Jade」分类，直接添加已生成的 AttributeSet 即可, 也可添加其他方式创建的AttributeSet；
  * 若需为其他类型 Actor 添加 AttributeSet：
    * 先手动为该 Actor 挂载 AbilitySystemComponent 和 AttributeSetComponent；
    * 再在 AttributeSetComponent 中添加要为Actor绑定的 AttributeSet；
  * 如果你不需要使用 AttributeSetComponent，可直接在 C++ 编辑器中手动为 Actor 绑定 AttributeSet。

* ### 步骤 5：创建 PlayerController 并配置输入映射
  * 在 UE 资源浏览器中右键，选择「JadeGame」分类，点击「PlayerController」创建新的玩家控制器；
  * 在新建 PlayerController 的编辑器「细节」面板中，找到「Jade | Input」分类，在此处添加输入映射规则和对应的 Ability；
  * ***注意***：为输入映射分配的回调函数名称必须以「Actor_」开头（示例：Actor_Move）。

* ### 步骤 6：应用 Actor 并运行游戏
  * 新建 GameModeBase，在其配置面板中指定已创建的 PlayerState、PlayerController 等核心类；
  * 完成配置后启动游戏，至此你已完成该插件的基础应用，可测试角色的生命值属性和移动能力。
---

**上一页:** ***[核心功能指南](zh-Core-Features-Guide)*** **下一页:** **[常见问题](zh-FAQ)**
