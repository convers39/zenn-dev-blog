---
title: "HTTPリクエストの旅ーOSIモデル編"
emoji: "🚅"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["HTTP", "TCP/IP", "OSI", "protocol"]
published: false
---

## 前書き

結構以前からこの記事を書こうと思いました。この前に良いアーキテクチャの本([Fenix architecture](https://github.com/fenixsoft/awesome-fenix))を読んで、改めてアーキテクチャ観点から一つのHTTPリクエストが通る各コンポーネントについて改めて勉強になりました。これは、「zenn.devをブラウザーのURL欄に入れて画面が表示されるまで何が起こっていますか」というようなただの面接問題のためではなく、今時のアプリケーションのシステム にどのようなコンポーネントがあるか、どのような働きをするか、どういった場面に必要になるか、をまとめる学習ノートになります。

上記の本の著者が、`Transparent Multilevel Diversion System`との概念を提唱しています。これは`Multilevel-cache`にちなんだ名前ですが、システム全体で見ればもちろんキャッシュの話だけではありません。また、`Transparent`はコンポーネントの間の通信でその後ろにあるマルチレベルの構造に意識しないから「透明」と説明されています。

この本では、フェニックス（不死鳥）のような何度でも蘇る堅牢なシステムを構築するために、考慮すべき内容を網羅しています。今時かなり普及されているクラウドサービスも含めて、よく見られるアーキテクチャ構成で考えるときに、リクエストがクライエント（この記事では主にブラウザーを指す）からサーバーまでは通常6つほどのレイヤーを通すことが必要です。すなわち、Client Cache -> DNS -> OSI Model -> CDN Server -> Load Balancer -> Server Cacheを経て、ようやくサーバーの方に届きます。

上記の流れで記事を書いている途中でトピックがだいぶ広がってしまいそうに感じたので、数回の記事に分けようと思います。

- 初回：クライエントキャッシュとDNSクエリー、旅の始まりについて書きます。
- 2回目：OSIモデル、肝心になるネットワーク通信のプロトコルについて書きます。
- 3回目：CDNとLB、中間サーバー・プロクシーについて書きます。
- 最終回：サーバーキャッシュ、サーバーに辿りづく最後の一駅について書きます。

この記事では、OSIモデルとネットワーク通信プロトコルについてまとめます。

## OSIモデル

### WHAT

OSIモデル(Open Systems Interconnection model) は名前通り、システム間の接続のために作られた規範・ルールの集まりをモデル化したものです。モデル自体は取り扱うデータの抽象化程度や取り扱う主語（アプリケーションか、ルーターかなど）によってレイヤーに分離されています。各自のレイヤーには対応するプロトコルが存在します。通信方式によって各レイヤーで使うプロトコルが違いますが、システム間の通信時に全てのレイヤーを通っていくイメージになります。

![](https://storage.googleapis.com/zenn-user-upload/a66d1a17ce73-20250106.png)
*出典：[wikipedia](https://en.wikipedia.org/wiki/OSI_model)*

レイヤーの分け方についていくつか視点がありますが、上記の図のように7層で定義するものや、TCP/IPのようにApplication, Presentation, Sessionの三つを合併してPDUの粒度の視点からApplicationレイヤーとして扱う5層で定義したり、その上でさらに最後の物理レイヤーを省く4層の定義もあります。つまり、Application -> Transport -> Network -> Link -> Physical との順番で通信時のリクエストが通っていき、向こうのシステム（例えばリクエスト先のサーバー）ではまた逆の順番でリクエストを解析していくのです。


これを例えで言えば、飛行機に乗る時の流れとして考えられます。

![](https://storage.googleapis.com/zenn-user-upload/46ad440e8165-20241223.png)
*出典：[Computer Networkking: A Top-down Approach (p.48)](https://gaia.cs.umass.edu/kurose_ross/index.php) *

それぞれのレイヤーには責務がありますが、飛行機で移動するときに下記のようなステップが必要し、そして着陸したらまた逆のプロセスが必要になります。

- 荷物を片付けてスーツケースに入れる
- 荷物を預けてチェックインする
- ゲートまで移動
- 飛行機がゲートから滑走路まで移動する
- 離陸

通常ウェブアプリケーションの視点から関心を持つプロトコル群はは5/4層構造のTCP/IP or Internet protocol suiteと呼ばれているものです。今回のトピックのHTTPリクエストの旅を例で言えば、各レイヤーにあるTCP/IPのプロトコルは以下となります。
| layer | protocol | data unit |
| --------------- | --------------- | --------------- |
| Application | HTTP,DNS,TLS/SSL | messages |
| Transport | TCP,UDP,QUIC | segments |
| Network | IP, IPsec | datagrams |
| Link | Ethernet,WiFi,PPP | frames |


![](https://storage.googleapis.com/zenn-user-upload/131e3203679c-20250110.png)
*[出典](https://en.wikipedia.org/wiki/Internet_protocol_suite) *

### WHY

レイヤー構造にするのはもちろん、複雑な工程をステップごとに分けて、関心を分離させることや、それぞれのレイヤー内で複雑性をカプセル化するメリットがあります。また、プロトコルの設計はインターフェースの決まりも含めているので、レイヤーを切り分けることによって、インターフェースが保証される限り、変更と互換性のハードルがだいぶ下がります。ここはコード設計にも共通するプリンシパルになるでしょう。


### HOW

今回のトピックのHTTPリクエストを例にすると、前回の記事で言及していたDNSやHTTPというのはLayer7のプロトコルになります。HTTPはTCP/IPプロトコル群に属し、TCPベースで接続を確立しています。

![](https://storage.googleapis.com/zenn-user-upload/317a1825b703-20250117.png)
*出典：[Computer Networkking: A Top-down Approach (p.87)](https://gaia.cs.umass.edu/kurose_ross/index.php) *

上記の図のように、我々が使っているアプリケーションがソケットというインターフェースを経由して、TCP通信をしています。TCPプロトコルは、接続指向(connection-oriented)や信頼できるデータ送信(reliable data transfer)との特徴があります。接続指向というのは、アプリケーションレイヤーの通信ができる前に、TCPのレイヤーで先にハンドシェークなどのフェーズを経て、送信元と送信先のソケットの間に双方向通信(full-duplex connection)可能な状態を作り出し、アプリケーションレイヤーの通信が終わると、TCPのレイヤーの接続も切ることになる、といううところです。信頼できるデータ送信は、UDPとの比較はよくされますが、TCPはデータのパケットを順番通りかつエラー、パケットロス、重複がない状態でデータを送信先に届く、ということです。また、もう一つ輻輳制御(congestion-control)のメカニズムがあり、シンプルにいえばネットワークのハンド幅に合わせて送信のスピードを制御することです。


## HTTP over TCP

TCPの接続成立するまでは、3ステップのハンドシェークが必要になります。送信元が先に`SYN`を送り、送信先が受け取ったメッセージ`SYN-ACK`を返し、最後に送信元が`ACK`を送信先に返す、との3ステップです。接続を切る時も同じで、`FIN`->`ACK-FIN`->`ACK`になります。また、渋滞制御の話をしたと思いますが、これはTCP接続確率後、適切なデータ量を図るために、送るデータ量を徐々に増やしていく[ slow start ](https://en.wikipedia.org/wiki/TCP_congestion_control#Slow_start)する仕組みがあります。

これらのプロセス自体は通信の信頼性を確保するものの、ネットワーク経由のコストが高くなります。HTTP1.0では、3ステップハンドシェークの仕様通りでHTTPリクエスト毎にTCPの接続を立てたり切ったりしていました。それに対処するためにHTTP1.1からは、`Connection: keep-alive`のヘッダーを導入し、TCPの接続を無駄にしないように複数のHTTPリクエストに利用する仕組みになります。サーバー側がレスポンスを送った後に、接続を切るメッセージを送らず、同じクライエントとのコミュニケーションが続けられますし、リクエストがパイプライン形式になるので前のリクエストが終わるまで次
を送る必要もありません。一定時間で利用がなかったらTCP接続が切るようになります。HTTP1.1であれば`keep-alive`はデフォルト有効になります。


### HTTP2

ただ`keep-alive`で全て解決というわけではなく、制限もやはり1.1には色々とありました。

- head-of-line(HOL) blocking問題

`keep-alive`によってリクエストもパイプライン形式に送られるようになりましたが、レスポンスは順番通りに返ってくることが必要なので、結局先頭に送ったリクエストの関係で継続のリクエストが詰まったりすることがあります。これはHTTPレイヤーのHOL問題となります。

HTTP2の場合は、HTTPリクエストの多重化(multiplexing)することができるようになるため、順番通りではなく並行にリクエスト・レスポンスが可能になります。にしてもこの方法は完全に解決できていません。また下記のHTTP3のところで説明します。

また、この問題により、必要なリソースが受け取れず画面が表示できないとか、肝心な機能が見えるまで遅れるとかの問題もあり得ます（シンプルにリソースが多い時も）。同じドメインへのTCP接続は通常6つしかないので、並列でリクエストしても完全に避けられません。HTTP2では、リクエストに優先順位をつけることが可能になったため、リクエスト処理の順序を細かく制御することも可能になりました。


- リクエストーレスポンスモデルの問題

このモデルだけを見るとそれ悪いというわけではなく、ウェブアプリの事情的にネックになることがありえるとのことです。例えばHTMLファイルを先にサーバーから取得して、それでそのファイル上に記載されたCSS, JSのリンクからまたリソースを取得する、との順番になります。そうすると必ずHTMLのファイルリクエストが終わらないと、他のリソースのリクエストが始まらなく、そういう事情でリクエストが線形に並ぶのです。

HTTP2では、リクエストがなくてもサーバーからリソースを送ることが[ Linkとのヘッダー ](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Link)を通して可能になりました（Server Push）。上記のようなケースだと、HTMLファイルにあるリンクのリソースを一緒に送っておけば、継続のリクエストの必要もなくなります。例えば、

```
Link: </style.css>; rel=preload; as=style; fetchpriority="high"
```

- ヘッダーサイズの問題

HTTP1.1の場合、ヘッダーの内容は圧縮されない、かつ繰り返しの内容が全てのリクエストにつけられることがあるため、リクエスト数が多ければ多いほど、デメリットが増していきます。特にバンド幅に限りがある場合は、より一層圧迫されます。HTTP2からはHPACKのヘッダー圧縮アルゴリズムが開発され、predefinedのテーブル（static dictionary）でよく使われるヘッダーや値を保存したり、接続中に出会ったヘッダーを保存する動的テーブル（dynamic dictionary）、そしてテキストを圧縮するHuffman Encodingを合わせて運用しています。[こちらの記事によると](https://blog.cloudflare.com/hpack-the-silent-killer-feature-of-http-2/)、ヘッダーのサイズがテキストの約1/4に圧縮され、そのおかげでリクエストの通信量も半分程度になっていた。

この効果は`h2load`とのツールで検証できますが、HPACKの恩恵が分かりやすく教えてくれます。

```bash
h2load https://blog.cloudflare.com | tail -6 |head -1
```
HPACKはHTTP3/QUICにも運用されており、[QPACK](https://www.ietf.org/archive/id/draft-ietf-quic-qpack-20.html)とのバリエーションが定義されています。

- TCL slow start問題

これはTCLのcongestion-controlの一部ですが、シンプルに言えば、バンド幅がわからない状態なので、初回からサーバーが送るデータ量が徐々に増えていく仕組みになります。初回で10個のパケットを送って、クライエント側からロスがないことが確認取れたら、また次に20とかに増えていくイメージです。

この初期のデータ量（initcwnd or Initial Congestion Window Size）は、LinkレイヤーのMTU(maximum transmission unit)のサイズの倍数になっています。MTUは一つのデータユニットのサイズになりますが、HTTP -> TCP -> IP -> Ethernetの順にデータを渡すので、最後のレイヤーのEthernetのデータユニットのサイズ1500バイト([参考](https://en.wikipedia.org/wiki/Maximum_transmission_unit) )が実質上限になります。また、TCP側のヘッダーとIP側のヘッダーもスペースが必要で、それを除外するとデータのスペースが1460バイト程度になります。実際はPPP,PPPoEが入る場合はもう少し減ります([参考](https://www.infraexpert.com/info/5adsl.htm) )。まとめると、例えばinitcwndがデフォルト10の場合、初回のレスポンスで送るデータ量が、(MTU size - HEADERs size) * initcwnd = (1500-40)*10 = 14600Byte = 14.2KBになるのです。


ウェブサイトのホームページのサイズが12KBまでにしておくと、画面の初回ロードが非常に早い、との言い方を聞いたことがあるかもしれませんが、理由はこのslow startにあります。[こちらの記事](https://sirupsen.com/napkin/problem-15)によると、各サーバーのinitcwndが多少違うので、初回のリクエストで帰ってくるデータ量も違います。とは言え、TLS介在する場合は証明書のところが先に送られるので、この12KBルールが必ずしも適応できるわけではありません。その辺りの詳細は上記の記事で結構詳しく解説されているので、気になる方はぜひご覧ください。

![](https://storage.googleapis.com/zenn-user-upload/492dffa1bb41-20250131.png)

で、このslow startはHTTP2でどう解決されるかと言われると、直接的な対策がありませんが、今まで紹介したいくつかの新機能により間接的に緩和されている
- multiplexingによりTCP接続の数がすくなるなったので、TCP接続の初期コストが最小化できている
- HPACKによりヘッダーサイズが少なくなり、一度送れるデータ量が増える
- server pushによりリクエスト数自体を減らす

と考えられます。

#### HTTP2まとめ

HTTP2は2015年前後提出されてから今日にはTOP百万のウェブサイトには50%近く普及されており、TOP十万だと60%超えています([出典](https://w3techs.com/technologies/comparison/ce-http2,ce-http3) )。上記の話は徐々に当たり前になるかもしれません。

その違いをビジュアル化したのは[こちら](https://freecontent.manning.com/animation-http-1-1-vs-http-2-vs-http-2-with-push/) のアニメーションとなります。

  - head-of-line blocking in keep-alive
  - one connection per origin
  - HPACK header compression([text](https://blog.cloudflare.com/hpack-the-silent-killer-feature-of-http-2/) )
  - faster in small requests

### HTTP3/QUIC


- TCP bottle neck

HTTP2のところでHOLの問題をふれましたが、それはあくまでもHTTPレイヤーの話になります。HTTP1, 2ともにTCPをベースにしているので、実はTCPのレイヤーにも似たような問題が存在します。TCPを利用してパケットを送信しているのですが、TCPのパケットロス保証や順番保証の性質上、仮にどれかのパケットが受け取れなかった場合、再送が必要になります。再送が行われる時に継続のパケットが詰まってしまいます。HTTP2ではmultiplexingを行うため、場合によっては本来無関係なリクエストも巻き込まれてしまいます。これはTCPレイヤーのHOL問題になります（[ 参考記事 ](https://qiita.com/Jxck/items/0dbdee585db3e21639a8)）。

HTTP3/QUICの方はTCPからUDPに切り替えています。TCPは`connection-oriented`の性質を持っており、クライアントとサーバーの通信が始まる前に、まずはhandshakeを行って、接続を有効にする必要があります。これは、クライエントとサーバーの間に「パイプ」を張っているようなイメージで、パイプが詰まること（HOL問題）がありえるのです。

![](https://storage.googleapis.com/zenn-user-upload/90f1deff2bc8-20250217.png)

一方で、UDPは接続をまず作る必要がなく、データを指定のIPとポート番号と一緒に送っています。TCPのように最初の接続確率のステップがないため、パケットの順番は保証されないし、確実に届くことも限らない。とはいえ、UDPそのままだと通信の信頼性が問題になるので、QUICは何方かと言えば、UDPの軽量化を利用しつつ、自ら通信の信頼性（パケットロス保証、順番）関連の機能やcongestion-controlを実装しています（[参考](https://gosink.in/why-http-3-uses-udp-protocol-under-quic-instead-tcp/) ）。結果的に、TCPのHOL問題を回避しながらメリットも吸収しているプロトコルになります。

他にもメリットはいくつかあります。たとえば

- 自動で通信経路が変わった場合などによる、IPアドレスが変わっても通信を継続できる
  - TCPの接続は、送信先のIPとポート、送信元のIPとポート、IPヘッダのプロトコル、という5つの要素（five tupple）から構成されていて、どれかが変わったら接続は切ることになるが、QUICはコネクトションIDで識別しているのでここの制約がない。
- プロトコルの更新は早く提供できる
  - TCPの更新は基本OSレベルと紐付きされているので、OSの更新はそう頻繁に行われるものではないが、QUICはブラウザーの更新ができれば新機能が反映できる。
- TLSによる暗号化が前提になっている
 - 言葉通りTLSがないとQUICの通信ができない
 - TCP＋TLSの場合は、アプリケーションプロトコル（HTTPとか）を暗号化しますが、TCPの制御メッセージはしない。たとえばパケットを再送します、接続切ります、といった状態が観測できます。QUICではこれらの制御メッセージも暗号化されるのでより安全性が高いらしい。

詳細は[こちらの記事](https://gihyo.jp/admin/serial/01/http3/0002) に参考してください。

- HTTP3/QUIC
  - DNS over Dedicated QUIC Connection([text](https://www.ietf.org/archive/id/draft-ietf-dprive-dnsoquic-07.html) )

jkkk
### TLS/SSL

HTTP通信のデータはplane textになるので、目的地のサーバーにたどり着くまで、途中で誰にも確認することができる。TLSは暗号化技術を用いて、通信データが特定の条件しか見れないようにしています。

![TCP w/TLS](https://storage.googleapis.com/zenn-user-upload/14c379aad06e-20250203.png)


TLSはアプリケーションレイヤーとtransportレイヤーの間で暗号化を行うのですが、TCPと同じくtransportレイヤーのプロトコルとされています。

このレイヤーが入ると何が変わるかというと、今まで述べてきたTCP経由の接続確立にもう一つステップが増えることになります。

![](https://storage.googleapis.com/zenn-user-upload/338c2de9a871-20250303.png)

[TLS1.3の仕様書](https://datatracker.ietf.org/doc/html/rfc8446#section-2)によると、ハンドシェイクの流れは大まか、キー交換 -> サーバーパラメータ用意 -> 認証となっています。

  ```text
       Client                                           Server

Key  ^ ClientHello
Exch | + key_share*
     | + signature_algorithms*
     | + psk_key_exchange_modes*
     v + pre_shared_key*       -------->
                                                  ServerHello  ^ Key
                                                 + key_share*  | Exch
                                            + pre_shared_key*  v
                                        {EncryptedExtensions}  ^  Server
                                        {CertificateRequest*}  v  Params
                                               {Certificate*}  ^
                                         {CertificateVerify*}  | Auth
                                                   {Finished}  v
                               <--------  [Application Data*]
     ^ {Certificate*}
Auth | {CertificateVerify*}
     v {Finished}              -------->
       [Application Data]      <------->  [Application Data]

              +  Indicates noteworthy extensions sent in the
                 previously noted message.

              *  Indicates optional or situation-dependent
                 messages/extensions that are not always sent.

              {} Indicates messages protected using keys
                 derived from a [sender]_handshake_traffic_secret.

              [] Indicates messages protected using keys
                 derived from [sender]_application_traffic_secret_N.

               Figure 1: Message Flow for Full TLS Handshake
  ```

- キー交換
  - この段階の目的は、クライエント側がサポートしている暗語化のアルゴリズム、キー交換のアルゴリズムなどの情報を含めた「サイファーセット」をサーバーに送り、サーバー側が適切に選んだ上で、暗号化通信のやり方を交渉する部分となっている
  - `pre_shared_key`は、初回の握手完了後に、クライエント側で保持することによって、新しい握手のステップを全て踏まなくてもTLSの暗号化ステートを確保できる、いわば`session resumption`に必要なものとなる。
- サーバーパラメータ用意
  - この段階の目的は、クライエント側から受け取ったサイファーセットから適切なものを選んで、クライエント側に今の接続セッションに使われる暗号化通信の共有キー（shared key）を用意ことになる
  - 共有キーは、クライエント側のランダムデータ（client random）とサーバー側のランダムデータ（server random）から作られるため、毎回の握手で異なる
- 認証
  - この段階の目的は、証明書情報の確認をした上で握手を完了させ、暗号化通信を開始させることになる
  - 証明書ベースの認証になるため、サーバー側は今の通信でリクエストされているURLのドメインに発行された証明書の情報を送り、正しいサーバーだと証明する
  - サーバー側も`CertificateRequest`を送ることによって、クライエント側の``

TLS1.3(Diffie-Hellman)をベースに述べると以下となります([TLS1.2DH, RSAの流れは多少異なる](https://blog.cloudflare.com/rfc-8446-aka-tls-1-3/) )。

- step0 TCP handshakeで接続を確立し、TLS Handshakeが進められる
- step1) ClientHello クライエント側からclient helloを以下の情報と一緒に送る
  - client public key
  - 利用可能なcipher suite(e.g. `AES-256-GCM`)
  - ランダムな文字列（`client_random`）を送る
- step2) ServerHelloでは上記のリクエストを受け取った上で、いくつかのものをクライエント側に返す
  - 選んだcipher suite
  - ランダムな文字列（`server_random`）
  - server public key
  - サーバー側の証明書をprivate keyでサインする
  - `Finished`のメッセージ
- c) クライエント側でレスポンスのチェック
  - まずは証明書の確認し、サーバーの身分確認となる
  - `Finished`のメッセージをチェック
  - 受けとったpublic keyを使ってclient randomを暗号化して返す -> これはいわばpre-master key
- d) サーバー側は
  - client random, server random, pre-master keyを使って自身のprivate keyを使ってclientを復号化する
  - public keyは他のエンドユーザーも取得可能なため、本当に同じクライエントからのリクエストを判別するために、このマスターシークレットを会話双方しか共有されない意図で運用されている

[ TLS1.3キャプチャ ](https://zenn.dev/arailly/books/41061020f0cfaa)

[coverage](https://w3techs.com/technologies/comparison/ce-http2,ce-http3)

optimization
- connection counts
- file size
- compression


## IP and Routing


- IGP(Interior Gateway protocol), EGP
- BGP
 - https://www.cloudflare.com/learning/security/glossary/what-is-bgp/


---

HOLについて参考になった記事: https://qiita.com/Jxck/items/0dbdee585db3e21639a8
server push: https://blog.redbox.ne.jp/http2-server-push-cdn.html
