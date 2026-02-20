
import random

# Generate the HTML content for the Valentine Yes/No clickable page
html_content = """
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Will You Be My Valentine?</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Poppins:wght@400;600&display=swap');
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background: linear-gradient(135deg, #ff9a9e 0%, #fecfef 50%, #fecfef 100%);
            font-family: 'Poppins', sans-serif;
            overflow: hidden;
            position: relative;
        }
        
        /* Floating hearts background */
        .heart {
            position: absolute;
            font-size: 20px;
            color: rgba(255, 255, 255, 0.6);
            animation: float 6s ease-in-out infinite;
            pointer-events: none;
        }
        
        @keyframes float {
            0%, 100% { transform: translateY(100vh) rotate(0deg); opacity: 0; }
            10% { opacity: 1; }
            90% { opacity: 1; }
            100% { transform: translateY(-100vh) rotate(360deg); opacity: 0; }
        }
        
        .container {
            text-align: center;
            z-index: 10;
            background: rgba(255, 255, 255, 0.95);
            padding: 50px 60px;
            border-radius: 30px;
            box-shadow: 0 20px 60px rgba(255, 105, 180, 0.3);
            max-width: 500px;
            animation: pulse 2s ease-in-out infinite;
        }
        
        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.02); }
        }
        
        h1 {
            font-family: 'Dancing Script', cursive;
            font-size: 3.5em;
            color: #e91e63;
            margin-bottom: 30px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.1);
        }
        
        .buttons {
            display: flex;
            gap: 30px;
            justify-content: center;
            margin-top: 40px;
            position: relative;
        }
        
        .btn {
            padding: 15px 40px;
            font-size: 1.3em;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s ease;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 1px;
        }
        
        .btn-yes {
            background: linear-gradient(135deg, #ff6b6b, #ee5a24);
            color: white;
            box-shadow: 0 10px 30px rgba(238, 90, 36, 0.4);
        }
        
        .btn-yes:hover {
            transform: scale(1.1) rotate(-3deg);
            box-shadow: 0 15px 40px rgba(238, 90, 36, 0.6);
        }
        
        .btn-no {
            background: linear-gradient(135deg, #a8a8a8, #7f8c8d);
            color: white;
            box-shadow: 0 10px 30px rgba(127, 140, 141, 0.4);
            position: relative;
        }
        
        .btn-no:hover {
            transform: scale(0.9);
        }
        
        .message {
            margin-top: 30px;
            font-size: 1.2em;
            color: #555;
            min-height: 30px;
            font-style: italic;
        }
        
        .celebration {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(255, 182, 193, 0.9);
            z-index: 1000;
            justify-content: center;
            align-items: center;
            flex-direction: column;
            animation: fadeIn 0.5s ease;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        
        .celebration h2 {
            font-family: 'Dancing Script', cursive;
            font-size: 4em;
            color: #fff;
            text-shadow: 3px 3px 6px rgba(0,0,0,0.2);
            margin-bottom: 20px;
            animation: bounce 1s ease infinite;
        }
        
        @keyframes bounce {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-20px); }
        }
        
        .big-heart {
            font-size: 100px;
            animation: heartbeat 1s ease infinite;
        }
        
        @keyframes heartbeat {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.2); }
        }
        
        .sad-message {
            display: none;
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background: white;
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
            z-index: 1000;
            text-align: center;
        }
        
        .sad-message h3 {
            color: #7f8c8d;
            font-size: 2em;
            margin-bottom: 20px;
        }
        
        .overlay {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.5);
            z-index: 999;
        }
    </style>
</head>
<body>
    <!-- Floating hearts -->
    <div class="heart" style="left: 10%; animation-delay: 0s;">💕</div>
    <div class="heart" style="left: 20%; animation-delay: 1s;">💖</div>
    <div class="heart" style="left: 30%; animation-delay: 2s;">💗</div>
    <div class="heart" style="left: 40%; animation-delay: 3s;">💝</div>
    <div class="heart" style="left: 50%; animation-delay: 4s;">💕</div>
    <div class="heart" style="left: 60%; animation-delay: 5s;">💖</div>
    <div class="heart" style="left: 70%; animation-delay: 0.5s;">💗</div>
    <div class="heart" style="left: 80%; animation-delay: 1.5s;">💝</div>
    <div class="heart" style="left: 90%; animation-delay: 2.5s;">💕</div>
    
    <div class="container">
        <h1>Will You Be My Valentine? 💘</h1>
        <div class="buttons">
            <button class="btn btn-yes" onclick="sayYes()">Yes! 💖</button>
            <button class="btn btn-no" id="noBtn" onclick="sayNo()">No 💔</button>
        </div>
        <div class="message" id="message"></div>
    </div>
    
    <!-- Celebration overlay -->
    <div class="celebration" id="celebration">
        <div class="big-heart">💝</div>
        <h2>You Said YES! 🎉</h2>
        <p style="color: white; font-size: 1.5em; margin-top: 20px;">Happy Valentine's Day! 💕</p>
    </div>
    
    <!-- Sad overlay -->
    <div class="overlay" id="overlay"></div>
    <div class="sad-message" id="sadMessage">
        <h3>💔 Are you sure?</h3>
        <p style="font-size: 1.2em; color: #666;">Think again... 😢</p>
        <button class="btn btn-yes" onclick="closeSad()" style="margin-top: 20px;">Let me reconsider! 💕</button>
    </div>
    
    <script>
        let noClickCount = 0;
        const messages = [
            "Pretty please? 🥺",
            "I'll be really sad... 😢",
            "Think about all the chocolates! 🍫",
            "I promise to make you smile! 😊",
            "You're breaking my heart! 💔",
            "Just one chance? 🙏",
            "I believe in us! 💪",
            "Don't you feel the love? 💕"
        ];
        
        function sayYes() {
            document.getElementById('celebration').style.display = 'flex';
            createConfetti();
        }
        
        function sayNo() {
            noClickCount++;
            const btn = document.getElementById('noBtn');
            const msg = document.getElementById('message');
            
            // Make the No button smaller and Yes button bigger
            const yesBtn = document.querySelector('.btn-yes');
            
            if (noClickCount < 5) {
                // Shrink No button
                btn.style.transform = `scale(${1 - noClickCount * 0.15})`;
                btn.style.opacity = `${1 - noClickCount * 0.15}`;
                
                // Grow Yes button
                yesBtn.style.transform = `scale(${1 + noClickCount * 0.15})`;
                
                // Show message
                msg.textContent = messages[noClickCount - 1];
                msg.style.color = '#e91e63';
            } else {
                // Hide No button completely
                btn.style.display = 'none';
                msg.textContent = "There's only one right answer now! 💕";
                yesBtn.style.transform = 'scale(1.8)';
            }
            
            // Move button randomly on hover after 2 clicks
            if (noClickCount >= 2) {
                btn.addEventListener('mouseover', moveButton);
            }
        }
        
        function moveButton(e) {
            const btn = e.target;
            const x = Math.random() * 200 - 100;
            const y = Math.random() * 200 - 100;
            btn.style.transform = `translate(${x}px, ${y}px) scale(${1 - noClickCount * 0.15})`;
        }
        
        function closeSad() {
            document.getElementById('overlay').style.display = 'none';
            document.getElementById('sadMessage').style.display = 'none';
        }
        
        function createConfetti() {
            const colors = ['#ff6b6b', '#feca57', '#ff9ff3', '#54a0ff', '#5f27cd'];
            for (let i = 0; i < 100; i++) {
                setTimeout(() => {
                    const confetti = document.createElement('div');
                    confetti.style.position = 'fixed';
                    confetti.style.width = '10px';
                    confetti.style.height = '10px';
                    confetti.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
                    confetti.style.left = Math.random() * 100 + 'vw';
                    confetti.style.top = '-10px';
                    confetti.style.borderRadius = '50%';
                    confetti.style.zIndex = '1001';
                    confetti.style.animation = `fall ${Math.random() * 3 + 2}s linear`;
                    document.body.appendChild(confetti);
                    
                    setTimeout(() => confetti.remove(), 5000);
                }, i * 30);
            }
        }
    </script>
    <style>
        @keyframes fall {
            to { transform: translateY(100vh) rotate(360deg); }
        }
    </style>
</body>
</html>
"""

# Save to file
output_path = '/mnt/kimi/output/valentine.html'
with open(output_path, 'w', encoding='utf-8') as f:
    f.write(html_content)

print(f"✅ Valentine's Day interactive page saved to: {output_path}")
print(f"\n📋 File size: {len(html_content)} characters")
print("\n💝 Features:")
print("   • Beautiful gradient background with floating hearts")
print("   • 'Yes' and 'No' clickable buttons")
print("   • No button shrinks/moves when clicked (playful anti-rejection)")
print("   • Yes button grows to encourage the right choice")
print("   • Celebration screen with confetti when 'Yes' is clicked")
print("   • Romantic animations and transitions")# index.html-
