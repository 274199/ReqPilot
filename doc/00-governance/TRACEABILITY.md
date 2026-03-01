# 追溯台账

用于建立迭代计划、迭代报告、需求变更、技术规范、代码与验证证据之间的对应关系。

## 台账字段

| Iteration | 原始需求(RI) | 计划文档 | 变更报告 | 需求文档(CR/R) | 技术文档(TS/ADR) | 代码标识(commit/PR) | 证据目录 |
|---|---|---|---|---|---|---|---|
| S01 | `doc/02-requirements/00-raw-inputs/RI-0001-原始需求记录.md` | `doc/01-iterations/S01/S01-开发计划.md` | `doc/01-iterations/S01/S01-变更报告.md` | `doc/02-requirements/R-0001-需求基线.md` | `doc/03-tech-specs/TS-0001-技术规范.md` | 待补充 | `doc/01-iterations/S01/evidence/` |

## 使用规则

1. 迭代开始时登记计划文档。
2. 迭代结束时补齐变更报告与证据路径。
3. 若中途新增需求变更或技术变更，需更新对应列。
4. 直接输入需求（非正式文档）必须先登记 `RI` 列。
