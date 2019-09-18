
# 参考リンク

[動的に作成した要素にCSSを反映させるにはどうすればよいか](https://teratail.com/questions/44017)

# サンプル集

> {1}
```vim
var app = app || {
    time: 0,
    count: 0,
    init: function(){
       var self = this;
       self.time = setInterval(function (){
   self.count++;
},1000);
       document.getElementById("hoge").innerHTML = self.count;
    },
};

window.onload = app.init();

```
> {2}


