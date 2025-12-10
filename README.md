<!doctype html>
<html lang="id">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Game Fisika: Naik Menara Newton</title>
  <script src="/_sdk/element_sdk.js"></script>
  <style>
  body {
    box-sizing: border-box;
    margin: 0;
    font-family: 'Arial', sans-serif;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 50%, #f093fb 100%);
    background-size: 400% 400%;
    animation: gradientShift 8s ease infinite;
    overflow-x: hidden;
    color: #fff;
    text-align: center;
    min-height: 100%;
  }
  
  @keyframes gradientShift {
    0% { background-position: 0% 50%; }
    50% { background-position: 100% 50%; }
    100% { background-position: 0% 50%; }
  }
  
  html, body {
    height: 100%;
  }
  
  #game-container {
    max-width: 1200px;
    margin: auto;
    padding: 20px;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 30px;
    align-items: start;
  }
  
  @media (max-width: 768px) {
    #game-container {
      grid-template-columns: 1fr;
      gap: 20px;
    }
  }
  
  #left-panel {
    display: flex;
    flex-direction: column;
    gap: 20px;
  }
  
  #right-panel {
    display: flex;
    flex-direction: column;
    gap: 20px;
  }
  
  #name-input-container {
    position: fixed;
    top: 20px;
    right: 20px;
    background: rgba(0, 0, 0, 0.8);
    padding: 15px;
    border-radius: 10px;
    border: 2px solid rgba(255, 215, 0, 0.7);
    z-index: 100;
  }
  
  #player-name-input {
    padding: 8px 12px;
    border: 2px solid #ddd;
    border-radius: 5px;
    margin-right: 10px;
    font-size: 14px;
    color: #333;
    background-color: #fff;
  }
  
  #start-game-btn {
    padding: 8px 16px;
    background: linear-gradient(45deg, #4CAF50, #45a049);
    color: white;
    border: none;
    border-radius: 5px;
    font-size: 14px;
    cursor: pointer;
    transition: all 0.3s ease;
  }
  
  #start-game-btn:hover {
    transform: scale(1.05);
    box-shadow: 0 4px 15px rgba(76, 175, 80, 0.4);
  }
  
  #leaderboard {
    background: rgba(0, 0, 0, 0.8);
    padding: 20px;
    border-radius: 15px;
    border: 2px solid rgba(255, 215, 0, 0.7);
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);
  }
  
  #leaderboard h3 {
    margin: 0 0 15px 0;
    color: #FFD700;
    text-align: center;
    font-size: 20px;
  }
  
  .leaderboard-entry {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 8px 12px;
    margin: 5px 0;
    background: rgba(255, 255, 255, 0.1);
    border-radius: 8px;
    border-left: 4px solid #FFD700;
  }
  
  .leaderboard-entry.rank-1 {
    background: linear-gradient(45deg, rgba(255, 215, 0, 0.3), rgba(255, 193, 7, 0.2));
    border-left-color: #FFD700;
  }
  
  .leaderboard-entry.rank-2 {
    background: linear-gradient(45deg, rgba(192, 192, 192, 0.3), rgba(169, 169, 169, 0.2));
    border-left-color: #C0C0C0;
  }
  
  .leaderboard-entry.rank-3 {
    background: linear-gradient(45deg, rgba(205, 127, 50, 0.3), rgba(184, 115, 51, 0.2));
    border-left-color: #CD7F32;
  }
  
  .rank-medal {
    font-size: 18px;
    margin-right: 8px;
  }
  
  .player-info {
    flex: 1;
  }
  
  .player-name {
    font-weight: bold;
    color: #fff;
  }
  
  .player-score {
    font-size: 12px;
    color: #ccc;
  }
  
  #game-start-screen {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.9);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 200;
  }
  
  #game-start-screen.hidden {
    display: none;
  }
  
  .start-screen-content {
    text-align: center;
    background: linear-gradient(45deg, rgba(76, 175, 80, 0.9), rgba(139, 195, 74, 0.9));
    padding: 40px;
    border-radius: 20px;
    border: 3px solid rgba(255, 215, 0, 0.8);
    box-shadow: 0 0 30px rgba(76, 175, 80, 0.6);
  }
  
  .start-screen-content h2 {
    margin: 0 0 20px 0;
    font-size: 28px;
    color: #fff;
  }
  
  .start-screen-content p {
    margin: 10px 0;
    font-size: 16px;
    color: #fff;
  }
  
  #map-container {
    position: relative;
    height: 500px;
    width: 400px;
    margin: 20px auto;
    background: 
      radial-gradient(circle at 20% 80%, rgba(139, 69, 19, 0.3) 0%, transparent 50%),
      radial-gradient(circle at 80% 20%, rgba(105, 105, 105, 0.4) 0%, transparent 50%),
      radial-gradient(circle at 60% 60%, rgba(34, 139, 34, 0.3) 0%, transparent 40%),
      linear-gradient(135deg, #87CEEB 0%, #98FB98 25%, #228B22 50%, #8FBC8F 70%, #D2B48C 85%, #A0522D 100%);
    border-radius: 20px;
    overflow: hidden;
    box-shadow: 
      0 0 30px rgba(0, 255, 255, 0.3), 
      0 0 20px rgba(0,0,0,0.5) inset,
      inset 0 0 50px rgba(255, 255, 255, 0.1);
    border: 3px solid rgba(255, 215, 0, 0.7);
    animation: mapGlow 3s ease-in-out infinite alternate;
  }
  
  #map-container::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: 
      radial-gradient(circle at 15% 25%, rgba(255, 255, 255, 0.8) 2px, transparent 3px),
      radial-gradient(circle at 85% 75%, rgba(255, 255, 255, 0.6) 1px, transparent 2px),
      radial-gradient(circle at 45% 15%, rgba(255, 255, 255, 0.7) 1.5px, transparent 2.5px),
      radial-gradient(circle at 75% 45%, rgba(255, 255, 255, 0.5) 1px, transparent 2px);
    pointer-events: none;
  }
  
  @keyframes mapGlow {
    0% { box-shadow: 0 0 30px rgba(0, 255, 255, 0.3), 0 0 20px rgba(0,0,0,0.5) inset; }
    100% { box-shadow: 0 0 50px rgba(255, 215, 0, 0.6), 0 0 20px rgba(0,0,0,0.5) inset; }
  }
  
  .map-path {
    position: absolute;
    width: 4px;
    background: linear-gradient(to bottom, #8B4513, #D2691E);
    border-radius: 2px;
    box-shadow: 0 0 10px rgba(139, 69, 19, 0.5);
    z-index: 1;
  }
  
  .checkpoint {
    position: absolute;
    width: 40px;
    height: 40px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 20px;
    z-index: 3;
    transition: all 0.3s ease;
    border: 3px solid rgba(255, 255, 255, 0.8);
    box-shadow: 0 0 15px rgba(0, 0, 0, 0.3);
  }
  
  .checkpoint.house {
    background: linear-gradient(45deg, #FF6B6B, #FF8E53);
    animation: houseGlow 2s ease-in-out infinite alternate;
  }
  
  .checkpoint.city {
    background: linear-gradient(45deg, #4ECDC4, #44A08D);
    animation: cityGlow 2s ease-in-out infinite alternate;
  }
  
  .checkpoint.finish {
    background: linear-gradient(45deg, #FFD700, #FFA500);
    animation: finishGlow 1.5s ease-in-out infinite alternate;
    width: 50px;
    height: 50px;
    font-size: 24px;
  }
  
  .checkpoint.visited {
    background: linear-gradient(45deg, #98FB98, #90EE90);
    transform: scale(0.8);
    opacity: 0.7;
  }
  
  .checkpoint.current {
    animation: currentPulse 1s ease-in-out infinite;
    transform: scale(1.2);
  }
  
  @keyframes houseGlow {
    0% { box-shadow: 0 0 15px rgba(255, 107, 107, 0.5); }
    100% { box-shadow: 0 0 25px rgba(255, 107, 107, 0.8); }
  }
  
  @keyframes cityGlow {
    0% { box-shadow: 0 0 15px rgba(78, 205, 196, 0.5); }
    100% { box-shadow: 0 0 25px rgba(78, 205, 196, 0.8); }
  }
  
  @keyframes finishGlow {
    0% { box-shadow: 0 0 20px rgba(255, 215, 0, 0.6); }
    100% { box-shadow: 0 0 40px rgba(255, 215, 0, 1); }
  }
  
  @keyframes currentPulse {
    0% { transform: scale(1.2); }
    50% { transform: scale(1.4); }
    100% { transform: scale(1.2); }
  }
  
  #player {
    position: absolute;
    width: 50px;
    height: 50px;
    background: linear-gradient(45deg, #ff6b6b, #feca57, #48dbfb, #ff9ff3);
    background-size: 400% 400%;
    animation: travelerFloat 2s ease-in-out infinite, gradientShift 3s ease infinite;
    border-radius: 50%;
    transition: all 0.8s cubic-bezier(0.25, 0.46, 0.45, 0.94);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 24px;
    box-shadow: 0 0 20px rgba(255, 107, 107, 0.6), 0 4px 8px rgba(0,0,0,0.3);
    border: 3px solid rgba(255, 255, 255, 0.8);
    z-index: 5;
  }
  
  @keyframes travelerFloat {
    0%, 100% { transform: translateY(0px) scale(1); }
    50% { transform: translateY(-3px) scale(1.05); }
  }
  
  #player.correct {
    animation: correctCelebration 1s ease-in-out, travelerFloat 2s ease-in-out infinite, gradientShift 3s ease infinite;
    box-shadow: 0 0 40px rgba(76, 255, 76, 0.8), 0 0 60px rgba(76, 255, 76, 0.4);
  }
  
  #player.wrong {
    animation: wrongShake 0.6s ease-in-out, travelerFloat 2s ease-in-out infinite, gradientShift 3s ease infinite;
    box-shadow: 0 0 40px rgba(255, 76, 76, 0.8), 0 0 60px rgba(255, 76, 76, 0.4);
  }
  
  @keyframes correctCelebration {
    0% { transform: scale(1) rotate(0deg); }
    25% { transform: scale(1.3) rotate(10deg); }
    50% { transform: scale(1.4) rotate(-10deg); }
    75% { transform: scale(1.3) rotate(5deg); }
    100% { transform: scale(1.2) rotate(0deg); }
  }
  
  @keyframes wrongShake {
    0% { transform: translateX(0) scale(1); }
    10% { transform: translateX(-10px) scale(0.9); }
    20% { transform: translateX(10px) scale(1.1); }
    30% { transform: translateX(-8px) scale(0.95); }
    40% { transform: translateX(8px) scale(1.05); }
    50% { transform: translateX(-6px) scale(0.98); }
    60% { transform: translateX(6px) scale(1.02); }
    70% { transform: translateX(-4px) scale(0.99); }
    80% { transform: translateX(4px) scale(1.01); }
    90% { transform: translateX(-2px) scale(1); }
    100% { transform: translateX(0) scale(1); }
  }
  
  #question-box {
    margin-top: 20px;
    background: rgba(0,0,0,0.8);
    padding: 20px;
    border-radius: 15px;
    box-shadow: 0 4px 15px rgba(0,0,0,0.3);
  }
  
  .option-btn {
    display: block;
    margin: 10px auto;
    padding: 12px 20px;
    width: 80%;
    cursor: pointer;
    border: none;
    border-radius: 15px;
    background: linear-gradient(45deg, #ff6b6b, #feca57);
    color: white;
    font-size: 16px;
    font-weight: bold;
    transition: all 0.3s cubic-bezier(0.25, 0.46, 0.45, 0.94);
    box-shadow: 0 4px 15px rgba(255, 107, 107, 0.3);
    border: 2px solid rgba(255, 255, 255, 0.2);
    position: relative;
    overflow: hidden;
  }
  
  .option-btn::before {
    content: '';
    position: absolute;
    top: 0;
    left: -100%;
    width: 100%;
    height: 100%;
    background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.3), transparent);
    transition: left 0.5s;
  }
  
  .option-btn:hover {
    transform: scale(1.08) translateY(-2px);
    background: linear-gradient(45deg, #ff5252, #ffb74d);
    box-shadow: 0 8px 25px rgba(255, 107, 107, 0.5);
  }
  
  .option-btn:hover::before {
    left: 100%;
  }
  
  .option-btn:disabled {
    opacity: 0.6;
    cursor: not-allowed;
    transform: none;
  }
  
  #short-answer {
    padding: 12px;
    width: 70%;
    border-radius: 8px;
    border: 2px solid #ddd;
    margin: 10px auto;
    font-size: 16px;
    text-align: center;
    color: #333;
    background-color: #fff;
  }
  
  #submit-btn {
    padding: 10px 20px;
    background-color: #4CAF50;
    color: white;
    border: none;
    border-radius: 8px;
    font-size: 16px;
    cursor: pointer;
    margin-top: 10px;
    transition: background-color 0.2s;
  }
  
  #submit-btn:hover {
    background-color: #45a049;
  }
  
  #progress-bar {
    height: 25px;
    width: 100%;
    background: rgba(0, 0, 0, 0.3);
    border-radius: 15px;
    overflow: hidden;
    margin-top: 20px;
    box-shadow: 0 0 10px rgba(0, 255, 255, 0.3), 0 2px 5px rgba(0,0,0,0.2) inset;
    border: 1px solid rgba(0, 255, 255, 0.4);
  }
  
  #progress {
    height: 100%;
    width: 0;
    background: linear-gradient(45deg, #00f5ff, #00bcd4, #4caf50, #8bc34a);
    background-size: 400% 400%;
    animation: progressGlow 2s ease infinite;
    transition: width 0.8s cubic-bezier(0.25, 0.46, 0.45, 0.94);
    border-radius: 15px;
    box-shadow: 0 0 15px rgba(0, 245, 255, 0.6);
  }
  
  @keyframes progressGlow {
    0% { background-position: 0% 50%; }
    50% { background-position: 100% 50%; }
    100% { background-position: 0% 50%; }
  }
  
  .particles {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;
  }
  
  .particle {
    position: absolute;
    width: 4px;
    height: 4px;
    background: radial-gradient(circle, #fff, #00f5ff);
    border-radius: 50%;
    animation: float 3s ease-in-out infinite;
    opacity: 0.7;
  }
  
  .particle:nth-child(1) {
    left: 20%;
    animation-delay: 0s;
    animation-duration: 2.5s;
  }
  
  .particle:nth-child(2) {
    left: 40%;
    animation-delay: 0.5s;
    animation-duration: 3s;
  }
  
  .particle:nth-child(3) {
    left: 60%;
    animation-delay: 1s;
    animation-duration: 2.8s;
  }
  
  .particle:nth-child(4) {
    left: 80%;
    animation-delay: 1.5s;
    animation-duration: 3.2s;
  }
  
  .particle:nth-child(5) {
    left: 30%;
    animation-delay: 2s;
    animation-duration: 2.7s;
  }
  
  @keyframes float {
    0% {
      transform: translateY(400px) scale(0);
      opacity: 0;
    }
    10% {
      opacity: 1;
    }
    90% {
      opacity: 1;
    }
    100% {
      transform: translateY(-20px) scale(1);
      opacity: 0;
    }
  }
  
  #score {
    font-size: 18px;
    font-weight: bold;
    margin-top: 10px;
    color: #FFD700;
  }
  
  #timer-container {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-top: 15px;
    padding: 10px;
    background: rgba(0, 0, 0, 0.6);
    border-radius: 10px;
    border: 2px solid rgba(255, 215, 0, 0.5);
  }
  
  #question-timer {
    font-size: 18px;
    font-weight: bold;
    color: #00ff00;
    text-shadow: 0 0 10px rgba(0, 255, 0, 0.5);
  }
  
  #question-timer.warning {
    color: #ff6600;
    animation: timerWarning 0.5s ease-in-out infinite alternate;
  }
  
  #question-timer.danger {
    color: #ff0000;
    animation: timerDanger 0.3s ease-in-out infinite alternate;
  }
  
  @keyframes timerWarning {
    0% { transform: scale(1); }
    100% { transform: scale(1.1); }
  }
  
  @keyframes timerDanger {
    0% { transform: scale(1); text-shadow: 0 0 10px rgba(255, 0, 0, 0.5); }
    100% { transform: scale(1.2); text-shadow: 0 0 20px rgba(255, 0, 0, 1); }
  }
  
  #total-timer {
    font-size: 16px;
    font-weight: bold;
    color: #FFD700;
    text-shadow: 0 0 8px rgba(255, 215, 0, 0.5);
  }
  
  #game-complete {
    display: none;
    background: linear-gradient(45deg, rgba(76, 175, 80, 0.9), rgba(139, 195, 74, 0.9));
    padding: 30px;
    border-radius: 20px;
    margin-top: 20px;
    animation: celebration 1.5s ease-in-out;
    box-shadow: 0 0 30px rgba(76, 175, 80, 0.6), 0 0 50px rgba(139, 195, 74, 0.4);
    border: 2px solid rgba(255, 255, 255, 0.3);
    position: relative;
    overflow: hidden;
  }
  
  #game-complete::before {
    content: '';
    position: absolute;
    top: -50%;
    left: -50%;
    width: 200%;
    height: 200%;
    background: linear-gradient(45deg, transparent, rgba(255, 255, 255, 0.1), transparent);
    animation: celebrationShine 2s ease-in-out infinite;
  }
  
  @keyframes celebration {
    0% { 
      transform: scale(0.5) rotate(-10deg); 
      opacity: 0; 
    }
    25% { 
      transform: scale(1.1) rotate(5deg); 
    }
    50% { 
      transform: scale(0.95) rotate(-2deg); 
    }
    75% { 
      transform: scale(1.05) rotate(1deg); 
    }
    100% { 
      transform: scale(1) rotate(0deg); 
      opacity: 1; 
    }
  }
  
  @keyframes celebrationShine {
    0% { transform: translateX(-100%) translateY(-100%) rotate(45deg); }
    100% { transform: translateX(100%) translateY(100%) rotate(45deg); }
  }
  
  #restart-btn {
    padding: 12px 24px;
    background-color: #2196F3;
    color: white;
    border: none;
    border-radius: 8px;
    font-size: 16px;
    cursor: pointer;
    margin-top: 15px;
    transition: background-color 0.2s;
  }
  
  #restart-btn:hover {
    background-color: #1976D2;
  }
  
  #learning-links {
    position: fixed;
    top: 20px;
    left: 20px;
    display: flex;
    flex-direction: column;
    gap: 10px;
    z-index: 150;
  }
  
  .learning-link {
    display: flex;
    align-items: center;
    gap: 8px;
    background: linear-gradient(45deg, rgba(76, 175, 80, 0.9), rgba(139, 195, 74, 0.9));
    padding: 12px 16px;
    border-radius: 25px;
    cursor: pointer;
    transition: all 0.3s ease;
    border: 2px solid rgba(255, 255, 255, 0.3);
    box-shadow: 0 4px 15px rgba(76, 175, 80, 0.3);
    backdrop-filter: blur(10px);
    min-width: 160px;
  }
  
  .learning-link:hover {
    transform: scale(1.05) translateY(-2px);
    box-shadow: 0 8px 25px rgba(76, 175, 80, 0.5);
    background: linear-gradient(45deg, rgba(76, 175, 80, 1), rgba(139, 195, 74, 1));
  }
  
  .link-icon {
    font-size: 20px;
    animation: iconBounce 2s ease-in-out infinite;
  }
  
  .link-text {
    font-size: 12px;
    font-weight: bold;
    color: #fff;
    text-shadow: 0 1px 2px rgba(0, 0, 0, 0.3);
  }
  
  @keyframes iconBounce {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.1); }
  }
  
  .designer-credit {
    margin-top: 25px;
    padding-top: 20px;
    border-top: 2px solid rgba(255, 255, 255, 0.3);
    font-size: 14px;
    color: rgba(255, 255, 255, 0.9);
  }
  
  .designer-credit strong {
    color: #FFD700;
    text-shadow: 0 0 10px rgba(255, 215, 0, 0.5);
  }
  
  .learning-section {
    margin: 25px 0;
    padding: 20px;
    background: rgba(0, 0, 0, 0.3);
    border-radius: 15px;
    border: 2px solid rgba(255, 255, 255, 0.2);
  }
  
  .learning-section h3 {
    margin: 0 0 10px 0;
    color: #FFD700;
    font-size: 18px;
    text-shadow: 0 0 10px rgba(255, 215, 0, 0.5);
  }
  
  .start-learning-links {
    display: flex;
    gap: 15px;
    justify-content: center;
    flex-wrap: wrap;
  }
  
  .start-learning-link {
    display: flex;
    align-items: center;
    gap: 12px;
    background: linear-gradient(45deg, rgba(76, 175, 80, 0.8), rgba(139, 195, 74, 0.8));
    padding: 15px 20px;
    border-radius: 15px;
    cursor: pointer;
    transition: all 0.3s ease;
    border: 2px solid rgba(255, 255, 255, 0.3);
    box-shadow: 0 4px 15px rgba(76, 175, 80, 0.3);
    backdrop-filter: blur(10px);
    min-width: 180px;
    flex: 1;
    max-width: 220px;
  }
  
  .start-learning-link:hover {
    transform: scale(1.05) translateY(-3px);
    box-shadow: 0 8px 25px rgba(76, 175, 80, 0.6);
    background: linear-gradient(45deg, rgba(76, 175, 80, 1), rgba(139, 195, 74, 1));
  }
  
  .start-link-icon {
    font-size: 24px;
    animation: iconBounce 2s ease-in-out infinite;
    flex-shrink: 0;
  }
  
  .start-link-text {
    text-align: left;
    flex: 1;
  }
  
  .link-title {
    font-size: 14px;
    font-weight: bold;
    color: #fff;
    text-shadow: 0 1px 2px rgba(0, 0, 0, 0.3);
    margin-bottom: 2px;
  }
  
  .link-desc {
    font-size: 11px;
    color: rgba(255, 255, 255, 0.8);
    text-shadow: 0 1px 2px rgba(0, 0, 0, 0.3);
  }

  @media (max-width: 768px) {
    #learning-links {
      top: 10px;
      left: 10px;
    }
    
    .learning-link {
      padding: 8px 12px;
      min-width: 140px;
    }
    
    .link-text {
      font-size: 11px;
    }
    
    .start-learning-links {
      flex-direction: column;
      align-items: center;
    }
    
    .start-learning-link {
      min-width: 200px;
      max-width: 250px;
    }
  }
