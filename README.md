<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>نظام إدارة الشركة - مع حفظ البيانات</title>
<style>
    body { font-family: Arial, sans-serif; background: #f4f4f4; margin: 0; padding: 0; }
    h2 { text-align: center; margin-top: 20px; }
    .tab { display: none; padding: 20px; }
    .tab.active { display: block; }
    .tabs { text-align: center; margin-bottom: 10px; }
    .tabs button { padding: 10px 20px; margin: 5px; cursor: pointer; }
    input { padding: 5px; margin: 5px; }
    table { width: 100%; border-collapse: collapse; margin-top: 10px; background: #fff; }
    table, th, td { border: 1px solid #333; }
    th, td { padding: 8px; text-align: center; }
    .btn { padding: 5px 10px; margin: 5px; cursor: pointer; }
</style>
</head>
<body>

<h2>نظام إدارة الشركة</h2>
<div class="tabs">
    <button onclick="showTab('employees')">الموظفين</button>
    <button onclick="showTab('clients')">العملاء</button>
    <button onclick="showTab('products')">المنتجات</button>
    <button onclick="showTab('invoices')">الفواتير</button>
</div>

<!-- الموظفين -->
<div id="employees" class="tab active">
    <h3>الموظفين</h3>
    <input type="text" id="empName" placeholder="اسم الموظف">
    <input type="text" id="empPosition" placeholder="الوظيفة">
    <input type="number" id="empSalary" placeholder="الراتب">
    <button class="btn" onclick="addEmployee()">إضافة موظف</button>
    <button class="btn" onclick="updateEmployee()">تعديل الموظف</button>
    <button class="btn" onclick="deleteEmployee()">حذف الموظف</button>
    <table id="empTable">
        <thead>
            <tr><th>ID</th><th>الاسم</th><th>الوظيفة</th><th>الراتب</th></tr>
        </thead>
        <tbody></tbody>
    </table>
</div>

<!-- العملاء -->
<div id="clients" class="tab">
    <h3>العملاء</h3>
    <input type="text" id="clientName" placeholder="اسم العميل">
    <input type="email" id="clientEmail" placeholder="البريد الإلكتروني">
    <input type="text" id="clientPhone" placeholder="رقم الهاتف">
    <button class="btn" onclick="addClient()">إضافة عميل</button>
    <button class="btn" onclick="updateClient()">تعديل العميل</button>
    <button class="btn" onclick="deleteClient()">حذف العميل</button>
    <table id="clientTable">
        <thead>
            <tr><th>ID</th><th>الاسم</th><th>البريد الإلكتروني</th><th>الهاتف</th></tr>
        </thead>
        <tbody></tbody>
    </table>
</div>

<!-- المنتجات -->
<div id="products" class="tab">
    <h3>المنتجات</h3>
    <input type="text" id="prodName" placeholder="اسم المنتج">
    <input type="number" id="prodPrice" placeholder="السعر">
    <input type="number" id="prodStock" placeholder="الكمية">
    <button class="btn" onclick="addProduct()">إضافة منتج</button>
    <button class="btn" onclick="updateProduct()">تعديل المنتج</button>
    <button class="btn" onclick="deleteProduct()">حذف المنتج</button>
    <table id="prodTable">
        <thead>
            <tr><th>ID</th><th>الاسم</th><th>السعر</th><th>الكمية</th></tr>
        </thead>
        <tbody></tbody>
    </table>
</div>

<!-- الفواتير -->
<div id="invoices" class="tab">
    <h3>الفواتير</h3>
    <input type="number" id="invoiceClient" placeholder="Client ID">
    <input type="number" id="invoiceTotal" placeholder="Total Amount">
    <button class="btn" onclick="addInvoice()">إضافة فاتورة</button>
    <table id="invoiceTable">
        <thead>
            <tr><th>ID</th><th>Client ID</th><th>Total</th><th>Date</th></tr>
        </thead>
        <tbody></tbody>
    </table>
</div>

<script>
let employees=[], clients=[], products=[], invoices=[];
let selectedEmp=-1, selectedClient=-1, selectedProd=-1;

// تحميل البيانات من LocalStorage
function loadData(){
    employees=JSON.parse(localStorage.getItem('employees')||'[]');
    clients=JSON.parse(localStorage.getItem('clients')||'[]');
    products=JSON.parse(localStorage.getItem('products')||'[]');
    invoices=JSON.parse(localStorage.getItem('invoices')||'[]');
}
function saveData(){
    localStorage.setItem('employees', JSON.stringify(employees));
    localStorage.setItem('clients', JSON.stringify(clients));
    localStorage.setItem('products', JSON.stringify(products));
    localStorage.setItem('invoices', JSON.stringify(invoices));
}

function showTab(tabId){
    document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
    document.getElementById(tabId).classList.add('active');
}

// ======== الموظفين ========
function addEmployee(){
    let name=document.getElementById('empName').value;
    let position=document.getElementById('empPosition').value;
    let salary=document.getElementById('empSalary').value;
    if(!name||!position||!salary){ alert("جميع الحقول مطلوبة!"); return; }
    let id = employees.length ? employees[employees.length-1].id +1 : 1;
    employees.push({id,name,position,salary});
    saveData(); renderEmployees();
}

function updateEmployee(){
    if(selectedEmp<0){ alert("اختر موظف للتعديل"); return; }
    let name=document.getElementById('empName').value;
    let position=document.getElementById('empPosition').value;
    let salary=document.getElementById('empSalary').value;
    if(!name||!position||!salary){ alert("جميع الحقول مطلوبة!"); return; }
    employees[selectedEmp]={...employees[selectedEmp], name, position, salary};
    saveData(); renderEmployees();
}

function deleteEmployee(){
    if(selectedEmp<0){ alert("اختر موظف للحذف"); return; }
    employees.splice(selectedEmp,1); selectedEmp=-1; saveData(); renderEmployees();
}

function renderEmployees(){
    let tbody=document.querySelector('#empTable tbody'); tbody.innerHTML='';
    employees.forEach((e,i)=>{
        let row=tbody.insertRow();
        row.insertCell(0).innerText=e.id;
        row.insertCell(1).innerText=e.name;
        row.insertCell(2).innerText=e.position;
        row.insertCell(3).innerText=e.salary;
        row.onclick=()=>{selectedEmp=i; document.getElementById('empName').value=e.name; document.getElementById('empPosition').value=e.position; document.getElementById('empSalary').value=e.salary;}
    });
}

// ======== العملاء ========
function addClient(){
    let name=document.getElementById('clientName').value;
    let email=document.getElementById('clientEmail').value;
    let phone=document.getElementById('clientPhone').value;
    if(!name){ alert("الاسم مطلوب!"); return; }
    let id = clients.length ? clients[clients.length-1].id+1 : 1;
    clients.push({id,name,email,phone});
    saveData(); renderClients();
}

function updateClient(){
    if(selectedClient<0){ alert("اختر العميل للتعديل"); return; }
    let name=document.getElementById('clientName').value;
    let email=document.getElementById('clientEmail').value;
    let phone=document.getElementById('clientPhone').value;
    if(!name){ alert("الاسم مطلوب!"); return; }
    clients[selectedClient]={...clients[selectedClient], name,email,phone};
    saveData(); renderClients();
}

function deleteClient(){
    if(selectedClient<0){ alert("اختر العميل للحذف"); return; }
    clients.splice(selectedClient,1); selectedClient=-1; saveData(); renderClients();
}

function renderClients(){
    let tbody=document.querySelector('#clientTable tbody'); tbody.innerHTML='';
    clients.forEach((c,i)=>{
        let row=tbody.insertRow();
        row.insertCell(0).innerText=c.id;
        row.insertCell(1).innerText=c.name;
        row.insertCell(2).innerText=c.email;
        row.insertCell(3).innerText=c.phone;
        row.onclick=()=>{selectedClient=i; document.getElementById('clientName').value=c.name; document.getElementById('clientEmail').value=c.email; document.getElementById('clientPhone').value=c.phone;}
    });
}

// ======== المنتجات ========
function addProduct(){
    let name=document.getElementById('prodName').value;
    let price=document.getElementById('prodPrice').value;
    let stock=document.getElementById('prodStock').value;
    if(!name||!price||!stock){ alert("جميع الحقول مطلوبة!"); return; }
    let id = products.length ? products[products.length-1].id+1 : 1;
    products.push({id,name,price,stock});
    saveData(); renderProducts();
}

function updateProduct(){
    if(selectedProd<0){ alert("اختر المنتج للتعديل"); return; }
    let name=document.getElementById('prodName').value;
    let price=document.getElementById('prodPrice').value;
    let stock=document.getElementById('prodStock').value;
    if(!name||!price||!stock){ alert("جميع الحقول مطلوبة!"); return; }
    products[selectedProd]={...products[selectedProd], name, price, stock};
    saveData(); renderProducts();
}

function deleteProduct(){
    if(selectedProd<0){ alert("اختر المنتج للحذف"); return; }
    products.splice(selectedProd,1); selectedProd=-1; saveData(); renderProducts();
}

function renderProducts(){
    let tbody=document.querySelector('#prodTable tbody'); tbody.innerHTML='';
    products.forEach((p,i)=>{
        let row=tbody.insertRow();
        row.insertCell(0).innerText=p.id;
        row.insertCell(1).innerText=p.name;
        row.insertCell(2).innerText=p.price;
        row.insertCell(3).innerText=p.stock;
        row.onclick=()=>{selectedProd=i; document.getElementById('prodName').value=p.name; document.getElementById('prodPrice').value=p.price; document.getElementById('prodStock').value=p.stock;}
    });
}

// ======== الفواتير ========
function addInvoice(){
    let client=document.getElementById('invoiceClient').value;
    let total=document.getElementById('invoiceTotal').value;
    if(!client||!total){ alert("جميع الحقول مطلوبة!"); return; }
    let id = invoices.length ? invoices[invoices.length-1].id+1 :1;
    let date=new Date().toISOString().split('T')[0];
    invoices.push({id, client, total, date});
    saveData(); renderInvoices();
    document.getElementById('invoiceClient').value=''; document.getElementById('invoiceTotal').value='';
}

function renderInvoices(){
    let tbody=document.querySelector('#invoiceTable tbody'); tbody.innerHTML='';
    invoices.forEach(i=>{
        let row=tbody.insertRow();
        row.insertCell(0).innerText=i.id;
        row.insertCell(1).innerText=i.client;
        row.insertCell(2).innerText=i.total;
        row.insertCell(3).innerText=i.date;
    });
}

// ======== بدء التطبيق ========
loadData(); renderEmployees(); renderClients(); renderProducts(); renderInvoices();
</script>

</body>
</html>
