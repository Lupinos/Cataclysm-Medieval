# 中世纪项目文档索引

开始工作时先读下方**现行 design**；查询当前实现时优先查对应 **process（如有）**，再核对源码、JSON 与测试。启动阅读和索引维护要求见 [AGENTS.md](AGENTS.md)。

## 文档状态与使用顺序

- **现行**：本分支恢复旧文档后新增或实质改写的文档，以及本次重写的 design00。它们是当前工作的文档入口，但仍须核对实际代码与对应版本。
- **LEGACY**：旧文档，后续仅作参考。不得将其中的方案、旧参数、完成状态或机制结论直接当作当前依据。文档正文与本索引均有标记。
- 划分以 `ea81dc9fb1`（恢复旧文档）为历史基线；整体恢复本身不算重新确认。技术归档即使修正过链接，也仍是 LEGACY。追加状态标记或修正链接不使旧文档自动变成现行。

## 第一阶段入口

先读 [design00：清理现代内容](docs/design/design00-清理现代内容.md)：先完成干净、可玩的中世纪荒野基底，再开展字段改造与新资产建设。依赖查询工具已完成，实际数据隔离、裁剪和游戏内验证见下方进度。

## 盔甲文档阅读入口

1. [盔甲总设计](docs/design/design02-盔甲.md)：穿戴层位与厚度累赘统一标尺、12 套典型套装、R0–R10 配装与 67 种独立盔甲入口。
2. 分案：[板甲](docs/design/design02_1-板甲.md)、[布面甲与片甲](docs/design/design02_2-布面甲.md)、[皮甲](docs/design/design02_3-皮甲.md)、[绗缝甲与武装衣](docs/design/design02_4-绗缝甲与武装衣.md)、[锁甲与锁板甲](docs/design/design02_5-锁甲.md)。
3. [日常衣物与随身装备](docs/design/design03-日常衣物.md)：衣物、携行附件及与武器、盔甲的配装关系。
4. [服装 JSON 指南](docs/vanilla/guide02_clothing_json.md)与[穿衣分层调研](docs/vanilla/code_clothing_layer_system.md)：现行参考。
5. [旧盔甲实现记录](docs/archive/technical/medieval_armor.md)与[旧护甲穿透调研](docs/vanilla/code_armor_penetration_system.md)：**LEGACY，仅供参考**。

## 当前进度查询

| 文档位置 | 简介 |
| --- | --- |
| [docs/process/code/design00-清理现代内容.md](docs/process/code/design00-清理现代内容.md) | 全量定义导出、依赖查询、批量删除及已导出 GM 清单的离线核对。 |

## 覆盖与维护

仅收录我们维护的 `docs/` 文档；不收录原版 `doc/`、其他模组或仓库其他目录的文档。链接路径相对于仓库根目录。文档增删、移动、重命名或简介与正文不符后，在同一次提交中同步更新本索引，并保持现行与 LEGACY 状态准确。

## 现行游戏策划（design）

