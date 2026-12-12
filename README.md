# Class Feedback｜教师课后反馈助手

用 Codex 把课堂笔记整理成可编辑的 Excel 反馈表。已有班级台账时，沿用原来的列名和学生顺序。没有模板时，直接粘贴几行笔记也能开始。

> **老师记下**　小林解出方程后漏了验根。<br>
> **给学生的建议**　算出结果后，先代回原式检查每个分母，再看等式两边是否相等。

![第 11 讲分式方程反馈示例，包含六名虚构学生的课前测、课堂表现和课后建议](images/feedback.png)

[查看教案](examples/lesson.md)　·　[下载课堂记录](https://raw.githubusercontent.com/wusuobuyan/class-feedback/main/examples/records.xlsx)　·　[下载反馈成品](https://raw.githubusercontent.com/wusuobuyan/class-feedback/main/examples/feedback.xlsx)

## 在 Codex 中安装

把下面两行复制到 Codex 对话框。安装完成后，打开新对话，输入 `$class-feedback` 选择技能。

```text
请用 $skill-installer 从以下 GitHub 目录安装 class-feedback。
https://github.com/wusuobuyan/class-feedback/tree/main/class-feedback
```

也可以从仓库首页选择 **Code → Download ZIP**，解压后把含有 [SKILL.md](class-feedback/SKILL.md) 的内层 `class-feedback` 文件夹复制到项目的 `.agents/skills/` 下。最终路径应为 `.agents/skills/class-feedback/SKILL.md`。

## 第一次试用

**直接用文字试一遍**。复制这段话就能得到一张三人反馈表。

```text
$class-feedback 今天学习分式方程，练习去分母和验根。
小林解出方程后漏了验根，小禾在提示后补上了漏乘的一项，小安请假。
请给这三位学生生成 Excel 反馈表。每人一两句，请假只记录状态。
```

**用现成的 Excel 试一遍**。下载上方的课堂记录，把它和教案一起交给 Codex，再发送以下要求。

```text
$class-feedback 请处理第 11 讲，保留原表的姓名顺序、课前测和课堂表现。
把建议填入“课后反馈”列，在表尾写课堂总结和作业。另存为 Excel 副本。
```

对照示例成品时，重点看小舟的 0 分、小雨的“未测”和小安空白的成绩是否分别保留。评语措辞可以不同。小舟只有成绩，建议可以写如何复盘试卷，具体错因需要老师提供。

## 换成自己的班级

| 手头的材料 | 可以这样说 |
| --- | --- |
| 整学期教案和分讲次的台账 | 找第 11 讲，按同名工作表里的记录生成反馈。 |
| 已确认的名单和少量笔记 | 今天到课同学都完成了画图。小林漏了第二种情况，小安请假。 |
| 两个班的课堂记录 | 分班生成两份工作簿，分别沿用各班的作业和讲次。 |
| 需要修改一条评语 | 小禾是独立完成的。只改小禾这一行，其他记录保留。 |

只有教案时，可以先生成课堂总结。要写个人反馈，请补充本节记录或适用于到课学生的共同观察。

**隐私提醒**　仓库中的示例均为虚构。使用真实记录前，建议用代号替换姓名，移除联系方式和无关信息。请勿把真实台账上传到公开仓库或 Issues。发给家长前，请核对学生、成绩和评语，并只分享该学生的内容。
