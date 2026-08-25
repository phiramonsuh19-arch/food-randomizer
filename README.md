<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ระบบสุ่มเมนูอาหารและสั่งอาหาร</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    <!-- Google Fonts: Prompt -->
    <link href="https://fonts.googleapis.com/css2?family=Prompt:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Prompt', sans-serif; }
    </style>
</head>
<body class="bg-purple-50 min-h-screen text-slate-800 flex flex-col">

    <!-- Navbar -->
    <header class="bg-purple-700 text-white shadow-md sticky top-0 z-40">
        <div class="max-w-5xl mx-auto px-4 py-3 flex justify-between items-center">
            <div class="flex items-center space-x-2">
                <span class="text-2xl">🍲</span>
                <h1 class="text-lg md:text-xl font-bold">ระบบสุ่มและสั่งเมนูอาหาร</h1>
            </div>
            <div class="flex items-center space-x-2">
                <button onclick="openOrdersModal()" class="relative bg-purple-600 hover:bg-purple-500 text-white px-3 py-2 rounded-xl text-sm font-medium transition flex items-center space-x-1 shadow">
                    <span>🔔 คำสั่งซื้อ</span>
                    <span id="orderBadge" class="absolute -top-1 -right-1 bg-rose-500 text-white text-xs px-1.5 py-0.5 rounded-full hidden">0</span>
                </button>
                <button onclick="openShareModal()" class="bg-purple-800 hover:bg-purple-900 text-white px-3 py-2 rounded-xl text-sm font-medium transition flex items-center space-x-1 shadow">
                    <span>🔗 ส่งให้เพื่อน</span>
                </button>
                <button onclick="openAddMenuModal()" class="bg-white text-purple-700 hover:bg-purple-100 px-3 py-2 rounded-xl text-sm font-semibold transition shadow">
                    ➕ เพิ่มเมนู
                </button>
            </div>
        </div>
    </header>

    <!-- Main Container -->
    <main class="max-w-5xl mx-auto px-4 py-6 flex-1 w-full grid grid-cols-1 md:grid-cols-3 gap-6">
        
        <!-- Left Section: Randomizer & Filter -->
        <div class="md:col-span-2 space-y-6">
            <div class="bg-white p-6 rounded-2xl shadow-sm border border-purple-100">
                <h2 class="text-lg font-bold text-purple-900 mb-4 flex items-center">
                    <span class="mr-2">🎲</span> สุ่มเมนูอาหารตามใจคุณ
                </h2>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 mb-4">
                    <div>
                        <label class="block text-xs font-medium text-slate-600 mb-1">ชื่อเล่นของคุณ (สำหรับสั่งอาหาร)</label>
                        <input type="text" id="nicknameInput" placeholder="เช่น คุณเอ, น้องบี" class="w-full px-3 py-2 border border-slate-200 rounded-xl focus:ring-2 focus:ring-purple-500 focus:outline-none text-sm">
                    </div>
                    <div>
                        <label class="block text-xs font-medium text-slate-600 mb-1">กรองประเภทอาหาร</label>
                        <select id="filterCategory" onchange="filterMenus()" class="w-full px-3 py-2 border border-slate-200 rounded-xl focus:ring-2 focus:ring-purple-500 focus:outline-none text-sm bg-white">
                            <option value="all">ทั้งหมด</option>
                            <option value="จานเดียว">จานเดียว</option>
                            <option value="ต้ม/แกง">ต้ม/แกง</option>
                            <option value="ของทอด/ย่าง">ของทอด/ย่าง</option>
                            <option value="เส้น/ก๋วยเตี๋ยว">เส้น/ก๋วยเตี๋ยว</option>
                            <option value="สลัด">สลัด</option>
                            <option value="ของหวาน/เครื่องดื่ม">ของหวาน/เครื่องดื่ม</option>
                        </select>
                    </div>
                </div>

                <!-- Random Result Display Area -->
                <div id="randomResultBox" class="bg-purple-50/70 border-2 border-dashed border-purple-200 rounded-2xl p-6 text-center transition-all">
                    <div class="text-4xl mb-2">🍽️</div>
                    <h3 id="resultTitle" class="text-xl font-bold text-purple-900 mb-1">ยังไม่ได้สุ่มเมนู</h3>
                    <p id="resultDesc" class="text-sm text-slate-500 mb-4">กดปุ่มด้านล่างเพื่อเริ่มสุ่มเมนูอาหารที่คุณต้องการ</p>
                    <button onclick="startRandomize()" class="bg-purple-600 hover:bg-purple-700 text-white font-medium px-6 py-2.5 rounded-xl shadow-md transition transform active:scale-95">
                        🎲 สุ่มเมนูเลย!
                    </button>
                </div>

                <!-- Selected Item Customization -->
                <div id="customizationSection" class="mt-6 hidden bg-white border border-purple-200 rounded-xl p-4 shadow-sm">
                    <h4 class="font-semibold text-purple-900 mb-2 text-sm flex items-center justify-between">
                        <span>📝 ปรับแต่งเมนูที่เลือก</span>
                        <span id="selectedMenuPrice" class="text-purple-600 font-bold"></span>
                    </h4>
                    <div class="mb-3">
                        <label class="block text-xs font-medium text-slate-600 mb-1">เลือก Topping / Add-on เสริม:</label>
                        <div id="toppingsListContainer" class="flex flex-wrap gap-2"></div>
                    </div>
                    <div class="mb-3">
                        <label class="block text-xs font-medium text-slate-600 mb-1">หมายเหตุถึงร้านค้า:</label>
                        <input type="text" id="orderNoteInput" placeholder="เช่น ไม่ใส่ผัก, เผ็ดน้อยพิเศษ, แยกน้ำซุป" class="w-full px-3 py-2 border border-slate-200 rounded-xl text-sm focus:ring-2 focus:ring-purple-500 focus:outline-none">
                    </div>
                    <button onclick="submitOrder()" class="w-full bg-emerald-600 hover:bg-emerald-700 text-white font-medium py-2.5 rounded-xl transition shadow text-sm">
                        ✅ ยืนยันส่งออร์เดอร์ให้ร้านค้า
                    </button>
                </div>
            </div>
        </div>

        <!-- Right Section: Menu Directory & Management -->
        <div class="space-y-6">
            <div class="bg-white p-5 rounded-2xl shadow-sm border border-purple-100 flex flex-col h-[600px]">
                <div class="flex justify-between items-center mb-3">
                    <h3 class="font-bold text-purple-900 text-base">📋 รายการเมนูทั้งหมด</h3>
                    <span id="menuCountBadge" class="bg-purple-100 text-purple-700 text-xs px-2 py-1 rounded-full font-semibold">0 เมนู</span>
                </div>
                
                <div class="mb-3">
                    <input type="text" id="searchMenuInput" oninput="filterMenus()" placeholder="ค้นหาชื่อเมนู..." class="w-full px-3 py-1.5 border border-slate-200 rounded-xl text-sm focus:ring-2 focus:ring-purple-500 focus:outline-none">
                </div>

                <div id="menuListContainer" class="flex-1 overflow-y-auto space-y-2 pr-1"></div>
            </div>
        </div>
    </main>

    <!-- Modal: Add / Edit Menu -->
    <div id="menuModal" class="fixed inset-0 bg-black/50 hidden z-50 flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-xl max-h-[90vh] overflow-y-auto">
            <h3 id="modalTitleText" class="text-lg font-bold text-purple-900 mb-4">➕ เพิ่มเมนูอาหารใหม่</h3>
            <input type="hidden" id="editMenuId">
            <div class="space-y-4">
                <div>
                    <label class="block text-xs font-medium text-slate-600 mb-1">ชื่อเมนูอาหาร</label>
                    <input type="text" id="menuNameInput" placeholder="เช่น ข้าวผัดกระเพรา" class="w-full px-3 py-2 border border-slate-200 rounded-xl text-sm focus:ring-2 focus:ring-purple-500 focus:outline-none">
                </div>
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-medium text-slate-600 mb-1">ราคาเริ่มต้น (บาท)</label>
                        <input type="number" id="menuPriceInput" placeholder="50" class="w-full px-3 py-2 border border-slate-200 rounded-xl text-sm focus:ring-2 focus:ring-purple-500 focus:outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-medium text-slate-600 mb-1">ประเภทอาหาร</label>
                        <select id="menuCategoryInput" class="w-full px-3 py-2 border border-slate-200 rounded-xl text-sm focus:ring-2 focus:ring-purple-500 focus:outline-none bg-white">
                            <option value="จานเดียว">จานเดียว</option>
                            <option value="ต้ม/แกง">ต้ม/แกง</option>
                            <option value="ของทอด/ย่าง">ของทอด/ย่าง</option>
                            <option value="เส้น/ก๋วยเตี๋ยว">เส้น/ก๋วยเตี๋ยว</option>
                            <option value="สลัด">สลัด</option>
                            <option value="ของหวาน/เครื่องดื่ม">ของหวาน/เครื่องดื่ม</option>
                        </select>
                    </div>
                </div>

                <div>
                    <label class="block text-xs font-medium text-slate-600 mb-1">Topping / Add-on เพิ่มเติม (ชื่อและราคา)</label>
                    <div id="toppingInputsContainer" class="space-y-2 mb-2">
                        <div class="flex gap-2 topping-row">
                            <input type="text" placeholder="ชื่อท็อปปิ้ง เช่น ไข่ดาว" class="flex-1 px-3 py-1.5 border border-slate-200 rounded-xl text-sm top-name">
                            <input type="number" placeholder="ราคา" class="w-20 px-3 py-1.5 border border-slate-200 rounded-xl text-sm top-price">
                            <button type="button" onclick="removeToppingRow(this)" class="text-rose-500 px-2 py-1 text-sm font-bold">✕</button>
                        </div>
                    </div>
                    <button type="button" onclick="addToppingRow()" class="text-xs text-purple-600 font-semibold hover:underline">+ เพิ่มรายการ Topping อีก</button>
                </div>

                <div class="flex space-x-2 pt-2">
                    <button onclick="closeMenuModal()" class="flex-1 bg-slate-100 hover:bg-slate-200 text-slate-700 py-2 rounded-xl text-sm font-medium transition">ยกเลิก</button>
                    <button onclick="saveMenu()" class="flex-1 bg-purple-600 hover:bg-purple-700 text-white py-2 rounded-xl text-sm font-medium transition shadow">บันทึกเมนู</button>
                </div>
            </div>
        </div>
    </div>

    <!-- Modal: Orders Notification Box -->
    <div id="ordersModal" class="fixed inset-0 bg-black/50 hidden z-50 flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-lg w-full p-6 shadow-xl max-h-[85vh] flex flex-col">
            <div class="flex justify-between items-center mb-4">
                <h3 class="text-lg font-bold text-purple-900">🔔 รายการคำสั่งซื้อจากลูกค้า</h3>
                <button onclick="closeOrdersModal()" class="text-slate-400 hover:text-slate-600 font-bold text-lg">✕</button>
            </div>
            <div id="ordersListContainer" class="flex-1 overflow-y-auto space-y-3 pr-1">
                <p class="text-center text-sm text-slate-400 py-8">ยังไม่มีคำสั่งซื้อเข้ามาในขณะนี้</p>
            </div>
        </div>
    </div>

    <!-- Modal: Share Link Info -->
    <div id="shareModal" class="fixed inset-0 bg-black/50 hidden z-50 flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-xl">
            <h3 class="text-lg font-bold text-purple-900 mb-2">🔗 ส่งลิงก์ให้เพื่อนเล่น</h3>
            <p class="text-xs text-slate-500 mb-4">คัดลอกลิงก์ด้านล่างเพื่อแชร์ให้เพื่อนของคุณเข้ามาสุ่มและสั่งอาหารได้ทันที:</p>
            <div class="flex gap-2 mb-4">
                <input type="text" id="shareLinkInput" readonly class="flex-1 px-3 py-2 border border-slate-200 rounded-xl text-xs bg-slate-50 select-all" value="">
                <button onclick="copyShareLink()" class="bg-purple-600 hover:bg-purple-700 text-white px-4 py-2 rounded-xl text-xs font-medium transition">คัดลอก</button>
            </div>
            <button onclick="closeShareModal()" class="w-full bg-slate-100 hover:bg-slate-200 text-slate-700 py-2 rounded-xl text-sm font-medium transition">ปิดหน้าต่าง</button>
        </div>
    </div>

    <!-- Custom Alert Modal -->
    <div id="alertModal" class="fixed inset-0 bg-black/50 hidden z-50 flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-xs w-full p-5 shadow-xl text-center">
            <div id="alertIcon" class="text-3xl mb-2">⚠️</div>
            <p id="alertMessage" class="text-sm text-slate-700 mb-4">ข้อความแจ้งเตือน</p>
            <button onclick="closeAlert()" class="w-full bg-purple-600 hover:bg-purple-700 text-white py-2 rounded-xl text-sm font-medium transition">ตกลง</button>
        </div>
    </div>

    <footer class="text-center py-4 text-xs text-slate-400 border-t border-purple-100 mt-auto">
        ระบบสุ่มเมนูอาหารและจัดการออร์เดอร์ © 2026
    </footer>

    <!-- App Logic Script -->
    <script>
        let menus = [
            { id: 'm1', name: 'ข้าวผัดกระเพราหมูสับไข่ดาว', price: 60, category: 'จานเดียว', toppings: [{name:'ไข่ดาวกรอบ', price:10}, {name:'พิเศษหมู', price:15}] },
            { id: 'm2', name: 'ต้มยำกุ้งน้ำใส', price: 120, category: 'ต้ม/แกง', toppings: [{name:'เห็ดออรินจิ', price:20}] },
            { id: 'm3', name: 'ส้มตำไทยปูปลาร้า', price: 50, category: 'สลัด', toppings: [{name:'ไข่เค็ม', price:15}, {name:'แคบหมู', price:10}] },
            { id: 'm4', name: 'ก๋วยเตี๋ยวเรือน้ำตกหมู', price: 50, category: 'เส้น/ก๋วยเตี๋ยว', toppings: [{name:'ลูกชิ้นเพิ่ม', price:15}, {name:'กากหมู', price:10}] }
        ];

        let orders = [];
        let currentSelectedMenu = null;

        window.onload = function() {
            loadLocalMenus();
            renderMenus();
            document.getElementById('shareLinkInput').value = window.location.href;
        };

        function showAlert(msg, icon = '⚠️') {
            document.getElementById('alertMessage').innerText = msg;
            document.getElementById('alertIcon').innerText = icon;
            document.getElementById('alertModal').classList.remove('hidden');
        }

        function closeAlert() {
            document.getElementById('alertModal').classList.add('hidden');
        }

        function loadLocalMenus() {
            const saved = localStorage.getItem('app_food_menus');
            if (saved) {
                try { menus = JSON.parse(saved); } catch(e) {}
            }
        }

        function saveLocalMenus() {
            localStorage.setItem('app_food_menus', JSON.stringify(menus));
        }

        function renderMenus() {
            const filterCat = document.getElementById('filterCategory').value;
            const searchKeyword = document.getElementById('searchMenuInput').value.toLowerCase();
            const container = document.getElementById('menuListContainer');
            
            const filtered = menus.filter(m => {
                const matchCat = (filterCat === 'all' || m.category === filterCat);
                const matchSearch = m.name.toLowerCase().includes(searchKeyword);
                return matchCat && matchSearch;
            });

            document.getElementById('menuCountBadge').innerText = `${filtered.length} เมนู`;

            if (filtered.length === 0) {
                container.innerHTML = `<p class="text-center text-xs text-slate-400 py-6">ไม่พบรายการเมนู</p>`;
                return;
            }

            container.innerHTML = filtered.map(m => `
                <div class="bg-purple-50/50 hover:bg-purple-50 border border-purple-100 p-3 rounded-xl flex justify-between items-center transition">
                    <div class="flex-1 pr-2">
                        <div class="font-semibold text-sm text-purple-900">${m.name}</div>
                        <div class="text-xs text-slate-500 flex items-center space-x-2 mt-0.5">
                            <span class="bg-purple-200 text-purple-800 px-1.5 py-0.5 rounded text-[10px] font-medium">${m.category}</span>
                            <span class="text-purple-700 font-bold">฿${m.price}</span>
                        </div>
                        ${m.toppings && m.toppings.length > 0 ? `<div class="text-[11px] text-slate-400 mt-1">ท็อปปิ้ง: ${m.toppings.map(t=>`${t.name}(+${t.price})`).join(', ')}</div>` : ''}
                    </div>
                    <div class="flex space-x-1">
                        <button onclick="editMenu('${m.id}')" class="p-1.5 text-slate-400 hover:text-purple-600 transition text-xs" title="แก้ไข">✏️</button>
                        <button onclick="deleteMenu('${m.id}')" class="p-1.5 text-slate-400 hover:text-rose-600 transition text-xs" title="ลบ">🗑️</button>
                    </div>
                </div>
            `).join('');
        }

        function filterMenus() {
            renderMenus();
        }

        function startRandomize() {
            const filterCat = document.getElementById('filterCategory').value;
            const available = filterCat === 'all' ? menus : menus.filter(m => m.category === filterCat);

            if (available.length === 0) {
                showAlert('ไม่พบเมนูในหมวดหมู่นี้ กรุณาเพิ่มเมนูก่อนกดสุ่มค่ะ');
                return;
            }

            const box = document.getElementById('randomResultBox');
            box.classList.add('animate-pulse');

            let count = 0;
            const interval = setInterval(() => {
                const randomItem = available[Math.floor(Math.random() * available.length)];
                document.getElementById('resultTitle').innerText = randomItem.name;
                document.getElementById('resultDesc').innerText = `ประเภท: ${randomItem.category} | ราคาเริ่มต้น: ฿${randomItem.price}`;
                count++;
                if (count > 10) {
                    clearInterval(interval);
                    box.classList.remove('animate-pulse');
                    currentSelectedMenu = randomItem;
                    showCustomization(randomItem);
                }
            }, 80);
        }

        function showCustomization(menu) {
            const section = document.getElementById('customizationSection');
            section.classList.remove('hidden');
            document.getElementById('selectedMenuPrice').innerText = `฿${menu.price}`;
            
            const toppingsContainer = document.getElementById('toppingsListContainer');
            if (menu.toppings && menu.toppings.length > 0) {
                toppingsContainer.innerHTML = menu.toppings.map((t, idx) => `
                    <label class="inline-flex items-center bg-purple-50 border border-purple-200 px-2.5 py-1.5 rounded-xl text-xs cursor-pointer hover:bg-purple-100 transition">
                        <input type="checkbox" name="selectedTopping" value="${t.name}" data-price="${t.price}" class="rounded text-purple-600 focus:ring-purple-500 mr-1.5">
                        <span>${t.name} (+฿${t.price})</span>
                    </label>
                `).join('');
            } else {
                toppingsContainer.innerHTML = `<span class="text-xs text-slate-400 italic">ไม่มี Topping เพิ่มเติมสำหรับเมนูนี้</span>`;
            }
        }

        function submitOrder() {
            const nickname = document.getElementById('nicknameInput').value.trim();
            if (!nickname) {
                showAlert('กรุณากรอก "ชื่อเล่นของคุณ" ก่อนกดสั่งอาหารค่ะ');
                document.getElementById('nicknameInput').focus();
                return;
            }

            if (!currentSelectedMenu) {
                showAlert('กรุณากดสุ่มเมนูก่อนทำการสั่งอาหาร');
                return;
            }

            const selectedToppings = [];
            let extraPrice = 0;
            document.querySelectorAll('input[name="selectedTopping"]:checked').forEach(cb => {
                selectedToppings.push(cb.value);
                extraPrice += parseFloat(cb.dataset.price || 0);
            });

            const note = document.getElementById('orderNoteInput').value.trim();
            const totalPrice = currentSelectedMenu.price + extraPrice;

            const newOrder = {
                id: 'ord_' + Date.now(),
                nickname: nickname,
                menuName: currentSelectedMenu.name,
                basePrice: currentSelectedMenu.price,
                toppings: selectedToppings,
                totalPrice: totalPrice,
                note: note || 'ไม่มี',
                time: new Date().toLocaleTimeString('th-TH', { hour: '2-digit', minute: '2-digit' })
            };

            orders.unshift(newOrder);
            updateOrderBadge();
            renderOrdersList();

            showAlert(`ส่งออร์เดอร์สำเร็จ! ขอบคุณคุณ ${nickname} สำหรับคำสั่งซื้อ ${currentSelectedMenu.name}`, '🎉');
            
            document.getElementById('orderNoteInput').value = '';
            document.getElementById('customizationSection').classList.add('hidden');
            currentSelectedMenu = null;
        }

        function updateOrderBadge() {
            const badge = document.getElementById('orderBadge');
            if (orders.length > 0) {
                badge.innerText = orders.length;
                badge.classList.remove('hidden');
            } else {
                badge.classList.add('hidden');
            }
        }

        function renderOrdersList() {
            const container = document.getElementById('ordersListContainer');
            if (orders.length === 0) {
                container.innerHTML = `<p class="text-center text-sm text-slate-400 py-8">ยังไม่มีคำสั่งซื้อเข้ามาในขณะนี้</p>`;
                return;
            }

            container.innerHTML = orders.map(o => `
                <div class="bg-purple-50/60 border border-purple-100 p-3.5 rounded-xl space-y-1">
                    <div class="flex justify-between items-center">
                        <span class="font-bold text-sm text-purple-900">👤 ${o.nickname}</span>
                        <span class="text-xs text-slate-400">${o.time}</span>
                    </div>
                    <div class="text-sm font-semibold text-slate-700">🍜 เมนู: ${o.menuName}</div>
                    ${o.toppings.length > 0 ? `<div class="text-xs text-purple-700">Topping: ${o.toppings.join(', ')}</div>` : ''}
                    <div class="text-xs text-slate-600">หมายเหตุ: <span class="italic text-slate-500">${o.note}</span></div>
                    <div class="flex justify-between items-center pt-1 border-t border-purple-100 mt-2">
                        <span class="text-xs font-bold text-emerald-600">ราคารวม: ฿${o.totalPrice}</span>
                        <button onclick="removeOrder('${o.id}')" class="text-xs text-rose-500 hover:underline">ลบออร์เดอร์</button>
                    </div>
                </div>
            `).join('');
        }

        function removeOrder(id) {
            orders = orders.filter(o => o.id !== id);
            updateOrderBadge();
            renderOrdersList();
        }

        function openAddMenuModal() {
            document.getElementById('modalTitleText').innerText = '➕ เพิ่มเมนูอาหารใหม่';
            document.getElementById('editMenuId').value = '';
            document.getElementById('menuNameInput').value = '';
            document.getElementById('menuPriceInput').value = '';
            document.getElementById('menuCategoryInput').value = 'จานเดียว';
            document.getElementById('toppingInputsContainer').innerHTML = `
                <div class="flex gap-2 topping-row">
                    <input type="text" placeholder="ชื่อท็อปปิ้ง เช่น ไข่ดาว" class="flex-1 px-3 py-1.5 border border-slate-200 rounded-xl text-sm top-name">
                    <input type="number" placeholder="ราคา" class="w-20 px-3 py-1.5 border border-slate-200 rounded-xl text-sm top-price">
                    <button type="button" onclick="removeToppingRow(this)" class="text-rose-500 px-2 py-1 text-sm font-bold">✕</button>
                </div>
            `;
            document.getElementById('menuModal').classList.remove('hidden');
        }

        function editMenu(id) {
            const m = menus.find(item => item.id === id);
            if (!m) return;

            document.getElementById('modalTitleText').innerText = '✏️ แก้ไขเมนูอาหาร';
            document.getElementById('editMenuId').value = m.id;
            document.getElementById('menuNameInput').value = m.name;
            document.getElementById('menuPriceInput').value = m.price;
            document.getElementById('menuCategoryInput').value = m.category;

            const container = document.getElementById('toppingInputsContainer');
            if (m.toppings && m.toppings.length > 0) {
                container.innerHTML = m.toppings.map(t => `
                    <div class="flex gap-2 topping-row">
                        <input type="text" value="${t.name}" placeholder="ชื่อท็อปปิ้ง" class="flex-1 px-3 py-1.5 border border-slate-200 rounded-xl text-sm top-name">
                        <input type="number" value="${t.price}" placeholder="ราคา" class="w-20 px-3 py-1.5 border border-slate-200 rounded-xl text-sm top-price">
                        <button type="button" onclick="removeToppingRow(this)" class="text-rose-500 px-2 py-1 text-sm font-bold">✕</button>
                    </div>
                `).join('');
            } else {
                container.innerHTML = `
                    <div class="flex gap-2 topping-row">
                        <input type="text" placeholder="ชื่อท็อปปิ้ง เช่น ไข่ดาว" class="flex-1 px-3 py-1.5 border border-slate-200 rounded-xl text-sm top-name">
                        <input type="number" placeholder="ราคา" class="w-20 px-3 py-1.5 border border-slate-200 rounded-xl text-sm top-price">
                        <button type="button" onclick="removeToppingRow(this)" class="text-rose-500 px-2 py-1 text-sm font-bold">✕</button>
                    </div>
                `;
            }

            document.getElementById('menuModal').classList.remove('hidden');
        }

        function closeMenuModal() {
            document.getElementById('menuModal').classList.add('hidden');
        }

        function addToppingRow() {
            const container = document.getElementById('toppingInputsContainer');
            const row = document.createElement('div');
            row.className = 'flex gap-2 topping-row';
            row.innerHTML = `
                <input type="text" placeholder="ชื่อท็อปปิ้งเสริม" class="flex-1 px-3 py-1.5 border border-slate-200 rounded-xl text-sm top-name">
                <input type="number" placeholder="ราคา" class="w-20 px-3 py-1.5 border border-slate-200 rounded-xl text-sm top-price">
                <button type="button" onclick="removeToppingRow(this)" class="text-rose-500 px-2 py-1 text-sm font-bold">✕</button>
            `;
            container.appendChild(row);
        }

        function removeToppingRow(btn) {
            const rows = document.querySelectorAll('.topping-row');
            if (rows.length > 1) {
                btn.closest('.topping-row').remove();
            } else {
                btn.closest('.topping-row').querySelector('.top-name').value = '';
                btn.closest('.topping-row').querySelector('.top-price').value = '';
            }
        }

        function saveMenu() {
            const id = document.getElementById('editMenuId').value;
            const name = document.getElementById('menuNameInput').value.trim();
            const price = parseFloat(document.getElementById('menuPriceInput').value);
            const category = document.getElementById('menuCategoryInput').value;

            if (!name || isNaN(price)) {
                showAlert('กรุณากรอกชื่อเมนูและราคาให้ถูกต้องค่ะ');
                return;
            }

            const toppings = [];
            document.querySelectorAll('.topping-row').forEach(row => {
                const tName = row.querySelector('.top-name').value.trim();
                const tPrice = parseFloat(row.querySelector('.top-price').value) || 0;
                if (tName) {
                    toppings.push({ name: tName, price: tPrice });
                }
            });

            if (id) {
                const index = menus.findIndex(m => m.id === id);
                if (index !== -1) {
                    menus[index] = { id, name, price, category, toppings };
                }
            } else {
                const newMenu = {
                    id: 'm_' + Date.now(),
                    name,
                    price,
                    category,
                    toppings
                };
                menus.push(newMenu);
            }

            saveLocalMenus();
            renderMenus();
            closeMenuModal();
            showAlert('บันทึกเมนูอาหารเรียบร้อยแล้วค่ะ', '✨');
        }

        function deleteMenu(id) {
            menus = menus.filter(m => m.id !== id);
            saveLocalMenus();
            renderMenus();
            showAlert('ลบเมนูเรียบร้อยแล้ว');
        }

        function openOrdersModal() {
            renderOrdersList();
            document.getElementById('ordersModal').classList.remove('hidden');
        }

        function closeOrdersModal() {
            document.getElementById('ordersModal').classList.add('hidden');
        }

        function openShareModal() {
            document.getElementById('shareLinkInput').value = window.location.href;
            document.getElementById('shareModal').classList.remove('hidden');
        }

        function closeShareModal() {
            document.getElementById('shareModal').classList.add('hidden');
        }

        function copyShareLink() {
            const input = document.getElementById('shareLinkInput');
            input.select();
            input.setSelectionRange(0, 99999);
            document.execCommand('copy');
            showAlert('คัดลอกลิงก์เรียบร้อยแล้ว นำไปส่งให้เพื่อนได้เลย!', '📋');
        }
    </script>
</body>
</html>