</style>
  <style>@view-transition { navigation: auto; }</style>
  <script src="/_sdk/data_sdk.js" type="text/javascript"></script>
  <script src="https://cdn.tailwindcss.com" type="text/javascript"></script>
 </head>
 <body>
  <main>
   <div id="learning-links">
    <div class="learning-link" onclick="openLink('https://youtu.be/19ltugry5PA')" title="Video Pembelajaran Hukum Newton 1">
     <div class="link-icon">
      📚
     </div>
     <div class="link-text">
      Hukum Newton I
     </div>
    </div>
    <div class="learning-link" onclick="openLink('https://youtu.be/IVLLolHLUw8')" title="Video Pembelajaran Hukum Newton 2 &amp; 3">
     <div class="link-icon">
      🎓
     </div>
     <div class="link-text">
      Hukum Newton II &amp; III
     </div>
    </div>
   </div>
   <div id="game-start-screen">
    <div class="start-screen-content">
     <h2>🎮 Game Fisika: Naik Menara Newton 🎮</h2>
     <p>⏰ Waktu: 10 detik per pertanyaan</p>
     <p>🕐 Total waktu: 2 menit</p>
     <p>🎯 Target: Capai finish line!</p>
     <div class="learning-section">
      <h3>📚 Materi Pembelajaran</h3>
      <p style="font-size: 14px; margin-bottom: 15px; color: rgba(255,255,255,0.9);">Pelajari dulu sebelum bermain:</p>
      <div class="start-learning-links">
       <div class="start-learning-link" onclick="openLink('https://youtu.be/19ltugry5PA')">
        <div class="start-link-icon">
         📚
        </div>
        <div class="start-link-text">
         <div class="link-title">
          Hukum Newton I
         </div>
         <div class="link-desc">
          Hukum Kelembaman
         </div>
        </div>
       </div>
       <div class="start-learning-link" onclick="openLink('https://youtu.be/IVLLolHLUw8')">
        <div class="start-link-icon">
         🎓
        </div>
        <div class="start-link-text">
         <div class="link-title">
          Hukum Newton II &amp; III
         </div>
         <div class="link-desc">
          Gaya &amp; Aksi-Reaksi
         </div>
        </div>
       </div>
      </div>
     </div>
     <div style="margin-top: 25px;"><input type="text" id="player-name-input" placeholder="Masukkan nama Anda" maxlength="20"> <button id="start-game-btn">Mulai Game</button>
     </div>
     <div class="designer-credit">
      <p>🎨 Designed by: <strong>Fredynandus Takalamingan</strong></p>
     </div>
    </div>
   </div>
   <div id="name-input-container" style="display: none;">
    <div style="color: #FFD700; font-weight: bold;">
     👤 Pemain: <span id="current-player-name">-</span>
    </div>
   </div>
   <h1 id="game-title" style="text-align: center; margin-bottom: 20px;">Game Fisika: Naik Menara Newton</h1>
   <div id="game-container">
    <div id="left-panel">
     <div id="map-container">
      <div id="player">
       🚶
      </div>
      <div id="map-elements"></div>
     </div>
     <div id="progress-bar">
      <div id="progress"></div>
     </div>
     <div id="score">
      Skor: <span id="score-value">0</span>/10
     </div>
     <div id="current-location" style="margin-top: 10px; font-size: 16px; color: #FFD700; font-weight: bold;">
      📍 Lokasi: <span id="location-name">Rumah Start</span>
     </div>
     <div id="leaderboard">
      <h3>🏆 Papan Peringkat</h3>
      <div id="leaderboard-list">
       <div style="text-align: center; color: #ccc; font-style: italic;">
        Belum ada data peringkat
       </div>
      </div>
     </div>
    </div>
    <div id="right-panel">
     <div id="timer-container">
      <div id="question-timer">
       ⏰ Waktu: <span id="question-time">10</span>s
      </div>
      <div id="total-timer">
       🕐 Total: <span id="total-time">120</span>s
      </div>
     </div>
     <div id="question-box">
      <p id="question-text"></p>
      <div id="options"></div><input type="text" id="short-answer" placeholder="Masukkan jawaban Anda" style="display:none;"> <button id="submit-btn" style="display:none;">Kirim Jawaban</button>
     </div>
     <div id="game-complete">
      <h2>🎉 Selamat! 🎉</h2>
      <p id="completion-message">Anda telah menyelesaikan Menara Newton!</p>
      <p>Skor Akhir: <span id="final-score"></span></p><button id="restart-btn">Main Lagi</button>
     </div>
    </div>
   </div>
  </main>
  <script>
