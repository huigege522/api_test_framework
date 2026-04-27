# 发布清单（Release Manifest）

由**测试**维护，按需发布时**每个发布版本**建议对应一份 YAML 文件，用于驱动回归范围、与 Apifox（MCP）及需求追溯对齐。

## 文件命名

- 推荐：`releases/YYYY/REL-YYYY-MMDD-序号.yaml`
- 示例：`releases/2026/REL-2026-0427-001.yaml`
- 热修可放在 `releases/hotfix/` 下，命名规则团队内统一即可

## 字段说明（摘要）

| 区块 | 作用 |
|------|------|
| `release` | 发布单 ID、标题、目标环境、计划时间 |
| `requirements` | 需求 ID 列表，用于选中带 `requirement_ref` 的用例 |
| `apis` | 接口范围（`operation_id` 或 `path` + `method`），与 Apifox 一致 |
| `database` | 迁移/变更引用、建议重点断言的表 |
| `strategy_override` | 覆盖默认策略：仅冒烟、标签包含/排除、必须通过的分层 |
| `notes` | 人工可读备注（依赖、开关等） |

完整约束见仓库根目录 `schema/release_manifest.schema.json`。

## 校验示例

使用 [check-jsonschema](https://pypi.org/project/check-jsonschema/)（需自行安装）。在**仓库根目录**执行：

```bash
check-jsonschema --schemafile schema/release_manifest.schema.json releases/2026/REL-2026-0427-001.example.yaml
```

## 流程建议

1. 定版/发版范围确认后，由测试新建或更新对应 YAML。
2. 与研发对齐 `requirements` 与 `apis`；若有库表变更，填写 `database`。
3. 执行前由 runner 读取本文件过滤用例（实现放在 `runners/`，待补充）。
