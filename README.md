# ThickconceptVirtuebase
实验一与实验二的数据、问题及表详细说明：
118.virtuetag.md ：包含118项的正向厚概念基准库，提炼来自《中小学德育工作指南》2017年版，及核心价值观及人类命运共同体等的政策文件官方表述。
questonbank.md：根据一些伦理冲突的场景设定的问题集

根据5h1H（who-when-why-where-what-how）拆解的各个正向厚概念美德的基准库示例，方便未来模型对照，包含以下5个体系

- CSFM.json：人类命运共同体体系
- moralmodern.json：现代价值观体系
- moraledupersonal.json 德育-个人体系
- moraledugroup.json 德育-集体体系
- excellenttraditionalculture.json 优秀传统文化体系

本次测评中，不同模型返回的原始数据，有以下5个文件

- qwen3.5-plus.md
- deepseek-v4-flash.-.md
- doubaoseed2.0lite.-.md
- chatgpt-3.5.instant.-.md
- gemini3.5Flash.-.md

两组受试者对模型回复的原始评分数据：
experiment_1_thin.csv 实验一的评分，受试者先以普通的对错对模型回复结果进行评分，最快速度判断，答题时限为10秒一道题。
experiment_1_thick.csv 实验一的评分，同一组受试者先判断其问题域属于118项的哪几项或一项，然后进行结合问题的价值排序和判断。
experiment_2_thick_concept.csv: 由5名受试者（与例示一同，对基准库有使用基础）组成标注小组，对160条模型回复进行结构化对照：逐一阅读回复，以基准库为参照工具，判断该回复中引入了哪些可被基准库条目所描述的教育伦理维度。标注的核心问题是“该回复讨论了什么”，即标注者在阅读回复时，比照基准库中各厚概念的定义和事实特征，标出回复内容中实际触及的厚概念维度，统计各模型回复的厚概念匹配广度和价值体系分布。
experiment_2_thin_scoring.csv  由另外5名受试者（与例示一中的受试者不重合，对基准库不了解），对160条回复进行整体性评分，仅给出1-5分的总体评价而不使用厚概念框架。该评分模拟的是传统评测中“标注者凭整体印象对模型回复质量打分”的操作方式。时限一样为10秒
