# LP修正リスト（山下さん向け・最終版・合計18箇所）

> 対象ファイル：`lp-gap-program-v3-backup.html`  
> 方針：**LINE登録LP（無料コンテンツの広告）として整理 + META広告NG表現を排除**  
> Before / After 形式・行番号付き・コピペ可能

---

## 【セクションA】META広告NG表現対応（13箇所）

### A-1. `<title>`タグ

**場所**：line 7

**Before**：
```
スキルはあるのに稼げないあなたへ。｜GAPプログラム
```

**After**：
```
【スクールでは教えてくれない】案件依存から抜け出す、高単価フリーランス戦略
```

---

### A-2. `<meta name="description">`

**場所**：line 8

**Before**：
```
月収50〜100万円を目指せる"高単価フリーランス戦略"を無料公開。60分動画講座+9つの戦略資料、合計10大特典をLINE登録で完全無料プレゼント中。
```

**After**：
```
スクールでは教えてくれない、案件依存から抜け出す戦略を無料公開。フリーランスのための高単価設計ノウハウを、60分動画＋9特典でお届け。LINE登録無料。
```

---

### A-3. `<meta property="og:title">`

**場所**：line 12

**Before**：
```
スキルはあるのに稼げないあなたへ。｜GAPプログラム
```

**After**：
```
【スクールでは教えてくれない】案件依存から抜け出す、高単価フリーランス戦略
```

---

### A-4. `<meta property="og:description">`

**場所**：line 16

**Before**：
```
月収50〜100万円を目指せる高単価フリーランス戦略。LINE登録で動画講座+9資料の合計10大特典を完全無料プレゼント。
```

**After**：
```
スクールでは教えてくれない、案件依存から抜け出す戦略を無料公開。フリーランスのための高単価設計ノウハウを、60分動画＋9特典でお届け。LINE登録無料。
```

---

### A-5. FV見出し（`<h1 class="headline-mega">`）

**場所**：line 2252-2255

**Before**：
```html
<h1 class="headline-mega reveal" data-reveal-delay="120">
  スキルはあるのに<br>
  <span class="hero-emphasis">稼げない</span>あなたへ。
</h1>
```

**After**：
```html
<h1 class="headline-mega reveal" data-reveal-delay="120">
  案件依存から抜け出す、<br>
  <span class="hero-emphasis">高単価フリーランス戦略</span>
</h1>
```

---

### A-6. S4信念セクション 見出し（`<p class="lead">`）

**場所**：line 2314

**Before**：
```
実は、あなたが稼げない本当の理由は——
```

**After**：
```
スキルがあるのに伸び悩む。その構造的な理由は——
```

---

### A-7. S4信念セクション 本文

**場所**：line 2375-2378

**Before**：
```html
<p class="body-text">
  稼げないのは<strong style="color:var(--color-accent-deep);">あなたのせいではありません。</strong><br>
  誰も「収益構造の設計」を教えてくれなかっただけです。
</p>
```

**After**：
```html
<p class="body-text">
  思うように収益が伸びないのは、<strong style="color:var(--color-accent-deep);">スキルの問題ではありません。</strong><br>
  誰も「収益構造の設計」を教えてくれなかっただけです。
</p>
```

---

### A-8. 特典02 リード文

**場所**：line 2592

**Before**：
```
今すぐ単価を3倍にする！
```

**After**：
```
高単価を狙える！
```

---

### A-9. 特典03 リード文

**場所**：line 2600

**Before**：
```
月50万円を実現する
```

**After**：
```
ゴールから逆算する
```

---

### A-10. 特典08 リード文

**場所**：line 2640

**Before**：
```
0→月30万円までの
```

**After**：
```
収益ステップごとの
```

---

### A-11. 特典09 リード文

**場所**：line 2648

**Before**：
```
月50万円も実現できる！
```

**After**：
```
自分の武器を見つける
```

---

### A-12. S9特典セクション 全体リード

**場所**：line 2552-2555

**Before**：
```html
<p class="lead reveal" data-reveal-delay="240" style="color:var(--color-text-sub);">
  フリーランスが月50万円を実現するための<br>
  <strong style="color:var(--color-accent-deep);">実践ノウハウ集</strong>。<br>
  登録直後に動画、面談参加で9つの戦略資料が<br>手に入ります。
</p>
```

