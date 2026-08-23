---
title: "P2Pとマグネットリンクの仕組みを学ぶ（前編）―ハッシュ一つからファイルを見つけるまで"
emoji: "🧲"
type: "tech"
topics: ["p2p", "bittorrent", "dht", "network"]
published: true
---

## 経緯

Magnet Linkをクリックすると、しばらくしてファイルのダウンロードが始まります。ところが、リンクの中身を見ると、普通のURLにあるhostnameやpathが見当たりません。

```text
magnet:?xt=urn:btih:...
```

サーバーの場所がないのに、クライアントはどうやってファイルを見つけるのでしょうか。さらに、見知らぬ相手から受け取ったデータを、なぜそのまま信用できるのでしょうか。

前編では、まずBitTorrentが大きなファイルを小さな断片に分け、参加者同士で配る仕組みから始めます。そのうえで、場所の書かれていないMagnet Linkだけを手がかりに、その断片を持つ相手へどうたどり着くのかを追います。

## 先に全体像

BitTorrentの仕組みは、一つの「P2P」という言葉でまとめるより、五つの問題に分けると見通しが良くなります。まずは、記事を読むための地図として五つの問いを置いておきます。

| 問題 | 確認したいこと |
| --- | --- |
| Distribution | 大きなファイルをどう分担して受け取るのか |
| Identity | 場所を指定せず、何を探しているかをどう決めるのか |
| Discovery | そのデータを持つ相手をどう見つけるのか |
| Integrity | 見知らぬ相手から受け取った内容をどう検証するのか |
| Availability | 一部の参加者が消えても、どうすればデータが残るのか |

## 大きなファイルをみんなで分ける

普通のHTTPダウンロードでは、ファイルを持つサーバーからクライアントへデータを送ります。

利用者が増えるほど、配信元の帯域や接続数がボトルネックになりやすい構造です。

BitTorrentの配り方は、大きなジグソーパズルを小さなピースに分け、参加者が手元にあるピースを交換する姿に似ています。一人が完成品を持っていなくても、参加者全体で必要なピースがそろっていれば、少しずつ集めて完成させられます。

この小さく分けたデータの断片を`piece`、交換に参加するクライアントを`Peer`と呼びます。例えば、新しく参加したPeer Dが、三人から別々のpieceを受け取る場合を考えます。

```mermaid
flowchart LR
    A[Peer A] -->|piece 0| D[Peer D]
    B[Peer B] -->|piece 1| D
    C[Peer C] -->|piece 2| D
    D -->|受け取ったpiece 0| E[別のPeer]
```

Peer DはAからpiece 0、Bからpiece 1、Cからpiece 2を同時に受け取れます。そしてpiece 0を受け取った時点で、ファイル全体が完成していなくても、そのpieceを別のPeerへ配る側にもなれます。

