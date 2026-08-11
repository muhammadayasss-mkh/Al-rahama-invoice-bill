<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<link rel="icon" type="image/png" href="C:\Users\asifb\Downloads\clean plus.jpg">

<title>Al Rahma Invoice</title>

<style>

/* =========================
   BASIC
========================= */

* {
    box-sizing: border-box;
}

:root {
    --brown: #7b3028;
    --line: #8d4a43;
    --light: #f8eeee;
}

body {
    margin: 0;
    padding: 20px;

    font-family: Arial, Tahoma, sans-serif;

    background: linear-gradient(
        135deg,
        #e7edf1,
        #ffffff
    );
}


/* =========================
   INVOICE PAPER
========================= */

.invoice {
    width: 210mm;
    min-height: 297mm;

    margin: auto;

    background: white;

    padding: 9mm;

    color: var(--brown);

    box-shadow: 0 5px 25px rgba(0,0,0,0.18);
}


/* =========================
   HEADER
========================= */

.header {
    position: relative;

    text-align: center;

    height: 88px;
}


.logo {
    position: absolute;

    left: 8px;
    top: 4px;

    width: 84px;
    height: 55px;

    border: 3px solid var(--brown);

    border-radius: 50%;

    display: flex;

    flex-direction: column;

    align-items: center;

    justify-content: center;

    font-weight: bold;

    font-size: 11px;

    line-height: 17px;
}


.logo .arabic {
    direction: rtl;

    font-size: 15px;
}


.company-arabic {
    margin: 0;

    font-size: 34px;

    line-height: 34px;

    direction: rtl;

    font-weight: bold;
}


.company-name {
    margin: 0;

    font-size: 31px;

    line-height: 34px;

    font-weight: bold;
}


/* =========================
   TOP INFORMATION
========================= */

.top-info {

    display: grid;

    grid-template-columns:
        1fr
        1.18fr
        1fr;

    gap: 7px;

    margin-top: 3px;
}


.top-box {

    height: 44px;

    border: 2px solid var(--line);

    border-radius: 10px;

    display: flex;

    align-items: center;

    padding: 4px 10px;

    font-weight: bold;
}


.top-box input {

    flex: 1;

    min-width: 0;

    border: none;

    outline: none;

    background: transparent;

    color: var(--brown);

    font-size: 16px;

    font-weight: bold;
}


.invoice-type {

    flex-direction: column;

    justify-content: center;

    text-align: center;
}


.invoice-type .ar {

    direction: rtl;

    font-size: 14px;
}


.invoice-type .en {

    font-size: 12px;
}


/* =========================
   CUSTOMER
========================= */

.customer {

    min-height: 40px;

    margin-top: 7px;

    border: 2px solid var(--line);

    border-radius: 10px;

    display: flex;

    align-items: center;

    padding: 4px 10px;

    font-weight: bold;
}


.customer input {

    flex: 1;

    min-width: 0;

    border: none;

    outline: none;

    font-size: 14px;

    padding: 4px;

    color: #222;
}


.customer .ar {

    width: 230px;

    text-align: right;

    direction: rtl;

    font-size: 13px;
}


/* =========================
   TABLE
========================= */

.invoice-table {

    width: 100%;

    margin-top: 7px;

    border-collapse: separate;

    border-spacing: 0;

    table-layout: fixed;
}


.invoice-table col.desc-col {
    width: 48%;
}


.invoice-table col.qty-col {
    width: 7%;
}


.invoice-table col.price-col {
    width: 22%;
}


.invoice-table col.total-col {
    width: 23%;
}


/* =========================
   TABLE HEADER
========================= */

.invoice-table th {

    height: 68px;

    padding: 2px;

    text-align: center;

    vertical-align: middle;

    background: var(--light);

    border-top: 2px solid var(--line);

    border-right: 2px solid var(--line);

    border-bottom: 2px solid var(--line);
}


.invoice-table th:first-child {

    border-left: 2px solid var(--line);

    border-top-left-radius: 12px;
}


.invoice-table th:last-child {

    border-top-right-radius: 12px;
}


.title-ar {

    display: block;

    direction: rtl;

    font-size: 15px;

    font-weight: bold;
}


.title-en {

    display: block;

    font-size: 13px;

    font-weight: bold;

    margin-top: 1px;
}


/* =========================
   KD / FILS
========================= */

.sub-head {

    display: grid;

    grid-template-columns: 1fr 1fr;

    margin-top: 3px;

    font-size: 10px;
}


.sub-head span:first-child {

    border-right: 1px solid var(--line);
}


/* =========================
   TABLE BODY
========================= */

.invoice-table td {

    height: 38px;

    padding: 0;

    border-right: 2px solid var(--line);

    border-bottom: 1px dotted #999;

    background: white;
}


