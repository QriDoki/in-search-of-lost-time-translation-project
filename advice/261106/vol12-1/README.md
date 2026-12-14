# vol12-1 逐段逐句审校

据 [章节对照表](../../../docs/chapter-map.md)，[第十二册法文续章](../../../raw-md/vol12/chapters/001.md) 对应 [开发稿 vol12-1](../../../polish/dev/chapters/polished-vol12-1.md)。原译以 `fc0794e9e2f6eb087121ec5fa05c39004f792730` 为准。

## 章题和分段

法文第 1 行为 *Chapitre deuxième (suite)*（第二章，续），没有另列副题。[出版目录](../../../publish/arrange.json) 把 vol11-2 和 vol12-1 依次编入第五卷《女囚》第二章“维尔迪兰夫妇与夏吕斯先生决裂”。续文沿用章题，开发稿从正文起笔。

正文 **55/55** 段已逐句核对，每段各由一名新启动的子 agent 独立审校。第 039 至 047 段含拉丁语歌谣、叠句和叙述者的过渡语，按底本空行逐段编号。原有段界与 178 组注释标记均保留，个别注释随解释对象调整了位置。

## 几处需要连读的修订

- [第 017 段](paragraphs/017.md)末句的 *Il* 承接被推迟的“时刻”。[下一段](paragraphs/018.md)随即写出维尔迪兰夫人的怒气。
- [第 022 段](paragraphs/022.md)的 *exécution* 同时有“处决”和“演奏”两义。[第 049 段](paragraphs/049.md)又用它预告夏吕斯即将受辱。
- [第 024 段](paragraphs/024.md)先说欧多克西王后的旧事，再写那不勒斯王后主动走近女主人。应当陪在王后身边却不懂礼数的是维尔迪兰夫人。
- [第 029 段](paragraphs/029.md)回忆海边的传戒指游戏，[第 052 段](paragraphs/052.md)以同一游戏比喻话在人群里兜了一圈又传回原处。
- [第 034 段](paragraphs/034.md)用“缺席、出席、首席”补偿男爵拿 *présence* 和 *préséance* 说笑的近音效果。
- [第 048 段](paragraphs/048.md)的代词 *l’* 单看词形不能确定性别。军中语境、下文及英译都支持将“他”理解为于克塞尔元帅。该项记录列出另一种读法。
- [第 050 段](paragraphs/050.md)中夫人说的是 Auguste（奥古斯特），[第 052 段](paragraphs/052.md)叙述者却明说维尔迪兰先生名叫 Gustave（古斯塔夫）。两处依底本各留其名。

## 查阅方法

- 每份记录列出法文短引、基线译文及取舍理由。句内分项按法文顺序定位，共 1624 项。引语、插话和接续的叙述有时同列一项，编号不等于语法句数。
- 表中行号依次为法文和开发稿。末列为各段的独立审校任务。主审在复核时结合上下段统一用语，有补充裁定的记录以末尾清单为准。
- 各段末尾的 JSON 数组列出相对于同一版原译的改前、改后片段。每项在原段中唯一匹配，按原位置同时替换。共修订 53 段，原样保留 2 段，计 1225 处替换，含注释文字和标点。

