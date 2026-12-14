# vol14-2 逐段逐句审校

- 基线为 `origin/main` 的 `fc0794e9e2f6eb087121ec5fa05c39004f792730`，工作分支为 `codex/polish-vol14-2-20261106`。
- 按 [章节对照表](../../../docs/chapter-map.md) 核对[法文](../../../raw-md/vol14/chapters/002.md)与[中文开发稿](../../../polish/dev/chapters/polished-vol14-2.md)。每一正文段由一个新启动的独立子 agent 审校，主审复核后统一写入开发稿。记录中的“现译”指基线译文，若有主审补记，以补记为准。
- 完成进度为 **62/62**，其中 **62** 段修订，**0** 段保留。

## 标题与段落

法文章题“Chapitre II — M. de Charlus pendant la guerre” 对应“第二章 战争期间的夏吕斯先生”。中文沿用本卷二级标题，与目录一致。斜体副题重提章名，再并列“ses opinions, ses plaisirs”。本章多写男爵对交战各方的看法，译作“他的政见与他的享乐”保留这两面的并置和两个所有格。章题和副题均保留，分别占位置编号 0000、0001。

两稿各有 65 个以空行分开的文本块。除去上述两块和一行分隔，正文共 62 段。第 029 段末写维尔迪兰夫人的偏头痛，第 030 段转回夏吕斯先生，之间的法文 `\* \* \*` 与中文 `🥒🥒🥒🥒🥒` 对应，占位置编号 0031。表内段号从 001 起，位置编号则依 [开发说明](../../../DEVELOPMENT.md) 从首个非空行按 0 起计。

## 跨段复核

- 法中两稿逐段起讫相合，段内有拆句、合句和插语移位。正文沿用原段界，书信、对话和引文都在所属段内逐句核对。
- 第 [033](paragraphs/033.md) 段夏吕斯的话在法文末尾未收引，第 [034](paragraphs/034.md) 段又开引续说。第 [035](paragraphs/035.md) 段末的右引号只配对 `private`，下一段已回到叙述者。第 [042](paragraphs/042.md) 段两段话的外层引号分别在庞贝题字和“走鹅步”处缺收。四处均保留中文原有收引位置，调整内引和叙述插语。
- 原稿有六个斜体标题的星号跨过注释边界。按项目渲染器对锚点和普通文本分别解析的规则，将星号移入锚点。第 [002](paragraphs/002.md) 段补出 `a fortiori` 的强调，第 [047](paragraphs/047.md) 段只强调萨拉·贝尔纳的称谓。第 [008](paragraphs/008.md) 段以“贝贝尔”和“梅梅”两个昵称写妇人的故作熟稔，订正旧注并相应调整分类。
- 第 [044](paragraphs/044.md) 段中叙述者获分四十三号房，莫里斯被叫去十四号乙，顶层所见房间未明说号码。第 [057](paragraphs/057.md) 段另说朱皮安换掉四十三号房的木床，两处分别保留。第 [052](paragraphs/052.md) 段先约十点三刻，临行又说十点半更好，第 [058](paragraphs/058.md) 段回引十点半。

## 逐段记录