const defaultConfig = {
  game_title: "Game Fisika: Naik Menara Newton",
  tower_label: "Menara Newton",
  success_message: "Anda telah menyelesaikan Menara Newton!"
};

let config = {};

const questions = [
  {type:"tf", q:"Hukum Newton pertama dikenal sebagai hukum kelembaman.", a:"benar"},
  {type:"mc", q:"Gaya = massa x percepatan merupakan hukum Newton ke-", options:["1","2","3"], a:"2"},
  {type:"short", q:"Satuan gaya dalam SI adalah ____.", a:"newton"},
  {type:"tf", q:"Jika tidak ada gaya, benda tetap diam atau bergerak lurus beraturan.", a:"benar"},
  {type:"mc", q:"Hukum aksi-reaksi adalah hukum Newton ke-", options:["1","2","3"], a:"3"},
  {type:"short", q:"Gaya gesek berlawanan dengan arah ____ benda.", a:"gerak"},
  {type:"tf", q:"Benda yang lebih berat jatuh lebih cepat jika di udara bebas.", a:"salah"},
  {type:"mc", q:"Jika gaya yang bekerja pada benda 10 N dan massanya 2 kg, percepatan adalah?", options:["5 m/s²","20 m/s²","10 m/s²"], a:"5 m/s²"},
  {type:"short", q:"Satuan massa dalam SI adalah ____.", a:"kg"},
  {type:"tf", q:"Gaya sentripetal bekerja menjauhi pusat lingkaran.", a:"salah"}
];

