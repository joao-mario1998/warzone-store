<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Loja Warzone Store</title>
<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background-color: #0d0d0d;
    color: #ffffff;
}

header {
    background: linear-gradient(90deg, #000000, #1a1a1a);
    padding: 20px;
    text-align: center;
    border-bottom: 3px solid #00ff88;
}

header h1 {
    color: #00ff88;
    text-transform: uppercase;
}

.container {
    padding: 20px;
}

.products {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
}

.card {
    background-color: #1a1a1a;
    border: 1px solid #00ff88;
    padding: 15px;
    border-radius: 8px;
    text-align: center;
}

.card h3 {
    color: #00ff88;
}

button {
    background-color: #00ff88;
    color: #000;
    border: none;
    padding: 10px;
    cursor: pointer;
    font-weight: bold;
    border-radius: 5px;
}

button:hover {
    background-color: #00cc6a;
}

#checkout {
    margin-top: 40px;
    padding: 20px;
    background-color: #1a1a1a;
    border-radius: 10px;
    display: none;
}

.qrcode {
    margin-top: 15px;
}
</style>
</head>
<body>

<header>
    <h1>Warzone Store</h1>
    <p>Itens e CP para sua conta</p>
</header>

<div class="container">

    <h2>Itens em Destaque</h2>
    <div class="products">
        <div class="card">
            <h3>Skin Operador Ghost</h3>
            <p>R$ 59,90</p>
            <button onclick="comprar('Skin Ghost',59.90)">Comprar</button>
        </div>

        <div class="card">
            <h3>2400 CP</h3>
            <p>R$ 79,90</p>
            <button onclick="comprar('2400 CP',79.90)">Comprar</button>
        </div>

        <div class="card">
            <h3>Battle Pass</h3>
            <p>R$ 49,90</p>
            <button onclick="comprar('Battle Pass',49.90)">Comprar</button>
        </div>
    </div>

    <div id="checkout">
        <h2>Pagamento via PIX</h2>
        <p id="produto"></p>
        <p id="valor"></p>
        <p>Escaneie o QR Code abaixo:</p>
        <img class="qrcode" 
        src="https://api.qrserver.com/v1/create-qr-code/?size=200x200&data=CHAVEPIXEXEMPLO123456"
        alt="QR Code PIX">
        <p><strong>Chave PIX:</strong> sua-chave-pix@email.com</p>
    </div>

</div>

<script>
function comprar(produto, valor){
    document.getElementById("checkout").style.display = "block";
    document.getElementById("produto").innerText = "Produto: " + produto;
    document.getElementById("valor").innerText = "Valor: R$ " + valor.toFixed(2);
}
</script>

</body>
</html>