| 段号 | 行号（法 / 中） | 法文起句 | 核对项 | 处理 | 独立审校 |
| --- | --- | --- | ---: | --- | --- |
| [001](paragraphs/001.md) | 3 / 1 | Les grosses plaisanteries de Brichot, au… | 16 | 修订 21 处 | `/root/p001` |
| [002](paragraphs/002.md) | 5 / 3 | Faisant semblant de ne pas voir le louche… | 5 | 修订 9 处 | `/root/p002` |
| [003](paragraphs/003.md) | 7 / 5 | « C'est comme ça, Brichot, que vous vous… | 30 | 修订 29 处 | `/root/p003` |
| [004](paragraphs/004.md) | 9 / 7 | « Il y a longtemps que vous l'avez vu ? »… | 14 | 修订 11 处 | `/root/p004` |
| [005](paragraphs/005.md) | 11 / 9 | Il est possible que le baron fût sincère… | 1 | 修订 3 处 | `/root/p005` |
| [006](paragraphs/006.md) | 13 / 11 | En effet, disons (en interrompant pendant… | 15 | 修订 15 处 | `/root/p006` |
| [007](paragraphs/007.md) | 15 / 13 | M. de Charlus n'avait jamais été, dans la… | 11 | 修订 12 处 | `/root/p007` |
| [008](paragraphs/008.md) | 17 / 15 | « Et qu'est devenu, ajouta-t-il en se… | 30 | 修订 29 处 | `/root/p008` |
| [009](paragraphs/009.md) | 19 / 17 | Quant aux autres jeunes gens, M. de Charlus… | 45 | 修订 29 处 | `/root/p009` |
| [010](paragraphs/010.md) | 21 / 19 | M. de Charlus, qui l'avait connu depuis… | 48 | 修订 44 处 | `/root/p010` |
| [011](paragraphs/011.md) | 23 / 21 | Au moment où nous allions sonner à la porte… | 10 | 修订 7 处 | `/root/p011` |
| [012](paragraphs/012.md) | 25 / 23 | Comme nous entrions dans l'antichambre de… | 11 | 修订 11 处 | `/root/p012` |
| [013](paragraphs/013.md) | 27 / 25 | M. de Charlus était en train de donner son… | 7 | 修订 13 处 | `/root/p013` |
| [014](paragraphs/014.md) | 29 / 27 | « Est-ce que vous retournerez, cette année, à… | 7 | 修订 9 处 | `/root/p014` |
| [015](paragraphs/015.md) | 31 / 29 | À ce moment M. Verdurin vint à notre… | 25 | 修订 10 处 | `/root/p015` |
| [016](paragraphs/016.md) | 33 / 31 | Cependant Mme Verdurin était en grande… | 5 | 修订 9 处 | `/root/p016` |
| [017](paragraphs/017.md) | 35 / 33 | Mais ce besoin de s'engouer, de faire aussi… | 16 | 修订 14 处 | `/root/p017` |
| [018](paragraphs/018.md) | 37 / 35 | Mme Verdurin était furieuse et décidée à «… | 88 | 修订 62 处 | `/root/p018` |
| [019](paragraphs/019.md) | 39 / 37 | Pour en revenir à M. de Charlus, Mme Verdurin… | 67 | 修订 49 处 | `/root/p019` |
| [020](paragraphs/020.md) | 41 / 39 | M. de Charlus s'éloigna avec Morel, sous… | 8 | 修订 5 处 | `/root/p020` |
| [021](paragraphs/021.md) | 43 / 41 | On eût été bien étonné si l'on avait noté les… | 21 | 修订 17 处 | `/root/p021` |
| [022](paragraphs/022.md) | 45 / 43 | « Je trouve que ce serait de notre devoir de… | 19 | 修订 18 处 | `/root/p022` |
| [023](paragraphs/023.md) | 47 / 45 | Ce qui perdit M. de Charlus ce soir-là fut la… | 12 | 修订 9 处 | `/root/p023` |
| [024](paragraphs/024.md) | 49 / 47 | M. de Charlus avait, à Balbec, finement… | 14 | 修订 18 处 | `/root/p024` |
| [025](paragraphs/025.md) | 51 / 49 | Il faut rendre pourtant cette justice à M. de… | 5 | 修订 9 处 | `/root/p025` |
| [026](paragraphs/026.md) | 53 / 51 | En voyant se ranger sur la petite estrade non… | 2 | 修订 3 处 | `/root/p026` |
| [027](paragraphs/027.md) | 55 / 53 | Mme Verdurin s'assit à part, les hémisphères… | 19 | 修订 27 处 | `/root/p027` |
| [028](paragraphs/028.md) | 57 / 55 | Je regardai la Patronne, dont l'immobilité… | 11 | 修订 10 处 | `/root/p028` |
| [029](paragraphs/029.md) | 59 / 57 | Mais bien vite, le motif triomphant des… | 47 | 修订 48 处 | `/root/p029` |
| [030](paragraphs/030.md) | 61 / 59 | Cette patrie perdue, les musiciens ne se la… | 56 | 修订 59 处 | `/root/p030` |
| [031](paragraphs/031.md) | 63 / 61 | Comme dans les illisibles carnets où un… | 2 | 修订 6 处 | `/root/p031` |
| [032](paragraphs/032.md) | 65 / 63 | Ce qu'elle avait permis, grâce à son labeur,… | 6 | 修订 10 处 | `/root/p032` |
| [033](paragraphs/033.md) | 67 / 65 | Au reste, le contraste apparent, cette union… | 7 | 修订 16 处 | `/root/p033` |
| [034](paragraphs/034.md) | 69 / 67 | M. de Charlus recommença, au moment où, la… | 96 | 修订 64 处 | `/root/p034` |
| [035](paragraphs/035.md) | 71 / 69 | Les autres invitées de M. de Charlus s'en… | 84 | 修订 57 处 | `/root/p035` |
| [036](paragraphs/036.md) | 73 / 71 | Rien qu'en parlant avec cette faconde, M. de… | 162 | 修订 68 处 | `/root/p036` |
| [037](paragraphs/037.md) | 75 / 73 | Cependant Ski s'était assis au piano, où… | 6 | 修订 9 处 | `/root/p037` |
| [038](paragraphs/038.md) | 77 / 75 | Je dis à M. de Charlus mon regret que M.… | 214 | 修订 95 处 | `/root/p038` |
| [039](paragraphs/039.md) | 79 / 77 | Carus Amicus Mussexus, | 1 | 修订 1 处 | `/root/p039` |
| [040](paragraphs/040.md) | 81 / 79 | Ah ! Deus bonus quod tempus | 2 | 修订 1 处 | `/root/p040` |
| [041](paragraphs/041.md) | 83 / 81 | Landerirette | 1 | 修订 1 处 | `/root/p041` |
| [042](paragraphs/042.md) | 85 / 83 | Imbre sumus perituri. | 1 | 修订 1 处 | `/root/p042` |
| [043](paragraphs/043.md) | 87 / 85 | Et La Moussaye le rassure en lui disant : | 1 | 保留 | `/root/p043` |
| [044](paragraphs/044.md) | 89 / 87 | Securae sunt nostrae vitae | 1 | 修订 1 处 | `/root/p044` |
| [045](paragraphs/045.md) | 91 / 89 | Sumus enim Sodomitae | 1 | 修订 2 处 | `/root/p045` |
| [046](paragraphs/046.md) | 93 / 91 | Igne tantum perituri | 1 | 修订 1 处 | `/root/p046` |
| [047](paragraphs/047.md) | 95 / 93 | Landeriri | 1 | 保留 | `/root/p047` |
| [048](paragraphs/048.md) | 97 / 95 | -- Je retire ce que j'ai dit, dit Charlus… | 89 | 修订 65 处 | `/root/p048` |
| [049](paragraphs/049.md) | 99 / 97 | Lâche comme je l'étais déjà dans mon enfance… | 4 | 修订 3 处 | `/root/p049` |
| [050](paragraphs/050.md) | 101 / 99 | Pendant que nous causions, M. Verdurin, sur… | 26 | 修订 24 处 | `/root/p050` |
| [051](paragraphs/051.md) | 103 / 101 | Déjà, dans l'esprit rusé de Morel, avait… | 11 | 修订 12 处 | `/root/p051` |
| [052](paragraphs/052.md) | 105 / 103 | Mais nous avons trop anticipé, car tout ceci… | 87 | 修订 66 处 | `/root/p052` |
| [053](paragraphs/053.md) | 107 / 105 | L'ambassadeur disgracié, le chef de bureau… | 21 | 修订 17 处 | `/root/p053` |
| [054](paragraphs/054.md) | 109 / 107 | Tandis que M. de Charlus, assommé sur le coup… | 81 | 修订 61 处 | `/root/p054` |
| [055](paragraphs/055.md) | 111 / 109 | Pour revenir en arrière, à la soirée… | 53 | 修订 35 处 | `/root/p055` |
