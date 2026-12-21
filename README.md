<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Personal Payment Request</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#101827;color:white;
 font-family:Arial,sans-serif;padding:20px;
}
.card{
 max-width:400px;margin:20px auto;
 background:#1d293b;padding:25px;
 border-radius:20px;text-align:center;
}
.amount{font-size:36px;color:#55dda2;font-weight:bold}
img{width:230px;max-width:100%;background:white;
 padding:8px;border-radius:12px;margin:20px 0}
button{
 width:100%;padding:14px;margin-top:12px;
 border:0;border-radius:10px;
 background:#55dda2;font-size:16px;font-weight:bold;
 cursor:pointer;
}
input{
 width:100%;padding:14px;margin-top:12px;
 border-radius:9px;border:1px solid #718096;
 background:#101827;color:white;font-size:15px;
}
.timer{font-size:28px;color:#55dda2}
.small{color:#c0cad8;font-size:13px}
</style>
</head>
<body>
<div class="card">
<h2>Personal Payment Request</h2>
<p class="small">Payment amount</p>
<div class="amount">₹2,500</div>

<img src="qr.jpeg" alt="UPI QR Code">

<p>UPI ID</p>
<p id="upi">as.80542@ptyes</p>
<button onclick="copyUPI()">Copy UPI ID</button>

<hr>
<p>Session Timer</p>
<div class="timer" id="timer">02:00</div>
<p class="small">Timer is informational only.</p>

<hr>
<h3>Transaction Reference (UTR)</h3>
<input id="utr" placeholder="Enter UTR number">
<button onclick="submitUTR()">Submit UTR</button>
<p id="message" class="small"></p>

<p class="small">
Please verify the recipient details before paying.
Submitting a UTR does not confirm payment.
</p>
</div>

<script>
function copyUPI(){
 navigator.clipboard.writeText(
 document.getElementById('upi').innerText
 ).then(()=>alert('UPI ID copied'));
}

let time=120;
setInterval(()=>{
 if(time>0)time--;
 document.getElementById('timer').innerText=
 String(Math.floor(time/60)).padStart(2,'0')+':'+
 String(time%60).padStart(2,'0');
},1000);

function submitUTR(){
 let utr=document.getElementById('utr').value.trim();
 if(!utr){
  alert('Please enter UTR number');
  return;
 }
 if(!/^[a-zA-Z0-9]{8,30}$/.test(utr)){
  alert('Please enter a valid reference number');
  return;
 }
 document.getElementById('message').innerText=
 'UTR entered. Please share it with the payment recipient for verification.';
}
</script>
</body>
</html>
