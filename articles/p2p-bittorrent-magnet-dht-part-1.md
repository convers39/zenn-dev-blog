---
# TODO: 公開前に title / emoji / topics を確認する
title: "P2Pとマグネットリンクの仕組みを学ぶ（前編）―ハッシュ一つからファイルを見つけるまで"
emoji: "🧲"
type: "tech"
topics: ["p2p", "bittorrent", "dht", "network"]
published: false
---

## 経緯

P2P、Torrent、Magnet Link、Seeder。この辺りの言葉は知っていても、実際にマグネットリンクをクリックしてからファイルのダウンロードが始まるまで、裏側で何が起きているかを順番に説明しようとすると、意外と難しいです。

自分が最初に混乱したのは、マグネットリンクにはURLらしいサーバーの場所が書かれていないところでした。

```text
magnet:?xt=urn:btih:...
```

サーバーの場所がないのに、クライアントはどうやってファイルを見つけるのでしょうか。さらに、見知らぬ相手から受け取ったデータを、なぜそのまま信用できるのでしょうか。

この仕組みは、次の問題に分けるとかなり見通しが良くなります。

```text
Identity     → 何を探しているのか
Discovery    → 誰が持っているのか
Distribution → どう分担して受け取るのか
Integrity    → 受け取った内容は正しいのか
Availability → どうすればデータが消えにくいのか
```

前編では、BitTorrentがこのうち「何を」「どこから」「どうやって」取得するかを見ていきます。

## 一台のサーバーから、Swarm全体へ

普通のHTTPダウンロードでは、ファイルを持つサーバーからクライアントへデータを送ります。

```text
Client A ─┐
Client B ─┼─→ Server
Client C ─┘
```

利用者が増えるほど、配信元の帯域や接続数がボトルネックになりやすい構造です。

BitTorrentでは、ダウンロード対象を複数の`piece`に分けます。各Peerは、まだ持っていないpieceを他のPeerから取得し、すでに持っているpieceは別のPeerへ提供できます。

```text
Peer A: [0][1][ ][3]
Peer B: [ ][1][2][ ]
Peer C: [0][ ][2][3]
```

新しく参加したPeer Dは、Aからpiece 0、Bからpiece 1、Cからpiece 2を同時に受け取れます。そしてpiece 0を受け取った時点で、ファイル全体が完成していなくても、そのpieceをほかのPeerへ配る側にもなれます。

