# Real World HTTP 読書会 第4回

- https://daraz-tek.connpass.com/event/64472/
- 2017/09/10(日) 10:00

## 進行の説明など

- 略。前回と同様

## 第9章ふりかえり

- WebSocket(server)のスケールは結局どうやるんだろう
- goの select~caseの書式は・・・慣れれる気がしない(´д`)
- `case <-XXX:` ってどういう意味や
- `case <-XXX():` との違い
- 具体的には
  ```
  case <-ctx.Done(): //これと
  case <-events: // これ
  ```
- selectはチャネル処理専用なのか

## 第10章ふりかえり

- http2 対応としてはおまじないを加えるだけ。。。というのは罠でサンプルがかんたんだからそう見えてるだけ？
- websocket, server-sent events とかスケール考えると難しいよね問題
- nginx で websocket を捌くしくみがあるとかないとか
- http://www.publickey1.jp/blog/17/nginx_unit.html
- http://www.publickey1.jp/blog/15/nginxhttp2nginx_open_source_195.html
- nginxの想定する同時接続数って幾つくらいなんだろう  
  Apache/forkが10~20
  Apache/threadが100~200
くらいの感覚だけど
- `Content-Security-Policy` 知らんかった
- inlineのstyleでXSS、ってのが判らんなぁ。styleにjs書けるっけ
    - 昔 IE の css でごにょごにょ計算できた気が
- `Content-Security-Policy` 昨今の js で html をごにょごにょするのと相性悪そう
    - react とか vue とか
    - キツくすると webpackも動かなくなる予感
    - 10.3.4 に書いてあった
      - うい。ページめくるとやっぱりねー的展開
        - それな
- `upgrade-insecure-requests` で無理やり全部 https でリクエストするようにできる、ふむ
- hsts ( の申請受け入れ機関 ) に金の匂いを感じる (edited)
- ガラケーの端末識別番号とかクソ懐かしいわけで
- googleがhttpを根絶しようとする気持ちがわからんではない感
- セッショントークンのURL埋め込み、今考えるととてもアレなアイデア
- cookie使えない時点でPOSTかURLしか情報を載せる手段が無い辛み
- ログイン前後でセッションID振り直しが超重要だった
- ETagでユーザー識別っておもろいな
- サイト毎にキャッシュが分かれているってことは、CDNを使ったJSライブラリもキャッシュの恩恵にあずかれないってことか。 > Safari


## 第11章ふりかえり

- 「マッシュアップ」10年前かーｗ
- やはり原理主義者と現実の実装者は相容れない面があるなw > REST-ish
- `Accept` じゃhttp-serverでアプリサーバーをdispatchできんじゃん（面倒やん）
- 表中、PATCH メソッドはべき等に○がついてないのは僕の理解と違うかも
- 言葉通りに「差分のよる」と考えると、
例えば gsub(/FROM/, "TO") のような PATCHメソッドを作るとべき等性無い・・かも？
（そんなん作るのか、という事はさておき
- `application/problem+json` という content type が定義されている
    - なにその専用 content-type w
    - JSONの構造もある程度規定してるなら判るが・・・
    - 決まってるのか・・・？ (edited)
- https://www.eisbahn.jp/yoichiro/2017/01/rfc_7807.html
```Members of a Problem Details Object

問題詳細オブジェクトは、以下のメンバーを持つことができます:

"type" (string) - 問題タイプを示すURI参照 RFC3986 です。参照先のデータが得られたとき、人間が読むことができるドキュメントを問題種別から提供することをこの仕様は勧めます（例: HTML W3C.REC-html5-20141028 の使用）。このメンバーがなかったときは、その値は"about:blank"と見なされます。
"title" (string) - 問題タイプに関する人間が読むことができる短いサマリーです。ローカライズの目的以外で、問題の発生の度に変更すべきではありません（例: 積極的なコンテンツネゴシエーションの利用、RFC7231, Section 3.4 を参照）。
"status" (number) - この問題の発生のための、オリジンサーバによって生成された HTTP ステータスコード（RFC7231, Section 6）。
"detail" (string) - この問題の発生を示す人間が読むことができる説明文。
"instance" (string) - 特定の問題の発生を示すURI参照。参照先のデータを取得した際には、更なる情報を得られる可能性があります。
```
- なおAppendixはJSONパースの話だった模様
- HATEOASにSOAP/WSDLと同じ臭いを感じる

----

## ふりかえりのふりかえり

- してない。すぅ～と済んだ
- 次はエヴァンス本でテンサョンあげていきましょう