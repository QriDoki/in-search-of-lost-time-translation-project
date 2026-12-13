# vol13-3 逐段逐句审校

- 基线为 `origin/main` 的 `fc0794e9`，工作分支为 `codex/polish-vol13-3-20261106`。
- 据 [章节对照表](../../../docs/chapter-map.md)，[法文](../../../raw-md/vol13/chapters/003.md)与[开发稿](../../../polish/dev/chapters/polished-vol13-3.md)均有 68 段正文。每段由一名独立子 agent 逐句核对，主审复核后统一写入开发稿。记录中的“现译”指基线译文，修订统计包括仅调整注释的段落。
- 已完成 **68/68**，其中 **58** 段修订，**10** 段保留。

## 标题与分段

`Chapitre III — Séjour à Venise` 译作“第三章 威尼斯小住”。开篇写明逗留数周，“小住”合乎语境，沿用目录中的章名和开发稿的二级标题。

法中均以空行分段，三节依次有 51、9、8 段。逐段对读，未见需要合段、拆段或移段之处。正文从 001 起算，标题与两处场景分隔另计。第 105、125 行的法文三星号与中文 `🥒🥒🥒🥒🥒` 对齐，分别在 051、060 段之后。049 段以斜体 *Dernière heure* 起头，属于报刊引文，计入正文。

[位置编码](../../../DEVELOPMENT.md)从标题的 `0000` 起算，两处分隔占用 `0052`、`0062`。下表列出对应的开发稿位置，段号链接指向逐句记录。

## 跨段复核

- [001](paragraphs/001.md)、[002](paragraphs/002.md)、[005](paragraphs/005.md) 与 [058](paragraphs/058.md) 区分圣马可广场、圣马可小广场和街区里的广场。开篇窗子已经“望见我”，到 [062](paragraphs/062.md)，整座城却仿佛“还不认识你”。
- [022](paragraphs/022.md) 的两次发言之间夹有叙述，按说话人分清引号。[045](paragraphs/045.md) 与 [046](paragraphs/046.md) 对读诺尔普瓦的问话和报纸改写的笑容。[048](paragraphs/048.md) 至 [051](paragraphs/051.md) 区分社论、快讯与叙述者的插话，保留套语中的反复。
- [053](paragraphs/053.md) 按叙述者初读时的理解译电报，[054](paragraphs/054.md) 保留他当时对死讯的解释，到 [068](paragraphs/068.md) 才揭示发报人。第054段另核对了拉辛原剧和小说改引的区别。
- [061](paragraphs/061.md) 至 [065](paragraphs/065.md) 的七处歌名统一作《我的太阳》。[064](paragraphs/064.md) 记录了法文嵌套引号缺一重收尾的情况。译文在自语结束处合拢引号，未改法文。

## 逐段记录