let currentQuestion = 0;
let score = 0;
let gameActive = false;
let questionTimeLeft = 10;
let totalTimeLeft = 120; // 2 minutes total
let questionTimer = null;
let totalTimer = null;
let playerName = '';
let gameStarted = false;
let leaderboard = [];

// Map checkpoint positions and types
const checkpoints = [
  { x: 50, y: 450, type: 'house', emoji: '🏠', name: 'Rumah Start' },
  { x: 120, y: 380, type: 'city', emoji: '🏢', name: 'Kota Fisika' },
  { x: 200, y: 320, type: 'house', emoji: '🏡', name: 'Desa Newton' },
  { x: 280, y: 250, type: 'city', emoji: '🏛️', name: 'Kota Gaya' },
  { x: 180, y: 200, type: 'house', emoji: '🏘️', name: 'Kampung Massa' },
  { x: 100, y: 150, type: 'city', emoji: '🌆', name: 'Kota Percepatan' },
  { x: 220, y: 100, type: 'house', emoji: '🏰', name: 'Istana Gerak' },
  { x: 320, y: 80, type: 'city', emoji: '🏙️', name: 'Metropolis Energi' },
  { x: 250, y: 50, type: 'house', emoji: '🎪', name: 'Sirkus Momentum' },
  { x: 180, y: 20, type: 'city', emoji: '🏆', name: 'Kota Kemenangan' },
  { x: 200, y: 10, type: 'finish', emoji: '🎯', name: 'FINISH!' }
];

