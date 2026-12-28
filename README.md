# Past Paper Finder

A bilingual field guide to matching a question paper with its mark scheme. Includes a [revision log (CSV)](revision-log.csv). No exam papers or answer keys are stored in this repository.

**[Open Past Paper Finder](https://pastpaperfinder.com/)** · [Paper code finder](https://pastpaperfinder.com/guides/en/paper-code-finder/) · [中文查卷工具](https://pastpaperfinder.com/guides/paper-code-finder/)

## Which file goes with my paper?

Keep the course, session and component fixed. Change only the document type. Check the cover before marking: a filename alone can be misleading.

### Cambridge International (CIE / CAIE)

Start with `9702_s25_qp_42.pdf`. The course is Physics **9702**, the session is May/June **2025** and the component is **42**. Look for `9702_s25_ms_42.pdf` in the same session. The ending `41` would point to a different variant, even if the subject and year match.

[Cambridge IGCSE and AS & A Level subject guide](https://pastpaperfinder.com/guides/en/cie-past-papers/)

### AQA GCSE English

In the June 2025 English Language example, `87001` means **8700**, Paper **1**. These three files belong together:

| File | Use |
| --- | --- |
| `aqa-87001-qp-jun25.pdf` | Read the questions and attempt the paper. |
| `aqa-87001-ins-jun25.pdf` | Use the source text alongside the questions. |
| `aqa-87001-ms-jun25.pdf` | Check the mark scheme after your attempt. |

A common mix-up: `87002` means English Language Paper 2 here. **8702** is a different course, English Literature. A reference like `8700/1` does not tell you the date.

[AQA GCSE and A Level English guide](https://pastpaperfinder.com/guides/en/aqa-past-papers/)

### Try it without uploading anything

Paste a **file name**, not the PDF, into the code finder. It looks up the course in your browser. A recognised reference is not a guarantee that every file or session is available.

1. Download the CSV above. Import the **Code** column as text to preserve leading zeroes like `0580`. Replace the two sample rows with your own attempts.
2. Instead of writing “careless”, record one action, e.g. “convert centimetres to metres before substituting”.
3. Two days later, retry the same question without the mark scheme. Record the new score separately and see whether that action helped.

## 中文速查：配对试卷和评分标准

- **剑桥物理**：在 `9702_s25_qp_42.pdf` 中，`9702` 是科目，`s25` 是 2025 年 5–6 月考季，`42` 是卷号。只把 `qp` 换成 `ms`，其他字段不要变。尾号 41 的评分标准不适用于 42。
- **AQA 英语**：`87001` 拆成 `8700`（英语语言）和第 1 卷。同一考季的 `qp`、`ins` 和 `ms` 分别是试题、阅读材料和评分标准。若只有 `8700/1`，先核对封面的年份和月份。
- **复练**：下载上方中英双语表格，把“代码”列设为文本，保留 `0580` 开头的零。删掉两行示例，记下失分原因和下次要做的具体动作。两天后遮住答案重做，另记得分。

Past Paper Finder is an independent study tool, not affiliated with Cambridge International or AQA. Always check the specification and paper cover for your course.