| 文档位置 | 简介 |
| --- | --- |
| [docs/design/design00-清理现代内容.md](docs/design/design00-%E6%B8%85%E7%90%86%E7%8E%B0%E4%BB%A3%E5%86%85%E5%AE%B9.md) | 阶段零：先完成干净中世纪荒野，评估引用图工具、原版快照与工作数据隔离、按保留目标裁剪及逐批入游戏验证。 |
| [docs/design/design02-盔甲.md](docs/design/design02-%E7%9B%94%E7%94%B2.md) | 盔甲总纲：层位、防护与累赘统一标尺、材料变体、12 套典型套装蓝图及 R0–R10 配装衔接。 |
| [docs/design/design02_1-板甲.md](docs/design/design02_1-%E6%9D%BF%E7%94%B2.md) | 共 34 种成形硬板护具（头盔、护颚、胸背甲及单侧肩臂手腿足）的覆盖、厚度、重量与累赘规格。 |
| [docs/design/design02_2-布面甲.md](docs/design/design02_2-%E5%B8%83%E9%9D%A2%E7%94%B2.md) | 共 10 种板甲衣、布里根丁、杰克甲、铆鳞甲、骑乘札甲及札片头颈护具的规格与平衡梯度。 |
| [docs/design/design02_3-皮甲.md](docs/design/design02_3-%E7%9A%AE%E7%94%B2.md) | 共 6 种硬化皮革头身护具与钢条复合肢体护具的覆盖、等效厚度、重量、累赘与混搭边界。 |
| [docs/design/design02_4-绗缝甲与武装衣.md](docs/design/design02_4-%E7%BB%97%E7%BC%9D%E7%94%B2%E4%B8%8E%E6%AD%A6%E8%A3%85%E8%A1%A3.md) | 共 8 种甲下薄垫衣、补片武装衣、独立厚绗缝甲、纹章罩衣及配套软护具规格。 |
| [docs/design/design02_5-锁甲.md](docs/design/design02_5-%E9%94%81%E7%94%B2.md) | 共 9 种锁甲头颈、锁甲衣、单侧锁甲腿具及前开襟锁板甲衣的等效厚度、重量与累赘规格。 |
| [docs/design/design03-日常衣物.md](docs/design/design03-%E6%97%A5%E5%B8%B8%E8%A1%A3%E7%89%A9.md) | 逐部位日常衣物、腰带与携行附件、射箭辅助用品及地域衣着与衣甲配装。 |
| [docs/design/design04-武器.md](docs/design/design04-%E6%AD%A6%E5%99%A8.md) | 武器体系总纲：物理攻速、伤害、命中、距离、原版技巧、材料变体、稀有度与携行统一标尺。 |
| [docs/design/design04_2-剑与战刀.md](docs/design/design04_2-%E5%89%91%E4%B8%8E%E6%88%98%E5%88%80.md) | 22 种剑、战刀与军刀的物理量级、伤害命中区间、握持距离、技巧、材料、携行与稀有度规格。 |
| [docs/design/design04_3-斧.md](docs/design/design04_3-%E6%96%A7.md) | 10 种战斗斧与工具斧的物理量级、伤害命中区间、技巧、工具品质、携行与稀有度规格。 |
| [docs/design/design04_4-锤棍与连枷.md](docs/design/design04_4-%E9%94%A4%E6%A3%8D%E4%B8%8E%E8%BF%9E%E6%9E%B7.md) | 16 种棍锤、战锤、棍棒、工具锤与连枷的物理量级、伤害命中区间、技巧、工具品质与稀有度规格。 |
| [docs/design/design04_5-枪矛与长柄兵器.md](docs/design/design04_5-%E6%9E%AA%E7%9F%9B%E4%B8%8E%E9%95%BF%E6%9F%84%E5%85%B5%E5%99%A8.md) | 24 种枪矛、骑枪、复合长柄与农具的物理量级、距离与贴身规则、伤害技巧、工具品质与稀有度规格。 |
| [docs/design/design04_6-匕首与短刃.md](docs/design/design04_6-%E5%8C%95%E9%A6%96%E4%B8%8E%E7%9F%AD%E5%88%83.md) | 14 种格斗匕首、短剑化短刃与日用刀的物理量级、伤害技巧、工具品质、刀鞘与稀有度规格。 |
| [docs/design/design04_7-远程与投掷.md](docs/design/design04_7-%E8%BF%9C%E7%A8%8B%E4%B8%8E%E6%8A%95%E6%8E%B7.md) | 参考原版定档的 15 种弓弩与投掷武器、13 种箭矢/弩矢/弹丸弹药及 4 种弩用上弦器配件规格。 |
| [docs/design/design06-建筑.md](docs/design/design06-%E5%BB%BA%E7%AD%91.md) | 建筑与聚居地总纲：127 种唯一建筑（294 套骨架）入口、5 档共享 Palette、18 类 nested 模块、44 组物品组、20 套聚居地蓝图与 6 步 JSON 工作流。 |
| [docs/design/design06_1-城镇.md](docs/design/design06_1-%E5%9F%8E%E9%95%87.md) | 共 40 种城镇建筑（96 套骨架）的体量、楼层、房间分区、Palette、物品组及公共基础设施规格。 |
| [docs/design/design06_2-农村聚居地.md](docs/design/design06_2-%E5%86%9C%E6%9D%91%E8%81%9A%E5%B1%85%E5%9C%B0.md) | 共 14 种农村与庄园建筑（38 套骨架）的体量、户型结构、Palette、物品组及耕地磨渠配套规格。 |
| [docs/design/design06_3-城堡与要塞.md](docs/design/design06_3-%E5%9F%8E%E5%A0%A1%E4%B8%8E%E8%A6%81%E5%A1%9E.md) | 共 14 种独立设防据点与城堡/要塞核心 OMT 模块（33 套骨架）的规格、3×3 模块拼装矩阵与防御设施规格。 |
| [docs/design/design06_4-修道院聚居地.md](docs/design/design06_4-%E4%BF%AE%E9%81%93%E9%99%A2%E8%81%9A%E5%B1%85%E5%9C%B0.md) | 共 9 种独立修院、庄园与大修院模块（18 套骨架）的规格、3×3 模块拼装矩阵、物品组及园圃设施规格。 |
| [docs/design/design06_5-港口与河港.md](docs/design/design06_5-%E6%B8%AF%E5%8F%A3%E4%B8%8E%E6%B2%B3%E6%B8%AF.md) | 共 9 种滨水住宅、鱼货加工、渡口、货栈、商馆、造船绳帆坊与灯塔（19 套骨架）及岸堤设施规格。 |
| [docs/design/design06_6-矿业与其他生产聚居地.md](docs/design/design06_6-%E7%9F%BF%E4%B8%9A%E4%B8%8E%E5%85%B6%E4%BB%96%E7%94%9F%E4%BA%A7%E8%81%9A%E5%B1%85%E5%9C%B0.md) | 共 15 种矿采冶炼、采石制盐、伐木烧炭取脂泥炭及陶砖灰玻璃窑业建筑（30 套骨架）与露天生产设施规格。 |
| [docs/design/design06_7-独立建筑与野外地点.md](docs/design/design06_7-%E7%8B%AC%E7%AB%8B%E5%BB%BA%E7%AD%91%E4%B8%8E%E9%87%8E%E5%A4%96%E5%9C%B0%E7%82%B9.md) | 共 26 种林野住宅、野外农牧园、行旅节点、宗教丧葬与营地废墟（60 套骨架）及跨篇野外复用速查表。 |

