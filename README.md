< html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vegas Hub</title>
    <style>
        body { background: #121212; color: white; font-family: sans-serif; display: flex; flex-direction: column; align-items: center; padding-top: 20px; }
        .grid { display: grid; grid-template-columns: repeat(5, 60px); gap: 10px; margin: 20px 0; }
        .cell { width: 60px; height: 60px; background: #282828; border-radius: 8px; display: flex; align-items: center; justify-content: center; cursor: pointer; }
        .cell.active { background: #ffcc00; }
        .btn { width: 80%; padding: 15px; background: #007bff; border-radius: 12px; text-align: center; font-weight: bold; }
    </style>
</head>
<body>
    <h2>Баланс: 10.00 ⭐</h2>
    <div class="grid" id="grid"></div>
    <div class="btn" onclick="alert('Ставка принята!')">Сделать ставку</div>

    <script>
        const grid = document.getElementById('grid');
        for(let i=0; i<25; i++) {
            let div = document.createElement('div');
            div.className = 'cell';
            div.innerText = '⭐';
            // Делаем кнопки рабочими
            div.onclick = function() { this.classList.add('active'); };
            grid.appendChild(div);
        }
    </script>
</body>
</html>