| 段号 | 位置 ID | 法文起句锚点 | 处理 | 独立子 agent |
| --- | --- | --- | --- | --- |
| [001](paragraphs/001.md) | `vol13-3_0001` | Ma mère m'avait emmené passer quelques semaines à Veni… | 修订 | `/root/p001` |
| [002](paragraphs/002.md) | `vol13-3_0002` | Et pour aller chercher maman qui avait quitté la fenêt… | 修订 | `/root/p002` |
| [003](paragraphs/003.md) | `vol13-3_0003` | On sentait qu'entre les pauvres demeures que le petit … | 修订 | `/root/p003` |
| [004](paragraphs/004.md) | `vol13-3_0004` | Parfois apparaissait un monument plus beau, qui se tro… | 修订 | `/root/p004` |
| [005](paragraphs/005.md) | `vol13-3_0005` | Le soleil était encore haut dans le ciel quand j'allai… | 修订 | `/root/p005` |
| [006](paragraphs/006.md) | `vol13-3_0006` | Plusieurs des palais du Grand Canal étaient transformé… | 修订 | `/root/p006` |
| [007](paragraphs/007.md) | `vol13-3_0007` | « Est-ce que les vieux mangent dans leur chambre ? Ils… | 修订 | `/root/p007` |
| [008](paragraphs/008.md) | `vol13-3_0008` | Malgré son dédain, le garçon aurait voulu savoir ce qu… | 修订 | `/root/p008` |
| [009](paragraphs/009.md) | `vol13-3_0009` | « Alors M. de Villeparisis ne va pas tarder à descendr… | 修订 | `/root/p009` |
| [010](paragraphs/010.md) | `vol13-3_0010` | Je me demandais quel était celui de ses parents avec l… | 修订 | `/root/p010` |
| [011](paragraphs/011.md) | `vol13-3_0011` | Son grand âge avait affaibli la sonorité de sa voix, m… | 修订 | `/root/p011` |
| [012](paragraphs/012.md) | `vol13-3_0012` | Mme de Villeparisis garda, pendant quelques minutes, l… | 修订 | `/root/p012` |
| [013](paragraphs/013.md) | `vol13-3_0013` | -- Êtes-vous passé chez Salviati ? | 修订 | `/root/p013` |
| [014](paragraphs/014.md) | `vol13-3_0014` | -- Oui. | 保留 | `/root/p014` |
| [015](paragraphs/015.md) | `vol13-3_0015` | -- Enverront-ils demain ? | 保留 | `/root/p015` |
| [016](paragraphs/016.md) | `vol13-3_0016` | -- J'ai rapporté moi-même la coupe. Je vous la montrer… | 修订 | `/root/p016` |
| [017](paragraphs/017.md) | `vol13-3_0017` | -- Avez-vous donné l'ordre de bourse pour mes Suez ? | 修订 | `/root/p017` |
| [018](paragraphs/018.md) | `vol13-3_0018` | -- Non, l'attention de la Bourse est retenue en ce mom… | 修订 | `/root/p018` |
| [019](paragraphs/019.md) | `vol13-3_0019` | -- Moi, oui, mais vous, cela vous est défendu. Demande… | 保留 | `/root/p019` |
| [020](paragraphs/020.md) | `vol13-3_0020` | -- Cela ne fait rien. Garçon, apportez-nous d'abord de… | 保留 | `/root/p020` |
| [021](paragraphs/021.md) | `vol13-3_0021` | Un nouveau et long silence. | 保留 | `/root/p021` |
| [022](paragraphs/022.md) | `vol13-3_0022` | « Tenez, je vous apporte des journaux, le Corriere del… | 修订 | `/root/p022` |
| [023](paragraphs/023.md) | `vol13-3_0023` | Un monsieur qui finissait de dîner salua M. de Norpois… | 修订 | `/root/p023` |
| [024](paragraphs/024.md) | `vol13-3_0024` | -- Ah ! mais c'est le prince Foggi, dit le marquis. | 保留 | `/root/p024` |
| [025](paragraphs/025.md) | `vol13-3_0025` | -- Ah ! je ne sais pas au juste qui vous voulez dire, … | 修订 | `/root/p025` |
| [026](paragraphs/026.md) | `vol13-3_0026` | -- Mais parfaitement si. C'est le prince Odon. C'est l… | 修订 | `/root/p026` |
| [027](paragraphs/027.md) | `vol13-3_0027` | -- Ah ! Odon, c'est celui qui faisait de la peinture ? | 修订 | `/root/p027` |
| [028](paragraphs/028.md) | `vol13-3_0028` | -- Mais pas du tout, c'est celui qui a épousé la sœur … | 修订 | `/root/p028` |
| [029](paragraphs/029.md) | `vol13-3_0029` | M. de Norpois disait tout cela sur le ton assez désagr… | 修订 | `/root/p029` |
| [030](paragraphs/030.md) | `vol13-3_0030` | Quand le prince eut fini son café et quitta sa table, … | 修订 | `/root/p030` |
| [031](paragraphs/031.md) | `vol13-3_0031` | Un garçon vint me dire que ma mère m'attendait, je la … | 修订 | `/root/p031` |
| [032](paragraphs/032.md) | `vol13-3_0032` | -- Mme de Villeparisis, Mlle de Bouillon ? me dit-elle… | 修订 | `/root/p032` |
| [033](paragraphs/033.md) | `vol13-3_0033` | -- Oui. | 保留 | `/root/p033` |
| [034](paragraphs/034.md) | `vol13-3_0034` | -- Est-ce que je ne pourrais pas l'apercevoir une seco… | 保留 | `/root/p034` |
| [035](paragraphs/035.md) | `vol13-3_0035` | -- Alors ne perdez pas trop de temps, Madame, car elle… | 保留 | `/root/p035` |
| [036](paragraphs/036.md) | `vol13-3_0036` | -- Mais Mme de Villeparisis, c'était en premières noce… | 修订 | `/root/p036` |
| [037](paragraphs/037.md) | `vol13-3_0037` | Je menai Mme Sazerat, tremblante d'émotion, jusqu'au r… | 修订 | `/root/p037` |
| [038](paragraphs/038.md) | `vol13-3_0038` | Mais comme les aveugles qui dirigent leurs yeux ailleu… | 修订 | `/root/p038` |
| [039](paragraphs/039.md) | `vol13-3_0039` | -- Mais elle doit être partie, je ne la vois pas où vo… | 修订 | `/root/p039` |
| [040](paragraphs/040.md) | `vol13-3_0040` | Et elle cherchait toujours, poursuivant la vision déte… | 修订 | `/root/p040` |
| [041](paragraphs/041.md) | `vol13-3_0041` | -- Mais si, à la seconde table. | 修订 | `/root/p041` |
| [042](paragraphs/042.md) | `vol13-3_0042` | -- C'est que nous ne comptons pas à partir du même poi… | 修订 | `/root/p042` |
| [043](paragraphs/043.md) | `vol13-3_0043` | -- C'est elle ! | 保留 | `/root/p043` |
| [044](paragraphs/044.md) | `vol13-3_0044` | Cependant, Mme de Villeparisis ayant demandé à M. de N… | 修订 | `/root/p044` |
| [045](paragraphs/045.md) | `vol13-3_0045` | Le prince, pour mettre le marquis à l'aise et lui mont… | 修订 | `/root/p045` |
| [046](paragraphs/046.md) | `vol13-3_0046` | Toujours est-il que le prince Foggi, qui comptait pass… | 修订 | `/root/p046` |
| [047](paragraphs/047.md) | `vol13-3_0047` | Pourtant M. de Norpois avait à sa dévotion un très anc… | 修订 | `/root/p047` |
| [048](paragraphs/048.md) | `vol13-3_0048` | « L'opinion semble prévaloir dans les cercles autorisé… | 修订 | `/root/p048` |
| [049](paragraphs/049.md) | `vol13-3_0049` | Dernière heure : « On a appris avec satisfaction dans … | 修订 | `/root/p049` |
| [050](paragraphs/050.md) | `vol13-3_0050` | Le journal ne pouvait pas se dispenser de faire suivre… | 修订 | `/root/p050` |
| [051](paragraphs/051.md) | `vol13-3_0051` | « Jamais le public n'a fait preuve d'un calme aussi ad… | 修订 | `/root/p051` |
| [052](paragraphs/052.md) | `vol13-3_0053` | Parfois, au crépuscule, en rentrant à l'hôtel je senta… | 修订 | `/root/p052` |
| [053](paragraphs/053.md) | `vol13-3_0054` | Ainsi, par exemple, un soir une lettre de mon coulissi… | 修订 | `/root/p053` |
| [054](paragraphs/054.md) | `vol13-3_0055` | J'aurais été incapable de ressusciter Albertine parce … | 修订 | `/root/p054` |
| [055](paragraphs/055.md) | `vol13-3_0056` | Mais alors je songeai : je tenais à Albertine plus qu'… | 修订 | `/root/p055` |
| [056](paragraphs/056.md) | `vol13-3_0057` | Après le déjeuner, quand je n'allais pas errer seul da… | 修订 | `/root/p056` |
| [057](paragraphs/057.md) | `vol13-3_0058` | Le soir, je sortais seul, au milieu de la ville enchan… | 修订 | `/root/p057` |
| [058](paragraphs/058.md) | `vol13-3_0059` | Je m'étais engagé dans un réseau de petites ruelles, d… | 修订 | `/root/p058` |
| [059](paragraphs/059.md) | `vol13-3_0060` | Le lendemain je partais à la recherche de ma belle pla… | 修订 | `/root/p059` |
| [060](paragraphs/060.md) | `vol13-3_0061` | La veille de notre départ, nous voulûmes pousser jusqu… | 修订 | `/root/p060` |
| [061](paragraphs/061.md) | `vol13-3_0063` | Quand j'appris, le jour même où nous allions rentrer à… | 修订 | `/root/p061` |
| [062](paragraphs/062.md) | `vol13-3_0064` | Le soleil continuait de descendre. Ma mère ne devait p… | 修订 | `/root/p062` |
| [063](paragraphs/063.md) | `vol13-3_0065` | Ma pensée, sans doute pour ne pas envisager une résolu… | 修订 | `/root/p063` |
| [064](paragraphs/064.md) | `vol13-3_0066` | Sans doute ce chant insignifiant, entendu cent fois, n… | 修订 | `/root/p064` |
| [065](paragraphs/065.md) | `vol13-3_0067` | Ma mère devait être arrivée à la gare. Bientôt elle se… | 修订 | `/root/p065` |
| [066](paragraphs/066.md) | `vol13-3_0068` | Ainsi restais-je immobile, avec une volonté dissoute, … | 修订 | `/root/p066` |
| [067](paragraphs/067.md) | `vol13-3_0069` | Mais enfin, d'antres plus obscurs que ceux d'où s'élan… | 修订 | `/root/p067` |
| [068](paragraphs/068.md) | `vol13-3_0070` | Les heures passaient. Ma mère ne se pressait pas de li… | 修订 | `/root/p068` |
