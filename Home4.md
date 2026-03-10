const express = require("express")

const app = express()

app.use(express.json())

app.post("/topup",(req,res)=>{

let order = req.body

console.log(order)

res.send("Order received")

})

app.listen(3000,()=>{

console.log("Server running")

})