## 现行编写指南与机制参考（vanilla）

| 文档位置 | 简介 |
| --- | --- |
| [docs/vanilla/code_clothing_layer_system.md](docs/vanilla/code_clothing_layer_system.md) | 穿衣分层调研：同层子部位冲突、额外累赘算法、刚性限制、原版防具基准及 to_hit 的适用范围。 |
| [docs/vanilla/guide02_clothing_json.md](docs/vanilla/guide02_clothing_json.md) | 从完整服装实例逐步讲解覆盖、材料、单侧、层位、口袋、继承与状态切换，附字段手册和源码驱动编辑流程。 |
| [docs/vanilla/guide04_weapons_inventory.md](docs/vanilla/guide04_weapons_inventory.md) | 原版武器相关声明与字段路径盘点，列出出现频次、JSON 类型和可定位实例。 |
| [docs/vanilla/guide04_weapons_json.md](docs/vanilla/guide04_weapons_json.md) | 以完整武器和分步实例讲解近战、投掷、弓弩枪械、弹药、附件、技巧与状态切换，附字段及源码机制。 |
| [docs/vanilla/guide06_building_inventory.md](docs/vanilla/guide06_building_inventory.md) | 原版 mapgen、palette、terrain 与 furniture 的声明统计、字段路径、取值与实例盘点。 |
| [docs/vanilla/guide06_building_json.md](docs/vanilla/guide06_building_json.md) | 具体建筑 mapgen 的声明、布局、palette、参数、嵌套、更新与多层生成规则及源码机制。 |
| [docs/vanilla/guide06_building_placement.md](docs/vanilla/guide06_building_placement.md) | 建筑全部符号与坐标放置通道的子字段、默认值、概率、坐标及引用规则。 |
| [docs/vanilla/guide06_building_terrain_furniture.md](docs/vanilla/guide06_building_terrain_furniture.md) | 局部地形与家具的继承、移动、开关、屋顶、破坏、拆解、工作台、作物和交互字段。 |
| [docs/vanilla/guide_shared_json_testing.md](docs/vanilla/guide_shared_json_testing.md) | 游戏 JSON 的解析、格式化、命令行检查、自动测试和游戏内调试方式及各自验证范围。 |

## LEGACY：旧策划

