function selectPack(pack){

document.getElementById("pack").value = pack

}

function submitTopup(){

let player = document.getElementById("player").value
let pack = document.getElementById("pack").value
let pay = document.getElementById("pay").value

alert(
"Player ID: "+player+
"\nPack: "+pack+
"\nPayment: "+pay
)

}