function render(newConfig) {
  config = newConfig;
  
  // Update text content
  document.getElementById('game-title').textContent = config.game_title || defaultConfig.game_title;
  document.getElementById('completion-message').textContent = config.success_message || defaultConfig.success_message;
}

function initializeGame() {
  // Load leaderboard from localStorage
  const savedLeaderboard = localStorage.getItem('physicsGameLeaderboard');
  if (savedLeaderboard) {
    leaderboard = JSON.parse(savedLeaderboard);
  }
  updateLeaderboardDisplay();
  
  // Set up start game button
  document.getElementById('start-game-btn').onclick = startGame;
  
  // Allow Enter key to start game
  document.getElementById('player-name-input').onkeypress = (e) => {
    if (e.key === 'Enter') {
      startGame();
    }
  };
}

function startGame() {
  const nameInput = document.getElementById('player-name-input');
  playerName = nameInput.value.trim();
  
  if (!playerName) {
    nameInput.style.border = '2px solid #ff0000';
    nameInput.placeholder = 'Nama wajib diisi!';
    return;
  }
  
  // Hide start screen and show game
  document.getElementById('game-start-screen').classList.add('hidden');
  document.getElementById('name-input-container').style.display = 'block';
  document.getElementById('current-player-name').textContent = playerName;
  
  // Initialize game state
  gameStarted = true;
  gameActive = true;
  currentQuestion = 0;
  score = 0;
  questionTimeLeft = 10;
  totalTimeLeft = 120;
  
  // Start the game
  createMap();
  startTotalTimer();
  showQuestion();
  updateScore();
}