**After**：
```html
<p class="lead reveal" data-reveal-delay="240" style="color:var(--color-text-sub);">
  案件依存から抜け出し、自分でビジネスを設計したい人のための<br>
  <strong style="color:var(--color-accent-deep);">実践ノウハウ集</strong>。<br>
  LINE登録直後に動画をお届け。個別面談参加で9つの戦略資料も<br>すべて無料で受け取れます。
</p>
```

---

### A-13. S9末の注記に1行追加

**場所**：line 2664-2667

**Before**：
```html
<p class="section-note reveal" data-reveal-delay="520" style="margin-top:var(--s6);">
  ※ 特典02〜10は、動画視聴後にご案内する個別相談へご参加された方限定です。<br>
  ※ 強引な営業は一切しません。受け取りのみのご参加も歓迎です。
</p>
```

**After**（3行目を追加）：
```html
<p class="section-note reveal" data-reveal-delay="520" style="margin-top:var(--s6);">
  ※ 特典02〜10は、動画視聴後にご案内する個別相談へご参加された方限定です。<br>
  ※ 強引な営業は一切しません。受け取りのみのご参加も歓迎です。<br>
  ※ 掲載の戦略資料は学習目的のコンテンツです。成果には個人差があり、特定の収益を保証するものではありません。
</p>
```

---

## 【セクションB】GAPプログラム言及書き換え＋S7セクション削除（5箇所）

> **方針**：LP本文中の「GAPプログラム」言及を削除/書き換え。  
> ※ title / og:title 内の「GAPプログラム」は **A-1 / A-3 の修正で同時に削除済み**。  
> ※ プライバシーポリシー第3条内の「GAPプログラム等」（line 2809）は法務文書なので残す。

---

### B-1. FV メイン画像 alt属性

**場所**：line 2259

**Before**：
```
alt="GAPプログラム 10大特典"
```

**After**：
```
alt="10大特典"
```

---

### B-2. S6 ベネフィット画像 alt属性

**場所**：line 2411

**Before**：
```
alt="GAPプログラムで手に入ること"
```

**After**：
```
alt="フリーランスとして手に入ること"
```

---

### B-3. ⚠️ S7 受講生実績セクション 全体削除

**場所**：line 2416-2497（コメント行も含む）

**理由**：
- METAビフォーアフター（収益）NG項目の最大の該当箇所
- 「月収50万円」「月収70万円」「月収85万円」の具体金額表記が含まれており、Disclaimer注記でも Meta審査では免責されない
- LP全体を「無料コンテンツの広告」として整理する方針と整合

**削除対象**（以下のセクション全体を削除）：

```html
<!-- ═══════════════════════════════════════════════════════════
     S7: 受講生実績（テキスト引用カード・写真なし）
     ═══════════════════════════════════════════════════════════ -->
<section class="section" id="s7-results">
  <span class="deco-mini-pill" style="top:8%; left:6%;" aria-hidden="true"></span>
  <span class="deco-dot deco-dot--ink" style="top:12%; right:10%;" aria-hidden="true"></span>

  <div class="container section-inner">
    <span class="pill pill--en reveal">SUCCESS STORIES</span>

    <h2 class="headline-h1 reveal" data-reveal-delay="120">
      <span class="headline-underline">GAPプログラムの受講生が出した成果</span>
    </h2>

    <!-- ...じゅんさん・ゆうやさん・こうじさんの3カード... -->

    <p class="testimonial__photo-note reveal" style="margin-top:var(--s4);">※プライバシー配慮のため受講生の顔写真は非掲載とさせていただいております。</p>
    <p class="section-note reveal" data-reveal-delay="500" style="margin-top:var(--s2);">
      ※ 上記はいずれも個人の実績です。全ての方に同様の成果を保証するものではありません。<br>
      成果には個人差があり、ご本人の努力・取り組み内容・環境により大きく異なります。
    </p>
  </div>
</section>
```

→ S6（ベネフィット）の直後に **S8（プロフィール）が来る**形になります。

---

### B-4. S8 プロフィール見出し

**場所**：line 2507

