<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Swift Shipping Express Delivery - Track Your Package</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 0; padding: 0; background: #f0f4f8; color: #333; }
        .header { background: linear-gradient(135deg, #003087, #d32f2f); color: white; padding: 20px; text-align: center; }
        .container { max-width: 900px; margin: 20px auto; padding: 20px; background: white; border-radius: 12px; box-shadow: 0 4px 15px rgba(0,0,0,0.1); }
        h1 { margin: 0; font-size: 28px; }
        .tagline { font-size: 16px; opacity: 0.9; }
        input, button { padding: 12px; margin: 10px 0; width: 100%; max-width: 500px; border-radius: 8px; font-size: 16px; }
        button { background: #d32f2f; color: white; border: none; cursor: pointer; font-weight: bold; }
        button:hover { background: #b71c1c; }
        .tracking-result { margin-top: 20px; padding: 20px; background: #f9f9f9; border-radius: 10px; border-left: 6px solid #003087; }
        .status { font-weight: bold; color: #388e3c; font-size: 18px; }
        .timeline { margin-top: 15px; }
        .timeline-item { padding: 12px 0; border-bottom: 1px solid #eee; }
        .admin-section { display: none; margin-top: 40px; padding-top: 20px; border-top: 2px solid #ddd; }
        .contact-btns { display: flex; flex-wrap: wrap; gap: 10px; margin: 20px 0; justify-content: center; }
        .contact-btns button { max-width: 220px; background: #25D366; }
        .contact-btns button.email { background: #4285F4; }
        .contact-btns button.line { background: #00C300; }
    </style>
</head>
<body>
    <div class="header">
        <h1>🚀 Swift Shipping Express Delivery</h1>
        <p class="tagline">Fast • Reliable • International Shipping</p>
    </div>

    <div class="container">
        <!-- Customer Tracking -->
        <h2>Track Your International Shipment</h2>
        <input type="text" id="trackingCode" placeholder="Enter Tracking Code (e.g. SWIFT-20260415-001)" onkeypress="if(event.key==='Enter') trackOrder()">
        <button onclick="trackOrder()">🔍 Track Package</button>
        <div id="trackingResult" class="tracking-result"></div>

        <!-- Contact Support -->
        <h3 style="text-align:center; margin-top:30px;">Need Help? Contact Customer Service</h3>
        <div class="contact-btns">
            <button onclick="window.open('https://wa.me/234YOURWHATSAPPNUMBER','_blank')">💬 WhatsApp Support</button>
            <button class="email" onclick="window.location.href='mailto:swiftshippingexpressdelivery@gmail.com'">✉️ Email Us (Gmail)</button>
            <button class="line" onclick="window.open('https://line.me/R/ti/p/@YOUR_LINE_ID','_blank')">📱 Line Support</button>
        </div>

        <!-- Admin Button -->
        <button onclick="showAdmin()" style="background:#003087; max-width:250px; margin:30px auto; display:block;">👨‍💼 Admin Panel (Staff Only)</button>

        <!-- Admin Panel -->
        <div id="admin-panel" class="admin-section">
            <h2>Swift Shipping Admin - Update Shipments</h2>
            <p>Password: <input type="password" id="adminPass" placeholder="Enter admin password"></p>
            <button onclick="loginAdmin()">Login</button>
            
            <div id="admin-content" style="display:none;">
                <h3>Add New International Shipment</h3>
                <input type="text" id="newTracking" placeholder="Tracking Code (e.g. SWIFT-20260420-005)">
                <input type="text" id="newCustomer" placeholder="Customer Name / Company">
                <input type="text" id="newOrigin" placeholder="Origin (e.g. Onitsha, Nigeria)">
                <input type="text" id="newDestination" placeholder="Destination (e.g. London, UK)">
                <button onclick="addNewOrder()">Add Shipment</button>

                <h3>Existing Shipments</h3>
                <div id="ordersList"></div>
            </div>
        </div>
    </div>

    <script>
        let orders = JSON.parse(localStorage.getItem('swiftOrders')) || {
            "SWIFT-20260415-001": {
                customer: "Chinedu Okeke",
                origin: "Onitsha, Nigeria",
                destination: "Dubai, UAE",
                status: "In Transit - Customs Clearance",
                location: "Lagos International Airport",
                updates: [
                    { time: "2026-04-14 09:15", status: "Order Received", loc: "Onitsha Shop" },
                    { time: "2026-04-15 11:30", status: "Picked Up", loc: "Onitsha" },
                    { time: "2026-04-15 18:45", status: "Departed Nigeria", loc: "Lagos Airport" },
                    { time: "2026-04-16 08:20", status: "In Transit", loc: "En Route to Dubai" }
                ]
            },
            "SWIFT-20260416-002": {
                customer: "Adaobi Eze",
                origin: "Onitsha, Nigeria",
                destination: "London, UK",
                status: "Delivered",
                location: "Delivered to recipient",
                updates: [
                    { time: "2026-04-13 10:00", status: "Order Received", loc: "Onitsha" },
                    { time: "2026-04-17 14:30", status: "Delivered", loc: "London, UK" }
                ]
            }
        };

        function saveOrders() {
            localStorage.setItem('swiftOrders', JSON.stringify(orders));
        }

        function trackOrder() {
            const code = document.getElementById('trackingCode').value.trim().toUpperCase();
            const resultDiv = document.getElementById('trackingResult');
            
            if (!orders[code]) {
                resultDiv.innerHTML = `<p style="color:red;">❌ Tracking code not found. Please check and try again or contact support.</p>`;
                return;
            }

            const order = orders[code];
            let html = `<h3 style="color:#003087;">Tracking: ${code}</h3>
                        <p><strong>Customer:</strong> ${order.customer}</p>
                        <p><strong>From:</strong> ${order.origin} → <strong>To:</strong> ${order.destination}</p>
                        <p><strong>Current Status:</strong> <span class="status">${order.status}</span></p>
                        <p><strong>Current Location:</strong> ${order.location}</p>
                        <h4>International Timeline</h4><div class="timeline">`;

            order.updates.forEach(u => {
                html += `<div class="timeline-item"><strong>${u.time}</strong><br>${u.status} — ${u.loc}</div>`;
            });
            html += `</div>`;
            resultDiv.innerHTML = html;
        }

        function showAdmin() {
            document.getElementById('admin-panel').style.display = 'block';
        }

        function loginAdmin() {
            const pass = document.getElementById('adminPass').value;
            if (pass === 'chibuike2244') {   // ← CHANGE THIS!
                document.getElementById('admin-content').style.display = 'block';
                loadOrdersList();
            } else {
                alert('Incorrect password. Default is chibuike2244 — change it in the code for security.');
            }
        }

        function loadOrdersList() {
            const listDiv = document.getElementById('ordersList');
            let html = '';
            for (let code in orders) {
                const o = orders[code];
                html += `<div style="padding:15px; margin:10px 0; background:#f9f9f9; border-radius:8px;">
                    <strong>${code}</strong> — ${o.customer}<br>
                    ${o.origin} → ${o.destination}<br>
                    Status: <span style="color:#388e3c;">${o.status}</span> | Location: ${o.location}<br>
                    <button onclick="updateOrder('${code}')" style="background:#003087; color:white; padding:8px 16px; margin-top:8px;">Update This Shipment</button>
                </div>`;
            }
            listDiv.innerHTML = html || '<p>No shipments yet. Add one above.</p>';
        }

        function addNewOrder() {
            const code = document.getElementById('newTracking').value.trim().toUpperCase();
            const customer = document.getElementById('newCustomer').value.trim();
            const origin = document.getElementById('newOrigin').value.trim() || "Onitsha, Nigeria";
            const dest = document.getElementById('newDestination').value.trim();
            
            if (!code || !customer || !dest) {
                alert('Tracking code, customer name, and destination are required!');
                return;
            }

            orders[code] = {
                customer: customer,
                origin: origin,
                destination: dest,
                status: "Order Received",
                location: "Onitsha, Nigeria",
                updates: [{ time: new Date().toLocaleString(), status: "Order Received", loc: "Onitsha, Nigeria" }]
            };
            saveOrders();
            alert('New international shipment added successfully!');
            loadOrdersList();
            // Clear fields
            document.getElementById('newTracking').value = '';
            document.getElementById('newCustomer').value = '';
            document.getElementById('newOrigin').value = '';
            document.getElementById('newDestination').value = '';
        }

        function updateOrder(code) {
            const newStatus = prompt('New Status (e.g. In Transit - At Airport, Customs Cleared, Delivered):', orders[code].status);
            const newLoc = prompt('New Location (e.g. Dubai Airport, London Hub):', orders[code].location);
            
            if (newStatus) orders[code].status = newStatus;
            if (newLoc) orders[code].location = newLoc;
            
            orders[code].updates.push({
                time: new Date().toLocaleString(),
                status: newStatus || orders[code].status,
                loc: newLoc || orders[code].location
            });
            
            saveOrders();
            alert('Shipment updated! Customer will see the latest timeline.');
            loadOrdersList();
        }

        // Global functions
        window.trackOrder = trackOrder;
        window.showAdmin = showAdmin;
        window.loginAdmin = loginAdmin;
        window.addNewOrder = addNewOrder;
        window.updateOrder = updateOrder;
    </script>
</body>
</html>
