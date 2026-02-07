### 📚 ***[核心功能指南](zh-Core-Features-Guide)*** | ***[常见问题](zh-FAQ)*** | ***[更新日志](zh-Changelog)***

***[主页](Home)*** | ***[English Documentation](en-Getting-Started)***

---

# 快速入门

本指南将引导您在5分钟内，使用本插件创建一个拥有基础属性（生命值）和移动能力的角色。

## 前提条件
已安装 **Jade GAS Game Starter** 插件。  *从[Fab]()下载*(插件上架成功后更新)。

## 开始

* ### 步骤 1：生成你的第一个AttributeSet
1.  打开"Attribute Generator"窗口。(安装并启用该插件后, 在UE编辑器工具栏中会出现插件图标)。
2.  在弹出的窗口中, 在左侧的"Source File"面板中, 你可以管理由该插件为本项目创建的创建的所有AttributeSet。

* ### 步骤 2：设置你的第一个AttributeSet
1. 双面左侧的"Source File"面板中的任意一条AttributeSet条目,进入编辑模式。在此处新建文件后, 不会在磁盘生成文件,只有在右侧Detail面板点击生成后, 才会在磁盘生成文件。
2. 中间面板为代码预览窗口, 不可修改。
3. 右侧"Detail"面板为选中AttributeSet条目的详细属性设置面板。
   * File

        | 名称           | 说明                                                         |
        |--------------|------------------------------------------------------------|
        | Name         | 文件名,决定最终生成的AttributeSet代码的文件名                              |
        | Modular      | 项目中所有c++模块列表, 表示当前AttributeSet所属模块, 如果为纯蓝图项目, 则为"None"     |
        | Authority    | AttributeSet权限, 可选值为Public, Private, Root                  |
        | Modular Path | 项目Modular路径, 确定AttributeSet主目录                             |
        | Hader Path   | 最终生成的AttributeSet的.h文件路径, 由Authority和Modular Path决定,不可修改   |
        | Source Path  | 最终生成的AttributeSet的.cpp文件路径, 由Authority和Modular Path决定,不可修改 |

   * Attribute
   
     | 名称            | 说明                                                                                                                         |
     |---------------|----------------------------------------------------------------------------------------------------------------------------|
     | AttributeName | 属性名,如: Health                                                                                                              |
     | IsNotify      | *[bate]* 属性值改变时发出通知, 如果为true                                                                                               |
     | IsReplicated  | 是否支持网络复制                                                                                                                   |
     | IsGenerateMax | 是否生成最大属性, 如果为true. 如: MaxHealth                                                                                            |
     | IsClampValue  | *[bate]* 是否限制属性最大值与最小值                                                                                                     |
     | ClampModel    | *[bate]* 如果IsClampValue为true时, 选择限制属性最大值与最小值的方式, Max或Custom. 如果IsGenerateMax为false, 则只能是Custom , 否则用最大属性(如:MaxHealth)做为最大值 |  
     | MinValue      | *[bate]* 如果IsClampValue为true时, 限制属性的最小值                                                                                    |
     | MaxValue      | *[bate]* 如果IsClampValue为true & ClampModel为Custom时, 限制属性的最大值                                                                |

* ### 步骤 3：设置你的第一个AttributeSet
---

**上一页:** ***[核心功能指南](zh-Core-Features-Guide)*** **下一页:** **[常见问题](zh-FAQ)**
