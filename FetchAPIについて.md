# FatchAPIとは
fetchAPIはリクエストやレスポンスといったプロトコルを操作するためのJSインターフェースである。fetch()メソッドを提供し、従来のXMLHttpRequestよりも柔軟で協力である良い代替となっている。

## fetchの仕様について
fetch()はグローバルのメソッドであり、ネットワークからリソースを取得する一連の処理を開始し、リスポンスが使用できるようになったら履行されるプロミスを返す。

### 注意点
このプロミスは、ネットワークエラーでのみ拒否され、HTTPエラー(例:404)などでは拒否できません。そのためthen()ハンドラ内で`Response.ok`や`response.status`プロパティを用いて確認する必要があります。

## 構文
`fetch(resource, option)`
引数は以下の通りである。
## サンプルコード
```
//js側
data = {"a": 1, "b": 2};
fetch("./request.php", {
  method: "POST",
  headers: {"Content-Type": "applecation/json"}
  body: JSON.stringify(data)
})
.then((response) =>{
  // レスポンス後処理
  // Httpエラーを判定する
  if(response.ok){
    return renponse.json()
})
.then((res) =>{
  console.log(res);
})
.catch((error) =>{
  console.error("Error", error);
});
```

```
// ./request.php
$raw = file_get_contents('php://input'); 
$data = json_decode($raw); // json形式をphp変数に変換

$res = $data; // やりたい処理

// echoすると返せる
echo json_encode($res); // json形式にして返す
```



