<!DOCTYPE html>
<html>
<head>
<title>AI Signal Pro</title>
<style>
body{background:black;color:white;text-align:center;font-family:sans-serif}
.box{background:#111;padding:20px;margin:20px;border-radius:10px}
button{padding:10px 20px;background:gold;border:none}
</style>
</head>

<body>

<h1>🔥 AI SIGNAL PRO</h1>

<p>Trading Coach & Signal Provider</p>

<a href="https://t.me/yourusername">
<button>Join Telegram</button>
</a>

<div class="box">
<h2>📊 Free Signal</h2>
<p>BTC → UP</p>
<p>Entry: 62500</p>
</div>

<div class="box">
<h2>💎 VIP Access</h2>
<p>bKash: 017XXXXXXXX</p>
<p>Send proof on Telegram</p>

<input id="code" placeholder="VIP Code">
<button onclick="unlock()">Unlock</button>

<div id="vip" style="display:none">
<p>🔥 VIP SIGNAL: BTC STRONG BUY</p>
</div>
</div>

<script>
function unlock(){
let c=document.getElementById("code").value;
if(c=="VIP123"){
document.getElementById("vip").style.display="block";
}else{
alert("Wrong code");
}
}
</script>

</body>
</html>
