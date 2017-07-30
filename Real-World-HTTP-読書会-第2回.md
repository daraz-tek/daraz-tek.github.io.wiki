# Real World HTTP 読書会 第2回

- https://daraz-tek.connpass.com/event/62105/
- 2017/07/23(日) 10:00

## 進行の説明など

- 略。前回と同様

## 第3章ふりかえり

- Go 、規約がディフェンシブなぐぐるさんが作ったのがよくわかる
- Goデビューを果たした
- (　´_ゝ｀)ﾌｰﾝって感じだった
- よし go を勉強をしよう
- url.values の中カッコなんやねん現象
- 寄り道して、 Tour of Go やってみようか
- https://go-tour-jp.appspot.com/
- 冗長だなぁと思ってしまう（こなみかん
- オリジナル: https://tour.golang.org/

## 第4章ふりかえり

- TLS気になった
- TLS 意外と普通のイメージ
- 意外と普通の技術者でも脆弱性は見つけられる希ガス
- 同時接続数をプロトコルで決めてたのね (1.0 => 4, 1.1 => 2)
- nginx のキープアライブ長ぇ
- SSLはオワコン
- `fciv.exe` なかった(´・ω・｀)
- 共通鍵暗号のビット、 256ビットで量子コンピュータからの攻撃に対する耐性
- `OPTIONS` , `TRACE` , `CONNECT` 不遇メソッド三銃士
- continue , chunk とか Web フレームワークで実装は厳しいよねぇ

## 第5章ふりかえり

- `Content-Disposition:` の `filename*=utf8'' ファイル名` に闇を感じる (edited)
- comet とかまだあるんかな?
- SOAP: しんぷるおぶじぇくとｗｗｗｗ
- SOAP, WSDL つらかった話がよくわかる
- JSON-RPC を見ると今の REST の課題が浮かび上がってくる
- みんな大好きだった WebDAV
    - drivee という WebDAV サービスにお世話になっていた。2017年8月にサービス終えるというタイムリー
- git における https って、 webdav だったのね
- SAML 認証で G Suite にシングルサインオンができるとな
- OAuth の Resource Owner Passowrd Credentials Grant じゃないとダメな理由ってなんだ?
    - iPhoneにアカウント登録する（＝iPhoneにログインさせておく）ことで、OAuthのログインをiPhoneに任せてSSOしたいとき・・・じゃないかな
- WebDAVに分割アップロードの仕様が無い疑惑
- oauth は認可の仕組みなので identify したいだけなら openid 使えって風潮があったけど最近はどんな風ふいてるんだろ
- WebDAV、ファイル共有プロトコルとしては非常にできが悪いので死滅した印象。とりあえずOneDriveも隠しAPIでWebDAVアクセス可能 (edited)
- 俺の今の仕事は統合認証なのでOpenID Connectなんかは勉強する必要があるがやる気なし
- gitのHTTPはリポジトリをWbDAVでみえるようにしただけなんじゃねえの？
- 「Web上でファイル群を扱う」という点で再発明する必要がないならWebDAVでいいじゃん感はある。
- comet 自前?
- ~~その他いろいろ cencered~~
```残り
 6章: 24
 7章: 36
 8章: 28
 9章: 18
10章: 26
11章: 22
```

## ふりかえりのふりかえり

- してなかった忘れてた。次はちゃんとやろう