**Before**：
```html
<span class="headline-underline">GAPプログラム 代表より</span>
```

**After**：
```html
<span class="headline-underline">代表より</span>
```

---

### B-5. S8 プロフィール本文

**場所**：line 2520

**Before**：
```
住宅販売の現場で実績を積んだ後、現在は住宅会社の役員を兼任しながら、フリーランス向けの収益構造設計プログラム「GAP」を提供しています。
```

**After**：
```
住宅販売の現場で実績を積んだ後、現在は住宅会社の役員を兼任しながら、フリーランス向けの収益構造設計を提供しています。
```

---

### B-6. FAQ「スクールを卒業していないと難しいですか？」回答

**場所**：line 2710

**Before**：
```
GAPプログラムはスキル習得済みの方を主な対象としています。ただし、まずLINE登録して動画をご覧いただくだけなら、どなたでも無料で受け取れます。
```

**After**：
```
本プログラムはスキル習得済みの方を主な対象としています。ただし、まずLINE登録して動画をご覧いただくだけなら、どなたでも無料で受け取れます。
```

---

## 修正ポイント早見表

| # | 種別 | 場所 | 変更内容 |
|---|---|---|---|
| A-1 | META | line 7（title） | 「稼げないあなたへ｜GAPプログラム」→「【スクールでは教えてくれない】案件依存から抜け出す、高単価フリーランス戦略」 |
| A-2 | META | line 8（description） | 「月収50〜100万円〜」→「スクールでは教えてくれない、案件依存から抜け出す戦略〜」 |
| A-3 | META | line 12（og:title） | A-1と同じ |
| A-4 | META | line 16（og:description） | A-2と同じ |
| A-5 | META | line 2252-2255（FV H1） | 「スキルはあるのに稼げないあなたへ」→「案件依存から抜け出す、高単価フリーランス戦略」 |
| A-6 | META | line 2314（S4見出し） | 「あなたが稼げない」→「伸び悩む構造的理由」 |
| A-7 | META | line 2376（S4本文） | 「稼げないのはあなたのせい」→「スキルの問題ではない」 |
| A-8 | META | line 2592（特典02） | 「3倍にする！」→「高単価を狙える！」 |
| A-9 | META | line 2600（特典03） | 「月50万円を実現する」→「ゴールから逆算する」 |
| A-10 | META | line 2640（特典08） | 「0→月30万円までの」→「収益ステップごとの」 |
| A-11 | META | line 2648（特典09） | 「月50万円も実現できる！」→「自分の武器を見つける」 |
| A-12 | META | line 2552-2555（S9リード） | 「月50万円を実現する」→「案件依存から抜け出す」 |
| A-13 | META | line 2664-2667（S9末注記） | 学習目的・個人差注記の1行追加 |
| B-1 | GAP削除 | line 2259（alt） | 「GAPプログラム 10大特典」→「10大特典」 |
| B-2 | GAP削除 | line 2411（alt） | 「GAPプログラムで〜」→「フリーランスとして〜」 |
| **B-3** | **削除** | **line 2416-2497（S7全体）** | **受講生実績セクション全体を削除** |
| B-4 | GAP削除 | line 2507（S8見出し） | 「GAPプログラム 代表より」→「代表より」 |
| B-5 | GAP削除 | line 2520（プロフィール本文） | 「プログラム『GAP』を提供」→「収益構造設計を提供」 |
| B-6 | GAP削除 | line 2710（FAQ） | 「GAPプログラムは」→「本プログラムは」 |

---

## 注意事項

- 行番号は `lp-gap-program-v3-backup.html`（最新版）基準
- 全18箇所の修正完了後、UTAGE本番（https://utage-system.com/p/kgy6vqpYaF3U）にも反映が必要
- title 内の「GAPプログラム」は A-1 / A-3 修正により**完全削除**されます（SEO気にしない方針）
- プライバシーポリシー第3条内の「GAPプログラム等」（line 2809）は法務文書なので残します
- **B-3（S7セクション全体削除）**：受講生実績の写真なし＋具体金額提示は METAビフォーアフター NG項目の最大ポイントのため、削除推奨
- META広告再申請にはこの18箇所の修正が必須