function saveToLeaderboard() {
  const timeUsed = 120 - totalTimeLeft;
  const newEntry = {
    name: playerName,
    score: score,
    totalQuestions: questions.length,
    timeUsed: timeUsed,
    timestamp: new Date().toISOString()
  };
  
  leaderboard.push(newEntry);
  
  // Sort by score (descending), then by time used (ascending)
  leaderboard.sort((a, b) => {
    if (b.score !== a.score) {
      return b.score - a.score;
    }
    return a.timeUsed - b.timeUsed;
  });
  
  // Keep only top 10
  leaderboard = leaderboard.slice(0, 10);
  
  // Save to localStorage
  localStorage.setItem('physicsGameLeaderboard', JSON.stringify(leaderboard));
  
  updateLeaderboardDisplay();
}

function updateLeaderboardDisplay() {
  const leaderboardList = document.getElementById('leaderboard-list');
  
  if (leaderboard.length === 0) {
    leaderboardList.innerHTML = '<div style="text-align: center; color: #ccc; font-style: italic;">Belum ada data peringkat</div>';
    return;
  }
  
  leaderboardList.innerHTML = '';
  
  leaderboard.forEach((entry, index) => {
    const entryDiv = document.createElement('div');
    entryDiv.className = `leaderboard-entry rank-${index + 1}`;
    
    const medal = index === 0 ? '🥇' : index === 1 ? '🥈' : index === 2 ? '🥉' : `${index + 1}.`;
    
    entryDiv.innerHTML = `
      <div style="display: flex; align-items: center;">
        <span class="rank-medal">${medal}</span>
        <div class="player-info">
          <div class="player-name">${entry.name}</div>
          <div class="player-score">${entry.score}/${entry.totalQuestions} • ${entry.timeUsed}s</div>
        </div>
      </div>
    `;
    
    leaderboardList.appendChild(entryDiv);
  });
}

