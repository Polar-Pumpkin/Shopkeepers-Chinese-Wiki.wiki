通常不需要命令来创建或设置商店. 因此， 列出大多数的命令仅管理员可使用. 有关每一条命令所需要的权限节点信息可以在 **权限 | Permissions** 页面找到.

### 插件帮助(Help)

运行 **/shopkeepers help** 命令可以列出所有可用命令列表. 玩家没有所需权限来运行的命令会被自动过滤掉.

### 通过命令创建 Shopkeeper 商店

可以通过看向一个方块同时运行 **/shopkeepers [商店类型] \[实体类型]** 指令来创建管理员商店. 玩家可以在配置文件中允许玩家通过命令创建商店时看向一个箱子运行同样的命令来创建一个玩家商店.

### 重载插件(Reload)

你可以使用 **/shopkeepers reload** 命令来重载插件. 这将会保存所有修改同时重载配置文件.

### 调试模式(Debug)

使用 **/shopkeepers debug** 命令来开关调试模式. 此模式会向控制台输出调试信息(有时很有用).
另外还有一个 **/shopkeepers checkitem** 命令, 将会输出手持物品和下一格物品的调试信息.  
然后 **/shopkeepers check** 命令将会输出一些有用的统计信息, 比如已加载的区块数量, 已加载的Shopkeepers商店数量还有运算AI和重力所需的时间.

### 列表(List)

使用 **/shopkeeper list [player|'admin'] \[页码]** 来列出所有玩家商店(如果未指定玩家或'admin'), 如果指定玩家或者是'admin'将会显示指定玩家拥有的商店或所有管理员商店. 显示内容将会被分成很多页.

### 删除(Remove)

使用 **/shopkeeper remove [player|'all'|'admin']** 来删除所有玩家商店 (如果未指定玩家或'admin'), 指定玩家的所有商店, 或者所有管理员商店. 此命令需要玩家通过 **/shopkeeper confirm** 命令确认执行.

### 远程控制(Remote)

**/shopkeepers remote \<商店名>** 允许你远程打开一个 **管理员** 商店的交互菜单来刷新它们的名字, id或者UUID.

### 转移从属关系(Transfer)

使用 **/shopkeepers transfer \<新主人>**来转移一个Shopkeepers商店的主人关系给另一玩家. 使用此命令时必须看向一个Shopkeepers商店的源箱子.

### 交易权限(Trading permission)

使用 **/shopkeepers setTradePerm \<商店ID> \<交易权限|-|?>** 来设置, 删除 (-) 或者显示 (?) 一个通过Shopkeepers商店ID, UUID或名字指定的管理员商店当前的交易权限. 玩家若想和此Shopkeepers商店交易需要拥有此此交易权限, 可选作为全局交易权限需求.

### 出租(Hire)

使用 **/shopkeepers setforhire** 来设置一个玩家商店为出租状态. 手持租下此商店的花费物品, 运行此命令时需要看向一个Shopkeepers商店源箱子. 此功能允许其他玩家通过花费一定物品来暂时获得此Shopkeepers商店的主人关系.