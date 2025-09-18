<!DOCTYPE html>  
<html lang="ar">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>رسالة اعتذار لنني 💙</title>  
    <style>  
        body {  
            background: linear-gradient(120deg, #ff9a9e, #fad0c4);  
            font-family: "Arial", sans-serif;  
            display: flex;  
            justify-content: center;  
            align-items: center;  
            height: 100vh;  
            margin: 0;  
            overflow: hidden;  
        }  
        .container {  
            background-color: rgba(255,255,255,0.95);  
            padding: 40px;  
            border-radius: 20px;  
            box-shadow: 0 8px 25px rgba(0,0,0,0.3);  
            text-align: center;  
            max-width: 550px;  
            position: relative;  
        }  
        h1 {  
            color: #e74c3c;  
            margin-bottom: 20px;  
        }  
        p {  
            font-size: 18px;  
            color: #333;  
            margin-bottom: 30px;  
            line-height: 1.6;  
        }  
        button {  
            padding: 12px 25px;  
            font-size: 16px;  
            margin: 10px;  
            border: none;  
            border-radius: 8px;  
            cursor: pointer;  
            transition: 0.3s;  
            position: relative;  
        }  
        .accept {  
            background-color: #2ecc71;  
            color: white;  
        }  
        .accept:hover {  
            background-color: #27ae60;  
        }  
        .decline {  
            background-color: #e74c3c;  
            color: white;  
        }  
        .decline:hover {  
            background-color: #c0392b;  
        }  
        .response {  
            margin-top: 20px;  
            font-size: 18px;  
            color: #34495e;  
            min-height: 24px;  
        }  
        .heart {  
            position: absolute;  
            font-size: 20px;  
            color: #e74c3c;  
            animation: rise 1.5s forwards;  
            user-select: none;  
        }  
        @keyframes rise {  
            0% { transform: translateY(0) scale(1); opacity: 1; }  
            100% { transform: translateY(-150px) scale(1.5); opacity: 0; }  
        }  
    </style>  
</head>  
<body>  
    <div class="container">  
        <h1>نني 💙، أعتذر</h1>  
        <p>  
            أعلم أنني ارتكبت أخطاء متكررة وأزعجتك في مرات عديدة.    
            قلبي مليء بالندم، وأعدك أن أحاول بكل جهدي أن أكون أفضل.    
            أرجو أن تتقبلي اعتذاري من أعماق قلبي، فأنتِ غالية جدًا عليّ.  
        </p>  
        <button class="accept" id="acceptBtn">قبول الاعتذار ❤️</button>  
        <button class="decline" id="declineBtn">لم أستطع قبول الاعتذار 😢</button>  
        <div class="response" id="responseText"></div>  
    </div>  
  
    <script>  
        const declineBtn = document.getElementById('declineBtn');  
        const acceptBtn = document.getElementById('acceptBtn');  
        const container = document.querySelector('.container');  
        const responseDiv = document.getElementById('responseText');  
  
        // حركة زر الرفض  
        declineBtn.addEventListener('mouseover', () => {  
            const x = Math.random() * 200 - 100;  
            const y = Math.random() * 50 - 25;  
            declineBtn.style.transform = `translate(${x}px, ${y}px)`;  
        });  
  
        // الرد عند الضغط على أي زر  
        function showResponse(accepted) {  
            if(accepted) {  
                responseDiv.innerText = "شكراً لتفهمك يا نني 💙! سأعمل جاهدًا على أن لا تتكرر أخطائي ❤️";  
                createHearts(15);  
            } else {  
                responseDiv.innerText = "أفهم شعورك يا نني 💙، سأستمر في المحاولة لأثبت لكِ أنني أستحق مسامحتك 🙏";  
            }  
        }  
  
        acceptBtn.addEventListener('click', () => showResponse(true));  
        declineBtn.addEventListener('click', () => showResponse(false));  
  
        // دالة إنشاء القلوب المتطايرة  
        function createHearts(count) {  
            for(let i=0; i<count; i++) {  
                const heart = document.createElement('div');  
                heart.classList.add('heart');  
                heart.innerText = '❤️';  
                heart.style.left = Math.random() * (container.offsetWidth - 20) + 'px';  
                container.appendChild(heart);  
                setTimeout(() => heart.remove(), 1500);  
            }  
        }  
    </script>  
</body>  
</html>  
