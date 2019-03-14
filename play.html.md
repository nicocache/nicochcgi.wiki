[play.html](https://github.com/nicocache/nicochcgi/blob/master/nicoch/play.html)だけでもニコニコ動画のビュワーとして機能します。  
自前のニコニコ動画キャッシュサーバーを作る際など是非ともご利用ください。

# 機能一覧
* HTML 5 Video / Canvasを利用。
* ニコニコ動画基準のコメント表示
  * ニコニコ動画のコメントXMLファイルを読み込みコメントを表示します。
  * 完全な互換性は追及していませんが、コメントアートの再現は一定程度可能です。
* [ショートカットキー](%E3%82%B7%E3%83%A7%E3%83%BC%E3%83%88%E3%82%AB%E3%83%83%E3%83%88%E3%82%AD%E3%83%BC%E4%B8%80%E8%A6%A7)対応
* 全画面表示/画面サイズ切り替え
* PC/スマートフォン両者に対応したデザイン
* タッチ操作による直観的なシーク
* ブラウザの標準ビデオコントローラーを活用
  * 将来の機能拡張にも追従できます。
  * 環境に合わせた最適なUIが期待できます。
* postMessageによるメッセージ通信
  * iframe埋め込みでも自然に利用できます。
* 右クリックメニューによるコメントのコピー/検索
* 外部CSS/JS無しでポータブル
  * ただし動画やコメント取得はサーバー側のCGIを利用しています。
* jQuery等外部JavaScriptライブラリ未使用
  * 最新JavaScriptの標準機能しか使っていないので、長期的に安定した動作が期待できます。

# 利用方法
play.htmlを取得後、以下を参考に``SetVideoLocation()``を書き換えてください。

```
      function SetVideoLocation(){
        var id = "ニコニコ動画でのID";//IDがない場合空白にしてください。
        CommentSource="コメントのアドレス";//コメントプロキシ設定
        SetVideoSource("動画アドレス");//動画のアドレス

        return id;
      }
```

コメントプロキシや動画はニコニコ動画のXMLを返すならば静的リソースで構いません。  
URLのハッシュを利用して指定する方法などが手軽でおすすめです。

iframeで埋め込む場合はフルスクリーンを許可する事をお勧めします。
```
<iframe id="player" allow="fullscreen"></iframe>
```
またmessageを監視する事で連携できます。  
例えば、動画サイズ変更等にも対応できるのでシームレスな体験が期待できます。
```
window.addEventListener("message", function(e){
  if(e.origin != self.origin) return;
  if(e.data.message=="movie_ended"){
    // 動画再生完了時の処理
  }else if(e.data.message=="request_size"){
    // play.htmlのサイズ変更要求時の処理
    let v=document.getElementById("player");
    v.style.width=e.data.width+"px";
    v.style.height=e.data.height+"px";
  }else if(e.data.message=="comment_updated"){
    // コメント取得完了時の処理
    // e.data.comment : コメント更新結果
  }else if(e.data.message=="hash_changed"){
    // play.htmlのコメント取得時の処理
    // e.data.channel_id : 更新後のチャンネルID
    // e.data.video_id : 更新後の動画ID
  }
}, false);
```
# ライセンス
ライセンスはMITライセンスです。