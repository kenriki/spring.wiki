# WebComponentsのメリット
> ブラウザ上で動作する  
> 動作しないブラウザもある  
> モダンブラウザであれば基本的に動くと思って良いが、プロダクトへの適用はまだ早い感があるかもしれない  
> ツールやライブラリ、フレームワークに依存しない  
> Web標準技術のため、流行り廃りではない。またライブラリやフレームワーク（サードパーティ）に影響されない  
> 既存技術と競合しない  
> ReactやVueと言ったUIライブラリと共存可能  

[https://qiita.com/s-yoshida/items/056c23b1dc25e0ac7555](https://qiita.com/s-yoshida/items/056c23b1dc25e0ac7555)

## 一例
### Shadow DOM
> JavaScriptフレームワークでは決して実現できないカプセル化を、ブラウザの実装機能として提供してくれます。  

> DOMをカプセル化するとはどういうことでしょうか。先ほど書いたカプセル化の説明を少し書き換えてみましょう。

> 「あるHTML要素の中身に直接アクセスすることはできず、中身の詳細を覗くこともできず、HTML要素を実装した人の用意した方法でしかその中身にアクセスできない仕組み」となります。

> なんとなく想像できるでしょうか。具体的な状態としては、Webページ側のCSSルールは適用されず、JavaScriptからDOMを通じてアクセスすることもできず、Webインスペクタを使って要素内を調べることもできない、ということです。

[https://app.codegrid.net/entry/shadow-dom-concepts](https://app.codegrid.net/entry/shadow-dom-concepts)

[https://www.html5rocks.com/ja/tutorials/webcomponents/shadowdom-201/](https://www.html5rocks.com/ja/tutorials/webcomponents/shadowdom-201/)

# 開発用リンク集

[動的に作成した要素にCSSを反映させるにはどうすればよいか](https://teratail.com/questions/44017)

# 開発用サンプル集

## {1}  
> カウント処理  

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

## {1.1} カウント処理 別パターン
```script.js
var testModule = (function(){
    var counter = 0 ;
    return { 
        incrementCounter : function () { 
            return ++ counter; 
        }, 
        resetCounter : function () { 
            console . log ( "counter value prior to reset: " + counter ); 
            counter = 0; 
        } 
    }; 
})();

// Increment our counter 
testModule.incrementCounter(); 

// Check the counter value and reset 
// Outputs: 1 
testModule.resetCounter();

```
```bash
"counter value prior to reset: 1"
```

[https://jsbin.com/hefalenike/edit?console](https://jsbin.com/hefalenike/edit?console)


## {2}   
> Ajaxは「Asynchronous JavaScript and XML」の略  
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

## {3}  Spring bootで作ったAPIをフロント側のフレームワークVue.jsのdata に乗せるときの例  

> Vue.js とは  

> Vue.js、またはVueは、Webアプリケーションにおけるユーザーインターフェイスを構築するための、オープンソースのJavaScriptフレームワークである。他のJavaScriptライブラリを使用するプロジェクトへの導入において、容易になるように設計されている

[https://jp.vuejs.org/index.html](https://jp.vuejs.org/index.html)

> 基本の new Vue(), v-model, v-on について

```sample.html
<html>
<script src='https://cdnjs.cloudflare.com/ajax/libs/vue/2.5.22/vue.min.js'></script><!-- 2019-01-25 https://cdnjs.com/libraries/vue -->
<body>

<div id="vue_example"></div>

<script>
var vue_example = new Vue({
  el: '#vue_example',

  template: `<div>
    <p>{{ message }}</p>
    <input v-model="message" />
    <button v-on:click="reverse()">Reverse</button>
    </div>`,

  data: {
    message: 'Hello Vue.js!',
  },

  methods: {
    reverse: function () {
      this.message = this.message.split('').reverse().join('')
    },
  },
})
</script>
</body>
</html>

```

[https://codepen.io/yamazaki3104/pen/MZNXoK](https://codepen.io/yamazaki3104/pen/MZNXoK)

> v-for を使って配列を表示サンプル  

```sample.html
<html>
<script src='https://cdnjs.cloudflare.com/ajax/libs/vue/2.5.22/vue.min.js'></script><!-- 2019-01-21 https://cdnjs.com/libraries/vue -->
<body>

<div id="vue_example"></div>

<script>
var vue_example = new Vue({
  el: '#vue_example',

  template: `<div>
    <ol><li v-for="(it,idx) in items">
    {{ it }} <button v-on:click="del_item( idx )"> x </button>
    </li></ol>
    <input v-model="item" />
    <button v-on:click="add_item()">Add Item</button>
    </div>`,

  data: {
    items: [ 'aaa', 'bbb', 'ccc', ],
    item: 'Hello Vue.js!',
  },

  methods: {
    add_item: function () { this.items.push( this.item ) },
    del_item: function ( _idx ) { this.items.splice( _idx, 1 ) }
  }
})

</script>
</body>
</html>

```
[https://codepen.io/yamazaki3104/pen/zygLpL](https://codepen.io/yamazaki3104/pen/zygLpL)


> 参考リンク

[https://qiita.com/yamazaki3104/items/c793d77a19f104c2a63e](https://qiita.com/yamazaki3104/items/c793d77a19f104c2a63e)

## {4} spring とangular-cli

> Angular2を手軽に始められるangular-cliからUIフレームワークをいれるまで  

[https://qiita.com/hatappi/items/94d6f2746f853e67ce58](
https://qiita.com/hatappi/items/94d6f2746f853e67ce58)

> AngularとSpring Bootで商品一覧画面を作ってみる

[https://poppingcarp.com/angular_spring-boot_item_list_display/](https://poppingcarp.com/angular_spring-boot_item_list_display/)


> Angular2のファイルをSpring Bootのプロジェクトファイルと統合する  

[https://qiita.com/shin_hayata/items/c01b7966ac0387a4dd23](https://qiita.com/shin_hayata/items/c01b7966ac0387a4dd23)

## {5}  API返却結果によってメニューを変える

```index.html
<body>
  <div id="id_header_div" class="style-bg">
    <h1>タイトル</h1>
  </div>
  <div id="id_content_div" class="style-bg">
    <ul id="id_menu">
    </ul>
    <div id="id_area" class="style-area"></div>
  </div>
  <div id="id_footer_div" class="style-bg">
  </div>
</body>
```

```style.css
body {
  background: rgb(122,122,122);;
}

ul li {
  list-style-type: none;
  border-right: 1px solid #ccc;
  float: left;
  margin: 3px;
  padding: 7px;
  box-shadow: 8px 8px 0px 0px　rgba(0,0,0,0.6) inset;
  background: rgb(200,200,200);
  color: #fff;
}

ul li:hover {
  transition: 0.3s;
  list-style-type: none;
  border-right: 1px solid #ccc;
  float: left;
  margin: 3px;
  padding: 7px;
  border-radius: 8px;
  text-decoration: underline;
  background: rgba(45,255,100,0.8);
  color: #fff;
  cursor:pointer;
}

a:link {
  color: #fff;
  text-decoration: none;
}

.style-menu{
  margin: 5px;
}

#id_menu {
  margin: 20px 10px 10px 10px;
}

.style-area {
  width: 100%;
  height:100%;
  padding:30px 15px;
  clear: both;
  background: rgba(230,230,230,0.34);
  border-radius: 8px;
}

#id_header_div {
  background: rgb(12,152,122);
  color: #fff;
}

#id_footer_div {
  background: rgb(122,122,122);
}
```

```script.js
var app = app || {
  data: {
     "test1":{
         id:"id_hoge1",
         class:"style-menu",
         url: "#",
         name: "hoge1",
     },
    "test2":{
         id:"id_hoge2",
         class:"style-menu",
         url: "#",
         name: "hoge2",
     },
    "test3":{
         id:"id_hoge3",
         class:"style-menu",
         url: "#",
         name: "hoge3",
     },
    "test4":{
         id:"id_hoge4",
         class:"style-menu",
         url: "#",
         name: "hoge4",
     },
    "test5":{
         id:"id_hoge5",
         class:"style-menu",
         url: "#",
         name: "hoge5",
     },
    "test6":{
         id:"id_hoge6",
         class:"style-menu",
         url: "#",
         name: "hoge6",
     },
    "test7":{
         id:"id_hoge7",
         class:"style-menu",
         url: "#",
         name: "hoge7",
     },
    "test8":{
         id:"id_hoge8",
         class:"style-menu",
         url: "#",
         name: "hoge8",
     },
    "test9":{
         id:"id_hoge9",
         class:"style-menu",
         url: "#",
         name: "hoge9",
     },
  },
  init : function(){
    var self = this;
    var html_menu = "";
    var obj = self.data;
    Object.keys(obj).forEach(function (key) {
      //console.log("キー : " + key + ", 値 : " + obj[key]);
      html_menu += "<li><a href="+obj[key]['url']+
        " id="+obj[key]['id']+" class="+obj[key]['class']+">"+
      obj[key]['name']+"</a></li>";
    });
    
    
    document.getElementById("id_menu").innerHTML = html_menu;
  },
  
};


window.addEventListener('load', function() {
  app.init();
  
  var obj = app.data;
  
  Object.keys(obj).forEach(function (key) {
      
      document.getElementById(obj[key]['id'])
        .addEventListener('click', function() {
          //alert(obj[key]['name']);
          document.getElementById("id_area").innerHTML = obj[key]['name'];
        });
  });
  
  
});

```
[https://jsbin.com/yumesiheci/edit?output](https://jsbin.com/yumesiheci/edit?output)

## {6} createElement で動的DOM作成  

```script.js
var app = app || {
  init : function(){
     var self = this;
     
     self.createTag("h1","タイトル");
    
     self.createTag("h2","サブタイトル");
    
     self.createTag("div","Hi there and greetings!","color:red","id_text01");
    
     self.createTag("div","sample","font-size:15pt;");
  },
  createTag: function(tag,val,style,id){
     // 新しい div 要素を作成します 
     var newDiv = document.createElement(tag); 
     // いくつかの内容を与えます 
     var newContent = document.createTextNode(val); 
     // テキストノードを新規作成した div に追加します
     newDiv.appendChild(newContent);
    
     if(style !== undefined){
       newDiv.style = style;
     }
    
     if(id !== undefined){
       newDiv.id = id;
     }
    
     // DOM に新しく作られた要素とその内容を追加します 
     var currentDiv = document.getElementById("div1"); 
     document.body.insertBefore(newDiv, currentDiv); 

  }

};

window.addEventListener('load',function(){
  app.init();
});

```
[https://jsbin.com/vitaxituge/edit?js,output](https://jsbin.com/vitaxituge/edit?js,output)

## {7} PC、スマホ振り分け、デバイス対応

```script.js

function sphone_getUserAgent(){
	
	var sphone_flg	= 0;
	if(navigator.userAgent.indexOf("iPhone") != -1){
		sphone_flg = 1;
		sphone_kind = 1;
	}else if(navigator.userAgent.indexOf("iPod") != -1){
		sphone_flg = 1;
		sphone_kind = 2;
	}else if(navigator.userAgent.indexOf("Android") != -1){
		sphone_flg = sphone_Distinct("Mobile",sphone_Android_EXP_List);
		sphone_kind = (sphone_flg == 0) ? 4 : 3;
	}else{
		sphone_flg = 0;
		sphone_kind = 0;
	}

	return sphone_flg;

}

function sphone_Distinct(regstr , sphoneList){

	var reg_flg = 0;

	if(navigator.userAgent.indexOf(regstr) != -1){
		reg_flg = 1;
	}else{
		var cnt = sphoneList.length;
		for(var i = 0; i < cnt; i++){
			if(navigator.userAgent.indexOf(sphoneList[i]) != -1){
				reg_flg = 1;
				break;
			}
		}
	}
	
	return reg_flg;
}

window.addEventListener('load',function(){

var sphone_mode_param = "sphone_mode=pc";
var sphone_flg = sphone_getUserAgent();
var sphone_kind;
var sphone_Android_EXP_List = new Array(
	"HTCX06HT"
);

if(sphone_flg){
	par = location.href.split("?");
	par[1] = par[1].replace(/&*(sphone_mode=pc|device_mode=pc)/g, "");
	par[1] = par[1].replace(/^&/g, "");
	if(par[1]){
		par[1] = "sphone/?" + par[1];
	}else{
		par[1] = "sphone/";
	}
	document.write("<div id=\"toSmartPhoneSite\"><a href=\"" + par[1] + "\" target=\"_top\">スマートフォンサイトはこちら</a></div>");
}
});

```
## {8} 
> cssファイル 自動生成

```script.js

//CSS
var cssImport=document.createElement("link");
cssImport.rel="stylesheet";
cssImport.type="text\/css";
cssImport.href="/Top09/common/css/pc2smartphone.css";
document.getElementsByTagName("head")[0].appendChild(cssImport);
```

## {9}
> {7}の続き  

```script.js
sphone_pc2sphone();

function sphone_pc2sphone(){

	var sphone_param = null;
	var sphone_params = window.top.location.search.substr(1).split("&");
	for (var i=0; i<sphone_params.length; i++){
		var pos = sphone_params[i].indexOf('=');

		if (pos > 0){
			var key = sphone_params[i].substring(0,pos+1);
			var val = sphone_params[i].substring(pos+1);
			
			var str = key + val;
			if (str == "sphone_mode=pc" || str == "device_mode=pc") sphone_param = str;

		}
	}

	if(sphone_flg == 1){
		if(sphone_param == null){
			par = location.href.split("?");
			if(par[1]){
				window.top.location.href = "sphone/?"+par[1];
			}else{
				window.top.location.href = "sphone/";
			}
			location.target="_top";
			//location.href="sphone/";
		}
	}
	
	return;
	
}

```
## {8} Chart.js サンプル  Line

```index.html
<canvas id="myChart"></canvas>
<form>
  <div>
    <select id="id_select_1">
      <option value="data1">data1</option>
      <option value="data2">data2</option>
      <option value="data3">data3</option>
      <option value="data4">data4</option>
      <option value="data5">data5</option>
    </select>
  </div>
  <div>
    <input type="button" value="再描画" onclick="drawSet(document.getElementById('id_select_1').value);">
  </div>
</form>
<script src="https://code.jquery.com/jquery-3.1.0.js"></script>
<script src="https://cdn.jsdelivr.net/npm/chart.js@2.8.0"></script>

```

```script.js

var app = app || {
   chart: '',
   init:function(){
      var self = this;
      var ctx = document.getElementById('myChart').getContext('2d');
      self.chart = new Chart(ctx, {
        // 作成したいチャートタイプ
        type: 'line',
  
        // データセットの情報
        data: {
            labels: [
                     "January", 
                     "February", 
                     "March", 
                     "April",
                     "May", 
                     "June",
                     "July",
                     "August",
                     "September",
                     "October",
                     "November",
                     "December"
            ],
            datasets: [{
                label: "My First dataset",
                backgroundColor: 'rgb(255, 99, 132)',
                borderColor: 'rgb(255, 99, 132)',
                data: self.setData,
            }]
        },

        // 設定オプションはここに
        options: {}
      });
  },
  setData : [0, 10, 5, 2, 20, 30, 45, 5, 2, 20, 30, 45],
};

// 再描画ボタン押下
function drawSet(data){
  app.chart.destroy();
  
  if(data === "data1"){
    app.setData = [0, 10, 5, 2, 20, 30, 45, 5, 2, 20, 30, 45];
  }
  else if(data === "data2"){
    app.setData = [0, 0, 5, 2, 20, 30, 45, 5, 2, 20, 30, 45];
  }
  else if(data === "data3"){
    app.setData = [0, 30, 5, 2, 20, 30, 45, 5, 2, 20, 30, 45];
  }
  else if(data === "data4"){
    app.setData = [0, 40, 5, 2, 20, 30, 45, 5, 2, 20, 30, 45];
  }
  else {
    app.setData = [0, 10, 15, 2, 20, 30, 45, 5, 2, 20, 30, 45];
  }
  
  app.init();
  
}

window.addEventListener('load',function(){
   app.init();
});
```
[https://jsbin.com/yeyajukaci/edit?js,output](https://jsbin.com/yeyajukaci/edit?js,output)

## {9} Chart.js Bubble
[参考1](https://www.it-swarm.net/ja/javascript/chartjs%E6%A3%92%E3%82%B0%E3%83%A9%E3%83%95%E3%82%92%E7%A0%B4%E6%A3%84%E3%81%97%E3%81%A6%E3%80%81%E5%90%8C%E3%81%98ltcanvasgt%E5%86%85%E3%81%AE%E4%BB%96%E3%81%AE%E3%82%B0%E3%83%A9%E3%83%95%E3%82%92%E5%86%8D%E6%8F%8F%E7%94%BB%E3%81%97%E3%81%BE%E3%81%99/827847683/#0)
```index.html
<canvas id="myChart"></canvas>
<form>
  <div>
    <select id="id_select_1">
      <option value="data1">data1</option>
      <option value="data2">data2</option>
      <option value="data3">data3</option>
      <option value="data4">data4</option>
      <option value="data5">data5</option>
    </select>
  </div>
  <div>
    <input type="button" value="再描画" onclick="drawSet(document.getElementById('id_select_1').value);">
  </div>
  <div>
    <input type="button" value="選択されたデータを消す" onclick="clearCanvas(document.getElementById('id_select_1').value);">
  
  </div>
  
</form>
<script src="https://code.jquery.com/jquery-3.1.0.js"></script>
<script src="https://cdn.jsdelivr.net/npm/chart.js@2.8.0"></script>

```

``` script.js

var app = app || {
   chart: '',
   init:function(){
      var self = this;
      var ctx = document.getElementById('myChart').getContext('2d');
      self.chart = new Chart(ctx, {
        // 作成したいチャートタイプ
        type: 'bubble',
  
        // データセットの情報
        data: {

            datasets: [
            {
               // データ(1個目)
               data: [self.setData1 ,],
               // 色（1個目）
               backgroundColor:[ "rgb(141,63,223)" ],
               // ラベル
               label: ["test1"] 
            },
            {
                // データ(2個目)
                data: [self.setData2 ,],
                // 色（2個目）
                backgroundColor:[ "rgb(141,29,73)"],
                // ラベル（2個目）
                label: ["test2"]  
            },
            {
                // データ(3個目)
                data: [self.setData3 ,],
                // 色（3個目）
                backgroundColor:["rgb(16,20,73)"],
                // ラベル（3個目）
                label: ["test3"]  
            },
            {
                // データ(4個目)
                data: [self.setData4 ,],
                // 色（4個目）
                backgroundColor:["rgb(136,120,3)"],
                // ラベル（4個目）
                label: ["test4"]  
            },
            {
                // データ(5個目)
                data: [self.setData5 ,],
                // 色（5個目）
                backgroundColor:["rgb(16,230,73)"],
                // ラベル（5個目）
                label: ["test5"]  
            }
        ]
        },

        // 設定オプションはここに
        options: {
          // タイトル
          title: {
            display: true,
            text: 'バブルチャートテスト'
          },
          // スケール
          scales: {
              // x軸
              xAxes: [{
                  ticks: {max: 50, min: 0,stepSize: 10}
              }],
              // x軸
              yAxes: [{
                  ticks: {max: 50,min: 0,stepSize: 10}
              }]
          },
          // tooltip
          tooltips: {
              callbacks: {
                 label: function(t, d) {
                    var rLabel = d.datasets[t.datasetIndex].data[t.index].r;
                    return d.datasets[t.datasetIndex].label + 
                           ': (x軸:' + t.xLabel + ', y軸:' + t.yLabel + ', 円の大きさ:' + rLabel + ')';
                 }
              }
           }
        }
      });
  },
  setData : {x:10,y:22,r:8},
};

// 再描画ボタン押下
function drawSet(data){
  app.chart.destroy();
  
  if(data === "data1"){
    app.setData1 = {x:15,y:20,r:5};
  }
  else if(data === "data2"){
    app.setData2 = {x:25,y:22,r:5};
  }
  else if(data === "data3"){
    app.setData3 = {x:50,y:22,r:5};
  }
  else if(data === "data4"){
    app.setData4 = {x:30,y:20,r:5};
  }
  else{
    app.setData5 = {x:16,y:10,r:5};
  }
  
  app.init();
  
}

function clearCanvas(data){
  
  if(data === "data1"){
    app.setData1 = {};
  }
  else if(data === "data2"){
    app.setData2 = {};
  }
  else if(data === "data3"){
    app.setData3 = {};
  }
  else if(data === "data4"){
    app.setData4 = {};
  }
  else{
    app.setData5 = {};
  }
  
  app.init();
  
}

window.addEventListener('load',function(){
   app.init();
});
```
[https://jsbin.com/wineyetuma/edit?output](https://jsbin.com/wineyetuma/edit?output)

## jQuery UI の Datepicker で年月をプルダウンから選択する方法

```test.html
<input type="text" id="xxdate" />
```

```style.css
/* 年プルダウンの変更 */
select.ui-datepicker-year{
  height: 2em!important;      /* 高さ調整 */
  margin-right:5px!important; /* 「年」との余白設定 */
  width:70px!important;       /* 幅調整 */
}
/* 月プルダウンの変更 */
select.ui-datepicker-month{
  height: 2em!important;      /* 高さ調整 */
  margin-left:5px!important;  /* 「年」との余白設定 */
  width:70px!important;       /* 幅調整 */
}
```

```script.js
$(function() {
  $("#xxdate").datepicker( {
    changeYear: true,  // 年選択をプルダウン化
    changeMonth: true  // 月選択をプルダウン化
  } );
 
  // 日本語化
  $.datepicker.regional['ja'] = {
    closeText: '閉じる',
    prevText: '<前',
    nextText: '次>',
    currentText: '今日',
    monthNames: ['1月','2月','3月','4月','5月','6月',
    '7月','8月','9月','10月','11月','12月'],
    monthNamesShort: ['1月','2月','3月','4月','5月','6月',
    '7月','8月','9月','10月','11月','12月'],
    dayNames: ['日曜日','月曜日','火曜日','水曜日','木曜日','金曜日','土曜日'],
    dayNamesShort: ['日','月','火','水','木','金','土'],
    dayNamesMin: ['日','月','火','水','木','金','土'],
    weekHeader: '週',
    dateFormat: 'yy/mm/dd',
    firstDay: 0,
    isRTL: false,
    showMonthAfterYear: true,
    yearSuffix: '年'};
  $.datepicker.setDefaults($.datepicker.regional['ja']);
});
```
[https://jsbin.com/coxefomeba/edit?output](https://jsbin.com/coxefomeba/edit?output)  
[https://webllica.com/jquery-ui-datepicker-select-pulldown/](https://webllica.com/jquery-ui-datepicker-select-pulldown/)  
[https://www.bugspray.co.jp/15](https://www.bugspray.co.jp/15)