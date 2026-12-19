<!DOCTYPE html>
<html>
<head>
 <meta charset="UTF-8">
 <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
 <title>Mobil AR Nişancı</title>
 <script src="https://aframe.io/releases/1.5.0/aframe.min.js"></script>
 <script src="https://raw.githack.com/AR-js-org/AR.js/master/aframe/build/aframe-ar.js"></script>
 <style>
 #ui { position: fixed; top: 20px; width: 100%; text-align: center; color: #fff; font-family: sans-serif; z-index: 999; pointer-events: none; text-shadow: 2px 2px 4px #000; }
 #crosshair { position: fixed; top: 50%; left: 50%; width: 30px; height: 30px; border: 3px solid #0f0; border-radius: 50%; transform: translate(-50%, -50%); z-index: 999; pointer-events: none; }
 </style>
</head>
<body style="margin: 0; overflow: hidden;">
 <div id="ui">
 <h1>Skor: <span id="score">0</span></h1>
 </div>
 <div id="crosshair"></div>

 <a-scene embedded arjs="sourceType: webcam; debugUIEnabled: false;" vr-mode-ui="enabled: false">
 <a-entity id="target-container"></a-entity>
 <a-camera></a-camera>
 </a-scene>

 <script>
 let score = 0;
 const container = document.getElementById('target-container');
 const scoreEl = document.getElementById('score');

 function spawnTarget() {
 const target = document.createElement('a-sphere');
 target.setAttribute('radius', '0.2');
 target.setAttribute('color', '#ff0000');
 // Kameranın 2 metre önünde rastgele konum
 const x = (Math.random() - 0.5) * 3;
 const y = (Math.random() - 0.5) * 2;
 target.setAttribute('position', `${x} ${y} -2`);
 
 target.addEventListener('click', () => {
 score++;
 scoreEl.textContent = score;
 target.remove();
 });

 container.appendChild(target);
 setTimeout(() => target.remove(), 2500);
 }

 setInterval(spawnTarget, 1200);
 </script>
</body>
</html>