function startQuestionTimer() {
  questionTimeLeft = 10;
  updateTimerDisplay();
  
  questionTimer = setInterval(() => {
    questionTimeLeft--;
    updateTimerDisplay();
    
    if (questionTimeLeft <= 0) {
      clearInterval(questionTimer);
      // Auto move to next question when time runs out
      handleTimeOut();
    }
  }, 1000);
}

function startTotalTimer() {
  totalTimer = setInterval(() => {
    totalTimeLeft--;
    document.getElementById('total-time').textContent = totalTimeLeft;
    
    if (totalTimeLeft <= 0) {
      clearInterval(totalTimer);
      clearInterval(questionTimer);
      endGameTimeOut();
    }
  }, 1000);
}

function updateTimerDisplay() {
  const timerElement = document.getElementById('question-timer');
  const timeElement = document.getElementById('question-time');
  
  timeElement.textContent = questionTimeLeft;
  
  // Remove all timer classes
  timerElement.classList.remove('warning', 'danger');
  
  // Add appropriate class based on time left
  if (questionTimeLeft <= 3) {
    timerElement.classList.add('danger');
  } else if (questionTimeLeft <= 5) {
    timerElement.classList.add('warning');
  }
}

function handleTimeOut() {
  if (!gameActive) return;
  
  const player = document.getElementById('player');
  player.classList.add('wrong');
  
  // Disable all buttons
  document.querySelectorAll('.option-btn').forEach(btn => btn.disabled = true);
  document.getElementById('submit-btn').disabled = true;
  
  setTimeout(() => {
    player.classList.remove('wrong');
    nextQuestion();
  }, 1000);
}

function endGameTimeOut() {
  gameActive = false;
  document.getElementById('question-box').style.display = 'none';
  
  // Save to leaderboard even if time out
  saveToLeaderboard();
  
  // Show time out message
  const gameComplete = document.getElementById('game-complete');
  gameComplete.style.display = 'block';
  gameComplete.querySelector('h2').textContent = '⏰ Waktu Habis! ⏰';
  document.getElementById('completion-message').textContent = 'Waktu telah habis! Coba lagi untuk mencapai finish.';
  document.getElementById('final-score').textContent = `${score}/${questions.length}`;
}

function stopTimers() {
  if (questionTimer) {
    clearInterval(questionTimer);
    questionTimer = null;
  }
  if (totalTimer) {
    clearInterval(totalTimer);
    totalTimer = null;
  }
}

function createMap() {
  const mapElements = document.getElementById('map-elements');
  mapElements.innerHTML = '';
  
  // Create path segments between checkpoints
  for (let i = 0; i < checkpoints.length - 1; i++) {
    const current = checkpoints[i];
    const next = checkpoints[i + 1];
    
    const path = document.createElement('div');
    path.className = 'map-path';
    
    const deltaX = next.x - current.x;
    const deltaY = next.y - current.y;
    const length = Math.sqrt(deltaX * deltaX + deltaY * deltaY);
    const angle = Math.atan2(deltaY, deltaX) * 180 / Math.PI;
    
    path.style.left = `${current.x + 20}px`;
    path.style.top = `${current.y + 20}px`;
    path.style.height = `${length}px`;
    path.style.transform = `rotate(${angle + 90}deg)`;
    path.style.transformOrigin = 'top center';
    
    mapElements.appendChild(path);
  }
  
  // Create checkpoints
  checkpoints.forEach((checkpoint, index) => {
    const checkpointEl = document.createElement('div');
    checkpointEl.className = `checkpoint ${checkpoint.type}`;
    checkpointEl.style.left = `${checkpoint.x}px`;
    checkpointEl.style.top = `${checkpoint.y}px`;
    checkpointEl.textContent = checkpoint.emoji;
    checkpointEl.title = checkpoint.name;
    
    if (index < currentQuestion) {
      checkpointEl.classList.add('visited');
    } else if (index === currentQuestion) {
      checkpointEl.classList.add('current');
    }
    
    mapElements.appendChild(checkpointEl);
  });
  
  // Position player at current checkpoint
  const currentCheckpoint = checkpoints[currentQuestion] || checkpoints[0];
  const player = document.getElementById('player');
  player.style.left = `${currentCheckpoint.x - 5}px`;
  player.style.top = `${currentCheckpoint.y - 5}px`;
}