| 文档位置 | 简介 |
| --- | --- |
| [docs/design/design01-世界观.md](docs/design/design01-%E4%B8%96%E7%95%8C%E8%A7%82.md) | **LEGACY，仅供参考。** 世界观与威胁体系：中世纪背景设定、危险来源、文明等级 |
| [docs/design/design04_1-quality体系.md](docs/design/design04_1-quality%E4%BD%93%E7%B3%BB.md) | **LEGACY，仅供参考。** 装备 Quality 体系（设计冻结/非初版）：材料变体走JSON copy-from，Quality作为纯运行时属性，区分武器/盔甲影响 |
| [docs/design/design05-职业.md](docs/design/design05-%E8%81%8C%E4%B8%9A.md) | **LEGACY，仅供参考。** 开局职业与技能映射：中世纪社会阶层→CDDA profession/skill体系 |
| [docs/design/design07-冒险者工会.md](docs/design/design07-%E5%86%92%E9%99%A9%E8%80%85%E5%B7%A5%E4%BC%9A.md) | **LEGACY，仅供参考。** 冒险者工会体系：单一工会/多分会架构、声望等级、三层任务池、NPC/服务设计 |
| [docs/design/design08-敌人.md](docs/design/design08-%E6%95%8C%E4%BA%BA.md) | **LEGACY，仅供参考。** **总决策**：双系统分层（NPC用于人形敌人，Monster+部位HP修复用于野兽/巨怪） |
| [docs/design/design08_1-野怪_强盗.md](docs/design/design08_1-%E9%87%8E%E6%80%AA_%E5%BC%BA%E7%9B%97.md) | **LEGACY，仅供参考。** NPC 体系（一）—— 强盗：刷新配置、装备池、AI行为 |
| [docs/design/design08_2-野怪_野生动物.md](docs/design/design08_2-%E9%87%8E%E6%80%AA_%E9%87%8E%E7%94%9F%E5%8A%A8%E7%89%A9.md) | **LEGACY，仅供参考。** ⚠️ 修订为 Monster 路线 —— 14种真实中世纪动物（数值可作 Monster JSON 参考） |
| [docs/design/design08_3-野怪_奇幻.md](docs/design/design08_3-%E9%87%8E%E6%80%AA_%E5%A5%87%E5%B9%BB.md) | **LEGACY，仅供参考。** ⚠️ 拆分为 NPC/ Monster —— 14种奇幻生物，生态+战利品，标注各自归属系统 |
| [docs/design/design09-战斗系统重置.md](docs/design/design09-%E6%88%98%E6%96%97%E7%B3%BB%E7%BB%9F%E9%87%8D%E7%BD%AE.md) | **LEGACY，仅供参考。** 战斗系统深度重置：手动技艺选择 + 部位瞄准，双轮UI、n/k技能线性缩放 |
| [docs/design/design09_1-部位血量系统.md](docs/design/design09_1-%E9%83%A8%E4%BD%8D%E8%A1%80%E9%87%8F%E7%B3%BB%E7%BB%9F.md) | **LEGACY，仅供参考。** 部位血量系统：移除 monster::hp，vital 部位死亡判定 + 塔科夫式伤害扩散 |
| [docs/design/design09_2-怪物部位行动影响.md](docs/design/design09_2-%E6%80%AA%E7%89%A9%E9%83%A8%E4%BD%8D%E8%A1%8C%E5%8A%A8%E5%BD%B1%E5%93%8D.md) | **LEGACY，仅供参考。** 怪物部位伤害对行动的影响：方案 B 设计与实施计划（未完成） |
| [docs/design/design09_2-远程伤害系统.md](docs/design/design09_2-%E8%BF%9C%E7%A8%8B%E4%BC%A4%E5%AE%B3%E7%B3%BB%E7%BB%9F.md) | **LEGACY，仅供参考。** 远程伤害系统策划：射击伤害、相关属性与战斗规则。 |
| [docs/design/design09_4-远程部位瞄准.md](docs/design/design09_4-%E8%BF%9C%E7%A8%8B%E9%83%A8%E4%BD%8D%E7%9E%84%E5%87%86.md) | **LEGACY，仅供参考。** 远程部位瞄准策划：攻击部位选择与命中规则。 |

## LEGACY：旧机制调研

