# ai_test_framework

独立测试框架仓库：结构化用例、发布清单（YAML）、策略文档与执行入口；与业务代码仓库分离。

## 目录说明

| 路径 | 说明 |
|------|------|
| `releases/` | 测试维护的发布清单（YAML），见该目录下 README |
| `schema/` | 发布清单 JSON Schema，供本地或 CI 校验 |
| `docs/` | 输入接入、测试策略、评审说明（按需补充） |
| `prompts/` | AI 提示词模板（按需补充） |
| `test_cases/` | 用例数据（按需补充） |
| `runners/` | 执行入口（按需补充） |

## 发布清单

- 规范与示例：`releases/README.md`
- 校验：`schema/release_manifest.schema.json`（可用 `check-jsonschema` 等工具校验 YAML）

## 配置与密钥

敏感信息仅放在本地或 CI Secret 中，勿提交 `.env`。
