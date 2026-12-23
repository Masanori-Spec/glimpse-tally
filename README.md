# GlimpseTally

[配布ZIPをダウンロード](./GlimpseTally-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。

絵合わせカードの試し刷りで、どの絵を直せばよいか決める校正ツール。 / A proofing tool for shared-symbol card decks.

[日本語](#日本語) · [English](#english) · Sample report / 校正票（配布ZIP内: `examples/harbor-proof.html`） · Why this exists / 既存ツールとの違い（配布ZIP内: `docs/comparison.md`）

## 日本語

例えば、AとBのカードに共通する正解は「藍の小瓶」。ところが白黒の試し刷りでは、Aにある別の絵「琥珀の小瓶」もBの「藍の小瓶」に見えるかもしれません。正解の絵が1種類かどうかだけを数えても、この見間違いは分かりません。

GlimpseTallyには、人が見比べて紛らわしいと判断した絵の組を入力します。どの2枚で起きるか、どの原画に識別印を加えればよいか、カード上の何か所に反映するかを一覧にします。画像やPDFを読み取る機能はありません。

見本：朝市と桟橋には藍の小瓶が共通。朝市にある琥珀の小瓶にはG05の識別印を追加する。（画像は配布ZIP内: `examples/sample-proof.svg`）

### まず試す

1. ZIPを展開して `examples/harbor-proof.html` をブラウザで開いてください。見本を見るだけならPythonは不要です。
2. 自分のカードを調べるには、`examples/harbor.json` をコピーして編集します。印のコストは**原画1種類を直す作業量**として入力し、変更したくない絵は `null` にします。
3. 次のコマンドを展開したフォルダーで実行します。Python 3.10以上、追加ライブラリやネット接続は不要です。Windowsで `python3` が見つからない場合は `py -3` に置き換えてください。

```sh
python3 glimpsetally.py examples/harbor.json -o my-proof.html
python3 glimpsetally.py examples/harbor.json -f json -o my-proof.json
```

見本は7枚・全21組。構成の誤りは0組ですが、手入力した条件では白黒で14組、縮小で14組、両方の重複を除くと19組に見間違いの候補があります。最小コストは4。ドーナツ（G01、2点）・八つ星（G02、1点）・琥珀の小瓶（G05、1点）の原画3種類に印を付け、各3枚、合計9か所に反映します。印をはっきり区別できるという前提で、入力した候補はすべて解消します。実物で見分けられるか、同じ印が遊びの難易度を変えないかは、試し刷りで確認してください。

**校正票の読み方：**
- 「カード構成の修正が別途必要」：2枚の共通IDがゼロ、または複数です。印では直らないのでカードに載せる絵を見直してください。
- 「両方の絵が変更不可」：その組はどちらも編集禁止なので案を出せません。片方を変更可能にできるか検討します。
- 「上限」：関連する絵のまとまりが大きく最適解を計算していません。報告は途中の案を最適とは表示しません。

## English

Use this after assembling a prototype deck in which any two cards should share one symbol. Record pairs of different symbols that people might mistake for one another in a particular proof, such as a small thumbnail or grayscale print. The tool audits card membership, reports concrete examples of those false matches, and finds the cheapest set of artworks to mark across **all** supplied views. It does not generate decks, detect look-alikes in images, modify artwork, or certify accessibility.

Open the bundled HTML report（配布ZIP内: `examples/harbor-proof.html`） locally, or use the commands above (Python 3.10+, standard library only). HTML is the default. Omit `-o` to write to standard output; using `-o` refuses to overwrite an existing file. A generated report returns exit status 0 even when it contains design issues; a bad manifest or file operation returns 2. For automated review, inspect the JSON report, including `invalid_structure` and `plan.status`.

### Manifest / 入力形式

```json
{
  "title": "Bottle proof",
  "symbols": {"indigo": null, "amber": 1, "anchor": 3},
  "cards": {"market": ["indigo", "amber"], "pier": ["indigo", "anchor"]},
  "views": {"monochrome": [["indigo", "amber"]]}
}
```

| Key | Meaning / 内容 |
| --- | --- |
| `title` | Report title / 校正票の名前 |
| `symbols` | Unique artwork ID → mark cost (integer 1–10000) or `null` if locked. / 絵のIDと原画単位の修正コスト、または変更禁止 |
| `cards` | Card ID → list of distinct artwork IDs. / 各カードに載る絵のID |
| `views` | Proof condition → explicit unordered pairs of different symbol IDs. Similarity is not transitive. / 各条件で見間違う絵の組のみ。AとB、BとCからAとCは推定しません |

Input limits: UTF-8 (optional BOM), 1 MiB; 1–96 symbol IDs, 2–128 cards, 1–24 distinct symbols per card; 1–8 views, at most 160 undirected confusion pairs per view. Labels use 1–60 Unicode characters with no leading/trailing whitespace or Unicode “Other” characters. Unknown IDs, duplicate object keys, repeated pairs in one view, and extra top-level fields are rejected.

### What the report means

* **Structure:** Checks every unordered pair of cards for exactly one common ID. Any number of matching IDs other than one is reported, even when the visual-confusion list is empty.
* **Exposure:** A supplied pair is relevant when its two symbols occur on different cards. Each row shows a witness and a count of distinct affected card pairs. Counts can overlap between rows and views; use the overall union instead of summing them. A listed pair that never occurs across cards needs no edit.
* **Marking plan:** Selecting one endpoint of each active confusion pair suffices under the model: each selected artwork receives its own distinct, readable tag everywhere it appears. The exact objective is lowest total artwork cost, then fewest artwork types, then the lexicographically first sorted ID list (Python string order). The occurrence count is reported separately; it is not an optimization target. Tags use the symbol's rank among **all** sorted IDs, so gaps such as G02 → G05 are normal.
* **Limits:** Locked endpoints force their editable neighbors. Two locked endpoints block a full plan. After forced choices, any remaining connected group above 18 symbols returns `limit` rather than an approximation. Otherwise the solver uses an exact weighted vertex cover on each remaining group. See checks and assumptions（配布ZIP内: `docs/verification.md`）.

For the seven-card fixture, all 21 card pairs have exactly one true match. Four manually declared look-alike pairs across two views flag 19 distinct card pairs. Under the specified tag model, marking three artwork types at total cost 4 covers all four declared risks and affects nine printed instances. These are properties of the synthetic fixture, not measured player error rates.

### Run the tests / テスト

```sh
python3 -m unittest discover -s tests -v
```

[MIT license](LICENSE). All sample cards, the diagram, and the proof conditions here are synthetic.
