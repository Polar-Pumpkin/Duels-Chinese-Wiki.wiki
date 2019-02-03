# 命令权限
| 权限 | 命令                 |
| ---------- | ------- |
| duels.duel (默认值: true) | /duel |
| duels.queue  | /duel queue |
| duels.stats  | /duel stats |
| duels.stats.others | /duel stats [玩家名]  |
| duels.toggle | /duel toggle |
| duels.top | /duel top |
| duels.spectate | /spectate |
| duels.admin | /duels |

# 其他权限
| 权限 | 介绍                                                       |
| ---------- | ----------- |
| duels.kits.\<装备包名\> | 如果一个装备包启用了 usePermission 配置选项, 只有拥有与之对应的权限节点才可使用此装备包. |
| duels.kits.* | 允许使用所有启用了 usePermission 配置选项的装备包. |
| duels.spectate.anonymously | 允许不提醒对方就能观战他人的决斗. |
| duels.teleport.bypass | 允许玩家在决斗中传送走, 就算在配置文件中启用了 `prevent-teleport-to-match-players` 配置选项也能被忽略. |
| duels.use.\<决斗邀请设置名\> | 如果一项决斗邀请设置启用了 usePermission 配置选项, 只有拥有与之对应的权限节点才可在发起决斗邀请时配置此决斗邀请设置. |
| duels.use.* | 允许配置所有启用了 usePermission 配置选项的决斗邀请设置. |
| duels.admin | 上面列出的所有权限节点的父级权限节点. |