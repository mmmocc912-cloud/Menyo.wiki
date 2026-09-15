<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>منيو بهبوري برجر | Bahboury Burger</title>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;700;900&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary-red: #8B1E28;
            --accent-orange: #E07A2B;
            --bg-color: #Fdf8f5;
            --text-dark: #333;
            --text-light: #fff;
        }

        body {
            font-family: 'Cairo', sans-serif;
            background-color: var(--bg-color);
            color: var(--text-dark);
            margin: 0;
            padding: 0;
        }

        /* Header Styles */
        header {
            background-color: var(--primary-red);
            color: var(--text-light);
            text-align: center;
            padding: 2rem 1rem;
            border-bottom: 5px solid var(--accent-orange);
        }

        header h1 {
            font-size: 3rem;
            margin: 0;
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        header p {
            font-size: 1.2rem;
            color: var(--accent-orange);
            font-weight: 700;
            margin-top: 5px;
        }

        .combo-banner {
            background-color: #ffcc00;
            color: #d32f2f;
            text-align: center;
            padding: 12px;
            font-weight: bold;
            font-size: 1.1rem;
            line-height: 1.5;
        }

        .fries-note {
            text-align: center;
            background-color: var(--primary-red);
            color: white;
            padding: 8px;
            font-weight: bold;
            font-size: 1rem;
            margin: 0 auto;
        }

        /* Container & Grid */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 2rem 1rem;
        }

        .section-title {
            text-align: center;
            color: var(--accent-orange);
            font-size: 2.5rem;
            margin-bottom: 0.5rem;
            text-transform: uppercase;
            margin-top: 3rem;
            text-shadow: 1px 1px 2px rgba(0,0,0,0.1);
        }

        .section-subtitle {
            text-align: center;
            color: var(--primary-red);
            font-weight: bold;
            margin-bottom: 2rem;
            font-size: 1.1rem;
        }

        .menu-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
            margin-bottom: 2rem;
        }

        .small-items-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
        }

        /* Card Styles */
        .card {
            background: #fff;
            border-radius: 15px;
            padding: 20px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
            border: 2px solid transparent;
            transition: transform 0.3s, border-color 0.3s;
            display: flex;
            flex-direction: column;
        }

        .card:hover {
            transform: translateY(-5px);
            border-color: var(--accent-orange);
        }

        .card h3 {
            color: var(--primary-red);
            margin-top: 0;
            font-size: 1.5rem;
            border-bottom: 2px dashed #eee;
            padding-bottom: 10px;
            text-align: left;
            direction: ltr;
        }

        .card p {
            font-size: 0.95rem;
            line-height: 1.6;
            color: #555;
            margin-bottom: 15px;
            flex-grow: 1;
        }

        .prices {
            display: flex;
            justify-content: space-between;
            align-items: center;
            direction: ltr;
            margin-top: 15px;
            border-top: 1px solid #f0f0f0;
            padding-top: 15px;
        }

        .single-price {
            justify-content: center;
        }

        .price-tag {
            background-color: var(--primary-red);
            color: white;
            padding: 6px 15px;
            border-radius: 20px;
            font-weight: bold;
            font-size: 1rem;
        }

        .price-tag span {
            color: #ffcc00;
            margin-right: 5px;
        }

        /* Small tables for sides/drinks */
        .side-list {
            list-style: none;
            padding: 0;
            margin: 0;
        }

        .side-list li {
            display: flex;
            justify-content: space-between;
            padding: 10px 0;
            border-bottom: 1px solid #eee;
            align-items: center;
        }
        
        .side-list li:last-child {
            border-bottom: none;
        }

        .side-list li strong {
            direction: ltr;
            color: var(--primary-red);
        }

        .side-list li .item-desc {
            font-size: 0.8rem;
            color: #777;
            display: block;
            direction: ltr;
            margin-top: 4px;
        }

        .side-price {
            font-weight: bold;
            color: var(--accent-orange);
            direction: ltr;
            background: #fff3e0;
            padding: 4px 10px;
            border-radius: 12px;
        }

        /* Footer / Contact */
        footer {
            background-color: var(--primary-red);
            color: white;
            text-align: center;
            padding: 2rem;
            margin-top: 3rem;
            border-top: 5px solid var(--accent-orange);
        }

        .branches {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 30px;
            margin-top: 20px;
        }

        .branch {
            background: rgba(255,255,255,0.1);
            padding: 20px;
            border-radius: 10px;
            width: 300px;
        }

        .branch h4 {
            color: #ffcc00;
            margin-top: 0;
            margin-bottom: 10px;
            font-size: 1.3rem;
        }
        
        .branch p {
            margin: 5px 0;
            font-size: 1rem;
            line-height: 1.5;
        }
        
        .phone-number {
            font-size: 1.4rem;
            font-weight: bold;
            direction: ltr;
            display: inline-block;
            margin-top: 10px;
            background: var(--accent-orange);
            color: white;
            padding: 5px 15px;
            border-radius: 5px;
            text-decoration: none;
        }
    </style>
