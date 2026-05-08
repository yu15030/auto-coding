# SWE-Bench 跑分说明

这是一个用于在 SWE-bench 数据集上运行和评估本项目代理的基准包，目标是衡量代理在真实软件工程任务上的表现。

## 概述

这个包提供了完整的测试流程，用于：

- 加载并处理 SWE-bench 数据集
- 管理隔离的 Docker 环境
- 执行测试用例并完成环境准备
- 评估测试结果
- 生成可提交的预测文件

## 使用方式

运行前需要 Python 3.11 或更高版本，以及 Docker。

使用 `uv` 启动基准：

```bash
uv run kwaak-bench-swe
```

默认流程会：

1. 加载 SWE-bench 测试集
2. 取每个仓库的前 2 个样本
3. 对每个样本：
   - 创建独立的 Docker 容器
   - 配置测试环境
   - 应用测试补丁
   - 运行代理
   - 执行测试套件
   - 评估结果
4. 生成 SWE-bench 提交格式的预测结果

### 命令行示例

```bash
# 运行指定样本
uv run kwaak-bench-swe --instance psf__requests-2317

# 评估指定试验结果
uv run kwaak-bench-swe --evaluate psf__requests-2317 --results-path /path/to/results
```

## 目录结构

- `src/kwaak_bench_swe/`
  - `main.py`：入口与流程编排
  - `benchmark.py`：基准执行与结果管理
  - `trial.py`：测试执行与评估
  - `swe_bench_instance.py`：样本表示
  - `docker_instance.py`：Docker 容器管理

## 输出文件

基准运行后会在 `results` 目录下生成以下内容：

1. `{benchmark-name}/{trial-name}.json` - 详细试验结果
2. `{benchmark-name}/{trial-name}-pre_patch_test_results.txt` - 初始测试结果
3. `{benchmark-name}/{trial-name}-test_results.txt` - 应用补丁后的测试结果
4. `{benchmark-name}/{trial-name}-patch.diff` - 生成的补丁
5. `{benchmark-name}/{trial-name}-report.json` - 评估报告
6. `{benchmark-name}/{trial-name}/agent_result.txt` - 代理输出或超时信息
7. `predictions.jsonl` - SWE-bench 提交格式预测文件

## 开发要求

如果你修改了这部分代码，建议同步检查以下内容：

1. 类型标注是否完整
2. 结果对象是否仍支持 JSON 序列化
3. 数据结构是否继续保持 dataclass 风格
4. Docker 隔离是否仍然可靠
