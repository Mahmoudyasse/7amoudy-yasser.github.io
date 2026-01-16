# 7amoudy-yasser.github.io
Programming engineer &amp; business manager 
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hamoudy Yasser - Programming Engineer & Business Manager</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            font-family: 'Courier New', monospace; /* ط®ط· ط¨ط±ظ…ط¬ظٹ ظ„ظ„ظ…ط¸ظ‡ط± ط§ظ„ظ‡ط§ظƒط± */
            background: #000; /* ط®ظ„ظپظٹط© ط³ظˆط¯ط§ط، ظ„ظ„ظ…ط¸ظ‡ط± ط§ظ„ظ‡ط§ظƒط± */
            color: #00ff00; /* ظ„ظˆظ† ط£ط®ط¶ط± ظ„ظ„ظ†طµظˆطµ ظ…ط«ظ„ ظپظٹ Matrix */
            overflow: hidden; /* ظ…ظ†ط¹ ط§ظ„طھظ…ط±ظٹط± ظ„ظ„طھط±ظƒظٹط² ط¹ظ„ظ‰ ط§ظ„ط®ظ„ظپظٹط© */
            position: relative;
        }
        
        /* ط®ظ„ظپظٹط© ظ…طھط­ط±ظƒط©: ط±ظ…ظˆط² طھطھط³ط§ظ‚ط· */
        .matrix-rain {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none; /* ظ„ط§ طھطھط¯ط§ط®ظ„ ظ…ط¹ ط§ظ„ظ…ط­طھظˆظ‰ */
            z-index: -1;
        }
        
        .matrix-rain span {
            position: absolute;
            font-size: 14px;
            color: #00ff00;
            opacity: 0.8;
            animation: fall linear infinite;
        }
        
        @keyframes fall {
            0% { transform: translateY(-100vh); opacity: 1; }
            100% { transform: translateY(100vh); opacity: 0; }
        }
        
        /* ظ…ط­طھظˆظ‰ ط§ظ„طµظپط­ط© */
        .container {
            position: relative;
            z-index: 1;
            text-align: center;
            padding: 50px;
            background: rgba(0, 0, 0, 0.7); /* ط®ظ„ظپظٹط© ط´ظپط§ظپط© ظ„ظ„ظ‚ط±ط§ط،ط© */
            border-radius: 10px;
            margin: 20px auto;
            max-width: 800px;
        }
        
        h1 {
            font-size: 3em;
            margin-bottom: 20px;
        }
        
        p {
            font-size: 1.5em;
            line-height: 1.6;
        }
        
        .info {
            margin-top: 30px;
        }
    </style>
</head>
<body>
    <!-- ط®ظ„ظپظٹط© ظ…طھط­ط±ظƒط© -->
    <div class="matrix-rain" id="matrixRain"></div>
    
    <!-- ظ…ط­طھظˆظ‰ ط§ظ„طµظپط­ط© -->
    <div class="container">
        <h1>ظ…ط±ط­ط¨ظ‹ط§طŒ ط£ظ†ط§ Hamoudy Yasser</h1>
        <p>ط£ظ†ط§ ظ…ظ‡ظ†ط¯ط³ ط¨ط±ظ…ط¬ط© ظˆظ…ط¯ظٹط± ط£ط¹ظ…ط§ظ„طŒ ظ…طھط®طµطµ ظپظٹ طھط·ظˆظٹط± ط§ظ„ط­ظ„ظˆظ„ ط§ظ„طھظ‚ظ†ظٹط© ظˆط§ظ„ط¥ط¯ط§ط±ط© ط§ظ„طھط¬ط§ط±ظٹط©. ط£ط¹ظ…ظ„ ط¹ظ„ظ‰ ظ…ط´ط§ط±ظٹط¹ ط¨ط±ظ…ط¬ظٹط© ظ…ط¨طھظƒط±ط© ظˆط£ط¯ظٹط± ط§ظ„ط£ط¹ظ…ط§ظ„ ط¨ظƒظپط§ط،ط© ظ„طھط­ظ‚ظٹظ‚ ط§ظ„ظ†ط¬ط§ط­.</p>
        <div class="info">
            <p><strong>ط§ظ„ظ…ظ‡ظ†ط©:</strong> Programming Engineer & Business Manager</p>
            <p><strong>ط§ظ„ط¹ظ…ط±:</strong> 21 ط¹ط§ظ…ظ‹ط§</p>
            <p><strong>ط§ظ„ط§ظ‡طھظ…ط§ظ…ط§طھ:</strong> ط§ظ„ط¨ط±ظ…ط¬ط©طŒ ط§ظ„ظ‡ط§ظƒط± ط§ظ„ط£ط®ظ„ط§ظ‚ظٹطŒ طھط·ظˆظٹط± ط§ظ„ط£ط¹ظ…ط§ظ„طŒ ظˆط§ظ„ط§ط¨طھظƒط§ط± ط§ظ„طھظ‚ظ†ظٹ.</p>
        </div>
    </div>
    
    <script>
        // JavaScript ظ„ط¥ظ†ط´ط§ط، ط±ظ…ظˆط² طھطھط³ط§ظ‚ط· ظپظٹ ط§ظ„ط®ظ„ظپظٹط© (ظ…ط«ظ„ Matrix)
        const matrixRain = document.getElementById('matrixRain');
        const chars = '01ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz!@#$%^&*()_+{}|:<>?[]\\;\'",./`~'; // ط±ظ…ظˆط² ط¨ط±ظ…ط¬ظٹط© ظˆظ‡ط§ظƒط±
        
        function createRain() {
            for (let i = 0; i < 100; i++) { // ط¹ط¯ط¯ ط§ظ„ط±ظ…ظˆط²
                const span = document.createElement('span');
                span.textContent = chars[Math.floor(Math.random() * chars.length)];
                span.style.left = Math.random() * 100 + '%';
                span.style.animationDuration = Math.random() * 3 + 2 + 's'; // ط³ط±ط¹ط© ظ…ط®طھظ„ظپط©
                span.style.animationDelay = Math.random() * 2 + 's';
                matrixRain.appendChild(span);
                
                // ط¥ط²ط§ظ„ط© ط§ظ„ط±ظ…ط² ط¨ط¹ط¯ ط§ظ†طھظ‡ط§ط، ط§ظ„طھط­ط±ظٹظƒ
                setTimeout(() => {
                    span.remove();
                }, 5000);
            }
        }
        
        // ط¥ط¹ط§ط¯ط© ط¥ظ†ط´ط§ط، ط§ظ„ط±ظ…ظˆط² ظƒظ„ ظپطھط±ط©
        setInterval(createRain, 200);
        createRain(); // ط¨ط¯ط، ظپظˆط±ظٹ
    </script>
</body>
</html>
