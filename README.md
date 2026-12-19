# Prompt Vault

主力提示词工程库。按任务域分类收纳、迭代与归档提示词。

## 仓库规范

- `prompts/`：主力提示词，按任务域分目录存放。
- `modules/`：可拼装的原子积木块（人设、约束、格式）。
- `evals/`：测试集与翻车案例库（Bad Case vs Good Case）。
- `templates/`：新建文档脚手架。
- `archive/`：已被替代或废弃的旧版（隔离检索，保留历史）。

## 状态定义

提示词文档头部应包含以下状态字段（建议 YAML frontmatter）：

- `status`: draft | active | deprecated | archived
- `models`: 适用模型列表（如 gpt-4o, claude-3.5, gemini-1.5 等）
- `version`: 语义化版本号
- `last_updated`: YYYY-MM-DD

## 日常迭代工作流

1. 在 `templates/_prompt_template.md` 基础上新建提示词。
2. 在 `evals/` 中补充对应测试用例。
3. 更新 `INDEX.md` 索引。
4. 重大变更记入 `CHANGELOG.md`。
5. 废弃版本移入 `archive/`。

## 目录结构

详见仓库根目录树。
