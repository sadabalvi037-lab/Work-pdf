<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <title>Customer Receipt</title>
    <style>
        @page {
            size: A4;
            margin: 15mm 12mm;
        }
        body {
            font-family: Arial, sans-serif;
            color: #333;
            margin: 0;
            padding: 0;
            font-size: 11pt;
        }
        .header {
            border-bottom: 2px solid #2c3e50;
            padding-bottom: 10px;
            margin-bottom: 20px;
        }
        .shop-name {
            font-size: 20pt;
            font-weight: bold;
            color: #2c3e50;
        }
        .info-table {
            width: 100%;
            margin-bottom: 25px;
            border-collapse: collapse;
        }
        .info-table td {
            padding: 5px 0;
        }
        .info-label { font-weight: bold; color: #34495e; width: 15%; }
        .info-value { color: #2c3e50; width: 35%; }
        
        .work-table {
            width: 100%;
            border-collapse: collapse;
            margin-bottom: 25px;
        }
        .work-table th {
            background-color: #2c3e50;
            color: white;
            padding: 10px;
            text-align: left;
        }
        .work-table td {
            padding: 12px 10px;
            border-bottom: 1px solid #eee;
        }
        .work-desc { font-weight: bold; color: #2c3e50; }
        
        /* Specially for your requirement: status row below the work name */
        .payment-breakdown {
            margin-top: 5px;
            font-size: 9.5pt;
            color: #555;
            background-color: #f9f9f9;
            padding: 6px 10px;
            border-left: 3px solid #f39c12;
        }
        .amount-col { text-align: right; font-weight: bold; width: 25%; }
        
        .summary-table {
            float: right;
            width: 40%;
            border-collapse: collapse;
            margin-top: 20px;
        }
        .summary-table td { padding: 8px 10px; }
        .due-row { background-color: #fadbd8; color: #c0392b; font-weight: bold; }
        
        .footer-note {
            margin-top: 40px;
            padding: 15px;
            background-color: #fcf3cf;
            border: 1px solid #f1c40f;
            border-radius: 4px;
            color: #7e5109;
        }
    </style>
</head>
<body>

    <div class="header">
        <div class="shop-name">Alvi Internet Cafe</div>
        <div style="float:right; margin-top:-25px; color:#7f8c8d; font-weight:bold;">Kaam Ka Hisab / Receipt</div>
    </div>

    <table class="info-table">
        <tr>
            <td class="info-label">Customer Name:</td>
            <td class="info-value">Rahul Kumar</td>
            <td class="info-label">Date:</td>
            <td class="info-value">29-06-2026</td>
        </tr>
        <tr>
            <td class="info-label">Mobile No:</td>
            <td class="info-value">+91 98765 43210</td>
            <td class="info-label">Receipt No:</td>
            <td class="info-value">#ACT-042</td>
        </tr>
    </table>

    <table class="work-table">
        <thead>
            <tr>
                <th>Kaam / Description of Work</th>
                <th class="amount-col">Amount (₹)</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>
                    <div class="work-desc">Aadhar Card Update & Document Upload</div>
                    <div class="payment-breakdown">
                        Is wale kaam me aapne ₹50 diye thhe. (Total ₹100 me se ₹50 Paid)
                    </div>
                </td>
                <td class="amount-col">100.00</td>
            </tr>
        </tbody>
    </table>

    <table class="summary-table">
        <tr>
            <td style="text-align:right; color:#7f8c8d;">Total Amount:</td>
            <td style="text-align:right; font-weight:bold;">₹100.00</td>
        </tr>
        <tr>
            <td style="text-align:right; color:#7f8c8d;">Total Paid:</td>
            <td style="text-align:right; font-weight:bold; color:#27ae60;">₹50.00</td>
        </tr>
        <tr class="due-row">
            <td style="text-align:right;">Baki / Due Amount:</td>
            <td style="text-align:right;">₹50.00</td>
        </tr>
    </table>
    <div style="clear: both;"></div>

    <div class="footer-note">
        <strong>Important Note:</strong> Baki payment (₹50.00) ko dene ke liye bola hai date: <strong>05-07-2026</strong> tak. Kripya samay par baki payment jama karein. Thank you!
    </div>

</body>
</html>
