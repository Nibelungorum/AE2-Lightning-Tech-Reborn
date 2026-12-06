# 无限AE磁盘

新增创造用物品 `ae2lt:infinite_ae_cell`，名称为「无限AE磁盘」。物品模型继承 `ae2lt:item/infinite_storage_cell`；名称下第一行使用绿色文字「千鸟在哭 我祝你幸福」。不新增合成配方，不改变既有无限存储元件或神秘元件。

## 供应目录

最终清单是白名单，不按命名空间整批收录。磁盘不供应自身。下列 ID 仅取普通物品键，不生成或匹配玩家自定义 NBT：

```
ae2:blank_pattern
ae2:pattern_provider
ae2:creative_energy_cell
ae2:fluix_smart_cable
ae2:storage_bus
ae2:import_bus
ae2:export_bus
ae2:speed_card
ae2lt:overloaded_frequency_card
ae2lt:overloaded_pattern_provider
ae2lt:extended_overloaded_pattern_provider
ae2lt:overloaded_interface
ae2lt:advanced_wireless_overloaded_controller
expatternprovider:wireless_connect
expatternprovider:wireless_hub
expatternprovider:ingredient_buffer
extendedae_plus:wireless_transceiver
extendedae_plus:labeled_wireless_transceiver
expatternprovider:wireless_tool
ae2lt:overloaded_wireless_connect_tool
```

## 行为与验证

物品注册完成后按 ID 查表一次，不遍历整个注册表；所有磁盘共享解析后的只读 `AEItemKey` 集合。缺少可选附属时只省略其条目，不将其声明为必需依赖，不以空气替代。`getAvailableStacks` 和 `extract` 共用此集合；提取不消耗库存，列表数量沿用原无限供应盘的显示约定。插入沿用固定无限盘的规则：白名单键可被接收但不增加库存，其他键拒收。

验证 dev33 下完整目录恰好 20 种；区分默认物品和改名／带额外 NBT 的变体；反复提取、模拟提取均不改变库存；没有可选附属时仍可挂载磁盘。检查发行 jar 的图标引用、翻译和模型。不改启动器实例。