| 段号 | 开发稿位置 | 法文起句 | 处理 | 独立子 agent |
| --- | --- | --- | --- | --- |
| [001](paragraphs/001.md) | `vol14-2_0002` | Un des premiers soirs dès mon nouveau retour à Paris… | 修订 | `/root/p001` |
| [002](paragraphs/002.md) | `vol14-2_0003` | Le Louvre, tous les musées étaient fermés, et quand … | 修订 | `/root/p002` |
| [003](paragraphs/003.md) | `vol14-2_0004` | M. Bontemps ne voulait pas entendre parler de paix a… | 修订 | `/root/p003` |
| [004](paragraphs/004.md) | `vol14-2_0005` | Je dois, du reste, dire que la connaissance du mari … | 修订 | `/root/p004` |
| [005](paragraphs/005.md) | `vol14-2_0006` | D'ailleurs les Verdurin, par le progrès fatal de l'e… | 修订 | `/root/p005` |
| [006](paragraphs/006.md) | `vol14-2_0007` | On fut très étonné à cette époque, où Mme Verdurin p… | 修订 | `/root/p006` |
| [007](paragraphs/007.md) | `vol14-2_0008` | Les choses étaient tellement les mêmes, tout en para… | 修订 | `/root/p007` |
| [008](paragraphs/008.md) | `vol14-2_0009` | Mme Verdurin disait : « C'est désolant, je vais télé… | 修订 | `/root/p008` |
| [009](paragraphs/009.md) | `vol14-2_0010` | Tous ces téléphonages de Mme Verdurin n'étaient pas,… | 修订 | `/root/p009` |
| [010](paragraphs/010.md) | `vol14-2_0011` | Avant l'heure où les thés d'après-midi finissaient, … | 修订 | `/root/p010` |
| [011](paragraphs/011.md) | `vol14-2_0012` | À l'heure du dîner les restaurants étaient pleins et… | 修订 | `/root/p011` |
| [012](paragraphs/012.md) | `vol14-2_0013` | Je songeais que je n'avais revu depuis bien longtemp… | 修订 | `/root/p012` |
| [013](paragraphs/013.md) | `vol14-2_0014` | Elle ne dormait plus, ne mangeait plus, se faisait l… | 修订 | `/root/p013` |
| [014](paragraphs/014.md) | `vol14-2_0015` | Le maître d'hôtel n'eût pu imaginer que les communiq… | 修订 | `/root/p014` |
| [015](paragraphs/015.md) | `vol14-2_0016` | Je n'étais pas, du reste, demeuré longtemps à Paris … | 修订 | `/root/p015` |
| [016](paragraphs/016.md) | `vol14-2_0017` | De même que les héros d'un esprit médiocre et banal … | 修订 | `/root/p016` |
| [017](paragraphs/017.md) | `vol14-2_0018` | Et maintenant, à mon second retour à Paris, j'avais … | 修订 | `/root/p017` |
| [018](paragraphs/018.md) | `vol14-2_0019` | Le lendemain du jour où j'avais reçu cette lettre, c… | 修订 | `/root/p018` |
| [019](paragraphs/019.md) | `vol14-2_0020` | Quand Saint-Loup était entré dans ma chambre, je l'a… | 修订 | `/root/p019` |
| [020](paragraphs/020.md) | `vol14-2_0021` | Je crus comprendre que Robert avait trouvé aux armée… | 修订 | `/root/p020` |
| [021](paragraphs/021.md) | `vol14-2_0022` | Je dis avec humilité à Robert combien on sentait peu… | 修订 | `/root/p021` |
| [022](paragraphs/022.md) | `vol14-2_0023` | Je demandai à Saint-Loup si cette guerre avait confi… | 修订 | `/root/p022` |
| [023](paragraphs/023.md) | `vol14-2_0024` | Il faut dire pourtant que si la guerre n'avait pas m… | 修订 | `/root/p023` |
| [024](paragraphs/024.md) | `vol14-2_0025` | Tout en me rappelant la visite de Saint-Loup j'avais… | 修订 | `/root/p024` |
| [025](paragraphs/025.md) | `vol14-2_0026` | Morel qui était au bureau de la presse et dont perso… | 修订 | `/root/p025` |
| [026](paragraphs/026.md) | `vol14-2_0027` | Mais si M. de Charlus et Mme Verdurin ne se fréquent… | 修订 | `/root/p026` |
| [027](paragraphs/027.md) | `vol14-2_0028` | Encore le premier de ces traits caractéristiques du … | 修订 | `/root/p027` |
| [028](paragraphs/028.md) | `vol14-2_0029` | Quant au changement qui avait affecté les plaisirs d… | 修订 | `/root/p028` |
| [029](paragraphs/029.md) | `vol14-2_0030` | Mais les coups qu'elles échangeaient étaient réglés … | 修订 | `/root/p029` |
| [030](paragraphs/030.md) | `vol14-2_0032` | M. de Charlus allait plus loin que ne pas souhaiter … | 修订 | `/root/p030` |
| [031](paragraphs/031.md) | `vol14-2_0033` | Mais enfin, je ne peux que supposer ce que j'aurais … | 修订 | `/root/p031` |
| [032](paragraphs/032.md) | `vol14-2_0034` | La guerre se prolongeait indéfiniment et ceux qui av… | 修订 | `/root/p032` |
| [033](paragraphs/033.md) | `vol14-2_0035` | M. de Charlus était étonné de voir que même des gens… | 修订 | `/root/p033` |
| [034](paragraphs/034.md) | `vol14-2_0036` | « C'est, du reste, une étrange chose, ajouta M. de C… | 修订 | `/root/p034` |
| [035](paragraphs/035.md) | `vol14-2_0037` | M. de Charlus, qui pouvait être si agréable, devenai… | 修订 | `/root/p035` |
| [036](paragraphs/036.md) | `vol14-2_0038` | Que cette parenthèse sur Mme de Forcheville m'autori… | 修订 | `/root/p036` |
| [037](paragraphs/037.md) | `vol14-2_0039` | « Enfin, mon pauvre ami, continua M. de Charlus, tou… | 修订 | `/root/p037` |
| [038](paragraphs/038.md) | `vol14-2_0040` | Après le raid de l'avant-veille, où le ciel avait ét… | 修订 | `/root/p038` |
| [039](paragraphs/039.md) | `vol14-2_0041` | La nuit était aussi belle qu'en 1914, comme Paris ét… | 修订 | `/root/p039` |
| [040](paragraphs/040.md) | `vol14-2_0042` | Malheureusement, dès le lendemain, disons-le tout de… | 修订 | `/root/p040` |
| [041](paragraphs/041.md) | `vol14-2_0043` | À l'accent soudain tremblant avec lequel M. de Charl… | 修订 | `/root/p041` |
| [042](paragraphs/042.md) | `vol14-2_0044` | Mais il faut revenir en arrière. Je descends les bou… | 修订 | `/root/p042` |
| [043](paragraphs/043.md) | `vol14-2_0045` | Il faisait une nuit transparente et sans un souffle.… | 修订 | `/root/p043` |
| [044](paragraphs/044.md) | `vol14-2_0046` | Quelque chose pourtant me frappa qui n'était pas sa … | 修订 | `/root/p044` |
| [045](paragraphs/045.md) | `vol14-2_0047` | Le baron en voulait même légèrement à Jupien, car il… | 修订 | `/root/p045` |
| [046](paragraphs/046.md) | `vol14-2_0048` | Je descendis et rentrai dans la petite antichambre o… | 修订 | `/root/p046` |
| [047](paragraphs/047.md) | `vol14-2_0049` | Le patron, pour en revenir à la scène de l'hôtel (da… | 修订 | `/root/p047` |
| [048](paragraphs/048.md) | `vol14-2_0050` | La mauvaise impression du baron fut d'ailleurs accru… | 修订 | `/root/p048` |
| [049](paragraphs/049.md) | `vol14-2_0051` | Le jeune homme eut beau, comprenant trop tard son er… | 修订 | `/root/p049` |
| [050](paragraphs/050.md) | `vol14-2_0052` | « Comme il est simple ! jamais on ne dirait un princ… | 修订 | `/root/p050` |
| [051](paragraphs/051.md) | `vol14-2_0053` | En même temps qu'on croyait M. de Charlus prince, en… | 修订 | `/root/p051` |
| [052](paragraphs/052.md) | `vol14-2_0054` | « Il paraît qu'il a un million à manger par jour », … | 修订 | `/root/p052` |
| [053](paragraphs/053.md) | `vol14-2_0055` | Dans une même salle de la maison de Jupien beaucoup … | 修订 | `/root/p053` |
| [054](paragraphs/054.md) | `vol14-2_0056` | Dès le début de l'alerte, j'avais quitté la maison d… | 修订 | `/root/p054` |
| [055](paragraphs/055.md) | `vol14-2_0057` | Certains des habitués plus que de retrouver leur lib… | 修订 | `/root/p055` |
| [056](paragraphs/056.md) | `vol14-2_0058` | Tout en me rapprochant de ma demeure, je songeais co… | 修订 | `/root/p056` |
| [057](paragraphs/057.md) | `vol14-2_0059` | Or, les aberrations sont comme des amours où la tare… | 修订 | `/root/p057` |
| [058](paragraphs/058.md) | `vol14-2_0060` | Enfin la berloque sonna comme j'arrivais à la maison… | 修订 | `/root/p058` |
| [059](paragraphs/059.md) | `vol14-2_0061` | Mon départ de Paris se trouva retardé par une nouvel… | 修订 | `/root/p059` |
| [060](paragraphs/060.md) | `vol14-2_0062` | Robert m'avait souvent dit avec tristesse, bien avan… | 修订 | `/root/p060` |
| [061](paragraphs/061.md) | `vol14-2_0063` | Il avait dû être bien beau en ces dernières heures ;… | 修订 | `/root/p061` |
| [062](paragraphs/062.md) | `vol14-2_0064` | Saint-Loup causa, sinon par sa mort, du moins par ce… | 修订 | `/root/p062` |
