# Relationship to Royalty OS

## 概要

この文書は、**Dispute Registry v0.1** と **Royalty OS** の関係を整理するものである。

両者は同じものではない。  
役割は明確に異なる。

- **Dispute Registry v0.1** は、責任ある主張や評価に対する異議・撤回・差し替え・再確認・解決といった**制度的ライフサイクル**を記録する。
- **Royalty OS** は、寄与・利用・責任・正当性を踏まえて、**価値配分や還流の判断**を行う。

要するに、

> **Dispute Registry は「争議と状態遷移の台帳」であり、Royalty OS は「その結果を消費して配分判断を変える下流OS」である。**

---

## なぜ両者は接続されるのか

Royalty OS が扱うのは、単なる「作品」や「寄与」ではない。  
本質的には、**どの主張を、どの程度、いつまで、どの条件で信頼して配分に反映させるか** である。

しかし、配分の基礎となる責任主張は、常に固定ではない。

たとえば、ある寄与評価が最初は妥当とされていても、後から次のようなことが起こり得る。

- 証拠不足が判明する
- 評価権限に問題が見つかる
- より正確な評価が後から出る
- 元の評価が撤回される
- 再審査の結果、元の評価が再確認される

このとき、Royalty OS が何も知らなければ、

- 誤った評価をもとに配分し続ける
- こっそり基礎データを書き換える
- なぜ配分が変わったのか説明できない

という問題が起きる。

Dispute Registry は、この問題を防ぐ。

---

## 基本関係

関係を最も単純に言うと、次のようになる。

### Signed Impact Attestation
「この寄与評価には、ある主体が責任を持つ」

### Dispute Registry
「その責任主張に対して、あとから何が起きたか」

### Royalty OS
「その制度履歴を踏まえて、どの主張を配分根拠として採用するか」

つまり、

> **Signed Impact Attestation が責任を固定し、Dispute Registry が争議を記録し、Royalty OS がその結果を配分へ反映する。**

---

## 役割の違い

### Dispute Registry の役割
Dispute Registry は、主に次のことを行う。

- 異議申し立てを記録する
- 争議の状態を記録する
- 差し替えや撤回を記録する
- 再確認や解決を記録する
- 制度的な履歴を残す

Dispute Registry 自体は、配分を実行しない。  
あくまで **「配分判断に影響する制度状態」** を残す層である。

### Royalty OS の役割
Royalty OS は、主に次のことを行う。

- 寄与の重みを参照する
- 利用ログや責任記録を参照する
- 配分対象かどうかを判断する
- 保留・停止・再開・再計算を行う
- 実際の価値還流を決定する

Royalty OS は、Dispute Registry の記録を読んで、**自分の判断条件を変える**。

---

## Dispute Registry が Royalty OS に与える影響

Dispute Registry の action は、そのまま Royalty OS の operational state に影響する。

### 1. `dispute`
ある責任主張や評価が争われていることを示す。

Royalty OS 側では通常、

- 配分を即停止する
- 一時保留にする
- 要再審査扱いにする

などの対応が起こる。

つまり `dispute` は、しばしば

> **eligible → under_review**

への移行を引き起こす。

---

### 2. `revoke`
その対象を、もはや下流利用の根拠として採用すべきでないことを示す。

Royalty OS 側では通常、

- 非配分扱い
- 将来の配分対象から除外
- 必要なら再計算候補化

になる。

つまり `revoke` は、

> **actionable → non-actionable**

への決定的な変更を引き起こす。

---

### 3. `supersede`
古い責任主張や評価が、新しいより適切な主張や評価に置き換えられたことを示す。

Royalty OS 側では通常、

- 元の attestation を配分根拠から外す
- 新しい attestation を配分根拠として採用する
- 重みや比率を更新する

になる。

つまり `supersede` は、

> **旧根拠を捨て、新根拠で再配分判断する**

ための橋である。

---

### 4. `reaffirm`
争議後も、元の責任主張が支持されることを示す。

Royalty OS 側では通常、

- 保留解除
- 配分再開
- confidence 回復

につながる。

つまり `reaffirm` は、

> **under_review → eligible again**

の回復を可能にする。

---

### 5. `resolve`
争議が正式に終了したことを示す。

ただし `resolve` そのものは、常に同じ意味ではない。  
重要なのは `resolution_outcome` である。

たとえば結果が：

- `target_upheld`
- `target_revoked`
- `target_superseded`
- `target_modified`

のどれかで、Royalty OS 側の処理は変わる。

つまり `resolve` は、**争議の終わり**であると同時に、  
**配分判断の再始動点**でもある。

---

## Royalty OS 側の典型ルール

Dispute Registry と接続するなら、Royalty OS には最低限、次のようなルールが必要になる。

### ルール1
有効な Signed Impact Attestation があり、かつ active な dispute が存在しない場合、配分対象として扱ってよい。

### ルール2
active な `dispute` が存在する場合、配分を保留または審査中とする。

### ルール3
認識された `revoke` が存在する場合、その対象は非配分扱いにする。

### ルール4
認識された `supersede` が存在する場合、置換後の artifact を優先する。

### ルール5
`reaffirm` が存在する場合、保留状態からの復帰を認める。

### ルール6
`resolve` は outcome とセットで解釈し、その結果に応じて再計算・停止・復帰を行う。

このように、Dispute Registry は単なる記録ではなく、  
Royalty OS の **配分前提条件を更新する制御信号** になる。

