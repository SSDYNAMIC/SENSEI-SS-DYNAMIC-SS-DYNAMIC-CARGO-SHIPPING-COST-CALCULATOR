# SENSEI-SS-DYNAMIC-SS-DYNAMIC-CARGO-SHIPPING-COST-CALCULATOR
SENSEI SS DYNAMIC &amp; SS DYNAMIC CARGO SHIPPING = COST CALCULATOR
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SS DYNAMIC CARGO SHIPPING COST CALCULATOR</title>

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
background:linear-gradient(rgba(0,0,0,0.85),rgba(0,0,0,0.85)),
url('https://images.unsplash.com/photo-1521295121783-8a321d551ad2');
background-size:cover;
background-position:center;
color:white;
}

header{
text-align:center;
padding:50px 20px;
background:#111;
border-bottom:3px solid red;
}

header h1{
font-size:45px;
color:red;
}

header h2{
font-size:25px;
margin-top:10px;
}

.flags{
font-size:50px;
margin:15px 0;
}

.container{
max-width:1200px;
margin:auto;
padding:40px 20px;
}

.card{
background:#111;
padding:25px;
border-radius:15px;
border:1px solid #333;
margin-bottom:20px;
}

label{
display:block;
margin-top:15px;
margin-bottom:5px;
font-weight:bold;
}

select,input{
width:100%;
padding:12px;
border:none;
border-radius:8px;
background:#222;
color:white;
font-size:16px;
}

button{
width:100%;
padding:15px;
background:red;
color:white;
font-size:18px;
font-weight:bold;
border:none;
border-radius:10px;
cursor:pointer;
margin-top:20px;
}

button:hover{
background:#cc0000;
}

.result{
margin-top:20px;
padding:20px;
background:black;
border-radius:10px;
font-size:22px;
font-weight:bold;
text-align:center;
color:#00ff88;
}

table{
width:100%;
border-collapse:collapse;
margin-top:20px;
}

table th{
background:red;
padding:12px;
}

table td{
padding:12px;
border:1px solid #333;
text-align:center;
}

footer{
text-align:center;
padding:30px;
background:#111;
margin-top:50px;
}

.whatsapp{
position:fixed;
bottom:20px;
right:20px;
width:70px;
height:70px;
background:#25D366;
border-radius:50%;
display:flex;
justify-content:center;
align-items:center;
font-size:35px;
text-decoration:none;
color:white;
}

</style>
</head>
<body>

<header>

<div class="flags">
🇨🇳 CHINA ➜ 🇲🇾 MALAYSIA
</div>

<h1>SENSEI SS DYNAMIC</h1>

<h2>SS DYNAMIC CARGO SHIPPING COST CALCULATOR</h2>

</header>

<div class="container">

<div class="card">

<h2>Shipping Cost Calculator</h2>

<label>Destination</label>
<select id="destination">
<option value="west">West Malaysia</option>
<option value="east">East Malaysia</option>
</select>

<label>Shipping Method</label>
<select id="method">
<option value="air">Air Freight</option>
<option value="sea">Sea Freight</option>
<option value="smallsea">Sea Small Freight</option>
</select>

<label>Cargo Type</label>
<select id="cargoType">
<option value="normal">Normal</option>
<option value="sensitive">Sensitive</option>
</select>

<label>Weight (KG)</label>
<input type="number" id="weight" placeholder="Enter Weight">

<label>CBM (Sea Freight Only)</label>
<input type="number" step="0.001" id="cbm" placeholder="Enter CBM">

<button onclick="calculateShipping()">
CALCULATE SHIPPING COST
</button>

<div class="result" id="result">
Total Shipping Cost: RM0.00
</div>

</div>

<div class="card">

<h2>Rate Reference Table</h2>

<table>

<tr>
<th>Destination</th>
<th>Method</th>
<th>Normal</th>
<th>Sensitive</th>
</tr>

<tr>
<td>West Malaysia</td>
<td>Air Freight</td>
<td>RM29/KG</td>
<td>RM39/KG</td>
</tr>

<tr>
<td>West Malaysia</td>
<td>Sea Freight</td>
<td>RM399/CBM</td>
<td>RM450/CBM</td>
</tr>

<tr>
<td>East Malaysia</td>
<td>Air Freight</td>
<td>RM49/KG</td>
<td>RM59/KG</td>
</tr>

<tr>
<td>East Malaysia</td>
<td>Sea Freight</td>
<td>RM599/CBM</td>
<td>RM650/CBM</td>
</tr>

<tr>
<td>Malaysia</td>
<td>Sea Small Freight</td>
<td colspan="2">
1st KG RM19<br>
Add On RM10/KG
</td>
</tr>

</table>

</div>

</div>

<footer>

<h2>🚢 SS DYNAMIC CARGO 🚢</h2>

<p>China Forwarder Logistics Specialist</p>

<p>🇨🇳 China ➜ 🇲🇾 Malaysia</p>

</footer>

<a class="whatsapp"
href="https://wa.me/601151453147"
target="_blank">
📱
</a>

<script>

function calculateShipping(){

let destination =
document.getElementById("destination").value;

let method =
document.getElementById("method").value;

let cargoType =
document.getElementById("cargoType").value;

let weight =
parseFloat(document.getElementById("weight").value) || 0;

let cbm =
parseFloat(document.getElementById("cbm").value) || 0;

let total = 0;

if(method=="air"){

if(destination=="west"){

total = cargoType=="normal"
? weight*29
: weight*39;

}

if(destination=="east"){

total = cargoType=="normal"
? weight*49
: weight*59;

}

}

if(method=="sea"){

if(destination=="west"){

total = cargoType=="normal"
? cbm*399
: cbm*450;

}

if(destination=="east"){

total = cargoType=="normal"
? cbm*599
: cbm*650;

}

}

if(method=="smallsea"){

if(weight<=1){

total = 19;

}else{

total = 19 + ((weight-1)*10);

}

}

document.getElementById("result").innerHTML =
"Total Shipping Cost: RM " +
total.toFixed(2);

}

</script>

</body>
