插件使用 [bStats](https://bstats.org/plugin/bukkit/Shopkeepers/) 搜集 **匿名** 统计数据, 这有助于统计使用Shopkeepers的服务器数量, 哪一个Minecraft版本服务器使用Shopkeepers最多, 以及不同功能的使用频率.

当前信息搜集列表:

* 常规信息: 

  - 使用该插件的服务器数

  - 服务器的在线玩家数
  - 是否正版模式
  - Minecraft服务器版本
  - 插件版本
  - 服务器核心数
  - 系统架构
  - 操作系统
  - 服务器所在国家
  - Java版本

* Shopkeepers统计信息:

  - 联动插件使用情况 (Citizens, Towny, WorldGuard, Gringotts, 其他类似Vault的经济插件)
  - Shopkeepers商店数量
  - 是否使用玩家商店
  - 是否在配置中启用了某些功能 (比如. World Guard/Towny兼容, Citizens NPC商店, 即时保存, 彩色名字, 箱子保护, 清除不活跃的商店, 税率, 严格型交易物品检查, 交易记录, 禁用原版村民, ...)
  - 包含商店的世界数量

所有信息都可以在这里公开查看: https://bstats.org/plugin/bukkit/Shopkeepers/

您可以通过编辑bStats配置文件(**plugins/bStats/config.yml**)来为服务器上的所有插件禁用bStats的数据统计功能, 或者仅通过设置Shopkeepers的配置选项 **enable-metrics** 为 **false** 来防止Shopkeepers发送统计数据.