---

## なぜ直接 Royalty OS に dispute を埋め込まないのか

一見すると、Royalty OS 自身が dispute 状態を内部に持てばよいようにも見える。  
だが、それをやると構造が濁る。

理由は単純である。

### 1. 配分ロジックと争議ロジックが混ざる
Royalty OS の本来の役割は配分であり、争議制度そのものではない。

### 2. 争議履歴の透明性が下がる
内部状態だけで処理すると、「なぜ保留になったのか」が外から見えにくい。

### 3. 再利用性が落ちる
同じ dispute layer を Trust OS や Gratitude OS にも使いたいのに、Royalty OS の内部に閉じ込めると転用しにくい。

### 4. 制度履歴が消えやすい
その場の状態更新だけだと、「以前 dispute があった」という履歴が失われやすい。

だから構造としては、

- **Dispute Registry = 共通の制度履歴層**
- **Royalty OS = その履歴を読む下流配分層**

と分けるほうが美しい。

---

## 状態変化の実例

ここでは、Dispute Registry が Royalty OS の状態をどう変えるかを簡単に示す。

### 初期状態
- SIA: approved
- dispute: none
- royalty_status: eligible
- allocation_status: active

### 異議発生後
- SIA: approved
- dispute: under_review
- royalty_status: under_review
- allocation_status: suspended

### 解決後（reaffirm）
- SIA: approved
- dispute: resolved
- outcome: target_upheld
- royalty_status: eligible
- allocation_status: active

### 解決後（revoke）
- SIA: approved as historical artifact
- dispute: resolved
- outcome: target_revoked
- royalty_status: ineligible
- allocation_status: stopped

### 解決後（supersede）
- old SIA: superseded
- new SIA: approved
- royalty_status: eligible_on_new_basis
- allocation_status: recalculated

このように、Royalty OS は dispute entry そのものを金銭に変換するのではなく、  
**どの根拠を採用するかの判断を変える**。

---

## 配分保留という重要な中間状態

Dispute Registry と Royalty OS の接続で特に重要なのは、  
**「即否定でも即確定でもない中間状態」** を持てることである。

これがないと、システムは極端になりやすい。

- 少しでも疑義が出たら全部無効
- 一度承認されたら永遠に固定

どちらも雑である。

そこで Royalty OS は、Dispute Registry を読んで

- `eligible`
- `under_review`
- `suspended`
- `ineligible`
- `reinstated`
- `superseded_basis`

のような中間状態を持てるようになる。

これは制度としてかなり強い。

---

## 経済的意味

Dispute Registry が Royalty OS に接続されると、争議は単なる記録ではなく、  
**価値循環に作用する制度イベント** になる。

つまり、

- dispute は配分保留を生み、
- revoke は配分停止を生み、
- supersede は配分再計算を生み、
- reaffirm は配分再開を生む。

この時点で Dispute Registry は、ただの苦情箱ではない。  
それは **価値配分の条件を変えるガバナンス層** である。

ここに来て初めて、責任のアフターライフが経済的に意味を持ち始める。

---

## Signed Impact Attestation を介した接続

Royalty OS が直接 dispute を読むのではなく、実際には多くの場合、

- Impact Score Profile
- Signed Impact Attestation
- Dispute Registry

の3層をまとめて読むことになる。

典型的にはこうである。

### Impact Score Profile
寄与重みそのもの

### Signed Impact Attestation
その寄与重みに対して誰が責任を持ったか

### Dispute Registry
その責任主張が後からどう扱われたか

Royalty OS はこの3つを合わせて、最終的な allocation basis を決める。

したがって、Dispute Registry と Royalty OS の関係は直接的であると同時に、  
**Signed Impact Attestation を媒介とする間接関係** でもある。

---

## 実装上の推奨解釈

実装上は、Royalty OS 側で少なくとも次のような判定順を持つとよい。

### Step 1
最新の有効な Signed Impact Attestation を確認する。

### Step 2
その attestation を対象とする active な Dispute Registry entry があるか確認する。

### Step 3
あれば action と status を解釈する。

### Step 4
必要なら superseding artifact を追う。

### Step 5
その結果として、配分根拠を

- 採用
- 保留
- 停止
- 差し替え
- 再開

のどれにするか決める。

この手順にすると、Dispute Registry は Royalty OS に対して  
**配分根拠の優先順位制御レイヤー** として働く。

---

## 哲学的関係

より深いところで言えば、両者の関係はこう整理できる。

### Royalty OS
価値をどう循環させるか

### Dispute Registry
その価値循環が、どの責任主張の上に立つかをどう再調整するか

つまり Royalty OS が「血流」だとすれば、Dispute Registry は  
**その血流をどこで止め、どこで再開し、どこへ付け替えるかを決める制度弁** のようなものである。

この比喩はかなり本質に近い。

---

## 最終まとめ

Dispute Registry v0.1 と Royalty OS は、密接に接続されるが、同一ではない。

- **Dispute Registry** は争議・撤回・差し替え・再確認の履歴を記録する
- **Royalty OS** はその履歴を読んで配分判断を変える
- 前者は制度台帳
- 後者は価値還流エンジン

一文で言えば、

> **Dispute Registry は配分を実行しない。だが、何を配分根拠として採用できるかを変えることで、Royalty OS の判断条件そのものを更新する。**

これが両者の本質的な関係である。
