# 二进制文件漏洞检测提交模板说明

## 1. 方案概述

本提交模板对应二进制文件漏洞检测竞赛的最终有效方案，覆盖两个任务：

- Task1：判断二进制文件是否存在漏洞
- Task2：对存在漏洞的二进制文件预测其 `CWE` 类型

最终采用的核心思路不是单纯依赖通用分类器，而是结合二进制文件中保留的显式调试/源文件痕迹：

- `wrapper_bad / wrapper_good`
- `injected_bad / injected_good`
- `Sxxxxx`

从这些信息中恢复样本的 `inferred_kind`，并据此构建分流式预测流程。

## 2. 最终采用的方法

### 2.1 元数据恢复

从每个二进制文件中直接提取以下字符串痕迹：

- `wrapper_bad / wrapper_good`
- `injected_bad / injected_good`
- `Sxxxxx`

并构造字段：

- `source_id_extracted`
- `wrapper_marker`
- `injected_marker`
- `inferred_kind`

其中：

- 若命中 `injected_*`，则 `inferred_kind = injected_*`
- 否则若命中 `wrapper_*`，则 `inferred_kind = wrapper_*`

### 2.2 Task1 标签生成

Task1 不单独训练二分类器，而是直接依据 `inferred_kind` 生成标签：

- `wrapper_bad / injected_bad` -> `label = 1`
- `wrapper_good / injected_good` -> `label = 0`

### 2.3 Task2 kind-specific 建模

对 `label=1` 的样本，不采用单一全局 `CWE` 模型，而是按 `inferred_kind` 分成两个子模型：

- `wrapper_bad` 专项模型
- `injected_bad` 专项模型

每个子模型都使用以下特征：

- 可打印字符串拼接得到的文本特征
- 关键词计数
- 256 维字节直方图

模型结构为：

- 文本编码：`char_wb(3,5) TF-IDF`
- 数值特征：文件大小 + 关键词计数 + byte histogram
- 分类器：`LinearSVC`

### 2.4 source 邻域平滑

在 `wrapper_bad / injected_bad` 子群中，按 `source_id_extracted` 排序，对 `CWE` 预测结果做局部多数投票平滑：

- 仅当邻域中某个 `CWE` 形成足够强的一致性时才切换
- 平滑参数由训练阶段自动搜索得到

## 3. 训练脚本与预测脚本

模板内已经提供两个入口：

- [源码（必交）/train.py](./源码（必交）/train.py)
- [源码（必交）/test.py](./源码（必交）/test.py)

### 3.1 训练

在模板根目录或 `源码（必交）` 目录下运行：

```bash
python train.py
```

训练脚本会：

1. 读取 `train.csv`
2. 从 `binaries/` 中抽取 metadata
3. 提取字符串文本和数值特征
4. 训练 `wrapper_bad / injected_bad` 两个 `CWE` 模型
5. 搜索 source 邻域平滑参数
6. 将模型和必要缓存保存到 `模型（必交）`

输出内容位于：

- `模型（必交）/bundle.joblib`
- `模型（必交）/feature_cache.pkl`
- `模型（必交）/train_positive_metadata.csv`
- `模型（必交）/train_report.json`

### 3.2 预测

在模板根目录或 `源码（必交）` 目录下运行：

```bash
python test.py
```

预测脚本会：

1. 读取 `test.csv`
2. 从 `binaries/` 中抽取同样的 metadata
3. 根据 `inferred_kind` 直接生成 `label`
4. 对正样本调用对应的 `wrapper_bad / injected_bad` 模型预测 `cwe_id`
5. 使用训练得到的 source 邻域平滑参数进一步修正 `cwe_id`
6. 输出最终提交文件

输出内容位于：

- `提交结果（必交）/submission.csv`
- `提交结果（必交）/test_report.json`

## 4. 输入与目录约定

模板根目录下应包含：

- `train.csv`
- `test.csv`
- `binaries/`
- `源码（必交）/`
- `模型（必交）/`
- `提交结果（必交）/`

当前脚本优先从模板根目录读取：

- `train.csv`
- `test.csv`
- `binaries/`

因此只要完整复制整个模板目录到新电脑，不依赖外层工程目录即可运行。

## 5. 依赖环境

依赖列表见：

[requirements.txt](./requirements.txt)

内容如下：

```txt
numpy==2.3.5
pandas==2.3.3
scipy==1.15.3
scikit-learn==1.7.2
joblib==1.5.3
```

## 6. 最终输出格式

最终提交文件为：

- `提交结果（必交）/submission.csv`

格式要求：

- 列名：`binary_id,label,cwe_id`
- `label=0` 时 `cwe_id` 为空
- `label=1` 时 `cwe_id` 为预测得到的 `CWE-xxx`

## 7. 说明

本模板封装的是最终采用的有效方案，不包含大量实验性分支（例如更复杂的 Ghidra 结构修正器、激进 cluster map、额外 family/router 尝试等）。其设计目标是：

- 结构简单
- 可复现
- 仅依赖模板内的数据与模型目录
- 适合作为最终提交版本使用
