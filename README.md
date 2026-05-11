# 🎬 ShortDrama-AI-Director (短剧 AI 分镜与资产自动化工作流)

![Version](https://img.shields.io/badge/version-v0.1.0--beta-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Status](https://img.shields.io/badge/status-Active%20Development-orange)

## 📖 项目简介 | Introduction

本项目是一个专为“真人短剧”工业化生产设计的 AI 多智能体（Multi-Agent）协作工作流。旨在解决短剧开发周期短、视觉筹备耗时长、角色资产难以保持连贯性的核心痛点。通过深度封装大语言模型与图像生成模型，实现从“长篇文字剧本”到“高精度概念分镜及角色三视图”的自动化闭环。

## ✨ 核心特性 | Core Features

该工作流由三个核心 Agent 构成，形成完整的长链路推理与生成：

* **📝 ScriptParser Agent (剧本结构化解析器)**
    * 支持长文本输入（如连续处理第 16-20 集剧本）。
    * 自动提取人物台词、动作、情绪微表情（如“隐忍但不违和”的状态）。
    * 精准剔除冗余的底层 AI 提示词，输出干净的 `JSON` 或 `CSV` 分镜表格。
* **⚙️ PromptCompiler Agent (视觉提示词编译器)**
    * 将剧本情境转化为专业摄影级别的 Prompt。
    * **刚性约束注入：** 强制全局执行“图中禁止出现任何文字/字体”指令。
    * **美学与镜头控制：** 自动附加“严格8头身超模比例”等美学要求，并精确匹配运镜方式、景别与镜头焦段参数。
* **🎭 Asset-Consistency Agent (角色资产一致性引擎)**
    * 专攻短剧核心角色的视觉连贯性（如：48岁/亚洲男性/定制深蓝西装/金丝眼镜 的商界精英设定）。
    * 支持多视角生成（特写、3/4侧面、全身三视图），确保脸部细节与服装特征在不同机位下保持绝对一致。

## 🚀 快速开始 | Quick Start (Mock)

目前核心逻辑正在进行微调封装，以下为 CLI 预期调用方式：

```bash
# 1. 解析指定集数剧本并生成基础分镜表
python core/parser.py --input ./scripts/eps_16_to_20.docx --output ./data/storyboard_base.csv

# 2. 运行角色一致性 Agent 生成视觉资产
python core/asset_agent.py --character "林父" --config ./configs/char_01.json --views "closeup, 3/4_profile, full_body"

# 3. 最终编译带台词与画面的完整分镜本
python run_workflow.py --task render_storyboard --script_id eps_16_to_20
