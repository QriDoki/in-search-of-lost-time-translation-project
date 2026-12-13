# vol14-1 逐段逐句审校

- 基线为 `origin/main` 的 `fc0794e`，分支为 `codex/polish-vol14-1-20261106`。
- 依[章节对照表](../../../docs/chapter-map.md)，[法文](../../../raw-md/vol14/chapters/001.md)与[开发稿](../../../polish/dev/chapters/polished-vol14-1.md)按空行分段，正文各 27 段，逐段对应，无合段、拆段或纯分隔行。
- 法文题名 `Chapitre premier — Tansonville` 对应「第一章 坦松维尔」。中文另列卷名「第七卷 · 重现的时光」，两行均与 [七卷目录](../../../publish/arrange.json) 一致，保留。
- 两行中文标题占用位置编号 0000 和 0001。下表的正文 001 至 027 对应 [位置 ID](../../../DEVELOPMENT.md) `vol14-1_0002` 至 `vol14-1_0028`。第 n 段在法文第 2n+1 行、中文第 2n+2 行。
- 每段单独启动一个审校子 agent（`gpt-6.3-astra`，`xhigh`）。记录里的「现译」指基线开发稿，修订结论以主审复核后的取舍为准。
- 已完成 **27/27** 段，共 **258** 项逐句记录。长句内的复引、独立问叹与省略语按语意合审或分审，计数方式见各段说明。27 段均有修订，原句保留理由列在相应条目中。

## 对读线索

- [001](paragraphs/001.md) 与 [018](paragraphs/018.md) 分别写窗中的钟楼和教堂。钟楼把相隔的路程和岁月一同收进一格玻璃。临行前，“我”却想起自己一次也没再去看过教堂。
- [002](paragraphs/002.md) 与 [016](paragraphs/016.md) 的原注锚点各在句后重复了一次正文。两处均移回句内，隐藏注释时也能连贯阅读。
- [013](paragraphs/013.md) 的“不正经”在 [014](paragraphs/014.md) 反转为“品行良好证明”。[015](paragraphs/015.md) 说经验治不好“我”，[016](paragraphs/016.md) 接着说妻子能把“我”治好。
- [017](paragraphs/017.md) 写借书，[019](paragraphs/019.md) 末尾才引出《龚古尔兄弟日志》。[020](paragraphs/020.md) 至 [022](paragraphs/022.md) 的“我”是仿作中的龚古尔，到 [023](paragraphs/023.md) 开头“我在这里停了下来”才换回小说叙述者。
- [023](paragraphs/023.md) 从人和作品的落差说起。[024](paragraphs/024.md) 谈艺术家，[025](paragraphs/025.md) 谈讲轶事的宾客，[026](paragraphs/026.md) 再看给艺术家以灵感的人。[027](paragraphs/027.md) 从这些念头转到两次重返巴黎。
- [020](paragraphs/020.md) 的 *raimer* 和 [022](paragraphs/022.md) 的 *beau* 恢复斜体。正文共 12 处斜体，112 处行内注释均带锚点。

## 逐段记录

| 段号 | 法文起句锚点 | 处理 | 独立子 agent |
| --- | --- | --- | --- |
| [001](paragraphs/001.md) | `Toute la journée, dans cette demeure de Tansonville un…` | 修订 | `/root/p001` |
| [002](paragraphs/002.md) | `Pendant nos promenades, Gilberte me parlait de Robert…` | 修订 | `/root/p002` |
| [003](paragraphs/003.md) | `Une fois, que j'avais quitté Gilberte assez tôt, je…` | 修订 | `/root/p003` |
| [004](paragraphs/004.md) | `Robert vint plusieurs fois à Tansonville pendant que j'y…` | 修订 | `/root/p004` |
| [005](paragraphs/005.md) | `Pour être complet il faudrait faire entrer en ligne de…` | 修订 | `/root/p005` |
| [006](paragraphs/006.md) | `Devenant beaucoup plus sec, il ne faisait presque plus…` | 修订 | `/root/p006` |
| [007](paragraphs/007.md) | `Françoise, qui avait déjà vu tout ce que M. de Charlus…` | 修订 | `/root/p007` |
| [008](paragraphs/008.md) | `De même estimait-elle plus Saint-Loup que Morel et…` | 修订 | `/root/p008` |
| [009](paragraphs/009.md) | `C'est au cours d'un de ces entretiens, qu'ayant demandé…` | 修订 | `/root/p009` |
| [010](paragraphs/010.md) | `Saint-Loup insistait pour que je restasse à Tansonville…` | 修订 | `/root/p010` |
| [011](paragraphs/011.md) | `« Ah ! vois-tu, me disait Saint-Loup -- avec un accent…` | 修订 | `/root/p011` |
| [012](paragraphs/012.md) | `Il est possible que Morel, étant excessivement noir, fût…` | 修订 | `/root/p012` |
| [013](paragraphs/013.md) | `Un autre jour je revins à la charge et demandai encore à…` | 修订 | `/root/p013` |
| [014](paragraphs/014.md) | `Gilberte disait-elle cela pour me cacher qu'elle-même…` | 修订 | `/root/p014` |
| [015](paragraphs/015.md) | `Ce qui est curieux et ce sur quoi je ne puis m'étendre…` | 修订 | `/root/p015` |
| [016](paragraphs/016.md) | `-- Justement, reprit Gilberte, le livre que je tiens…` | 修订 | `/root/p016` |
| [017](paragraphs/017.md) | `Je ne voulus pas emprunter à Gilberte *la Fille aux yeux…` | 修订 | `/root/p017` |
| [018](paragraphs/018.md) | `J'étais triste, ce dernier soir, en remontant dans ma…` | 修订 | `/root/p018` |
| [019](paragraphs/019.md) | `Quand, avant d'éteindre ma bougie, je lus le passage que…` | 修订 | `/root/p019` |
| [020](paragraphs/020.md) | `« Avant-hier tombe ici, pour m'emmener dîner chez lui…` | 修订 | `/root/p020` |
| [021](paragraphs/021.md) | `« Vous ne pouvez pas comprendre cela, vous autres…` | 修订 | `/root/p021` |
| [022](paragraphs/022.md) | `« Là-dessus, l'été suivant, ils revenaient, logeant toute…` | 修订 | `/root/p022` |
| [023](paragraphs/023.md) | `Je m'arrêtai là, car je partais le lendemain et…` | 修订 | `/root/p023` |
| [024](paragraphs/024.md) | `Je résolus de laisser provisoirement de côté les…` | 修订 | `/root/p024` |
| [025](paragraphs/025.md) | `Tout à l'autre extrémité de l'expérience, quand je voyais…` | 修订 | `/root/p025` |
| [026](paragraphs/026.md) | `Ce qui eût peut-être été plus troublant, c'était…` | 修订 | `/root/p026` |
| [027](paragraphs/027.md) | `Ces idées, tendant, les unes à diminuer, les autres à…` | 修订 | `/root/p027` |
