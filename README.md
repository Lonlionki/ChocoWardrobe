# ChocoWardrobe · 黑巧衣橱

国服卫月私用测试版 v0.1.0。只读幻化柜、背包与兵装库整理建议；不会自动丢弃、出售、还原或移动物品。

**目标版本：** Dalamud 15.0.5.0（API 15）/ FFXIVClientStructs 7.58.1.9870。已编译成功并通过 27 项离线规则测试，尚未完成真实游戏内验证。

## 安装

在游戏内输入 `/xlsettings`，进入实验性功能 → 自定义插件仓库，添加：

```
https://raw.githubusercontent.com/Lonlionki/ChocoWardrobe/main/pluginmaster.json
```

保存后打开 `/xlplugins`，搜索 ChocoWardrobe 并安装。使用 `/chocowardrobe` 打开窗口；先试演示模式。实际扫描需要打开旅馆的幻化柜；打开一次幻化投影台以读取引用后返回幻化柜。

## 功能

- 从本地游戏数据读取装备名称、ID、染色、分类等信息
- 识别收藏柜、同模型与套装合并候选、背包堆叠机会
- 手动保护名单、筛选、详细理由及 CSV 导出
- 依据本地游戏数据提供获取途径线索，不查询即时市场价格

## 安全及限制

首次使用不要依据任何候选直接丢弃。结果仅供人工复核，尤其是商城、活动、绝版、染色和绝本装备。未知编码保留。没有账号信息、日志、角色数据、外部游戏依赖或自动物品操作。非官方第三方工具有账号和客户端稳定性风险，版本变化时实时扫描会禁用。

发布包：`ChocoWardrobe-0.1.0.zip`；源代码和测试：`ChocoWardrobe-source-0.1.0.zip`。

## 参考

https://dalamud.dev/plugin-publishing/custom-repositories/
