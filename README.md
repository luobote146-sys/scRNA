# scRNA-Agent: 多智能体协作的单细胞测序数据分析系统

[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Code style](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)

## 📖 项目简介

**scRNA-Agent** 是一个基于多智能体协作的单细胞测序数据分析系统，旨在解决科研人员手动处理测序数据时流程繁琐、工具依赖复杂、分析结果难以复现的痛点。

### 核心特性

- 🤖 **多智能体协作**：预处理、推理、验证三大智能体分工协作
- 🔧 **多工具集成**：支持 scGPT、Seurat、Scanpy 等多种分析工具
- 🧠 **智能推理**：基于 LLM 自动设计分析方案
- 📊 **自动验证**：自动运行校验脚本并生成可视化报告
- 📈 **高效分析**：将单样本分析周期从 3 天压缩至 4 小时

### 架构概览
┌─────────────────────────────────────────────────────────────┐
│ 用户输入（数据 + 需求） │
└─────────────────────────────────────────────────────────────┘
│
▼
┌─────────────────────────────────────────────────────────────┐
│ Orchestrator（协调器） │
│ ┌─────────────────┐ ┌─────────────────┐ ┌─────────────┐ │
│ │ Preprocessing │ │ Reasoning │ │ Validation │ │
│ │ Agent │ │ Agent │ │ Agent │ │
│ │ (数据预处理) │ │ (长链推理) │ │ (验证) │ │
│ └─────────────────┘ └─────────────────┘ └─────────────┘ │
└─────────────────────────────────────────────────────────────┘
│
▼
┌─────────────────────────────────────────────────────────────┐
│ 结果输出（报告 + 可视化） │
└─────────────────────────────────────────────────────────────┘

text

## 🚀 快速开始

### 环境要求

- Python 3.9+
- R 3.6+（可选，用于 Seurat）
- CUDA 11.7+（可选，用于 GPU 加速）

### 安装

```bash
# 克隆仓库
git clone https://github.com/yourusername/scRNA-Agent.git
cd scRNA-Agent

# 安装依赖
pip install -r requirements.txt

# 安装可选依赖
pip install "flash-attn<1.0.5"  # 加速 transformer
配置
bash
# 设置环境变量
export OPENAI_API_KEY="your-api-key"  # 用于推理智能体
export SCGPT_PATH="/path/to/scgpt/model"  # scGPT 模型路径
运行示例
python
from agents.orchestrator import Orchestrator

# 创建协调器
orchestrator = Orchestrator()

# 运行分析
result = orchestrator.run_pipeline(
    data_path="data/your_data.h5ad",
    user_query="分析细胞亚群并标注细胞类型"
)

print(result)
命令行运行
bash
python examples/run_agent.py --data data/sample.h5ad --query "分析差异表达基因"
📁 项目结构
text
scRNA-Agent/
├── agents/                 # 智能体模块
│   ├── base_agent.py      # 智能体基类
│   ├── preprocessing_agent.py  # 预处理智能体
│   ├── reasoning_agent.py      # 推理智能体
│   ├── validation_agent.py     # 验证智能体
│   └── orchestrator.py         # 协调器
├── tools/                 # 工具封装
│   ├── scgpt_wrapper.py   # scGPT 封装
│   ├── seurat_wrapper.py  # Seurat 封装
│   ├── scanpy_wrapper.py  # Scanpy 封装
│   └── visualization.py   # 可视化工具
├── workflows/             # 分析工作流
│   ├── preprocessing.py   # 预处理流程
│   ├── analysis.py        # 分析流程
│   └── annotation.py      # 注释流程
├── validation/            # 验证模块
│   ├── quality_checks.py  # 质量检查
│   └── report_generator.py # 报告生成
├── config/                # 配置文件
│   └── settings.py        # 系统配置
├── examples/              # 示例代码
│   └── run_agent.py       # 运行示例
├── tests/                 # 单元测试
├── data/                  # 数据目录
└── results/               # 结果输出
🎯 核心功能
1. 数据预处理
自动加载多种格式数据（10x、h5ad、mtx、csv）

质量控制（过滤低质量细胞和基因）

标准化和归一化

高变基因筛选

2. 智能分析
基于 LLM 理解用户需求

自动设计分析方案

差异表达分析

细胞聚类

轨迹推断

3. 细胞注释
内置标记基因数据库

自动识别细胞类型

置信度评分

4. 验证报告
数据完整性检查

聚类质量评估

多格式报告生成（HTML、Markdown、JSON）

📊 性能指标
指标	数值
单样本分析时间	~4 小时
人工干预成本降低	90%
验证准确率	>85%
支持细胞数量	10 - 100,000+
📝 使用示例
示例1：基础分析
python
orchestrator.run_pipeline(
    data_path="data/pbmc_3k.h5ad",
    user_query="分析 PBMC 数据的细胞亚群"
)
示例2：自定义配置
python
from config.settings import AGENT_CONFIG

config = {
    "preprocessing": {
        "qc_thresholds": {
            "min_genes": 300,
            "max_genes": 5000,
            "max_mito": 15
        }
    },
    "analysis": {
        "clustering_resolution": 0.8,
        "deg_method": "wilcoxon"
    }
}

orchestrator = Orchestrator(config)
示例3：批量处理
python
data_files = ["sample1.h5ad", "sample2.h5ad", "sample3.h5ad"]

for file in data_files:
    result = orchestrator.run_pipeline(data_path=file)
    print(f"Processed {file}: {result['status']}")
🔧 扩展开发
添加新的智能体
python
from agents.base_agent import BaseAgent

class MyCustomAgent(BaseAgent):
    def run(self, *args, **kwargs):
        # 实现自定义逻辑
        return {"status": "success"}
添加新的工具
python
from tools.base_tool import BaseTool

class MyTool(BaseTool):
    def process(self, data):
        # 处理逻辑
        return processed_data
🤝 贡献指南
欢迎提交 Issue 和 Pull Request！

Fork 本仓库

创建功能分支 (git checkout -b feature/AmazingFeature)

提交更改 (git commit -m 'Add some AmazingFeature')

推送到分支 (git push origin feature/AmazingFeature)

提交 Pull Request

📄 许可证
本项目采用 MIT 许可证 - 详见 LICENSE 文件

📧 联系方式
如有问题或建议，请通过 Issue 联系我们。

🙏 致谢
感谢以下开源项目：

scGPT

Scanpy

Seurat

scvi-tools

