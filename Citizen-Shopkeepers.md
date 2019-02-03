## NPC商店 | Citizen Shopkeepers

Shopkeepers支持 **(实验性功能)将 Citizens NPC** 创建为商店对象 (默认禁用, 详情查看 **配置文件 | Configuration** 页面). 这个功能需要安装 [Citizens](https://www.spigotmc.org/resources/citizens.13811/) 插件.

此功能允许使用实体来创建商店, 这是一个Shopkeepers本体不支持的功能, 因为这么做会大幅度增加维护插件的工作量. 举个例子就是玩家NPC和各种怪物类型, 也支持Citizens NPC的附加功能, 比如自定义行为 (说话, 行走, 以及其他.).

创建Citizens NPC商店所需的权限节点为 `shopkeeper.citizen`.

你可以通过运行 `/shopkeeper npc` 这个命令来创建一个管理员Citizens NPC商店.  
另外, 你可以为已经存在的Citizens NPC添加一个 `'shopkeeper'` 标记, 然而, 更推荐使用上述命令来创建Citizens NPC商店.

管理员Citizens NPC商店默认情况下以村民作为实体类型. 你需要使用Citizens命令来更改NPC的实体类型.

玩家Citizens NPC商店将自动设置为名字为店主的玩家实体. 插件还有一个配置选项来决定玩家是否有权限自主重命名Citizens NPC商店的玩家实体 (默认值: `false`).