---
aliases:
  - 白質高信号
  - 白質病変
  - 脳室周囲高信号
  - 白質周囲高信号
  - WMH
  - PVH
  - DWMH
  - Fazekas分類
  - leukoaraiosis
tags:
  - 画像
  - 頭部MRI
  - 脳小血管病
updated: 2026-11-29
---

# 白質高信号（WMH）と Fazekas 分類

> [!summary] これだけ
> - **加齢＋高血圧で細動脈が傷み、白質が薄く水っぽくなったもの**（→ [[#なぜ白くなるのか|機序]]）
> - **FLAIR 高・DWI 陰性 → 慢性**。DWI 高なら急性梗塞（→ [[#シーケンスごとの見え方|見え方]]）
> - **DWMH 2 以上は病的**。PVH 1・DWMH 1 は高齢者ならほぼ正常（→ [[#臨床的意義|意義]]）
> - 対応は **血圧管理**。WMH だけで抗血小板薬は始めない（→ [[#一緒に確認するもの・対応|対応]]）

## 記載

```
両側側脳室周囲・深部白質に FLAIR 高信号域を認める。DWI で高信号なし。
評価：慢性虚血性変化（Fazekas 分類 PVH ○／DWMH ○）と考える。
```

- PVH と DWMH は分けて書く[^pvh-dwmh]
- T2*/SWI の微小出血とラクナも見る[^svd]

## Fazekas 分類[^fazekas]

![Fazekas grade 1〜3（FLAIR 軸位断）|600](attachments/fazekas-grade-flair.png)

*上から grade 1・2・3[^img]*

| | PVH（脳室周囲） | DWMH（深部白質） |
|---|---|---|
| 1 | caps・細い縁取り | 点状 |
| 2 | 滑らかな halo | 融合し始め |
| 3 | 不整、深部へ伸びる | 大きく融合 |

## 血管性らしくないサイン

**若い・左右差・脳梁・皮質直下・造影効果** → MS・CADASIL などを考える（→ [[flair-white-matter-ddx|白質が FLAIR で白い：鑑別]]）

---

## 詳細

### 記載のコツ

```
両側側脳室周囲・深部白質に FLAIR 高信号域を認める。DWI で高信号なし。
評価：慢性虚血性変化（Fazekas 分類 PVH ○／DWMH ○）と考える。
T2*/SWI：微小出血 −/＋（　個）　ラクナ −/＋
```

- PVH と DWMH は **分けて** 書く。1 つだけ書くなら **DWMH**[^pvh-dwmh]
- **DWI 陰性は必ず書く**（急性梗塞を除外した記録になる）
- 「慢性虚血性変化」は慣用表現。正確には「血管性と推定される白質高信号」[^strive]

### Fazekas 分類の詳細

| Grade | PVH（脳室周囲） | DWMH（深部白質） |
|---|---|---|
| 0 | なし | なし |
| 1 | caps（前角・後角の先端の帽子状）、鉛筆線のような細い縁取り[^caps] | 点状 |
| 2 | 滑らかな halo（脳室を一周する帯） | 点が融合し始める |
| 3 | 不整で、深部白質へ伸びる | 大きく融合 |

**画像の見方**
- **grade 1（上段）**：白い点がぽつぽつ。脳室の角に小さな caps
- **grade 2（中段）**：点が集まって斑になる。後角のまわりがはっきり白い
- **grade 3（下段）**：脳室のまわりから深部白質まで、白い領域がつながる
- 上の画像は 1 段＝1 grade で示している。実際の記載では PVH と DWMH を別々に付ける

**どこからが異常か**
- PVH 1（caps・細い縁取り）：高齢者ではほぼ正常[^caps]
- DWMH 1：高齢者ではよくある。加齢の範囲として扱うことが多い
- DWMH 2〜3：年齢にかかわらず病的[^risk]

### シーケンスごとの見え方

| | FLAIR | DWI | ADC | T1 |
|---|---|---|---|---|
| **慢性 WMH** | 高 | 等〜軽度高[^dwi] | 高 | 等〜軽度低 |
| **急性梗塞（ラクナ梗塞）** | 高 | **高** | **低** | 等〜軽度低 |
| **ラクナ（陳旧性の空洞）** | 低（髄液と同じ）＋縁が高信号 | 低 | 高 | 低（髄液と同じ） |
| **血管周囲腔** | 低（髄液と同じ） | 低 | 高 | 低 |

- FLAIR は **髄液の信号を消した T2 強調像**。脳室のすぐ横の病変も見える（T2 強調像だと脳室と一緒に白くなり、見分けにくい）
- DWI が光る ＝ 拡散制限 ＝ 急性梗塞（おおむね 2 週以内）
- 慢性 WMH は組織がまばらで、水はむしろ動きやすい（ADC 高）

### なぜ白くなるのか

```mermaid
flowchart TD
  A[加齢・高血圧] --> B[細動脈硬化<br/>壁が厚く、内腔が狭い]
  B --> C[慢性的な低灌流]
  B --> D[血液脳関門の破綻<br/>血漿が漏れる]
  E[静脈の壁の肥厚] --> F[水が抜けにくい]
  C --> G[髄鞘が薄くなる<br/>軸索が減る・グリオーシス]
  D --> H[間質の水が増える]
  F --> H
  G --> I[FLAIR 高信号]
  H --> I
```

- **白質の血管は終動脈**。皮質から脳室へ向かう髄質動脈は長く、ほかの血管とほとんどつながらない[^anatomy]
- **脳室周囲は血流の最下流**。髄質動脈と、深部からの穿通枝の境界域になる[^anatomy]
- 組織は完全な梗塞にはならず、**不完全梗塞** の状態[^patho]
- 虚血だけでなく、**血管から漏れる水** と **水の抜けにくさ** も関わる[^bbb]

### 危険因子と頻度

- **最大の危険因子は加齢**。60 歳以上ではほとんどの人に何かしらある[^prev]
- 修正できるものでは **高血圧が最も強い**
- ほかに糖尿病、喫煙、慢性腎臓病（CKD）、睡眠時無呼吸

### 臨床的意義

WMH がある人は、ない人に比べて[^risk]
- **脳卒中：約 3 倍**
- **認知症：約 2 倍**
- **死亡：約 2 倍**

関連する症状
- 遂行機能・処理速度の低下（血管性認知障害）
- 小刻み歩行、転倒
- 抑うつ（血管性うつ病）
- 切迫性尿失禁

### 鑑別

**若い・左右差が強い・脳梁にある・皮質直下（U 線維）にある・造影される** なら、血管性以外を考える。

| 疾患 | 疑うヒント |
|---|---|
| 多発性硬化症（MS） | 若年、脳室に垂直な楕円形（Dawson's fingers）、脳梁、皮質直下、テント下、造影効果[^ms] |
| CADASIL | 若年発症、**側頭極**・外包、家族歴、前兆のある片頭痛[^cadasil] |
| 正常圧水頭症（NPH） | 脳室拡大が強い、脳室周囲の滑らかで厚い halo、DESH[^nph] |
| PRES | 後頭葉優位、急性発症、血圧上昇・免疫抑制薬 |
| その他 | 片頭痛、白質ジストロフィー、放射線治療後、PML、CO 中毒 |

画像つきの詳しい鑑別 → [[flair-white-matter-ddx|白質が FLAIR で白い：鑑別]]

### 一緒に確認するもの・対応

**一緒に見るもの**（脳小血管病のセット[^svd]）
- ラクナ（髄液と同じ信号の空洞）
- 微小出血（T2*／SWI で黒い点）：多いと抗血栓薬で出血しやすい
- 血管周囲腔の拡大、脳萎縮

**対応**
- WMH そのものを元に戻す治療はない
- **血圧管理が中心**。厳格な降圧で WMH の増加がわずかに抑えられた[^sprint]
- **WMH だけで抗血小板薬は始めない**[^antiplatelet]

### 用語

- **WMH**（white matter hyperintensity）：白質高信号。T2 強調像・FLAIR で白質が白く見えるもの
- **PVH**（periventricular hyperintensity）：脳室周囲の高信号。側脳室に接する
- **DWMH**（deep white matter hyperintensity）：深部白質の高信号。脳室から離れている
- 「白質周囲」とは言わない。**脳室周囲（PVH）** と **深部白質（DWMH）** に分ける
- **leukoaraiosis**：白質希薄化。WMH の古い呼び名[^leuko]
- **脳小血管病**（cerebral small vessel disease, SVD）：細い動脈・細動脈・毛細血管・細静脈の病気をまとめた呼び名

---

[^pvh-dwmh]: PVH と DWMH の境目は研究によって違う（脳室に接するものを PVH とする、脳室から 10 mm 以内を PVH とする、など）。認知症の評価では DWMH の grade を書くのが一般的で、単に「Fazekas 2」と言えば DWMH 2 を指すことが多い。DWMH は主に小血管の虚血、PVH は虚血に加えて上衣下のグリオーシスや脱髄も混ざる。

[^svd]: total SVD score：ラクナ 1 個以上、微小出血 1 個以上、基底核の血管周囲腔が中等度以上（片側 11 個以上）、WMH（PVH 3 または DWMH 2 以上）を各 1 点とし、0〜4 点。点が高いほど脳卒中・認知機能低下が多い。Staals J, et al. *Neurology.* 2014;83:1228–1234.

[^fazekas]: Fazekas F, Chawluk JB, Alavi A, et al. MR signal abnormalities at 1.5 T in Alzheimer's dementia and normal aging. *AJR Am J Roentgenol.* 1987;149:351–356. もとは T2 強調像での評価で、今は FLAIR で付けるのが普通。臨床では「軽度・中等度・高度」と言うことも多い。

[^img]: 各段は左から 半卵円中心・側脳室体部・基底核の高さ。画像：Bruno Di Muzio, Radiopaedia.org（CC BY-NC-SA 3.0）。[Fazekas scale for white matter lesions](https://radiopaedia.org/articles/fazekas-scale-for-white-matter-lesions)

[^strive]: STRIVE（STandards for ReportIng Vascular changes on nEuroimaging）は、脳小血管病の画像所見の用語をそろえた国際基準。「WMH of presumed vascular origin（血管性と推定される白質高信号）」のほか、recent small subcortical infarct（最近の小さな皮質下梗塞）、lacune（ラクナ）、perivascular space（血管周囲腔）、cerebral microbleed（微小出血）、atrophy（萎縮）を定義した。Wardlaw JM, et al. *Lancet Neurol.* 2013;12:822–838.

[^caps]: caps・細い縁取りの組織像は、上衣細胞の欠落、上衣下のグリオーシス、もともと疎な髄鞘、脳室へ向かう間質液の集まり。虚血性の変化ではないことが多い。Fazekas F, et al. Pathologic correlates of incidental MRI white matter signal hyperintensities. *Neurology.* 1993;43:1683–1689.

[^risk]: 前向き研究のメタ解析：脳卒中 HR 3.3（95%CI 2.6–4.4）、認知症 HR 1.9（1.3–2.8）、死亡 HR 2.0（1.6–2.7）。Debette S, Markus HS. *BMJ.* 2010;341:c3666.

[^dwi]: T2 shine-through：T2 がとても長い病変は、拡散制限がなくても DWI で少し白く見える。ADC が高ければ拡散制限ではない（＝急性梗塞ではない）。なお急性のラクナ梗塞は、のちに空洞（ラクナ）になるもの、WMH のような高信号として残るもの、消えるものがある。

[^anatomy]: 白質の血流は 2 系統。① 脳表の軟膜動脈から出た髄質動脈が、皮質を貫いて脳室へ向かう（長さ 20〜50 mm、側副血行がほとんどない）。② 深部からはレンズ核線条体動脈などの穿通枝や上衣下の動脈が、脳室から外へ向かう。この 2 つがぶつかる脳室周囲が境界域（watershed）になる。De Reuck J. *Eur Neurol.* 1971;5:321–334.

[^patho]: 病理：細動脈硬化（lipohyalinosis＝壁が硝子様に厚くなる、fibrinoid necrosis）、髄鞘の淡明化（myelin pallor）、軸索の減少、アストロサイトの増生（グリオーシス）、血管周囲腔の拡大。

[^bbb]: 虚血以外の要因：① 血液脳関門の破綻で血漿成分が漏れ、間質が浮腫になる（WMH の周りの、見た目は正常な白質でも透過性が上がっている）。② 脳室周囲の細静脈の壁が厚くなり（periventricular venous collagenosis）、水が抜けにくくなる（Moody DM, et al. *Radiology.* 1995;194:469–476）。③ 間質液・グリンパティック系の排出が落ちる。

[^prev]: Rotterdam Scan Study：60〜90 歳の約 1000 人のうち、約 95% に何らかの白質病変があった。de Leeuw FE, et al. *J Neurol Neurosurg Psychiatry.* 2001;70:9–14.

[^ms]: 脳室に垂直に伸びる楕円形病変は、矢状断で Dawson's fingers として見える（髄質静脈に沿った炎症）。病変の中心に静脈が見える central vein sign も MS を支持する。McDonald 基準（2017）の空間的多発は、脳室周囲・皮質／皮質直下・テント下・脊髄の 4 領域で判定する。

[^cadasil]: CADASIL は NOTCH3 遺伝子変異による遺伝性の脳小血管病。若いうちから WMH・ラクナ梗塞が出る。側頭極と外包の WMH が特徴。

[^nph]: NPH の脳室周囲の滑らかな高信号は、髄液が上衣を越えて脳実質へしみ出したもの（transependymal flow）と考えられている。DESH（disproportionately enlarged subarachnoid-space hydrocephalus）：シルビウス裂と脳室は広いのに、高位円蓋部の脳溝は狭い。

[^sprint]: SPRINT MIND の MRI サブ研究：収縮期血圧 120 mmHg 未満を目標にした群は、140 mmHg 未満の群より WMH 体積の増え方が少なかった（0.92 vs 1.45 cm³）。ただし差は小さく、脳全体の体積はむしろ少し減った。Nasrallah IM, et al. *JAMA.* 2019;322:524–534.

[^antiplatelet]: 症状のない WMH（covert SVD）に抗血小板薬を使う根拠はない。WMH や微小出血が多い人は脳出血のリスクも高い。ESO（欧州脳卒中機構）の covert SVD ガイドライン（2021）でも勧められていない。Wardlaw JM, et al. *Eur Stroke J.* 2021.

[^leuko]: Hachinski らが提唱した言葉で、もとは CT で白質が低吸収（黒っぽく）に見える所見を指した。Hachinski VC, Potter P, Merskey H. *Arch Neurol.* 1987;44:21–23.
