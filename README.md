# 鲍曼皮肤类型测试 · Baumann Skin Type Test

一个基于鲍曼皮肤分类问卷的双语网页测试工具。它将皮肤状态拆分为四个维度，并输出四字母皮肤类型结果。

A bilingual web questionnaire based on the Baumann Skin Type classification system. It evaluates four skin dimensions and returns a four-letter skin type code.

## 在线测试 · Live Demo

[https://sherrycw.github.io/skin-test/](https://sherrycw.github.io/skin-test/)

## 功能 · Features

- 四个皮肤维度：水油、敏感、色素、皱纹
- 62 个答题页面：61 道原问卷题目，加 1 道医生诊断加分题
- 输出 16 种四字母组合，例如 `DRNT` 或 `OSPW`
- 支持上一题、答题进度、继续上次答题和重新测试
- 答案只保存在当前浏览器的 `localStorage`，不会上传到服务器
- 响应式布局，支持手机、桌面和系统暗色模式
- `dist/index.html` 为内联资源的单文件版本，可直接打开

## Four dimensions

| 维度 / Dimension | 代码 / Codes | 结果含义 / Meaning |
| --- | --- | --- |
| 水油状态 / Oil-Dry | `O / D` | 油性 / 干性，Oily / Dry |
| 敏感程度 / Sensitive-Resistant | `S / R` | 敏感 / 耐受，Sensitive / Resistant |
| 色素倾向 / Pigmented-Non-pigmented | `P / N` | 色素性 / 非色素性，Pigmented / Non-pigmented |
| 皱纹倾向 / Wrinkle-Tight | `W / T` | 皱纹型 / 紧致型，Wrinkle / Tight |

## 计分规则 · Scoring

普通选择题使用以下分值：

| 选项 / Option | A | B | C | D | E |
| --- | ---: | ---: | ---: | ---: | ---: |
| 分值 / Score | 1 | 2 | 3 | 4 | 2.5 |

特殊题目遵循原问卷设定：

- 是 / Yes：5 分
- 否 / No：0 分
- 其他科医生诊断：加 2 分
- 皮肤科医生诊断：加 5 分

Special questions follow the source questionnaire:

- Yes: 5 points
- No: 0 points
- Diagnosis by another medical specialist: +2 points
- Diagnosis by a dermatologist: +5 points


## 医疗与隐私说明 · Medical and privacy notice

本工具仅用于日常护肤参考和教育用途，不构成医学诊断，也不能替代皮肤科医生的面诊。如果出现持续红肿、瘙痒、疼痛、痤疮、湿疹或色斑问题，请咨询合格的医疗专业人员。

This tool is for general skincare education and reference only. It is not a medical diagnosis and does not replace an in-person consultation with a dermatologist. Seek qualified medical advice for persistent redness, itching, pain, acne, eczema or pigmentation concerns.

所有答题结果仅保存在当前浏览器的本地存储中。清除浏览器站点数据会删除已保存的答题进度。

Answers are stored only in the current browser's local storage. Clearing site data will remove saved progress.

## License

This repository does not currently declare a software license. Add a license file before redistributing the code.
