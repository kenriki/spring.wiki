
# リンク集

[動的に作成した要素にCSSを反映させるにはどうすればよいか](https://teratail.com/questions/44017)

# サンプル集

> {1}  
カウント処理
```sample.html
<div id="hoge"></div>
```

```sample.js
var app = app || {
    time: 0,
    count: 0,
    hoge: document.getElementById("hoge"),
    load: function(){
       var self = this;
       self.count++;
       hoge.innerHTML = self.count;
    },
    tickSecGo: function(){
       var self = this;
       self.time = setInterval(function(){
          self.load(); 
       },1000);
    },
};

window.onload =  app.tickSecGo();

```
[https://jsbin.com/yoberiyoja/edit?js,output](https://jsbin.com/yoberiyoja/edit?js,output)

> {2}   
Ajaxは「Asynchronous JavaScript and XML」の略  
簡単に言うとJavaScriptでサーバー側と非同期通信を行うための技術になります。JavaScriptには、サーバーと非同期で通信するために「XMLHttpRequest()」というAPIが提供されています。

```vim
var xhr = new XMLHttpRequest();
```

> インスタンス「xhr」を使って、「どのサーバーに？」「どんな方法で？」「いつデータを取得するか？」を決めます。

```vim
xhr.open('GET', 'http://sample.com/test.json');

xhr.send();
 
// コールバック関数はonreadystatechangedプロパティで設定
xhr.onreadystatechange = function() {
  var result = document.getElementById('result');
  if (xhr.readyState == 4) { // 通信の完了時
    if (xhr.status == 200) { // 通信の成功時
      result.innerHTML = xhr.responseText;
    }
  }else{
    result.innerHTML = "通信中...";
  }
}

```
> ↓jquery を使った例

```vim
$.ajax({
    type: "get",
    url: "test.json",
    data: {name: 'chara'},
    dataType: "json",
 
    //通信状態に問題がないかどうか
    success: function(data) {
 
        //データ取得処理を書く
 
    },
    //通信エラーになった場合の処理
    error: function(err) {
 
        //エラー処理を書く
 
    }
});

```
[https://jsfiddle.net/GRMule/WQXXT/](
https://jsfiddle.net/GRMule/WQXXT/)