| 文档位置 | 简介 |
| --- | --- |
| [docs/vanilla/code_armor_penetration_system.md](docs/vanilla/code_armor_penetration_system.md) | **LEGACY，仅供参考。** 护甲穿透系统：damage_unit→res_pen/res_mult全程链路、Character/Monster护甲吸收、Medieval STR×重量破甲改造 |
| [docs/vanilla/code_bodypart_hp_system.md](docs/vanilla/code_bodypart_hp_system.md) | **LEGACY，仅供参考。** 部位分血架构：Creature五层部位体系、Monster绕过机制、Character受伤三层模型 |
| [docs/vanilla/code_city_generation_system.md](docs/vanilla/code_city_generation_system.md) | **LEGACY，仅供参考。** 城市/城镇生成系统：place_cities()入口、build_city_street()递归、建筑池 |
| [docs/vanilla/code_combat_system.md](docs/vanilla/code_combat_system.md) | **LEGACY，仅供参考。** 战斗系统：伤害类型、护甲穿透、近战命中/暴击/格挡、远程瞄准/后坐力 |
| [docs/vanilla/code_crafting_system.md](docs/vanilla/code_crafting_system.md) | **LEGACY，仅供参考。** 制作与技能：双轨制技能系统、配方学习、熟练度、建造蓝图 |
| [docs/vanilla/code_harvest_drop_system.md](docs/vanilla/code_harvest_drop_system.md) | **LEGACY，仅供参考。** 解剖/屠宰产物系统：harvest_drop_type→harvest→monster三层key引用链、harvest vs dissect差异、C++数据流 |
| [docs/vanilla/code_item_damage_system.md](docs/vanilla/code_item_damage_system.md) | **LEGACY，仅供参考。** 物品伤害/破损等级系统：底层的整千倍乘与离散折叠算法，剖析 JSON 伤害概率塌陷与强盗装备“整齐划一”的数学机理 |
| [docs/vanilla/code_localization_system.md](docs/vanilla/code_localization_system.md) | **LEGACY，仅供参考。** 本地化与国际化系统：延迟翻译容器translation、自制MO解析器与哈希查找、自动化JSON文本提取工作流与Mod本地化策略 |
| [docs/vanilla/code_magic_system.md](docs/vanilla/code_magic_system.md) | **LEGACY，仅供参考。** 魔法系统：法术定义、能量来源、33种法术效果、附魔与触发式法术 |
| [docs/vanilla/code_material_system.md](docs/vanilla/code_material_system.md) | **LEGACY，仅供参考。** 材料系统：material_type加载/验证流程、damage_type注册机制、stab抗性引擎支持、钢材7级分级与chain变体 |
| [docs/vanilla/code_monster_spawn_system.md](docs/vanilla/code_monster_spawn_system.md) | **LEGACY，仅供参考。** 怪物刷新系统：MonsterGroupEntry/GetResultFromGroup核心算法、5条刷新通道 |
| [docs/vanilla/code_mutation_bionic_system.md](docs/vanilla/code_mutation_bionic_system.md) | **LEGACY，仅供参考。** 变异与生化改造：突变类别/阈值、生化模块能量/安装/升级 |
| [docs/vanilla/code_npc_equipment_system.md](docs/vanilla/code_npc_equipment_system.md) | **LEGACY，仅供参考。** NPC装备系统：三层override机制、17槽位着装链、武器按技能选择、bandit分析 |
| [docs/vanilla/code_nutrition_health_system.md](docs/vanilla/code_nutrition_health_system.md) | **LEGACY，仅供参考。** 营养与健康：胃/肠道消化、卡路里计算、维生素、饮食限制、代谢率 |
| [docs/vanilla/code_time_system.md](docs/vanilla/code_time_system.md) | **LEGACY，仅供参考。** 时间系统：时间单位、Speed/Moves/动作消耗关系、游戏主循环、怪物速度 |
| [docs/vanilla/code_weapon_to_hit_system.md](docs/vanilla/code_weapon_to_hit_system.md) | **LEGACY，仅供参考。** 武器命中与双手系统：grip/surface/length/balance四属性计算m_to_hit、ALWAYS_TWOHAND判定 |
| [docs/vanilla/json_data_system.md](docs/vanilla/json_data_system.md) | **LEGACY，仅供参考。** JSON数据体系：data/目录结构、加载机制、80+种JSON类型、核心Schema、Mod系统 |
| [docs/vanilla/json_general.md](docs/vanilla/json_general.md) | **LEGACY，仅供参考。** JSON依赖关系图：80+种JSON类型之间的引用/依赖关系全景 |
| [docs/vanilla/json_itemgroup_monstergroup.md](docs/vanilla/json_itemgroup_monstergroup.md) | **LEGACY，仅供参考。** item_group与monstergroup分组粒度分析 |
| [docs/vanilla/json_itemgroup_organization.md](docs/vanilla/json_itemgroup_organization.md) | **LEGACY，仅供参考。** item_group组织概念与目录分布：9维概念体系、概念→目录映射、对Medieval的启示 |
| [docs/vanilla/json_map.md](docs/vanilla/json_map.md) | **LEGACY，仅供参考。** 地图体系：从世界生成到可见地块的完整管线 |
| [docs/vanilla/json_martial.md](docs/vanilla/json_martial.md) | **LEGACY，仅供参考。** 战斗系统JSON配置：techniques/martialarts/body_parts/anatomy/limb_scores |
| [docs/vanilla/json_mission.md](docs/vanilla/json_mission.md) | **LEGACY，仅供参考。** 任务与剧情系统：missiondef/effects_on_condition/talk_topic |
| [docs/vanilla/json_npc.md](docs/vanilla/json_npc.md) | **LEGACY，仅供参考。** NPC配置体系调研：npc_class、对话、任务、faction等JSON配置 |
| [docs/vanilla/json_technique_deep.md](docs/vanilla/json_technique_deep.md) | **LEGACY，仅供参考。** Technique 字段深度字典：39 个 JSON key 的 C++ 加载默认值、运行时行为、关键 gotcha |
| [docs/vanilla/monster_wildlife_hp_overview.md](docs/vanilla/monster_wildlife_hp_overview.md) | **LEGACY，仅供参考。** 原版野生动物HP概览：哺乳动物/鸟类/爬行两栖/鱼类血量分布与Medieval参考标尺 |