[BitTorrent Protocol Specification（BEP 3）](https://www.bittorrent.org/beps/bep_0003.html)でも、同じファイルを複数人が同時にダウンロードするとき、ダウンローダー同士がアップロードし合うことがBitTorrentの利点として説明されています。

つまり、BitTorrentが変えたのは単に「複数箇所からダウンロードできる」ことではありません。ダウンロードする参加者自身が、配信能力の一部になります。

同じTorrentに参加するPeerの集合を`swarm`と呼びます。中央サーバー一台の能力ではなく、swarm全体の帯域と保有pieceを組み合わせてファイルを配るのが、BitTorrentの基本です。

ここまでで、ファイルを複数人で分けて配る方法は見えてきました。しかし、交換へ参加するには、全員が「どのファイルのpieceを探しているか」を同じように識別できなければなりません。

## 場所のないリンクから対象を特定する

### `.torrent`ファイルはデータ本体ではない

`.torrent`ファイルを「種」と呼ぶと、ここからデータ本体が生えてくるようにも感じます。しかし実体は、ダウンロード対象を説明する`metainfo`です。

BitTorrent v1の`.torrent`[^bittorrent-v2]には、概ね次の情報が入っています。

| Field | 内容 | 役割 |
| --- | --- | --- |
| `info.name` | ファイルやdirectoryの名前 | ダウンロード対象の構成を説明する |
| `info.length` / `info.files` | ファイルの長さ、または複数ファイルの一覧 | 完成時のファイル構成を決める |
| `info.piece length` | 一つのpieceの大きさ | どこでデータを分割するかを決める |
| `info.pieces` | 各pieceのSHA-1 hash | 受け取ったpieceを検証する |
| `announce` | TrackerのURL | Peer候補を問い合わせる入口になる |

重要なのは`info` dictionaryです。BEP 3では、この部分をbencodeしたバイト列のSHA-1ハッシュを`info_hash`としています。各pieceのハッシュもメタデータに含まれるため、Peerからpieceを受け取ったクライアントは、自分で計算したハッシュと期待値を比較できます。

```text
hash(received piece) == expected piece hash
```

一致しなければ、そのpieceは採用しません。

ここで面白いのは、データを送ってきたPeerを信用する必要がないところです。信じる対象を「相手の身元」から「手元で再計算できる結果」に移しています。

### Magnet Linkは「場所」ではなく「対象」を示す

Magnet Linkの中心にあるのもinfo hashです。[BEP 9](https://www.bittorrent.org/beps/bep_0009.html)にあるv1の形式を単純化すると、次のようになります。

```text
magnet:?xt=urn:btih:<info-hash>
```

`xt`は必須ですが、表示名の`dn`やTrackerを示す`tr`などは任意です。つまり、最小限のMagnet Linkが伝えるのは「このinfo hashに対応するTorrentを探したい」ということだけです。

普通のURLは「どこへ取りに行くか」を表します。

```text
https://example.com/files/data.zip
```

一方、Magnet Linkは「どの内容を探すか」を先に決めます。

| 形式 | 基準 | リンクが示すもの |
| --- | --- | --- |
| URL | Location addressing | hostnameやpathで「取りに行く場所」を示す |
| Magnet Link | Content identity | info hashで「探したい対象」を示す |

ただし、何を探すかが分かっても、誰が持っているかはまだ分かりません。ここで問題が`Identity`から`Discovery`へ移ります。

## Peerを見つける三つの入口

BitTorrentでPeerを見つける代表的な経路は、Tracker、DHT、PEXです。それぞれ競合する仕組みというより、異なる段階でPeer候補を増やします。

### Tracker

Trackerは同じTorrentに参加するPeerを紹介するサーバーです。

Tracker自身がファイル本体を配るわけではありません。BEP 3に定義されているように、クライアントがinfo hashや自分の待受portなどを通知し、TrackerがPeerの連絡先を返します。

これは分かりやすい一方、Trackerが停止すると新しいPeerを見つけにくくなるという中央の依存点が残ります。

### DHT

DHT（Distributed Hash Table）は、そのPeer発見の責任をノード間へ分散します。[BitTorrent DHT Protocol（BEP 5）](https://www.bittorrent.org/beps/bep_0005.html)は、Trackerを使わないTorrentのPeer連絡先を保存する仕組みで、各Peerが事実上Trackerの一部になります。

ここでDHTが保持するものを誤解しやすいです。DHT全体に映画や`.torrent`ファイルの完全なコピーが置かれているわけではありません。大まかには、info hashと、そのSwarmに参加しているPeerの連絡先の対応を扱います。

### PEX

PEX（Peer Exchange）は、すでに接続したPeer同士がほかのPeer情報を交換する仕組みです。[BEP 11](https://www.bittorrent.org/beps/bep_0011.html)では、DHTやTrackerなどで最初の接続を作った後の、追加的なPeer発見手段として位置づけられています。

最初の数人をTrackerやDHTから見つけ、その後はPEXでも接続候補を広げられます。

### ハッシュしかない状態からダウンロードが始まるまで

三つの入口は競合するというより、異なる方法でPeer候補を増やします。

| 経路 | 情報を得る相手 | 主な役割 |
| --- | --- | --- |
| Tracker | TorrentごとのTracker server | info hashを通知し、Peer候補を得る |
| DHT | 分散したDHT Node | Trackerに依存せずPeer候補を探す |
| PEX | すでに接続したPeer | 接続後に別のPeer候補を交換する |

この三つを含め、Magnet Linkを開いたクライアントがダウンロードを始めるまでの流れをつなげます。

```mermaid
flowchart TD
    A[Magnet Linkからinfo hashを読む] --> B[Tracker / DHTからPeer候補を探す]
    B --> C[Peerへ接続する]
    C --> D[Torrent metadataを受け取る]
    D --> E{info hashと一致するか}
    E -- No --> C
    E -- Yes --> F[ファイル構成とpiece hashを得る]
    F --> G[複数Peerからpieceを取得する]
    G --> H{piece hashと一致するか}
    H -- No --> G
    H -- Yes --> I[全pieceを組み立てる]
```

`.torrent`ファイルが手元になくてもmetadataをPeerから取得できるのは、[BEP 9のMetadata Exchange](https://www.bittorrent.org/beps/bep_0009.html)によるものです。受け取ったmetadata全体からinfo hashを計算できるため、見知らぬPeerが別のmetadataを返しても検出できます。

ここでMagnet Linkの役割がはっきりします。ファイルを持っている場所ではなく、探索と検証の基準点を渡しているのです。

## DHTはどうやって全体を知らずに探すのか

DHTについてさらに気になるのは、中央の一覧表がないのに、どうやって目的のinfo hashへ近づくかです。

### XOR距離が木構造を作る

BitTorrent DHTはKademliaをベースにしており、Node IDとinfo hashを同じ160-bit空間で扱います。二つのIDの距離にはXORを使います。

```text
distance(A, B) = A XOR B
```

例えば、単純化した4-bitの世界で考えます。

```text
target = 1010

node A = 1011
XOR      0001  → 1

node B = 1110
XOR      0100  → 4
```

この場合、node Aのほうがtargetに近いです。

XORの結果が小さいということは、上位bitの共通部分が長いことを意味します。ID空間を二分木として見ると、同じ接頭辞を長く共有するNodeほど近い位置にいます。

```mermaid
flowchart TB
    R[ID空間] --> A[0...]
    R --> B[1...]
    A --> A0[00...]
    A --> A1[01...]
    B --> B0[10...]
    B --> B1[11...]
```

この構造のおかげで、各Nodeはネットワーク全体を覚えなくても、targetに近いNodeへ問い合わせを進められます。

自分がKademliaで一番美しいと感じたのは、XORによる距離の定義から、木構造とルーティング方法が一緒に立ち上がるところです。XOR距離が小さいNodeほど上位bitを長く共有するため、「近いNodeを選ぶ」という局所的な判断が、そのまま木をたどる探索になります。各Nodeが不完全な地図しか持っていなくても、同じルールで問い合わせをつなげれば目的の場所へ近づけます。

### k-bucketは「近所ほど詳しい地図」

XORによって進む方向が分かっても、すべてのNodeの住所を保存していたら、参加者が増えるほどルーティングテーブルも巨大になります。そこで各Nodeは、ネットワークの一部だけを`k-bucket`という連絡先リストに保存します。

先ほどの二分木を、4-bitの世界で自分のNode IDが`0000`の場合に限定して見てみます。

```mermaid
flowchart LR
    R[ID空間<br/>自分は0000] --> F[1xxx<br/>遠い範囲]
    R --> A[0xxx]
    A --> M[01xx<br/>少し遠い範囲]
    A --> B[00xx]
    B --> N[001x<br/>近い範囲]
    B --> C[000x]
    C --> S[0000<br/>自分]
    C --> V[0001<br/>最も近い範囲]
```

自分を含む枝だけをさらに分割し、その隣の枝を一つの範囲として覚えます。そのため、`1xxx`のような遠い場所は広い範囲から少数の代表だけを覚え、`0001`のような近い場所は細かく区別できます。

現実の地図で、自宅周辺の細い道は詳しく知っている一方、遠い国については主要都市だけ知っている状態に似ています。[^k-bucket-size]

targetを探すときは、ルーティングテーブルの中からXOR距離が近いNodeへ問い合わせます。相手がPeer情報を持っていなければ、さらにtargetに近いNodeを返します。

単純化すると、問い合わせは次のように進みます。

```text
自分 → Node A → Node B → Node C → SwarmのPeer情報
```

これを反復し、これ以上近いNodeが見つからなくなるまで探索します。一つのNodeが全体像を知らなくても、局所的な「こちらのほうが近い」という判断を積み重ねれば、目的のkeyへ収束できます。

### 最初の一人はどう見つけるのか

ただし、ルーティングテーブルが空の状態では、問い合わせ相手が一人もいません。そこでクライアントは、既知のNodeやTorrentに含まれるNode情報などから最初の接続を作り、自分に近いNodeを探索しながらルーティングテーブルを構築します。

まず既知のBootstrap Nodeへ接続し、自分のNode IDに近いNodeを問い合わせます。応答で知ったNodeへさらに問い合わせを重ねることで、Routing Tableが少しずつ育ちます。

最初の入口は必要ですが、一度十分なルーティングテーブルができれば、最初に接続したNodeだけへ依存し続けるわけではありません。

この設計により、特定のTrackerや一台のディレクトリサーバーがなくてもPeerを探せます。

## 分散配布が成立する条件

### Seederが消えてもファイルは残るのか

ファイルを100%持ち、ダウンロード完了後もアップロードを続けるPeerを`Seeder`と呼びます。ただし、現在Seederが一人もいないからといって、必ずダウンロード不能とは限りません。

例えばSwarm全体で次のpieceが残っているとします。

| Peer | 保持しているpiece |
| --- | --- |
| A | 0, 1 |
| B | 2 |
| C | 3, 4 |

どのPeerも単独では完成ファイルを持っていませんが、Swarm全体ではpiece 0〜4がそろっています。この状態なら、交換によって完全なコピーを再構成できます。

逆に、誰も持っていないpieceが一つでもあれば、その時点では完成できません。このため、実装では希少なpieceを優先して取得する`rarest first`の考え方がよく使われます。少数のPeerしか持たないpieceを早めに複製し、Swarm全体から失われる可能性を下げるためです。

ここで可用性は、特別に信頼できる一台から生まれていません。不安定なPeer同士が、pieceの重複と交換によって全体の可用性を作っています。

### 分散化は匿名化ではない

DHTによってTrackerへの依存を減らせても、通信するPeer同士は相手のIP addressとportを知らなければなりません。BEP 5でも、DHTはPeerの連絡先を保存し、応答する仕組みとして定義されています。

したがって、次の二つは別の性質です。

| 性質 | 目的 | BitTorrent DHTで起きること |
| --- | --- | --- |
| Decentralization | 中央の制御点や単一障害点を減らす | TrackerがなくてもPeerを探索できる |
| Anonymity | 参加者の識別や追跡を難しくする | Peer同士の通信にはIP addressとportが見えるため、自動的には得られない |

公開swarmへ参加する監視者は、TrackerやDHTからPeer候補を得て、実際に接続を試すこともできます。ISP側にも接続先、通信量、時刻といった通信メタデータは残ります。

つまり、DHTが減らしたのは中央Trackerへの依存であり、IP、ISP、ルーターといった物理ネットワークそのものではありません。[^bittorrent-legality]

## ハッシュが答えられない問いへ

冒頭で置いた五つの問いへ戻ると、それぞれを別の仕組みが担当していることが分かります。

| 問題 | BitTorrentでの答え |
| --- | --- |
| Distribution | ファイルをpieceへ分け、Swarm内の複数Peerから並行して受け取る |
| Identity | info hashで探す対象を固定する |
| Discovery | Tracker、DHT、PEXでPeer候補を見つける |
| Integrity | metadataと各pieceをhashで検証する |
| Availability | Seeding、pieceの重複、rarest firstによって失われにくくする |

こうして見ると、BitTorrentは「中央サーバーなしで何でもできる魔法」ではありません。分配、識別、探索、検証、可用性という別々の問題を、別々の仕組みで解いています。

しかし、ここでまだ一つ大きな問題が残ります。

ハッシュは「受け取ったデータが、期待したデータと同じか」を検証できます。それでは、そもそも期待したハッシュは誰が決めたのでしょうか。複数の相手が矛盾する事実を主張したら、どれを信じればよいのでしょうか。

後編では、この問いをハッシュ、デジタル署名、Blockchain、PoW、PoSの順に追いかけます。

続きは[後編：中央管理者なしで何を信じるのか](https://zenn.dev/convers39/articles/p2p-trust-blockchain-part-2)で扱います。

[^bittorrent-v2]: この記事では基本的な流れを追いやすくするため、主にBitTorrent v1を基準に説明します。本文で扱う`btih`形式のMagnet Link、SHA-1の`info_hash`、pieceのハッシュ一覧はv1の仕組みです。より新しいv2（[BEP 52](https://www.bittorrent.org/beps/bep_0052.html)）では、SHA-256、Merkle Tree、`file tree`などが導入されていますが、v1を完全に置き換えたわけではなく、両方に対応するhybrid torrentも定義されています。

[^k-bucket-size]: [BEP 5](https://www.bittorrent.org/beps/bep_0005.html)では、各範囲のk-bucketに最大`K`個、現在は8個のNodeを保持します。

[^bittorrent-legality]: BitTorrent自体はファイル配布のためのプロトコルです。Linux ISOや公開データなど正当な用途にも使われ、利用の適法性は配布する内容と権利関係によって変わります。
