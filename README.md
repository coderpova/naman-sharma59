# naman-sharma59
this is my 16th repository
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Blinkit Style UI</title>
    <style>
        :root {
            --blink-yellow: #f7d51a;
            --blink-green: #0c831f;
            --text-main: #1f1f1f;
            --bg-gray: #f5f7f7;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: white;
            margin: 0;
            color: var(--text-main);
        }

        /* Top Sticky Header */
        header {
            position: sticky;
            top: 0;
            background: white;
            z-index: 100;
            border-bottom: 1px solid #eee;
            padding: 10px 0;
        }

        .header-top {
            display: flex;
            align-items: center;
            padding: 0 20px;
            gap: 20px;
            max-width: 1200px;
            margin: 0 auto;
        }

        .brand { font-weight: 900; font-size: 24px; color: var(--text-main); }
        .location { font-size: 13px; flex: 1; }
        .location b { display: block; }

        .search-bar {
            flex: 2;
            background: var(--bg-gray);
            border: 1px solid #eee;
            border-radius: 8px;
            padding: 12px;
            color: #666;
            font-size: 14px;
        }

        /* Category Section */
        .category-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(100px, 1fr));
            gap: 15px;
            padding: 20px;
            max-width: 1200px;
            margin: 0 auto;
        }

        .cat-item { text-align: center; cursor: pointer; }
        .cat-img { 
            width: 80px; 
            height: 80px; 
            background: #f8f8f8; 
            border-radius: 12px; 
            margin-bottom: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
        }

        /* Product Card */
        .product-section {
            padding: 20px;
            max-width: 1200px;
            margin: 0 auto;
        }

        .product-card {
            width: 180px;
            border: 1px solid #eee;
            border-radius: 12px;
            padding: 12px;
            position: relative;
        }

        .timer-tag {
            font-size: 10px;
            background: #eee;
            padding: 2px 4px;
            border-radius: 4px;
            font-weight: bold;
        }

        .add-btn {
            border: 1px solid var(--blink-green);
            color: var(--blink-green);
            background: white;
            padding: 5px 20px;
            border-radius: 6px;
            font-weight: bold;
            cursor: pointer;
            float: right;
        }

        .add-btn:hover { background: #f0fff0; }

    </style>
</head>
<body>

    <header>
        <div class="header-top">
            <div class="brand">blink<span style="color: var(--blink-yellow);">it</span></div>
            <div class="location">
                Delivery in <b>10 minutes</b>
                <span>Dadri, Uttar Pradesh ▼</span>
            </div>
            <div class="search-bar">Search "bread"</div>
            <div style="font-weight: bold;">Login</div>
        </div>
    </header>

    <div class="category-grid">
        <div class="cat-item"><div class="cat-img">🥛</div><span>Dairy</span></div>
        <div class="cat-item"><div class="cat-img">🍎</div><span>Fruits</span></div>
        <div class="cat-item"><div class="cat-img">🍪</div><span>Snacks</span></div>
        <div class="cat-item"><div class="cat-img">🧹</div><span>Cleaning</span></div>
    </div>

    <div class="product-section">
        <h3>Electronics & Tools</h3>
        <div class="product-card">
            <span class="timer-tag">⏱ 8 MINS</span>
            <div style="height: 120px; display: flex; align-items: center; justify-content: center;">
                <iframe src="https://www.youtube.com/embed/dQw4w9WgXcQ?controls=0" style="width:100%; height:80px; border:none;"></iframe>
            </div>
            <div style="font-size: 14px; font-weight: 500; margin: 8px 0;">NE555 Timer IC</div>
            <div style="font-size: 12px; color: #666;">1 unit</div>
            <div style="margin-top: 10px;">
                <span style="font-weight: bold;">₹15</span>
                <button class="add-btn">ADD</button>
            </div>
        </div>
    </div>

</body>
</html>