.invoice-table td:first-child {

    border-left: 2px solid var(--line);
}


.invoice-table tbody tr:last-child td {

    border-bottom: 2px solid var(--line);
}


.invoice-table tbody tr:last-child td:first-child {

    border-bottom-left-radius: 12px;
}


.invoice-table tbody tr:last-child td:last-child {

    border-bottom-right-radius: 12px;
}


/* =========================
   DESCRIPTION
========================= */

.description-input {

    width: 100%;

    height: 37px;

    border: none;

    outline: none;

    padding: 4px 8px;

    font-size: 14px;

    background: transparent;

    color: #222;
}


/* =========================
   QUANTITY
========================= */

.qty-input {

    width: 100%;

    height: 37px;

    border: none;

    outline: none;

    text-align: center;

    font-size: 14px;

    background: transparent;

    color: #222;
}


/* =========================
   UNIT PRICE / TOTAL
========================= */

.money-group {

    display: grid;

    grid-template-columns: 1fr 1fr;

    width: 100%;

    height: 37px;
}


.money-group input {

    width: 100%;

    height: 37px;

    border: none;

    outline: none;

    text-align: center;

    font-size: 13px;

    color: #222;

    background: transparent;

    min-width: 0;
}


.money-group input:first-child {

    border-right: 1px solid #b88c87;
}


.amount-group input {

    background: #fbf8f8;

    font-weight: bold;
}


input:focus {

    background: #fff1ee !important;
}


/* =========================
   GRAND TOTAL
========================= */

.grand-total {

    display: grid;

    grid-template-columns: 1fr 23%;

    margin-top: 5px;
}


.grand-label {

    height: 48px;

    border: 2px solid var(--line);

    border-radius: 10px 0 0 10px;

    display: flex;

    align-items: center;

    padding: 0 12px;

    font-size: 18px;

    font-weight: bold;
}


.grand-label .ar {

    margin-left: auto;

    direction: rtl;

    font-size: 16px;
}


.grand-money {

    height: 48px;

    border: 2px solid var(--line);

    border-left: none;

    border-radius: 0 10px 10px 0;

    display: grid;

    grid-template-columns: 1fr 1fr;
}


.grand-money span {

    display: flex;

    align-items: center;

    justify-content: center;

    font-size: 15px;

    font-weight: bold;
}


.grand-money span:first-child {

    border-right: 1px solid var(--line);
}


/* =========================
   SIGNATURE BOXES
========================= */

.signatures {

    display: grid;

    grid-template-columns: 1fr 1fr;

    gap: 10px;

    margin-top: 12px;
}


.signature {

    height: 85px;

    border: 2px solid var(--line);

    border-radius: 10px;

    display: flex;

    flex-direction: column;

    justify-content: flex-end;

    align-items: center;

    padding: 7px;
}


/* SIGNATURE INPUT */

.signature-input {

    width: 85%;

    height: 30px;

    border: none;

    border-bottom: 1px dotted var(--brown);

    outline: none;

    text-align: center;

    font-size: 14px;

    color: var(--brown);

    background: transparent;

    margin-bottom: 5px;
}


.signature-input::placeholder {

    color: #999;
}


.signature .ar {

    direction: rtl;

    font-size: 14px;

    font-weight: bold;
}


.signature .en {

    font-size: 12px;
}


/* =========================
   BUTTONS
========================= */

.buttons {

    text-align: center;

    margin-top: 18px;
}


button {

    border: none;

    border-radius: 7px;

    color: white;

    padding: 10px 16px;

    margin: 3px;

    cursor: pointer;

    font-size: 14px;
}


.add {
    background: #1976d2;
}


.calculate {
    background: #2e7d32;
}


.print {
    background: #6a1b9a;
}


.clear {
    background: #c62828;
}


/* =========================
   PRINT
========================= */

@media print {

    body {

        padding: 0;

        background: white;
    }


    .invoice {

        width: 210mm;

        min-height: 297mm;

        padding: 9mm;

        box-shadow: none;
    }


    .buttons {

        display: none;
    }


    input {

        color: #000 !important;
    }


    @page {

        size: A4;

        margin: 0;
    }
}


/* =========================
   MOBILE
========================= */

@media(max-width:800px) {

    body {

        padding: 5px;
    }


    .invoice {

        width: 100%;

        overflow-x: auto;
    }


    .top-info {

        grid-template-columns: 1fr;
    }


    .customer {

        flex-wrap: wrap;

        height: auto;

        min-height: 40px;
    }


    .customer input {

        width: 100%;

        flex: none;
    }


    .customer .ar {

        width: 100%;
    }

}

footer {
    text-align: center;
    padding: 15px;
    color: rgb(14, 13, 13);
    font-style: bold;
}