function showQuestion() {
  if (currentQuestion >= questions.length) {
    endGame();
    return;
  }
  
  const question = questions[currentQuestion];
  document.getElementById('question-text').textContent = `${currentQuestion + 1}. ${question.q}`;
  
  // Update current location display
  const currentCheckpoint = checkpoints[currentQuestion];
  if (currentCheckpoint) {
    document.getElementById('location-name').textContent = currentCheckpoint.name;
  }
  
  // Start question timer
  stopTimers();
  startQuestionTimer();
  
  const optionsDiv = document.getElementById('options');
  const shortAnswer = document.getElementById('short-answer');
  const submitBtn = document.getElementById('submit-btn');
  
  optionsDiv.innerHTML = '';
  shortAnswer.style.display = 'none';
  submitBtn.style.display = 'none';
  
  if (question.type === 'tf') {
    ['Benar', 'Salah'].forEach(option => {
      const btn = document.createElement('button');
      btn.className = 'option-btn';
      btn.textContent = option;
      btn.onclick = () => checkAnswer(option.toLowerCase());
      optionsDiv.appendChild(btn);
    });
  } else if (question.type === 'mc') {
    question.options.forEach(option => {
      const btn = document.createElement('button');
      btn.className = 'option-btn';
      btn.textContent = option;
      btn.onclick = () => checkAnswer(option);
      optionsDiv.appendChild(btn);
    });
  } else if (question.type === 'short') {
    shortAnswer.style.display = 'block';
    submitBtn.style.display = 'block';
    shortAnswer.value = '';
    shortAnswer.focus();
    
    submitBtn.onclick = () => {
      const answer = shortAnswer.value.trim().toLowerCase();
      if (answer) {
        checkAnswer(answer);
      }
    };
    
    shortAnswer.onkeypress = (e) => {
      if (e.key === 'Enter') {
        submitBtn.click();
      }
    };
  }
}

function checkAnswer(userAnswer) {
  if (!gameActive) return;
  
  // Stop question timer when answer is submitted
  if (questionTimer) {
    clearInterval(questionTimer);
    questionTimer = null;
  }
  
  const question = questions[currentQuestion];
  const correct = userAnswer === question.a;
  
  const player = document.getElementById('player');
  
  // Disable all buttons temporarily
  document.querySelectorAll('.option-btn').forEach(btn => btn.disabled = true);
  document.getElementById('submit-btn').disabled = true;
  
  if (correct) {
    score++;
    player.classList.add('correct');
    movePlayerToNextCheckpoint();
    updateScore();
    
    setTimeout(() => {
      player.classList.remove('correct');
      nextQuestion();
    }, 1000);
  } else {
    player.classList.add('wrong');
    
    setTimeout(() => {
      player.classList.remove('wrong');
      nextQuestion();
    }, 1000);
  }
}

function movePlayerToNextCheckpoint() {
  const nextCheckpoint = checkpoints[currentQuestion + 1];
  if (nextCheckpoint) {
    const player = document.getElementById('player');
    player.style.left = `${nextCheckpoint.x - 5}px`;
    player.style.top = `${nextCheckpoint.y - 5}px`;
  }
  
  // Update progress bar
  const progress = ((currentQuestion + 1) / questions.length) * 100;
  document.getElementById('progress').style.width = `${progress}%`;
  
  // Update checkpoint states
  createMap();
}

function updateScore() {
  document.getElementById('score-value').textContent = score;
}

function nextQuestion() {
  currentQuestion++;
  
  // Re-enable buttons
  document.querySelectorAll('.option-btn').forEach(btn => btn.disabled = false);
  document.getElementById('submit-btn').disabled = false;
  
  showQuestion();
}

function endGame() {
  gameActive = false;
  stopTimers();
  document.getElementById('question-box').style.display = 'none';
  
  // Save to leaderboard
  saveToLeaderboard();
  
  const gameComplete = document.getElementById('game-complete');
  gameComplete.style.display = 'block';
  gameComplete.querySelector('h2').textContent = '🎉 Selamat! 🎉';
  document.getElementById('final-score').textContent = `${score}/${questions.length}`;
}

function restartGame() {
  // Show start screen again
  document.getElementById('game-start-screen').classList.remove('hidden');
  document.getElementById('name-input-container').style.display = 'none';
  document.getElementById('game-complete').style.display = 'none';
  document.getElementById('question-box').style.display = 'block';
  
  // Reset game state
  currentQuestion = 0;
  score = 0;
  gameActive = false;
  gameStarted = false;
  questionTimeLeft = 10;
  totalTimeLeft = 120;
  playerName = '';
  
  // Stop any existing timers
  stopTimers();
  
  // Reset player position to start
  const startCheckpoint = checkpoints[0];
  const player = document.getElementById('player');
  player.style.left = `${startCheckpoint.x - 5}px`;
  player.style.top = `${startCheckpoint.y - 5}px`;
  
  // Reset progress bar
  document.getElementById('progress').style.width = '0%';
  
  // Reset timer displays
  document.getElementById('question-time').textContent = '10';
  document.getElementById('total-time').textContent = '120';
  document.getElementById('question-timer').classList.remove('warning', 'danger');
  
  // Reset name input
  document.getElementById('player-name-input').value = '';
  document.getElementById('player-name-input').style.border = '2px solid #ddd';
  document.getElementById('player-name-input').placeholder = 'Masukkan nama Anda';
  
  // Recreate map with reset states
  createMap();
  updateScore();
}

// Initialize game
document.getElementById('restart-btn').onclick = restartGame;

// Initialize SDK
if (window.elementSdk) {
  window.elementSdk.init({
    defaultConfig,
    render,
    mapToCapabilities: () => ({
      recolorables: [],
      borderables: [],
      fontEditable: undefined,
      fontSizeable: undefined
    }),
    mapToEditPanelValues: (config) => new Map([
      ["game_title", config.game_title || defaultConfig.game_title],
      ["tower_label", config.tower_label || defaultConfig.tower_label],
      ["success_message", config.success_message || defaultConfig.success_message]
    ])
  });
}

// Function to open learning links
function openLink(url) {
  window.open(url, '_blank', 'noopener,noreferrer');
}

// Initialize the game
initializeGame();
</script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'99293a53b70c0bfb',t:'MTc2MTEzODU2Mi4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
