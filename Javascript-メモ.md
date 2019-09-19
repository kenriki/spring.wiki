
# リンク集

[動的に作成した要素にCSSを反映させるにはどうすればよいか](https://teratail.com/questions/44017)

# サンプル集

> {1}  
カウント処理
```sample.html
<form>
  <select name="select" onchange="app.changeSpeed(this);">
    <option value="100">100</option>
    <option value="500">500</option>
    <option selected value="1000">1000</option>
    <option value="5000">5000</option>
    <option value="10000">10000</option>
  </select>
  <input type="button"  value="stop" onclick="app.stop();">
  <input type="button" id="id_start" disabled="disabled" value="start" onclick="app.tickSecGo();app.start();">
</form>
<div id="hoge"></div>
```

```style.css
select {
   margin : 20px;
   width: 150px;
}

div[id="hoge"] {
   margin : 20px;
   font-size: 33px;
}

input[type="button"]{
   width: 75px;
}

body{
  background : #ccc;
}
```

```sample.js
var app = app || {
    time: 0,
    count: 0,
    speed: 1000,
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
       },self.speed);
    },
    changeSpeed: function(obj){
      var self = this;
      var idx = obj.selectedIndex;
      var value = obj.options[idx].value; // 値

      self.speed = value;
      // alert(self.speed);
      
      document.getElementById("id_end").disabled = true;
      
    },
    stop: function(){
      var self = this;
      document.getElementById("id_start").disabled = false;
      clearInterval(self.time);
    },
    start: function(){
      document.getElementById("id_start").disabled = true;
    }
};

window.onload =  app.tickSecGo();

```
[https://jsbin.com/norewepewo/edit?output](https://jsbin.com/norewepewo/edit?output)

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

> ↓進行状態のサンプル

```vim
$.ajax({
    xhr: function() {
        var xhr = new window.XMLHttpRequest();
        xhr.upload.addEventListener("progress", function(evt) {
            if (evt.lengthComputable) {
                var percentComplete = evt.loaded / evt.total;
                //Do something with upload progress here
            }
       }, false);

       xhr.addEventListener("progress", function(evt) {
           if (evt.lengthComputable) {
               var percentComplete = evt.loaded / evt.total;
               //Do something with download progress
           }
       }, false);

       return xhr;
    },
    type: 'POST',
    url: "/",
    data: {},
    success: function(data){
        //Do something on success
    }
});

```










