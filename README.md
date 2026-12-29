# ArcadeCore-Maps

ArcadeCore 本地开发与兼容性验证所使用的大厅与 Zombies 竞技场地图快照存档。本仓库独立于 ArcadeCore 代码仓库，**不包含任何 ArcadeCore 源代码**，并设为私有仓库。

## 存档内容

### 大厅世界

| 文件 | 对应大厅 | 来源 |
|---|---|---|
| `Mainlobby-1798122071511.zip` | 主大厅（`Mainlobby`） | Hypixel WorldTools 26.2 局部快照 |
| `Arcade Lobby-1797513510357.zip` | 街机子大厅（`ArcadeLobby`） | Hypixel WorldTools 26.2 局部快照 |
| `Prototype.zip` | 实验室 / 原型子大厅（`PrototypeLobby`） | Hypixel WorldTools 局部快照 |

以上为 Hypixel WorldTools 局部快照，仅捕获玩家附近区域，范围外按 void 超平坦生成。

### Zombies 竞技场世界

| 文件 | 对应世界 | 来源 / 说明 |
|---|---|---|
| `外星游乐园.zip` | Alien Arcadium（`aa` / `ZombiesAA`） | Hypixel WorldTools 26.2 抓包（DataVersion 4903） |
| `Zombies Prison2-1797518433266.zip` | Prison（`prison` / `ZombiesPrison`） | Hypixel WorldTools 26.2 抓包（DataVersion 4903，玩家在练习区，完整地图在存档内） |
| `ZombiesDeadEndWorld.zip` | Dead End（`deadend` / `ZombiesDeadEnd`） | **来自 Lama06 Zombies-Plugin 的 release world**（1.20.4 / DataVersion 3700），并非 Hypixel 官方抓包 |
| `Zombies Bad Blood 1.2.zip` | Bad Blood（`badblood` / `ZombiesBadBlood`） | Hypixel WorldDownloader 抓包（2018-06-26，1.12.2 / DataVersion 1343，无 entities） |

说明：根目录的 `Zombies_Map_NecroAestasia.zip` 是 fanmade 地图、`HypixelZombies.zip` 是资源包，均不属于 ZombiesAA 的四张竞技场世界，未收录。

## 版权与权利声明

- **所有 Hypixel 来源的地图资产（包括但不限于世界快照、地图建筑、地图数据、NPC 外观、名称、文本及其他游戏内容）的知识产权均归 Hypixel 及其权利人所有。**
- Dead End 模板世界（`ZombiesDeadEndWorld.zip`）来自 Lama06 Zombies-Plugin 的 release world，并非 Hypixel 官方抓包，其权利归原作者所有；如原作者有异议，同样会立即删除。
- 本仓库与 Hypixel 不存在隶属、合作、授权或认可关系。
- 本仓库作者不对上述地图资产主张任何所有权；ArcadeCore 代码仓库的 MIT 许可证**不适用于**本仓库的任何内容。
- 这些快照仅用于个人本地开发、测试与兼容性研究，不用于商业分发或再发布。请勿将本仓库内容用于生产环境或对外提供下载。
- 本仓库设为私有，仅限获授权的本地开发使用。如相关权利人对本仓库内容有任何异议，请通过 Issue 联系；收到通知后将立即删除相关文件，并视需要清理提交历史。
