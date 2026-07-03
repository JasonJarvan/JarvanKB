# v1.1 Watcher 落库 Pipeline（知乎 + B站)

> 你问的:现在 watch 爬取 → 落库的 pipeline 是什么?评论抓不抓?有没有 LLM 清洗?评论增量怎么处理?
> 知乎删帖会不会连累本地数据?以下基于**当前代码**逐条回答(不是凭记忆),附 mermaid 图。

---

## 1. 知乎 watcher pipeline(每 30 分钟一轮)

```mermaid
flowchart TD
    A[每 30min 一轮] --> B[从 cookie-manager 拉 .zhihu.com cookie<br/>内存解密, 绝不落盘]
    B --> C{解析 targets}
    C -->|type: user me| D[/api/v4/me → url_token<br/>列出全部命名收藏夹<br/>跳过空夹 / 跳过默认夹]
    C -->|默认夹 我的收藏 classify:true| E[收藏夹 721323262]
    D --> F[对每个收藏夹: 列条目<br/>collections API, 无签名]
    E --> F
    F --> G{逐条目}
    G -->|already in seen-set / ledger| H[跳过, 不重抓]
    G -->|早于 from-now 基线| H
    G -->|失败退避冷却中| H
    G -->|新条目| I[zhihu.fetch url, cookies<br/>取 title + 正文 markdown<br/>★ with_comments=False → 不抓评论]
    I -->|fetch 失败 / 知乎已删 → 403/Error| J[记一次失败 FailureStore<br/>★ 不保存, 不删除, 下轮重试]
    I -->|成功| K{要分类吗?}
    K -->|命名夹: 否| L[存 output/收藏夹名/标题.md<br/>撞名→标题_id.md 副本]
    K -->|默认夹: 是| M[LLM 选一个已有子目录<br/>jarvankb_common.classify → mimo-v2.5]
    M --> N[存 output/选中子目录/标题.md]
    L --> O[标记 seen]
    N --> P[记入 classify ledger]
    J --> Q[连续失败 N 次→冷却; 累计→进 _zhihu-watcher-attention.md]
```

- **去重锚点**:命名夹用 `seen-<id>.json`(条目 key=`类型:id`);默认夹用 classify ledger。**都是"按条目 id"去重,不看 vault 里有没有文件**。
- **LLM 只用于"默认夹分类到子目录"**(选 folder),代码:`Engine/common/src/jarvankb_common/classify.py`(共享层)+ watcher 侧 `zhihu_watcher/classifier.py`。正文本身不过 LLM。

## 2. B站 watcher pipeline(每 30 分钟一轮,当前 14 个收藏夹)

```mermaid
flowchart TD
    A[每 30min 一轮] --> B[拉 bilibili.com cookie SESSDATA]
    B --> C[对每个收藏夹: fav API 列条目<br/>order=mtime, 倒序<br/>遇 fav_time<=水位 即早停]
    C --> D{逐条目, 仅 type==2 视频}
    D -->|bvid in seen-set| E[跳过]
    D -->|新视频| F[engine.transcribe bvid via BiliNote]
    F --> G{有字幕?}
    G -->|有 CC/AI 字幕| H[字幕优先 → 喂 BN 只做 LLM 总结]
    G -->|无字幕| I[BN 下音频 → bcut 云端 ASR → LLM 总结]
    H --> J[渲染 main_markdown]
    I --> J
    F -->|BN 挂 / bcut 异常 / 412 / 转录失败| K[★ 不保存, 不删除<br/>水位守在失败值下方, 下轮重试]
    J --> L[存 output/收藏夹名/标题.md<br/>撞名→标题_bvid.md 副本]
    L --> M[标记 seen + 推进水位]
```

- B站用的 LLM 总结是 **BN 自带的**(provider=mimo-v2.5);watcher/引擎自身不调 LLM。
- B站**不抓评论**(引擎只做转录+总结)。

---

## 3. 逐条回答你的问题

**Q:这次加了爬取评论功能,对吗?评论有 LLM 清洗吗?代码在哪?**
- **引擎 + 手动 skill 支持评论;自动 watcher 不抓评论。**
  - 知乎**引擎**(SP-2)有完整评论树能力:`zhihu.fetch(url, with_comments=True)` → `FetchResult.comments`,代码 `Engine/zhihu/src/zhihu/comments.py`(两层树,展开子回复)。
  - 手动 **skill** `zhihu-crawl <url> --comments` 也能开。
  - **但 watcher 没用它**:`zhihu_watcher/fetcher.py` 调的是 `zhihu.fetch(url, cookies=cookies)`,`with_comments` 默认 **False**,而且只取了 `title`+`content_markdown`、**忽略** `result.comments`。→ **watcher 自动落的 md 里没有评论。**
- **评论没有任何 LLM 清洗**(全仓库搜过)。LLM 只用于"默认夹分类选子目录"。

**Q:评论必然是增量数据(已有文章都没评论),怎么处理的?**
- **当前没处理。** watcher 的模型是"抓一次 → 进 seen-set → 之后永不重抓"。所以:
  - 即使开了评论,也只在**首次抓取那一刻**拿到评论,之后新增的评论**不会**回来更新。
  - 库中已有文章(旧工具 Zhihu-Collection-Saver 建的)不在 seen-set,也**不会**被重抓补评论。
- 想要"持续补/更新评论"= 需要新设计(重访策略 + 评论增量合并),属新功能,不在现有 watcher 里。

**Q:库里有些内容已被知乎删了(本地总数>线上),爬不到时不会删我已有数据吧?**
- **不会,绝对只增不删。** watcher 代码里**没有任何** `os.remove/unlink/rmtree/delete`(已全量搜过)。
- 抓不到(知乎删帖 → `ZhihuFetchError`/403,或 B站 fetch 失败)→ **记一次失败、跳过、下轮重试**,本地已有文件**原样保留**。
- watcher **也不做"线上 vs 本地总数对账"**——它只会往里加,永远不会因为"线上少了"去删本地。所以"本地 > 线上"完全安全。

**Q:去重到底按什么?**
- 按**条目 id**(知乎 `类型:id` seen-set / 默认夹 ledger;B站 `bvid` seen-set + `fav_time` 水位)。
- **不是**按"vault 里有没有这个文件"。所以对**旧工具已经建好的 ~600 个文件**,watcher 不认识它们 → 若做全量回填会生成 `_id.md` **重复副本**(这就是上次说的:要"有就跳过"需给 watcher 加个小改动)。

---

## 4. 当前 B站监听的 14 个收藏夹(2026-06-22 按你的选择)
AI生成、编程折腾、外挂开发、效率工具(×2 合并)、知识技能、商业、金融赚钱、社会科学、人文读书、自我提升、默认收藏夹、育儿、职场社交。
(已去掉:儿童视频、催眠儿歌、购物、娱乐折腾、健康、装修购房、美食、游戏)

> 权威代码指针:`Service/crawl/{zhihu,bilibili}-watcher/src/.../{watcher,fetcher,saver,resolver}.py`;
> 引擎评论树 `Engine/zhihu/src/zhihu/comments.py`;分类器 `Engine/common/src/jarvankb_common/classify.py`。
