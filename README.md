<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 620px)" srcset="./assets/sirius-mobile.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/sirius.png">
  <source media="(max-width: 620px)" srcset="./assets/sirius-mobile.gif">
  <img src="./assets/sirius.gif" width="100%" alt="LostSirius · 科研工具、中文自然语言处理与 LaTeX 模板。湖边，一只系着青色围巾的小猫守在望远镜旁，流星划过山顶。">
</picture>

<p align="center">
  <strong>我们唯一要决定的，是如何度过此生。</strong><br>
  <em>“All we have to decide is what to do with&nbsp;the&nbsp;time&nbsp;that&nbsp;is&nbsp;given&nbsp;to&nbsp;us.”</em>
</p>

嗨，我是 **LostSirius**。我做科研工具，也琢磨中文怎么分词、文章怎么排版。

<details>
<summary>「研究生研究生命的起源」里，「研究生」出现了几次？</summary>

这三个字出现了 **两次**，这个词只出现了 **一次**。第二处的「研究」是动词，后面的「生」属于「生命」。

**研究生**　研究　**生命**　的　起源

把 `s` 换成你想试的句子，在[分词项目](https://github.com/LostSirius/BiLSTM-Attention-CRF#python-接口)的 `1-源代码` 目录下运行。

```python
from predict import Segmenter

seg = Segmenter(device="cpu")
s = "研究生研究生命的起源"
words = seg.cut_with_offsets(s)
for w in words:
    print(w["start"], w["text"])
```

</details>

### 从查文献到排版

<img src="./assets/scope.png" width="22" height="22" alt=""> &nbsp;[**MentorOS**](https://github.com/LostSirius/MentorOS#第一次打开工作台)　查文献、写论文，把研究笔记和图表备份到同一个文件。

<img src="./assets/words.png" width="22" height="22" alt=""> &nbsp;[**中文分词**](https://github.com/LostSirius/BiLSTM-Attention-CRF#python-接口)　切分一句话或整份语料，标出每个词在原文中的位置。

<img src="./assets/pen.png" width="22" height="22" alt=""> &nbsp;[**WeChat Article Studio**](https://github.com/LostSirius/wechat-article-studio-skill#先试排一篇稿件)　用 8 种版式试排一篇校园手记，两栏同步看同一段。

<img src="./assets/books.png" width="22" height="22" alt=""> &nbsp;**LaTeX**　[同济大学课程报告](https://github.com/LostSirius/tongji-course-report-latex#快速开始)（[看样张](https://lostsirius.github.io/tongji-course-report-latex/)）和 [CUMCM 2026 论文](https://github.com/LostSirius/CUMCM2026-LaTeX-Template#第一次编译)（Fork），均为非官方模板。

<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 620px)" srcset="./assets/days-mobile.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/days.png">
  <source media="(max-width: 620px)" srcset="./assets/days-mobile.gif">
  <img src="./assets/days.gif" width="100%" alt="小猫依次点亮 2026 年的 11 颗星，对应 1 月 23 日、4 月 5 日、8 月 29 日、8 月 31 日、9 月 1 日、9 月 2 日、9 月 10 日、10 月 4 日、12 月 25 日、12 月 26 日和 12 月 27 日。">
</picture>

<p align="center"><sub>小猫脚下的每颗星，都代表我有公开贡献的一天。<br><a href="https://github.com/LostSirius?tab=overview&amp;from=2026-01-01&amp;to=2026-12-27">2026 年贡献日历</a> · 12 月 27 日快照</sub></p>
