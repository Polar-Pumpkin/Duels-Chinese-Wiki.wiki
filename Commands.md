查看更多有关权限的信息, 请查阅 [权限](https://github.com/Realizedd/Duels/wiki/Permissions/) 章节.

## 目录
**[玩家命令](#player-commands)**

1. [/duel](#duel)
   - [/duel [玩家名]](#duel-username)
   - [/duel [玩家名] [钱数]](#duel-username-money)
   - [/duel accept [玩家名]](#duel-accept-username)
   - [/duel deny [玩家名]](#duel-deny-username)
   - [/duel queue](#duel-queue)
   - [/duel queue [装备包名] [钱数]](#duel-queue-kit-bet)
   - [/duel stats](#duel-stats)
   - [/duel stats [玩家名]](#duel-stats-username)
   - [/duel toggle](#duel-toggle)
   - [/duel top [wins\|losses\|装备包名]](#duel-top-winslosseskitname)
2. [/spectate](#spectate)
   - [/spectate [玩家名]](#spectate-username)

**[管理员命令](#admin-commands)**

3. [/duels](#duels)
   - [/duels create [竞技场名]](#duels-create-name)
   - [/duels set [竞技场名] [1\|2]](#duels-set-name-12)
   - [/duels delete [竞技场名]](#duels-delete-name)
   - [/duels info [竞技场名]](#duels-info-name)
   - [/duels toggle [竞技场名]](#duels-toggle-name)
   - [/duels savekit [装备包名]](#duels-savekit-name)
   - [/duels loadkit [装备包名]](#duels-loadkit-name)
   - [/duels deletekit [装备包名]](#duels-deletekit-name)
   - [/duels setitem [装备包名]](#duels-setitem-name)
   - [/duels useoption [装备包名] [usepermission\|arenaspecific]](#duels-useoption-name-usepermissionarenaspecific)
   - [/duels createqueue [钱数]](#duels-createqueue-money)
   - [/duels createqueue [钱数] [装备包名]](#duels-createqueue-money-kitname)
   - [/duels deletequeue [钱数]](#duels-deletequeue-money)
   - [/duels deletequeue [钱数] [装备包名]](#duels-deletequeue-money-kitname)
   - [/duels addsign [钱数]](#duels-addsign-money)
   - [/duels addsign [钱数] [装备包名]](#duels-addsign-money-kitname)
   - [/duels delsign](#duels-delsign)
   - [/duels list](#duels-list)
   - [/duels setrating [玩家名] [装备包名] [数值]](#duels-setrating-username-kitname-amount)
   - [/duels edit [玩家名] [wins\|losses] [数值]](#duels-edit-username-winslosses-amount)
   - [/duels resetrating [玩家名] [装备包名\|all]](#duels-resetrating-username-kitnameall)
   - [/duels reset [玩家名]](#duels-reset-username)
   - [/duels setlobby](#duels-setlobby)
   - [/duels playsound [声音名称]](#duels-playsound-name)
   - [/duels reload [模块]](#duels-reload-module)
   - [/duels reload](#duels-reload)

***

# <a name="Player Commands" href="#player-commands">•</a> 玩家命令
## <a name="duel" href="#duel">•</a> /duel
**描述:**

显示帮助页面.

**用法:**

`/duel`

**所需权限:**

`duels.duel (默认: true)`

[返回顶部](#index)

***
## <a name="/duel [username]" href="#duel-username">•</a> /duel [玩家名]
**描述:**

向一名玩家发送决斗邀请.

**用法:**

`/duel [玩家名]`

**所需权限:**

`duels.duel (默认: true)`

[返回顶部](#index)

***
## <a name="/duel [username] [money]" href="#duel-username-money">•</a> /duel [玩家名] [钱数]
**描述:**

在给定投注的情况下向一名玩家发出决斗请求.

**用法:**

`/duel [玩家名] [钱数]`

**所需权限:**

`duels.duel (默认: true)`

[返回顶部](#index)
***
## <a name="/duel accept [username]" href="#duel-accept-username">•</a> /duel accept [玩家名]
**描述:**

同意某玩家的决斗邀请.

**用法:**

`/duel accept [玩家名]`

**所需权限:**

`duels.duel (默认: true)`

[返回顶部](#index)
***
## <a name="/duel deny [username]" href="#duel-deny-username">•</a> /duel deny [玩家名]
**描述:**

拒绝某玩家的决斗邀请.

**用法:**

`/duel deny [玩家名]`

**所需权限:**

`duels.duel (默认: true)`

[返回顶部](#index)
***
## <a name="/duel queue" href="#duel-queue">•</a> /duel queue
**描述:**

打开队列匹配GUI.

**用法:**

`/duel queue`

**所需权限:**

`duels.queue`

[返回顶部](#index)
***
## <a name="/duel queue [kit] [bet]" href="#duel-queue-kit-bet">•</a> /duel queue [装备包名] [赌注]
**描述:**

进入指定装备包和投注的决斗匹配队列.

**用法:**

`/duel queue [装备包名] [赌注]`

**所需权限:**

`duels.queue`

[返回顶部](#index)
***
## <a name="/duel stats" href="#duel-stats">•</a> /duel stats
**描述:**

显示你的决斗统计信息.

**用法:**

`/duel stats`

**所需权限:**

`duels.stats`

[返回顶部](#index)
***
## <a name="/duel stats [username]" href="#duel-stats-username">•</a> /duel stats [玩家名]
**描述:**

显示指定玩家的决斗统计信息.

**用法:**

`/duel stats [玩家名]`

**所需权限:**

`duels.stats.others`

[返回顶部](#index)
***
## <a name="/duel toggle" href="#duel-toggle">•</a> /duel toggle
**描述:**

开启/关闭接收决斗邀请. 拥有 **duels.admin** 权限节点的玩家无视对方的这个设置.

**用法:**

`/duel toggle`

**所需权限:**

`duels.toggle`

[返回顶部](#index)
***
## <a name="/duel top [wins\|losses\|kitname]" href="#duel-top-winslosseskitname">•</a> /duel top [wins\|losses\|装备包名]
**描述:**

显示胜利/失败场数前十名, 或者是受到评价最好的前十名装备包.

**用法:**

`/duel top [wins|losses|装备包名]`

**所需权限:**

`duels.top`

[返回顶部](#index)
***
## <a name="/spectate" href="#spectate">•</a> /spectate
**描述:**

显示帮助信息.

**用法:**

`/spectate`

**所需权限:**

`duels.spectate`

[返回顶部](#index)
***
## <a name="/spectate [username]" href="#spectate-username">•</a> /spectate [玩家名]
**描述:**

观战一名正在决斗的玩家.

**用法:**

`/spectate [玩家名]`

**所需权限:**

`duels.spectate`

[返回顶部](#index)
***
# <a name="Admin Commands" href="#admin-commands">•</a> 管理员命令
## <a name="/duels" href="#duels">•</a> /duels
**描述:**

显示帮助信息.

**用法:**

`/duels`

**所需权限:**

`duels.admin`

[返回顶部](#index)
***
## <a name="/duels create [name]" href="#duels-create-name">•</a> /duels create [竞技场名]
**描述:**

用指定名称创建一个竞技场.

**用法:**

`/duels create [竞技场名]`

**所需权限:**

`duels.admin`

[返回顶部](#index)
***
## <a name="/duels set [name] [1\|2]" href="#duels-set-name-12">•</a> /duels set [竞技场名] [1\|2]
**描述:**

设置指定竞技场的两个传送点.

**用法:**

`/duels set [竞技场名] [1|2]`

**所需权限:**

`duels.admin`

[返回顶部](#index)
***
## <a name="/duels delete [name]" href="#duels-delete-name">•</a> /duels delete [竞技场名]
**描述:**

删除指定竞技场.

**用法:**

`/duels delete [竞技场名]`

**所需权限:**

`duels.admin`

[返回顶部](#index)
***
## <a name="/duels info [name]" href="#duels-info-name">•</a> /duels info [竞技场名]
**描述:**

查看指定竞技场的详细信息.

**用法:**

`/duels info [name]`

**所需权限:**

`duels.admin`

[返回顶部](#index)
***
## <a name="/duels toggle [name]" href="#duels-toggle-name">•</a> /duels toggle [竞技场名]
**描述:**

启用/禁用一个竞技场.

**用法:**

`/duels toggle [竞技场名]`

**所需权限:**

`duels.admin`

[返回顶部](#index)
## <a name="/duels savekit [name]" href="#duels-savekit-name">•</a> /duels savekit [装备包名]
**描述:**

用指定名称保存一个装备包.

**用法:**

`/duels savekit [装备包名]`

**所需权限:**

`duels.admin`

[返回顶部](#index)
## <a name="/duels loadkit [name]" href="#duels-loadkit-name">•</a> /duels loadkit [装备包名]
**描述:**

将指定的装备包加载到背包中.

**用法:**

`/duels loadkit [装备包名]`

**所需权限:**

`duels.admin`

[返回顶部](#index)
## <a name="/duels deletekit [name]" href="#duels-deletekit-name">•</a> /duels deletekit [装备包名]
**描述:**

删除指定的装备包.

**用法:**

`/duels deletekit [装备包名]`

**所需权限:**

`duels.admin`

[返回顶部](#index)
## <a name="/duels setitem [name]" href="#duels-setitem-name">•</a> /duels setitem [装备包名]
**描述:**

设置指定装备包在GUI上显示的物品.

**用法:**

`/duels setitem [装备包名]`

**所需权限:**

`duels.admin`

[返回顶部](#index)
## <a name="/duels useoption [name] [usepermission\|arenaspecific]" href="#duels-useoption-name-usepermissionarenaspecific">•</a> /duels useoption [装备包名] [usepermission\|arenaspecific]
**描述:**

启用/禁用指定装备包的某些配置选项.

**用法:**

`/duels useoption [装备包名] [usepermission|arenaspecific]`

**所需权限:**

`duels.admin`

[返回顶部](#index)
## <a name="/duels createqueue [money]" href="#duels-createqueue-money">•</a> /duels createqueue [钱数]
**描述:**

创建一个带有指定投注的决斗匹配队列.

**用法:**

`/duels createqueue [钱数]`

**所需权限:**

`duels.admin`

[返回顶部](#index)
## <a name="/duels createqueue [money] [kitname]" href="#duels-createqueue-money-kitname">•</a> /duels createqueue [钱数] [装备包名]
**描述:**

创建一个带有指定装备包名和投注的决斗匹配队列.

**用法:**

`/duels createqueue [钱数] [装备包名]`

**所需权限:**

`duels.admin`

[返回顶部](#index)
## <a name="/duels deletequeue [money]" href="#duels-deletequeue-money">•</a> /duels deletequeue [钱数]
**描述:**

删除带有指定投注的决斗匹配队列.

**用法:**

`/duels deletequeue [钱数]`

**所需权限:**

`duels.admin`

[返回顶部](#index)
## <a name="/duels deletequeue [money] [kitname]" href="#duels-deletequeue-money-kitname">•</a> /duels deletequeue [钱数] [装备包名]
**描述:**

删除带有指定装备包名和投注的决斗匹配队列.

**用法:**

`/duels deletequeue [钱数] [装备包名]`

**所需权限:**

`duels.admin`

[返回顶部](#index)
## <a name="/duels addsign [money]" href="#duels-addsign-money">•</a> /duels addsign [钱数]
**描述:**

创建一个带有指定投注的决斗匹配队列牌子.

**用法:**

`/duels addsign [money]`

**所需权限:**

`duels.admin`

[返回顶部](#index)
## <a name="/duels addsign [money] [kitname]" href="#duels-addsign-money-kitname">•</a>/duels addsign [钱数] [装备包名]
**描述:**

创建一个带有指定装备包名和投注的决斗匹配队列牌子.

**用法:**

`/duels addsign [钱数] [装备包名]`

**所需权限:**

`duels.admin`

[返回顶部](#index)
## <a name="/duels delsign" href="#duels-delsign">•</a> /duels delsign
**描述:**

删除你正看向的决斗匹配队列牌子.

**用法:**

`/duels delsign`

**所需权限:**

`duels.admin`

[返回顶部](#index)
## <a name="/duels list" href="#duels-list">•</a> /duels list
**描述:**

列出所有竞技场, 装备包, 和匹配队列牌子.

**用法:**

`/duels list`

**所需权限:**

`duels.admin`

[返回顶部](#index)
## <a name="/duels setrating [username] [kitname] [amount]" href="#duels-setrating-username-kitname-amount">•</a> /duels setrating [玩家名] [装备包名] [数值]
**描述:**

设置指定玩家对指定装备包的评分为指定值.

**用法:**

`/duels setrating [玩家名] [装备包名] [数值]`

**所需权限:**

`duels.admin`

[返回顶部](#index)
## <a name="/duels edit [username] [wins\|losses] [amount]" href="#duels-edit-username-winslosses-amount">•</a> /duels edit [玩家名] [wins\|losses] [数值]
**描述:**

设置指定玩家的胜利/失败场数为指定值.

**用法:**

`/duels edit [玩家名] [wins\|losses] [数值]`

**所需权限:**

`duels.admin`

[返回顶部](#index)
## <a name="/duels resetrating [username] [kitname\|all]" href="#duels-resetrating-username-kitnameall">•</a> /duels resetrating [玩家名] [装备包名\|all]
**描述:**

重置指定玩家对指定/所有装备包的评分.

**用法:**

`/duels resetrating [username] [kitname\|all]`

**所需权限:**

`duels.admin`

[返回顶部](#index)
## <a name="/duels reset [username]" href="#duels-reset-username">•</a> /duels reset [玩家名]
**描述:**

重置指定玩家的所有统计数据.

**用法:**

`/duels reset [玩家名]`

**所需权限:**

`duels.admin`

[返回顶部](#index)
## <a name="/duels setlobby" href="#duels-setlobby">•</a> /duels setlobby
**描述:**

将你所处的位置设置为决斗大厅.

**用法:**

`/duels setlobby`

**所需权限:**

`duels.admin`

[返回顶部](#index)
## <a name="/duels playsound [name]" href="#duels-playsound-name">•</a> /duels playsound [声音名称]
**描述:**

播放在配置文件中指定的一个声音.

**用法:**

`/duels playsound [声音名称]`

**所需权限:**

`duels.admin`

[返回顶部](#index)
## <a name="/duels reload [module]" href="#duels-reload-module">•</a> /duels reload [模块]
**描述:**

重载指定模块.

**用法:**

`/duels reload [模块]`

**所需权限:**

`duels.admin`

[返回顶部](#index)
## <a name="/duels reload" href="#duels-reload">•</a> /duels reload
**描述:**

重载整个插件.

**用法:**

`/duels reload`

**所需权限:**

`duels.admin`

[返回顶部](#index)