<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Animated Online Bill Organizer</title>

<!-- ====== GOOGLE FONT ====== -->
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600&display=swap" rel="stylesheet">

<!-- ====== CSS ====== -->
<style>
    * {
        margin: 0; padding: 0; box-sizing: border-box;
        font-family: "Poppins", sans-serif;
    }

    body {
        background: linear-gradient(135deg, #4a63e7, #1b1f3b);
        height: 100vh;
        padding: 20px;
        overflow-x: hidden;
        color: #fff;
    }

    /* HEADER */
    h1 {
        text-align: center;
        font-size: 40px;
        font-weight: 600;
        margin-bottom: 25px;
        animation: fadeDown 1s ease-in-out;
    }

    /* GLASS FORM CARD */
    .container {
        max-width: 900px;
        margin: auto;
        padding: 20px;
        backdrop-filter: blur(15px);
        background: rgba(255,255,255,0.15);
        border-radius: 20px;
        box-shadow: 0 0 20px rgba(0,0,0,0.3);
        animation: popUp 0.8s ease;
    }

    @keyframes popUp {
        from { transform: scale(0.8); opacity: 0; }
        to { transform: scale(1); opacity: 1; }
    }

    @keyframes fadeDown {
        from { transform: translateY(-30px); opacity: 0; }
        to { transform: translateY(0); opacity: 1; }
    }

    .form-group {
        display: flex;
        gap: 10px;
        flex-wrap: wrap;
    }

    input {
        flex: 1;
        padding: 14px;
        border: none;
        border-radius: 12px;
        font-size: 16px;
        outline: none;
        background: rgba(255,255,255,0.8);
        transition: .3s;
    }

    input:focus {
        background: #fff;
        box-shadow: 0 0 10px rgba(255,255,255,0.5);
    }

    button {
        padding: 14px 20px;
        background: #ffbe0b;
        color: #000;
        border: none;
        border-radius: 12px;
        cursor: pointer;
        font-size: 16px;
        font-weight: 600;
        transition: .3s;
    }

    button:hover {
        background: #ffcf3c;
        transform: scale(1.05);
    }

    /* BILL LIST */
    .bill-list {
        margin-top: 25px;
    }

    .bill-card {
        background: rgba(255,255,255,0.2);
        padding: 20px;
        margin-bottom: 12px;
        border-radius: 15px;
        display: flex;
        justify-content: space-between;
        align-items: center;
        animation: slideUp 0.5s ease;
        backdrop-filter: blur(10px);
    }

    @keyframes slideUp {
        from { transform: translateY(20px); opacity: 0; }
        to { transform: translateY(0); opacity: 1; }
    }

    .bill-name {
        font-size: 20px;
        font-weight: 500;
    }

    .delete-btn {
        background: #ff006e;
        padding: 10px 16px;
        border-radius: 10px;
        border: none;
        color: #fff;
        cursor: pointer;
        transition: .3s;
    }

    .delete-btn:hover {
        background: #ff1e85;
        transform: scale(1.1);
    }

</style>
</head>
<body>

<h1>⚡ Online Bill Organizer</h1>

<div class="container">
    <!-- FORM -->
    <div class="form-group">
        <input type="text" id="billName" placeholder="Bill Name (Electricity)">
        <input type="number" id="billAmount" placeholder="Amount ₹">
        <input type="date" id="billDate">
        <button onclick="addBill()">Add</button>
    </div>

    <div class="bill-list" id="billList"></div>
</div>

<!-- ===== JS FUNCTIONALITY ===== -->
<script>
let bills = JSON.parse(localStorage.getItem("bills")) || [];

function addBill() {
    let name = document.getElementById("billName").value;
    let amount = document.getElementById("billAmount").value;
    let date = document.getElementById("billDate").value;

    if (!name || !amount || !date) {
        alert("Please fill all details!");
        return;
    }

    bills.push({ name, amount, date });
    localStorage.setItem("bills", JSON.stringify(bills));

    document.getElementById("billName").value = "";
    document.getElementById("billAmount").value = "";
    document.getElementById("billDate").value = "";

    showBills();
}

function deleteBill(i) {
    bills.splice(i, 1);
    localStorage.setItem("bills", JSON.stringify(bills));
    showBills();
}

function showBills() {
    const list = document.getElementById("billList");
    list.innerHTML = "";

    bills.forEach((bill, index) => {
        let card = document.createElement("div");
        card.className = "bill-card";

        card.innerHTML = `
            <div>
                <div class="bill-name">${bill.name}</div>
                <div>₹${bill.amount} • Due: ${bill.date}</div>
            </div>
            <button class="delete-btn" onclick="deleteBill(${index})">Delete</button>
        `;

        list.appendChild(card);
    });
}

showBills();
</script>

</body>
</html>
