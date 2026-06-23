# projeto agrinho
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Agricultura Sustentável</title>
    <style>
        :root {
            --primary-color: #2e7d32;
            --secondary-color: #81c784;
            --text-color: #333;
            --bg-color: #f1f8e9;
            --card-bg: #ffffff;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: Arial, sans-serif;
            line-height: 1.6;
            color: var(--text-color);
            background-color: var(--bg-color);
            padding: 20px;
        }

        header {
            text-align: center;
            padding: 40px 20px;
            background-color: var(--primary-color);
            color: white;
            border-radius: 8px;
            margin-bottom: 30px;
        }

        header h1 {
            font-size: 2.5rem;
            margin-bottom: 10px;
        }

        header p {
            font-size: 1.2rem;
            font-style: italic;
        }

        main {
            max-width: 1000px;
            margin: 0 auto;
        }

        .intro {
            background-color: var(--card-bg);
            padding: 25px;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
            margin-bottom: 30px;
        }

        .intro h2 {
            color: var(--primary-color);
            margin-bottom: 15px;
        }

        .grid-practices {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1xl));
            gap: 20px;
            margin-bottom: 30px;
        }

        .card {
            background-color: var(--card-bg);
            padding: 20px;
            border-radius: 8px;
            border-left: 5px solid var(--primary-color);
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
        }

        .card h3 {
            color: var(--primary-color);
            margin-bottom: 10px;
        }

        footer {
            text-align: center;
            padding: 20px;
            margin-top: 40px;
            font-size: 0.9rem;
            color: #666;
            border-top: 1px solid #ccc;
        }
    </style>
</head>
<body>

    <header>
        <h1>Agricultura Sustentável</h1>
        <p>Cultivando o futuro em harmonia com a natureza</p>
    </header>

    <main>
        <section class="intro">
            <h2>O que é?</h2>
            <p>A agricultura sustentável é um modelo de produção que busca suprir as necessidades alimentares do presente sem comprometer a capacidade das próximas gerações de atenderem às suas próprias necessidades. Ela equilibra a preservação ambiental, a justiça social e a viabilidade econômica.</p>
        </section>

        <section class="grid-practices">
            <div class="card">
                <h3>Rotação de Culturas</h3>
                <p>Alternar diferentes espécies de plantas na mesma área para melhorar a saúde do solo e quebrar o ciclo de pragas.</p>
            </div>

            <div class="card">
                <h3>Plantio Direto</h3>
                <p>Cultivar a terra sem revolver o solo previamente, mantendo a palhada anterior para evitar erosão e reter umidade.</p>
            </div>

            <div class="card">
                <h3>Adubação Verde</h3>
                <p>Utilizar plantas específicas, como leguminosas, que fixam nitrogênio naturalmente e enriquecem os nutrientes da terra.</p>
            </div>

            <div class="card">
                <h3>Manejo Integrado de Pragas</h3>
                <p>Combinar técnicas biológicas, culturais e físicas para controlar insetos nocivos, reduzindo o uso de defensivos químicos.</p>
            </div>

            <div class="card">
                <h3>Captação e Uso da Água</h3>
                <p>Implementar sistemas eficientes como a irrigação por gotejamento e cisternas para reutilizar a água da chuva de forma inteligente.</p>
            </div>

            <div class="card">
                <h3>Sistemas Agroflorestais</h3>
                <p>Integrar árvores nativas com plantações agrícolas ou criação de animais no mesmo espaço, imitando os ecossistemas naturais.</p>
            </div>
        </section>
    </main>

    <footer>
        <p>&copy; 2026 - Guia de Práticas Sustentáveis. Todos os direitos reservados.</p>
    </footer>

</body>
</html>