</head>
<body>

    <header>
        <h1>Bahboury Burger</h1>
        <p>FROM EAST AND WEST BAHBOURY IS THE BEST</p>
    </header>

    <div class="combo-banner">
        🔥 عرض الكومبو: مع أي ساندوتش تطلبه ممكن تأخذ ساندوتش هوت دوج أو أستربس بـ 60 جنيهاً فقط! 🔥
    </div>
    
    <div class="fries-note">
        🍟 All Sandwiches Are Served with Fries | جميع الساندوتشات تقدم مع بطاطس 🍟
    </div>

    <div class="container">
        
        <!-- ================= قسم اللحم ================= -->
        <h2 class="section-title">Beef Sandwiches</h2>
        <p class="section-subtitle">قطعة برجر لحمة مفروم بخلطة بهبوري السرية</p>
        <div class="menu-grid">
            <div class="card">
                <h3>Cheese Burger</h3>
                <p>قطعة من البرجر المشوي المميز مع شرائح الخس والبصل الطازج وصوص البيج تيستي وصوص الشيدر</p>
                <div class="prices">
                    <div class="price-tag"><span>S</span> 160 L.E</div>
                    <div class="price-tag"><span>D</span> 260 L.E</div>
                </div>
            </div>
            <div class="card">
                <h3>Juicy Lucy</h3>
                <p>قطعة من البرجر المشوي المميز محشي بالجبنة الشيدر مع شرائح الخس والبصل مع الجبنة الموتزاريلا السايحة مع صوص البيج تيستي</p>
                <div class="prices">
                    <div class="price-tag"><span>S</span> 175 L.E</div>
                    <div class="price-tag"><span>D</span> 275 L.E</div>
                </div>
            </div>
            <div class="card">
                <h3>Immortals</h3>
                <p>قطعة من البيف البرجر المشوي المميز مع المشروم الطازج المشوي مع شرائح البيف بيكون و خس و صوص الباربكيو و صوص الشيدر</p>
                <div class="prices">
                    <div class="price-tag"><span>S</span> 185 L.E</div>
                    <div class="price-tag"><span>D</span> 285 L.E</div>
                </div>
            </div>
             <div class="card">
                <h3>Bahboury's Beef</h3>
                <p>قطعة من البيف البرجر المشوي المميز مع قطعة الهوت دوج مع شرائح البيف بيكون المميز وصوص الرانش مع صوص الباربكيو والموتزاريلا السايحة</p>
                <div class="prices">
                    <div class="price-tag"><span>S</span> 190 L.E</div>
                    <div class="price-tag"><span>D</span> 290 L.E</div>
                </div>
            </div>
        </div>

        <!-- ================= قسم الفراخ كوردن ================= -->
        <h2 class="section-title">Chicken Cordon</h2>
        <p class="section-subtitle">قطعة كوردن فراخ سليمة محشي شيدر و روزبيف</p>
        <div class="menu-grid">
            <div class="card">
                <h3>Cordon Bleu</h3>
                <p>قطعة من الدجاج المقلي المميز المحشي شيدر و روزبيف يضاف لها الخس والبصل الفريش مع صوص البيج تيستي المميز</p>
                <div class="prices">
                    <div class="price-tag"><span>S</span> 160 L.E</div>
                    <div class="price-tag"><span>D</span> 260 L.E</div>
                </div>
            </div>
            <div class="card">
                <h3>Bahboury's Chicken</h3>
                <p>قطعة من الدجاج المقلي المميز المحشي شيدر و روزبيف يضاف لها المشروم المشوي الطازج مع شرائح البيف بيكون وصوص الشيدر والبيج تيستي المميز</p>
                <div class="prices">
                    <div class="price-tag"><span>S</span> 185 L.E</div>
                    <div class="price-tag"><span>D</span> 285 L.E</div>
                </div>
            </div>
            <div class="card">
                <h3>Kiev Mozzarella</h3>
                <p>قطعة من الدجاج المقلي المميز المحشي شيدر و روزبيف يضاف اليه الخس و البصل مع الموتزاريلا السايحة مع قطعة من الكيري مع صوص الرانش المميز</p>
                <div class="prices">
                    <div class="price-tag"><span>S</span> 185 L.E</div>
                    <div class="price-tag"><span>D</span> 285 L.E</div>
                </div>
            </div>
            <div class="card">
                <h3>Big Ramy</h3>
                <p>قطعة من الدجاج المقلي المميز المحشي شيدر و روزبيف يضاف اليه الخس و البصل الفريش مع الموتزاريلا السايحة مع هوت دوج و البيكون المميز مع صوص الرانش وصوص الباربكيو</p>
                <div class="prices">
                    <div class="price-tag"><span>S</span> 200 L.E</div>
                    <div class="price-tag"><span>D</span> 300 L.E</div>
                </div>
            </div>
        </div>

        <!-- ================= قسم الفراخ كلاب ================= -->
        <h2 class="section-title">Club Sandwiches</h2>
        <p class="section-subtitle">قطعة فراخ مقلية ومقرمشة طازجة</p>
        <div class="menu-grid">
            <div class="card">
                <h3>Chicken Club</h3>
                <p>قطعة من صدور الدجاج المقلي المقرمش يضاف لها الخس و البصل مع تركي المميز يضاف اليه صوص التيستي و الشيدر</p>
                <div class="prices">
                    <div class="price-tag"><span>S</span> 130 L.E</div>
                    <div class="price-tag"><span>D</span> 210 L.E</div>
                </div>
            </div>
            <div class="card">
                <h3>Club Mushroom</h3>
                <p>قطعة من صدور الدجاج المقلي المقرمش يضاف لها الخس و البصل مع تركي المميز يضاف اليه صوص التيستي و الشيدر و المشروم الفريش مع البصل المكرمل</p>
                <div class="prices">
                    <div class="price-tag"><span>S</span> 150 L.E</div>
                    <div class="price-tag"><span>D</span> 230 L.E</div>
                </div>
            </div>
            <div class="card">
                <h3>Hoba Club</h3>
                <p>قطعة من صدور الدجاج المقلي المقرمش يضاف لها الخس و البصل مع تركي المميز يضاف اليه الموتزاريلا السايحة و قطعة من الكيري مع صوص الرانش المميز</p>
                <div class="prices">
                    <div class="price-tag"><span>S</span> 150 L.E</div>
                    <div class="price-tag"><span>D</span> 230 L.E</div>
                </div>
            </div>
            <div class="card">
                <h3>Bahboury Club</h3>
                <p>قطعة من صدور الدجاج المقلي المقرمش يضاف لها الخس و البصل مع تركي المميز يضاف اليه الموتزاريلا السايحة و الهوت دوج مع صوص الرانش و الباربكيو المميز</p>
                <div class="prices">
                    <div class="price-tag"><span>S</span> 155 L.E</div>
                    <div class="price-tag"><span>D</span> 235 L.E</div>
                </div>
            </div>
        </div>

        <!-- ================= قسم الهوت دوج والاستربس ================= -->
        <h2 class="section-title">Hot Dog & Strips</h2>
        <div class="menu-grid" style="grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));">
            <div class="card">
                <h3>The hot dog</h3>
                <p>ساندوتش من صوابع الهوت دوج المميز مع الخس والبصل و صوص الباربكيو المميز</p>
                <div class="prices single-price">
                    <div class="price-tag">80 L.E</div>
                </div>
            </div>
            <div class="card">
                <h3>The Strips</h3>
                <p>قطع من الاستربس الفراخ المقرمش مع خس وبصل وتركي و صوص الرانش المميز</p>
                <div class="prices single-price">
                    <div class="price-tag">80 L.E</div>
                </div>
            </div>
        </div>

        <!-- ================= قسم الإضافات والمشروبات ================= -->
        <h2 class="section-title">Sides & Extras</h2>
        <div class="small-items-grid">
            
            <!-- Extra -->
            <div class="card">
                <h3>Extra</h3>
                <ul class="side-list">
                    <li><strong>Beef</strong> <span class="side-price">100 LE</span></li>
                    <li><strong>Corodn</strong> <span class="side-price">100 LE</span></li>
                    <li><strong>Club</strong> <span class="side-price">80 LE</span></li>
                </ul>
            </div>

            <!-- Fries -->
            <div class="card">
                <h3>Fries</h3>
                <ul class="side-list">
                    <li><strong>Original Fries</strong> <span class="side-price">25 LE</span></li>
                    <li><strong>Cheese Fries</strong> <span class="side-price">35 LE</span></li>
                    <li><strong>Double Fries</strong> <span class="side-price">50 LE</span></li>
                    <li><strong>Double Cheese Fries</strong> <span class="side-price">60 LE</span></li>
                    <li>
                        <div>
                            <strong>Double Sauce Fries</strong>
                            <span class="item-desc">Serve with 2 sauces</span>
                        </div>
                        <span class="side-price">70 LE</span>
                    </li>
                </ul>
            </div>

            <!-- Sauces -->
            <div class="card">
                <h3>Sauces</h3>
                <ul class="side-list">
                    <li><strong>Ranch</strong> <span class="side-price">15 LE</span></li>
                    <li><strong>Cheddar</strong> <span class="side-price">15 LE</span></li>
                    <li><strong>BBQ</strong> <span class="side-price">15 LE</span></li>
                    <li><strong>Tasty</strong> <span class="side-price">15 LE</span></li>
                    <li><strong>Spicy</strong> <span class="side-price">15 LE</span></li>
                    <li><strong>Mix 2 Sauces</strong> <span class="side-price">20 LE</span></li>
                </ul>
            </div>

            <!-- Drinks -->
            <div class="card">
                <h3>Drinks</h3>
                <ul class="side-list">
                    <li>
                        <div>
                            <strong>Spiro Spathis</strong>
                            <span class="item-desc">(Cola - Apple - Lemon - Grapes - Tangerine)</span>
                        </div>
                        <span class="side-price">20 LE</span>
                    </li>
                    <li>
                        <div>
                            <strong>Maxi</strong>
                            <span class="item-desc">(Cola - Apple - Lemon - Pomegrant - Orange)</span>
                        </div>
                        <span class="side-price">20 LE</span>
                    </li>
                    <li>
                        <div>
                            <strong>V Super Soda</strong>
                            <span class="item-desc">(Cola - Diet Cola - Lemon Lime)</span>
                        </div>
                        <span class="side-price">20 LE</span>
                    </li>
                    <li><strong>Water</strong> <span class="side-price">10 LE</span></li>
                </ul>
            </div>

        </div>
    </div>

    <footer>
        <h2>للطلب والاستفسار (Delivery)</h2>
        <div class="branches">
            <div class="branch">
                <h4>فرع المقطم</h4>
                <p>شارع 17 آخر شارع معهد القاهرة بجوار السبكي كافيه</p>
                <a href="tel:01004087609" class="phone-number">0100 408 7609</a>
            </div>
            <div class="branch">
                <h4>فرع مدينة نصر</h4>
                <p>شارع الطيران عماره 34 امام فودافون و بجوار توحيد المدينه</p>
                <a href="tel:01109124363" class="phone-number">0110 912 4363</a>
            </div>
        </div>
    </footer>

</body>
</html>