[BitTorrent Protocol Specification（BEP 3）](https://www.bittorrent.org/beps/bep_0003.html)でも、同じファイルを複数人が同時にダウンロードするとき、ダウンローダー同士がアップロードし合うことがBitTorrentの利点として説明されています。

つまり、BitTorrentが変えたのは単に「複数箇所からダウンロードできる」ことではありません。

> ダウンロードする参加者自身を、配信能力の一部に変えた。

同じTorrentに参加するPeerの集合を`swarm`と呼びます。中央サーバー一台の能力ではなく、swarm全体の帯域と保有pieceを組み合わせてファイルを配るのが、BitTorrentの基本です。

## `.torrent`ファイルはデータ本体ではない

`.torrent`ファイルを「種」と呼ぶと、ここからデータ本体が生えてくるようにも感じます。しかし実体は、ダウンロード対象を説明する`metainfo`です。

BitTorrent v1の`.torrent`には、概ね次のような情報が含まれます。

```text
info
├── name
├── length / files
├── piece length
└── pieces（各pieceのSHA-1 hash）

announce
└── TrackerのURL
```

重要なのは`info` dictionaryです。BEP 3では、この部分をbencodeしたバイト列のSHA-1ハッシュを`info_hash`としています。各pieceのハッシュもメタデータに含まれるため、Peerからpieceを受け取ったクライアントは、自分で計算したハッシュと期待値を比較できます。

```text
hash(received piece) == expected piece hash
```

一致しなければ、そのpieceは採用しません。

ここで面白いのは、データを送ってきたPeerを信用する必要がないところです。信じる対象を「相手の身元」から「手元で再計算できる結果」に移しています。

:::message
この記事では基本的な流れを追いやすくするため、主にBitTorrent v1を基準に説明します。本文で扱う`btih`形式のMagnet Link、SHA-1の`info_hash`、pieceのハッシュ一覧はv1の仕組みです。より新しいv2（[BEP 52](https://www.bittorrent.org/beps/bep_0052.html)）では、SHA-256、Merkle Tree、`file tree`などが導入されていますが、v1を完全に置き換えたわけではなく、両方に対応するhybrid torrentも定義されています。
:::

## Magnet Linkは「場所」ではなく「対象」を示す

Magnet Linkの中心にあるのもinfo hashです。[BEP 9](https://www.bittorrent.org/beps/bep_0009.html)にあるv1の形式を単純化すると、次のようになります。

```text
magnet:?xt=urn:btih:<info-hash>
```

`xt`は必須ですが、表示名の`dn`やTrackerを示す`tr`などは任意です。つまり、最小限のMagnet Linkが伝えるのは次の情報だけです。

> このinfo hashに対応するTorrentを探したい。

普通のURLは「どこへ取りに行くか」を表します。

```text
https://example.com/files/data.zip
```

一方、Magnet Linkは「どの内容を探すか」を先に決めます。

```text
Location addressing → この場所へ行く
Content identity     → この対象を探す
```

ただし、何を探すかが分かっても、誰が持っているかはまだ分かりません。ここで問題が`Identity`から`Discovery`へ移ります。

## Peerを見つける三つの入口

BitTorrentでPeerを見つける代表的な経路は、Tracker、DHT、PEXです。それぞれ競合する仕組みというより、異なる段階でPeer候補を増やします。

### Tracker

Trackerは同じTorrentに参加するPeerを紹介するサーバーです。

```text
Client
  │ info_hash / peer_id / port
  ↓
Tracker
  │ PeerのIPとport
  ↓
Peer list
```

Tracker自身がファイル本体を配るわけではありません。BEP 3に定義されているように、クライアントがinfo hashや自分の待受portなどを通知し、TrackerがPeerの連絡先を返します。

これは分かりやすい一方、Trackerが停止すると新しいPeerを見つけにくくなるという中央の依存点が残ります。

### DHT

DHT（Distributed Hash Table）は、そのPeer発見の責任をノード間へ分散します。[BitTorrent DHT Protocol（BEP 5）](https://www.bittorrent.org/beps/bep_0005.html)は、Trackerを使わないTorrentのPeer連絡先を保存する仕組みで、各Peerが事実上Trackerの一部になります。

ここでDHTが保持するものを誤解しやすいです。DHT全体に映画や`.torrent`ファイルの完全なコピーが置かれているわけではありません。大まかには次の対応を扱います。

```text
info_hash
  ↓
このSwarmに参加しているPeerの連絡先
```

### PEX

PEX（Peer Exchange）は、すでに接続したPeer同士がほかのPeer情報を交換する仕組みです。[BEP 11](https://www.bittorrent.org/beps/bep_0011.html)では、DHTやTrackerなどで最初の接続を作った後の、追加的なPeer発見手段として位置づけられています。

```text
自分 ── Peer A
          ├── Peer B
          ├── Peer C
          └── Peer D
```

最初の数人をTrackerやDHTから見つけ、その後はPEXでも接続候補を広げられます。

## ハッシュしかない状態からダウンロードが始まるまで

ここまでの流れを一度つなげます。Magnet Linkを開いたクライアントは、概ね次の順番で動きます。

```text
1. Magnet Linkからinfo hashを読む
        ↓
2. Tracker / DHTなどからPeer候補を探す
        ↓
3. Peerへ接続する
        ↓
4. PeerからTorrent metadataを受け取る
        ↓
5. metadataをinfo hashで検証する
        ↓
6. ファイル構成とpiece hashが分かる
        ↓
7. 複数Peerからpieceを取得する
        ↓
8. 各pieceをhashで検証する
        ↓
9. 全pieceを組み立てる
```

`.torrent`ファイルが手元になくてもmetadataをPeerから取得できるのは、[BEP 9のMetadata Exchange](https://www.bittorrent.org/beps/bep_0009.html)によるものです。受け取ったmetadata全体からinfo hashを計算できるため、見知らぬPeerが別のmetadataを返しても検出できます。

ここでMagnet Linkの役割がはっきりします。

> Magnet Linkはファイルを持っている場所ではなく、探索と検証の基準点を渡している。

## DHTはどうやって全体を知らずに探すのか

DHTについてさらに気になるのは、中央の一覧表がないのに、どうやって目的のinfo hashへ近づくかです。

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

```text
                *
              /   \
             0     1
            / \   / \
           00 01 10 11
```

この構造のおかげで、各Nodeはネットワーク全体を覚えなくても、targetに近いNodeへ問い合わせを進められます。

## k-bucketは「近所ほど詳しい地図」

各DHT Nodeは、少数のほかのNodeをルーティングテーブルに保持します。BEP 5ではID空間をbucketに分け、各bucketに最大`K`個、現在は8個のNodeを保持するルールになっています。

特徴は、自分のNode IDに近い範囲ほどbucketが細かく分割されるところです。

```text
自分の近所   → 細かく覚える
少し遠い範囲 → 代表を覚える
非常に遠い   → 少数の入口だけ覚える
```

現実の地図で、自宅周辺の細い道は詳しく知っている一方、遠い国については主要都市だけ知っている状態に似ています。

targetを探すときは、ルーティングテーブルの中からXOR距離が近いNodeへ問い合わせます。相手がPeer情報を持っていなければ、さらにtargetに近いNodeを返します。

```text
自分
  ↓ より近いNodeは？
Node A
  ↓ より近いNodeは？
Node B
  ↓ Peer情報を知っている
SwarmのPeer
```

これを反復し、これ以上近いNodeが見つからなくなるまで探索します。一つのNodeが全体像を知らなくても、局所的な「こちらのほうが近い」という判断を積み重ねれば、目的のkeyへ収束できます。

自分がKademliaで一番美しいと感じたのは、XORが単に二つのIDの距離を数値にするだけでなく、ID空間を自然な二分木として見せてくれるところです。XOR距離が小さいNodeほど上位bitを長く共有するため、「近いNodeを選ぶ」という局所的な判断が、そのまま木をたどる探索になります。

距離を定義する一つの演算から、木構造とルーティング方法が一緒に立ち上がる。各Nodeが不完全な地図しか持っていなくても、同じルールで問い合わせをつなげれば目的の場所へ近づけます。ここが自分にはとても精妙に感じました。

> XORは距離を測るだけでなく、分散したNodeに探索可能な構造を与えている。

## 最初の一人はどう見つけるのか

ただし、ルーティングテーブルが空の状態では、問い合わせ相手が一人もいません。そこでクライアントは、既知のNodeやTorrentに含まれるNode情報などから最初の接続を作り、自分に近いNodeを探索しながらルーティングテーブルを構築します。

最初の入口は必要ですが、一度十分なルーティングテーブルができれば、最初に接続したNodeだけへ依存し続けるわけではありません。

```text
Bootstrap
   ↓
少数のNodeを知る
   ↓
問い合わせと応答を重ねる
   ↓
自分のルーティングテーブルが育つ
```

この設計により、特定のTrackerや一台のディレクトリサーバーがなくてもPeerを探せます。

## Seederが消えてもファイルは残るのか

ファイルを100%持ち、ダウンロード完了後もアップロードを続けるPeerを`Seeder`と呼びます。ただし、現在Seederが一人もいないからといって、必ずダウンロード不能とは限りません。

例えばSwarm全体で次のpieceが残っているとします。

```text
Peer A: [0][1]
Peer B: [2]
Peer C: [3][4]
```

どのPeerも単独では完成ファイルを持っていませんが、Swarm全体ではpiece 0〜4がそろっています。この状態なら、交換によって完全なコピーを再構成できます。

逆に、誰も持っていないpieceが一つでもあれば、その時点では完成できません。このため、実装では希少なpieceを優先して取得する`rarest first`の考え方がよく使われます。少数のPeerしか持たないpieceを早めに複製し、Swarm全体から失われる可能性を下げるためです。

ここで可用性は、特別に信頼できる一台から生まれていません。

> 不安定なPeer同士が、pieceの重複と交換によって全体の可用性を作っている。

## 分散化は匿名化ではない

DHTによってTrackerへの依存を減らせても、通信するPeer同士は相手のIP addressとportを知らなければなりません。BEP 5でも、DHTはPeerの連絡先を保存し、応答する仕組みとして定義されています。

したがって、次の二つは別の性質です。

```text
Decentralization → 中央の制御点を減らす
Anonymity        → 参加者の識別を困難にする
```

公開swarmへ参加する監視者は、TrackerやDHTからPeer候補を得て、実際に接続を試すこともできます。ISP側にも接続先、通信量、時刻といった通信メタデータは残ります。

つまり、DHTが消したのは中央のTorrentディレクトリであり、IP、ISP、ルーターといった物理ネットワークではありません。

> 分散化は制御点を消滅させるというより、制御できる場所を別の層へ移すことがある。

BitTorrent自体はファイル配布のためのプロトコルです。Linux ISOや公開データなど正当な用途にも使われ、利用の適法性は配布する内容と権利関係によって変わります。

## 前編のまとめ

Magnet Linkからファイルを取得する流れを、もう一度五つの問題へ戻してみます。

```text
Identity
→ info hashで探す対象を決める

Discovery
→ Tracker / DHT / PEXでPeerを見つける

Distribution
→ Swarm内の複数Peerからpieceを受け取る

Integrity
→ metadataとpieceをhashで検証する

Availability
→ Seeding、pieceの複製、rarest firstで維持する
```

一つずつ見ると、BitTorrentは「中央サーバーなしで何でもできる魔法」ではなく、識別、探索、転送、検証、可用性という別々の問題を、別々の仕組みで解いていることが分かります。

しかし、ここでまだ一つ大きな問題が残ります。

ハッシュは「受け取ったデータが、期待したデータと同じか」を検証できます。それでは、そもそも期待したハッシュは誰が決めたのでしょうか。複数の相手が矛盾する事実を主張したら、どれを信じればよいのでしょうか。

後編では、この問いをハッシュ、デジタル署名、Blockchain、PoW、PoSの順に追いかけます。

続きは[後編：中央管理者なしで何を信じるのか](https://zenn.dev/optimind/articles/p2p-trust-blockchain-part-2)で扱います。