</style>
</head>


<body>


<div class="invoice">


<!-- =========================
     HEADER
========================= -->

<div class="header">

    <div class="logo">

        <span class="arabic">
            الرحمة
        </span>

        <span>
            ★ Al Rahma ★
        </span>

    </div>


    <h1 class="company-arabic">
        الرحمة
    </h1>


    <h1 class="company-name">
        Al Rahma
    </h1>

</div>



<!-- =========================
     TOP INFORMATION
========================= -->

<div class="top-info">


    <!-- INVOICE NUMBER -->

    <div class="top-box">

        <span>
            No.&nbsp;
        </span>

        <input
            type="text"
            id="invoiceNumber"
            value="4680"
        >

    </div>



    <!-- INVOICE TYPE -->

    <div class="top-box invoice-type">

        <span class="ar">
            فاتورة نقداً / بالحساب
        </span>

        <span class="en">
            CASH / CREDIT INVOICE
        </span>

    </div>



    <!-- DATE -->

    <div class="top-box">

        <span>
            Date&nbsp;
        </span>

        <input
            type="date"
            id="invoiceDate"
        >

    </div>

</div>



<!-- =========================
     CUSTOMER
========================= -->

<div class="customer">

    <span>
        Mr./Messrs.&nbsp;
    </span>


    <input
        type="text"
        id="customerName"
        placeholder="Customer Name"
    >


    <span class="ar">
        المطلوب من السيد / السادة
    </span>

</div>



<!-- =========================
     INVOICE TABLE
========================= -->

<table class="invoice-table">


<colgroup>

    <col class="desc-col">

    <col class="qty-col">

    <col class="price-col">

    <col class="total-col">

</colgroup>



<thead>

<tr>


    <!-- DESCRIPTION -->

    <th>

        <span class="title-ar">
            التفاصيل
        </span>

        <span class="title-en">
            Description
        </span>

    </th>



    <!-- QTY -->

    <th>

        <span class="title-ar">
            الكمية
        </span>

        <span class="title-en">
            Qty.
        </span>

    </th>



    <!-- UNIT PRICE -->

    <th>

        <span class="title-ar">
            سعر الوحدة
        </span>

        <span class="title-en">
            Unit Price
        </span>


        <div class="sub-head">

            <span>
                K.D. دينار
            </span>

            <span>
                Fils فلس
            </span>

        </div>

    </th>



    <!-- TOTAL AMOUNT -->

    <th>

        <span class="title-ar">
            المبلغ الإجمالي
        </span>

        <span class="title-en">
            Total Amount
        </span>


        <div class="sub-head">

            <span>
                K.D. دينار
            </span>

            <span>
                Fils فلس
            </span>

        </div>

    </th>


</tr>

</thead>



<tbody id="invoiceRows">

</tbody>


</table>



<!-- =========================
     GRAND TOTAL
========================= -->

<div class="grand-total">


    <div class="grand-label">

        <span>
            Total
        </span>


        <span class="ar">
            الإجمالي :
        </span>

    </div>



    <div class="grand-money">

        <span id="grandKD">
            0
        </span>


        <span id="grandFils">
            000
        </span>

    </div>

</div>



<!-- =========================
     RECEIVER + SALESMAN
========================= -->

<div class="signatures">


    <!-- RECEIVER -->

    <div class="signature">


        <input
            type="text"
            class="signature-input"
            id="receiverSignature"
            placeholder="Receiver Name / Signature"
        >


        <span class="ar">
            توقيع المستلم
        </span>


        <span class="en">
            Receiver's Sign.
        </span>

    </div>



    <!-- SALESMAN -->

    <div class="signature">


        <input
            type="text"
            class="signature-input"
            id="salesmanSignature"
            placeholder="Salesman Name / Signature"
        >


        <span class="ar">
            توقيع البائع
        </span>


        <span class="en">
            Salesman Sign.
        </span>

    </div>

</div>



<!-- =========================
     BUTTONS
========================= -->

<div class="buttons">


    <button
        class="add"
        onclick="addRow()"
    >
        ➕ Add Item
    </button>


    <button
        class="calculate"
        onclick="calculateInvoice()"
    >
        🧮 Calculate
    </button>


    <button
        class="print"
        onclick="window.print()"
    >
        🖨️ Print Invoice
    </button>


    <button
        class="clear"
        onclick="clearInvoice()"
    >
        🗑️ Clear
    </button>


</div>


</div>
<script src="C:\ayasss.html\AYAS.HTML\demo.js\demo.js"></script>

<footer class="footer">
    <p>© 2026 <strong> MOHAMEDAYAS</strong>. All Rights Reserved.</p>
</footer>
</body>
</html>
