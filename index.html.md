#   
<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />  
  <title>For Noor — XhuraiL ❤️</title>  
  <link rel="preconnect" href="https://fonts.googleapis.com">  
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>  
  <link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">  
  <style>  
    :root {  
      --bg-1: #fff0f5;  
      --bg-2: #ffe4ec;  
      --bg-3: #ffd6e5;  
      --card-bg: rgba(255, 255, 255, 0.86);  
      --rose: #e11d48;  
      --rose-dark: #be123c;  
      --rose-soft: #fecdd3;  
      --ink: #3b1222;  
      --muted: #7c3a52;  
      --gold: #f59e0b;  
      --shadow: 0 20px 50px rgba(190, 24, 93, 0.16);  
    }  
  
    * {  
      box-sizing: border-box;  
      margin: 0;  
      padding: 0;  
    }  
  
    body {  
      min-height: 100vh;  
      font-family: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, sans-serif;  
      color: var(--ink);  
      background: linear-gradient(135deg, var(--bg-1), var(--bg-2), var(--bg-3));  
      background-size: 220% 220%;  
      animation: bgShift 12s ease infinite;  
      overflow-x: hidden;  
      position: relative;  
    }  
  
    @keyframes bgShift {  
      0% { background-position: 0% 50%; }  
      50% { background-position: 100% 50%; }  
      100% { background-position: 0% 50%; }  
    }  
  
    .floating-layer {  
      position: fixed;  
      inset: 0;  
      pointer-events: none;  
      overflow: hidden;  
      z-index: 0;  
    }  
  
    .float-item {  
      position: absolute;  
      bottom: -40px;  
      font-size: 20px;  
      opacity: 0;  
      animation: floatUp linear infinite;  
      user-select: none;  
    }  
  
    @keyframes floatUp {  
      0% {  
        transform: translateY(0) translateX(0) rotate(0deg) scale(0.85);  
        opacity: 0;  
      }  
      12% {  
        opacity: 0.85;  
      }  
      50% {  
        transform: translateY(-50vh) translateX(18px) rotate(12deg) scale(1);  
      }  
      88% {  
        opacity: 0.75;  
      }  
      100% {  
        transform: translateY(-110vh) translateX(-16px) rotate(-10deg) scale(1.05);  
        opacity: 0;  
      }  
    }  
  
    .container {  
      position: relative;  
      z-index: 1;  
      max-width: 680px;  
      margin: 0 auto;  
      padding: 28px 18px 64px;  
    }  
  
    .card {  
      background: var(--card-bg);  
      backdrop-filter: blur(14px);  
      -webkit-backdrop-filter: blur(14px);  
      border: 1px solid rgba(255, 255, 255, 0.9);  
      border-radius: 28px;  
      padding: 32px 24px;  
      box-shadow: var(--shadow);  
      margin-bottom: 24px;  
      text-align: center;  
      animation: fadeSlideUp 0.8s ease both;  
    }  
  
    @keyframes fadeSlideUp {  
      from {  
        opacity: 0;  
        transform: translateY(22px);  
      }  
      to {  
        opacity: 1;  
        transform: translateY(0);  
      }  
    }  
  
    .badge {  
      display: inline-block;  
      background: #ffe4e6;  
      color: var(--rose-dark);  
      font-weight: 600;  
      font-size: 0.82rem;  
      letter-spacing: 0.04em;  
      padding: 6px 14px;  
      border-radius: 999px;  
      margin-bottom: 14px;  
      border: 1px solid #fda4af;  
    }  
  
    .script-title {  
      font-family: 'Great Vibes', cursive;  
      font-size: clamp(2.8rem, 8vw, 4.2rem);  
      color: var(--rose-dark);  
      line-height: 1.1;  
      margin-bottom: 8px;  
      text-shadow: 0 4px 16px rgba(225, 29, 72, 0.14);  
    }  
  
    .sub-greeting {  
      font-size: 1.05rem;  
      color: var  
