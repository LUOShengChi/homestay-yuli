# homestay-yuli

<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>旅館每週獲利試算器</title>
<style>
* { box-sizing: border-box; }
body {
  font-family: Arial, sans-serif;
  background: #f3f6f8;
  margin: 0;
  padding: 16px;
  color: #263746;
}
.container {
  max-width: 520px;
  margin: auto;
  background: white;
  padding: 22px;
  border-radius: 18px;
  box-shadow: 0 4px 18px #0001;
}
h2 { text-align:center; color:#244b63; }
h3 { margin-top:24px; color:#315c75; }
label { display:block; margin:14px 0 6px; }
input[type=number] {
  width:100%;
  padding:12px;
  font-size:18px;
  border:1px solid #ccd6dc;
  border-radius:9px;
}
input[type=range] { width:100%; accent-color:#357d91; }
.value { font-size:20px; font-weight:bold; }
.result {
  background:#edf5f5;
  padding:15px;
  border-radius:12px;
  margin-top:10px;
}
.result p {
  display:flex;
  justify-content:space-between;
  gap:10px;
}
.profit {
  background:#e1f3e8;
  color:#17683b;
  padding:18px;
  border-radius:12px;
  text-align:center;
  margin-top:15px;
}
.profit strong { font-size:30px; }
button {
  padding:12px;
  border:0;
  border-radius:9px;
  background:#356f82;
  color:white;
  font-size:15px;
  margin:5px 2px;
}
button.secondary { background:#687984; }
table {
  width:100%;
  border-collapse:collapse;
  margin-top:12px;
  font-size:13px;
}
th,td {
  border:1px solid #dce3e7;
  padding:8px 4px;
  text-align:center;
}
th { background:#edf2f4; }
</style>
</head>
<body>
<div class="container">

<h2>🏡 旅館每週獲利試算器</h2>
<p style="text-align:center;color:#71818a">
3間雙人房＋1間四人房｜每週7天
</p>

<h3>① 房價設定</h3>

<label>雙人房價格（元／晚）</label>
<input id="price2" type="number" min="0" value="600">

<label>四人房價格（元／晚）</label>
<input id="price4" type="number" min="0" value="1200">

<h3>② 入住次數設定</h3>

<label>雙人房入住次數：<span id="xValue" class="value">14</span> / 21</label>
<input id="x" type="range" min="0" max="21" value="14">

<label>四人房入住次數：<span id="yValue" class="value">5</span> / 7</label>
<input id="y" type="range" min="0" max="7" value="5">

<h3>③ 清潔成本設定</h3>

<label>雙人房清潔費（元／次）</label>
<input id="clean2" type="number" min="0" value="250">

<label>四人房清潔費（元／次）</label>
<input id="clean4" type="number" min="0" value="350">

<label>每週最低清潔支出（元）</label>
<input id="minimum" type="number" min="0" value="4500">

<h3>④ 每週試算結果</h3>

<div class="result">
<p>總營收 <strong id="revenue">0</strong></p>
<p>實際清潔費 <strong id="actual">0</strong></p>
<p>應付清潔成本 <strong id="cost">0</strong></p>
<p>總入住房間夜 <strong id="nights">0 / 28</strong></p>
</div>

<div class="profit">
  <div>每週獲利</div>
  <strong id="profit">0 元</strong>
  <div id="daily">每日平均 0 元</div>
</div>

<h3>⑤ 最佳入住組合</h3>
<div class="result">
<p>雙人房入住 <strong id="bestX">0 次</strong></p>
<p>四人房入住 <strong id="bestY">0 次</strong></p>
<p>最大每週獲利 <strong id="bestProfit">0 元</strong></p>
</div>

<h3>⑥ 快速設定</h3>
<button onclick="full()">全部滿房</button>
<button class="secondary" onclick="resetAll()">恢復預設</button>
<button class="secondary" onclick="clearAll()">清空入住</button>

<h3>⑦ 不同入住組合比較</h3>
<div style="overflow-x:auto">
<table>
<thead>
<tr>
<th>雙人房</th>
<th>四人房</th>
<th>營收</th>
<th>清潔費</th>
<th>獲利</th>
</tr>
</thead>
<tbody id="comparison"></tbody>
</table>
</div>

</div>

<script>
const ids = [
"price2","price4","x","y",
"clean2","clean4","minimum"
];

const $ = id => document.getElementById(id);
const money = n => Math.round(n).toLocaleString("zh-TW");

function num(id) {
  const v = Number($(id).value);
  return Number.isFinite(v) ? Math.max(0,v) : 0;
}

function calculate(x,y) {
  const revenue = num("price2")*x
                + num("price4")*y;

  const actual = num("clean2")*x
               + num("clean4")*y;

  const cost = Math.max(num("minimum"),actual);

  return {
    revenue,
    actual,
    cost,
    profit: revenue-cost
  };
}

function update() {
  const x = Math.min(21,num("x"));
  const y = Math.min(7,num("y"));

  $("xValue").textContent=x;
  $("yValue").textContent=y;

  const r=calculate(x,y);

  $("revenue").textContent=money(r.revenue)+" 元";
  $("actual").textContent=money(r.actual)+" 元";
  $("cost").textContent=money(r.cost)+" 元";
  $("nights").textContent=(x+y)+" / 28";
  $("profit").textContent=money(r.profit)+" 元";
  $("daily").textContent=
    "每日平均 "+money(r.profit/7)+" 元";

  // 搜尋所有合法入住組合
  let best=null;

  for(let i=0;i<=21;i++){
    for(let j=0;j<=7;j++){
      const result=calculate(i,j);
      if(!best || result.profit>best.profit){
        best={x:i,y:j,...result};
      }
    }
  }

  $("bestX").textContent=best.x+" 次";
  $("bestY").textContent=best.y+" 次";
  $("bestProfit").textContent=money(best.profit)+" 元";

  // 顯示目前雙人房、四人房各種入住組合
  let rows="";
  for(let i=0;i<=21;i++){
    for(let j=0;j<=7;j++){
      const r=calculate(i,j);
      if(i===x || j===y){
        rows+=`<tr>
          <td>${i}</td>
          <td>${j}</td>
          <td>${money(r.revenue)}</td>
          <td>${money(r.cost)}</td>
          <td>${money(r.profit)}</td>
        </tr>`;
      }
    }
  }
  $("comparison").innerHTML=rows;
}

function full(){
  $("x").value=21;
  $("y").value=7;
  update();
}

function clearAll(){
  $("x").value=0;
  $("y").value=0;
  update();
}

function resetAll(){
  $("price2").value=600;
  $("price4").value=1200;
  $("clean2").value=250;
  $("clean4").value=350;
  $("minimum").value=4500;
  $("x").value=14;
  $("y").value=5;
  update();
}

ids.forEach(id=>{
  $(id).addEventListener("input",update);
});

update();
</script>
</body>
</html>