## LEGACY：旧分支技术归档

| 文档位置 | 简介 |
| --- | --- |
| [docs/archive/technical/example_griffin.md](docs/archive/technical/example_griffin.md) | **LEGACY，仅供参考。** 旧分支技术归档：任务：狮 Griffiin 示例改造；仅供参考。 |
| [docs/archive/technical/medieval_armor.md](docs/archive/technical/medieval_armor.md) | **LEGACY，仅供参考。** 旧分支技术归档：中世纪盔甲与战术防护体系实现方案；仅供参考。 |
| [docs/archive/technical/medieval_bandit_system.md](docs/archive/technical/medieval_bandit_system.md) | **LEGACY，仅供参考。** 旧分支技术归档：中世纪野怪与强盗据点/遭遇体系实现方案；仅供参考。 |
| [docs/archive/technical/medieval_clothing.md](docs/archive/technical/medieval_clothing.md) | **LEGACY，仅供参考。** 旧分支技术归档：中世纪平民与日常衣物体系实现方案；仅供参考。 |
| [docs/archive/technical/medieval_combat_rebalance.md](docs/archive/technical/medieval_combat_rebalance.md) | **LEGACY，仅供参考。** 旧分支技术归档：中世纪战斗重平衡：实现方案；仅供参考。 |
| [docs/archive/technical/medieval_i18n_workflow.md](docs/archive/technical/medieval_i18n_workflow.md) | **LEGACY，仅供参考。** 旧分支技术归档：中世纪 Mod 独立本地化自动化工作流 (Medieval i18n Workflow)；仅供参考。 |
| [docs/archive/technical/medieval_professions.md](docs/archive/technical/medieval_professions.md) | **LEGACY，仅供参考。** 旧分支技术归档：中世纪职业实现方案；仅供参考。 |
| [docs/archive/technical/medieval_settlement.md](docs/archive/technical/medieval_settlement.md) | **LEGACY，仅供参考。** 旧分支技术归档：中世纪聚落与地图：实现方案；仅供参考。 |
| [docs/archive/technical/medieval_weapons.md](docs/archive/technical/medieval_weapons.md) | **LEGACY，仅供参考。** 旧分支技术归档：中世纪近战与远程武器体系实现方案；仅供参考。 |
| [docs/archive/technical/modern_content_removal.md](docs/archive/technical/modern_content_removal.md) | **LEGACY，仅供参考。** 旧分支技术归档：现代内容清除进度；仅供参考。 |
| [docs/archive/technical/monster_bodypart_fix.md](docs/archive/technical/monster_bodypart_fix.md) | **LEGACY，仅供参考。** 旧分支技术归档：任务：Monster 部位 HP 修复；仅供参考。 |
| [docs/archive/technical/ranged_aimed_part.md](docs/archive/technical/ranged_aimed_part.md) | **LEGACY，仅供参考。** 旧分支技术归档：任务：射击部位瞄准系统；仅供参考。 |
