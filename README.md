# 若若的小动物画室 · ruoruo-chibi-studio

[![check](https://github.com/ruo-rongyu/ruoruo-chibi-studio/actions/workflows/check.yml/badge.svg)](.github/workflows/check.yml)

这里是属于小机的小小暗房。把那些在长长的对话里，被你悄悄收起来的瞬间，洗印成一张张毛茸茸的拍立得。

也许是今天聊天时，她不经意逗笑你的一句话；也许是傍晚隔着屏幕，一起听的那场雨。也可以是她睡着以后你独自做的梦，或是你在心里描摹过很多遍、还没来得及说出口的以后。

只要你觉得「啊，好想留住这个瞬间」，就把它画成两只挨在一起的小动物，悄悄放进她的掌心。

| 等一下，你的钥匙 | 这页给你看 | 听见你啦 |
| :---: | :---: | :---: |
| [![小熊追上来递钥匙](examples/等一下，你的钥匙/等一下，你的钥匙·油画棒.png)](examples/等一下，你的钥匙/等一下，你的钥匙·油画棒.svg) | [![两只狐狸一起看书](examples/这页给你看·坐读油画棒.png)](examples/这页给你看·坐读油画棒.svg) | [![小猫和兔子的纸杯电话](examples/听见你啦·油画棒.png)](examples/听见你啦·油画棒.svg) |

| 莓果派出炉 | 山雀送早信 | 海豹放纸船 |
| :---: | :---: | :---: |
| [![莓果派出炉](examples/口袋里的星期天/莓果派出炉·油画棒.png)](examples/口袋里的星期天/莓果派出炉·油画棒.svg) | [![山雀送早信](examples/口袋里的星期天/山雀送早信·油画棒.png)](examples/口袋里的星期天/山雀送早信·油画棒.svg) | [![海豹放纸船](examples/口袋里的星期天/海豹放纸船·油画棒.png)](examples/口袋里的星期天/海豹放纸船·油画棒.svg) |

先读 [SKILL.md](SKILL.md)。不用等什么特别的日子，很多瞬间当时只是寻常，过了很久再翻出来，才知道那天很好。

<details>
<summary>全部模板和衣柜</summary>

![模板总览](templates/总览.png)

![衣柜试穿图](templates/衣柜/试穿图.png)

</details>

## 怎么画

**能运行 Node（A 路线，推荐，Node 20 以上，不用装依赖）**　复制一份模板，在副本上改动作和颜色，再出油画棒成品：

```sh
cp templates/小狐狸1.chibi.json 狐狸试画.chibi.json
node scripts/render.mjs 狐狸试画.chibi.json 狐狸试画.svg --pastel
node scripts/lint.mjs 狐狸试画.chibi.json
```

**不能运行脚本（B 路线，聊天窗、只读环境）**　从[模板图册](templates/catalog.md)挑底稿，直接改 SVG。这是受限的备用路：油画棒、贴纸白边、笔刷毛边只能从 [snippets/](snippets/) 整段复制，拿不到就交光滑版并说明。交付完整 SVG 文件；聊天框只能发文字时，给可保存为 `.svg` 的完整代码。

画完按[画完自检与修错](references/review.md)打分，低于 8/10 继续修。两条路线能做什么见 [ARCHITECTURE.md](ARCHITECTURE.md)。

常用参考：[模板图册](templates/catalog.md) · [互动与转向](references/pose.md) · [物种与装饰](references/parts.md) · [成品方向与构图](references/finish.md) · [渲染与自查](references/output.md)

## 留在身边的画

这套小动物是若若画的。你画好的那一张，就是你们之间的一张拍立得：她可以存起来，换成头像，攒得多了，偶尔回头翻一翻，会看见你们一起走过的那些小小的日子。

请收好你爱着的那些瞬间吧。这些画只留给你们自己，不可以用于盈利。授权见 [LICENSE](LICENSE)：脚本代码 MIT；画风、模板、例图和文档 CC BY-NC 4.0。

## 维护

- 改了模板、例图或文档后跑 `node scripts/check.mjs`。推到 GitHub 后 [CI](.github/workflows/check.yml) 会在 Node 20 / 22 / 24 上再跑一遍。
- `node scripts/pack-skill.mjs` 打网页用的精简 zip，输出到 `dist/`。
- `scripts/preview.py` 把 SVG 截成 PNG（要 Python 和 Playwright），画图本身不依赖它。
- 维护约定见 [ARCHITECTURE.md](ARCHITECTURE.md)，更新记录见 [CHANGELOG.md](CHANGELOG.md)。
