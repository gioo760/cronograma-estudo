<!DOCTYPE html>
<html lang="pt">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Painel de Estudos Interativo</title>
    <style>
        /* Variáveis de Cores - Tema Escuro Premium */
        :root {
            --bg-color: #090d16;
            --card-bg: #111827;
            --card-hover: #1f2937;
            --text-main: #f3f4f6;
            --text-muted: #9ca3af;
            --accent-blue: #3b82f6;
            --accent-green: #10b981;
            --accent-red: #ef4444;
            --border-color: #1f2937;
        }

        /* Reset e Configurações Gerais */
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-main);
            padding: 20px 20px 100px 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 100vh;
            overflow-x: hidden;
        }

        /* Canvas para o Efeito de Confetes */
        #confetti-canvas {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 9999;
        }

        /* Cabeçalho */
        header {
            text-align: center;
            margin-bottom: 30px;
            width: 100%;
            max-width: 800px;
        }

        h1 {
            font-size: 2.2rem;
            font-weight: 800;
            background: linear-gradient(to right, #3b82f6, #10b981);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin-bottom: 10px;
        }

        /* Gerador de Frases */
        .frase-box {
            background-color: var(--card-bg);
            border: 1px solid var(--border-color);
            border-radius: 12px;
            padding: 15px 20px;
            margin-top: 15px;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 10px;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
        }

        #texto-frase {
            font-style: italic;
            color: var(--text-muted);
            font-size: 0.95rem;
            text-align: center;
            line-height: 1.5;
        }

        .btn-frase {
            background-color: rgba(59, 130, 246, 0.1);
            color: var(--accent-blue);
            border: 1px solid var(--accent-blue);
            padding: 6px 16px;
            border-radius: 20px;
            font-size: 0.8rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .btn-frase:hover {
            background-color: var(--accent-blue);
            color: #fff;
            transform: translateY(-1px);
        }

        /* Grelha do Cronograma */
        .grelha-cronograma {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            width: 100%;
            max-width: 1200px;
            margin-top: 20px;
        }

        /* Cartão de Cada Dia */
        .dia-card {
            background-color: var(--card-bg);
            border: 1px solid var(--border-color);
            border-radius: 16px;
            padding: 20px;
            transition: transform 0.2s ease, box-shadow 0.2s ease;
            display: flex;
            flex-direction: column;
            position: relative;
        }

        .dia-card:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 30px rgba(0, 0, 0, 0.4);
            border-color: #374151;
        }

        .dia-titulo-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid var(--border-color);
            padding-bottom: 12px;
            margin-bottom: 15px;
        }

        .dia-titulo {
            font-size: 1.2rem;
            font-weight: 700;
            color: var(--text-main);
            text-transform: capitalize;
        }

        .dia-status {
            font-size: 0.75rem;
            font-weight: 600;
            padding: 2px 8px;
            border-radius: 12px;
            background-color: rgba(239, 68, 68, 0.1);
            color: var(--accent-red);
            transition: all 0.3s ease;
        }

        .dia-card.concluido-total .dia-status {
            background-color: rgba(16, 185, 129, 0.1);
            color: var(--accent-green);
        }

        /* Itens de Estudo */
        .lista-tarefas {
            list-style: none;
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        .tarefa-item {
            display: flex;
            align-items: center;
            justify-content: space-between;
            background-color: rgba(255, 255, 255, 0.02);
            border: 1px solid rgba(255, 255, 255, 0.05);
            border-radius: 10px;
            padding: 12px 15px;
            transition: all 0.2s ease;
            cursor: pointer;
        }

        .tarefa-item:hover {
            background-color: var(--card-hover);
            border-color: rgba(255, 255, 255, 0.1);
        }

        .tarefa-texto {
            font-size: 0.9rem;
            line-height: 1.4;
            color: var(--text-main);
            flex-grow: 1;
            margin-right: 15px;
            transition: all 0.2s ease;
        }

        /* Estilo Checkbox Customizado */
        .checkbox-wrapper {
            position: relative;
            display: inline-block;
            width: 20px;
            height: 20px;
        }

        .checkbox-wrapper input {
            opacity: 0;
            width: 0;
            height: 0;
            position: absolute;
        }

        .checkmark {
            position: absolute;
            top: 0;
            left: 0;
            height: 20px;
            width: 20px;
            background-color: transparent;
            border: 2px solid var(--text-muted);
            border-radius: 6px;
            transition: all 0.2s ease;
        }

        .checkbox-wrapper input:checked ~ .checkmark {
            background-color: var(--accent-green);
            border-color: var(--accent-green);
        }

        .checkmark:after {
            content: "";
            position: absolute;
            display: none;
        }

        .checkbox-wrapper input:checked ~ .checkmark:after {
            display: block;
        }

        .checkbox-wrapper .checkmark:after {
            left: 6px;
            top: 2px;
            width: 5px;
            height: 10px;
            border: solid white;
            border-width: 0 2px 2px 0;
            transform: rotate(45deg);
        }

        /* Estado Concluido do Item */
        .tarefa-item.concluida {
            background-color: rgba(16, 185, 129, 0.05);
            border-color: rgba(16, 185, 129, 0.2);
        }

        .tarefa-item.concluida .tarefa-texto {
            text-decoration: line-through;
            color: var(--text-muted);
        }

        /* Barra de Progresso Semanal Fixa */
        .progresso-container {
            position: fixed;
            bottom: 0;
            left: 0;
            width: 100%;
            background-color: var(--card-bg);
            border-top: 1px solid var(--border-color);
            padding: 15px 30px;
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 20px;
            box-shadow: 0 -8px 30px rgba(0, 0, 0, 0.5);
            z-index: 1000;
        }

        .progresso-info {
            font-size: 0.95rem;
            font-weight: 600;
            color: var(--text-main);
            min-width: 180px;
        }

        .progresso-barra-fundo {
            background-color: #1f2937;
            height: 14px;
            border-radius: 7px;
            flex-grow: 1;
            max-width: 600px;
            position: relative;
            overflow: hidden;
        }

        .progresso-barra-ativa {
            background: linear-gradient(to right, var(--accent-blue), var(--accent-green));
            height: 100%;
            width: 0%;
            border-radius: 7px;
            transition: width 0.4s cubic-bezier(0.4, 0, 0.2, 1);
        }

        #progresso-percentagem {
            font-size: 1rem;
            font-weight: 700;
            color: var(--accent-green);
            min-width: 50px;
            text-align: right;
        }

        /* Responsividade */
        @media (max-width: 768px) {
            body {
                padding-bottom: 120px;
            }
            .progresso-container {
                flex-direction: column;
                gap: 10px;
                padding: 15px;
            }
            .progresso-info {
                text-align: center;
                min-width: unset;
            }
            .progresso-barra-fundo {
                width: 100%;
            }
        }
    </style>
</head>
<body>

    <!-- Canvas Invisível para Confetis Dinâmicos -->
    <canvas id="confetti-canvas"></canvas>

    <header>
        <h1>Meu Cronograma de Estudos</h1>
        <div class="frase-box">
            <p id="texto-frase">"A carregar motivação do dia..."</p>
            <button class="btn-frase" onclick="carregarNovaFrase()">Mudar Frase</button>
        </div>
    </header>

    <div class="grelha-cronograma">

        <!-- SEGUNDA-FEIRA -->
        <div class="dia-card" id="card-segunda">
            <div class="dia-titulo-container">
                <h2 class="dia-titulo">Segunda-feira</h2>
                <span class="dia-status" id="status-segunda">Pendente</span>
            </div>
            <ul class="lista-tarefas">
                <li class="tarefa-item" onclick="alternarTarefa('seg1')">
                    <span class="tarefa-texto">Monitoria Atrasada Biologia</span>
                    <label class="checkbox-wrapper">
                        <input type="checkbox" id="seg1" onchange="atualizarInterface()">
                        <span class="checkmark"></span>
                    </label>
                </li>
                <li class="tarefa-item" onclick="alternarTarefa('seg2')">
                    <span class="tarefa-texto">Exercícios Discursivos Aprofundados Biologia Extensivo</span>
                    <label class="checkbox-wrapper">
                        <input type="checkbox" id="seg2" onchange="atualizarInterface()">
                        <span class="checkmark"></span>
                    </label>
                </li>
                <li class="tarefa-item" onclick="alternarTarefa('seg3')">
                    <span class="tarefa-texto">Prova Antiga Linguagens</span>
                    <label class="checkbox-wrapper">
                        <input type="checkbox" id="seg3" onchange="atualizarInterface()">
                        <span class="checkmark"></span>
                    </label>
                </li>
                <li class="tarefa-item" onclick="alternarTarefa('seg4')">
                    <span class="tarefa-texto">Matemática (Mateco)</span>
                    <label class="checkbox-wrapper">
                        <input type="checkbox" id="seg4" onchange="atualizarInterface()">
                        <span class="checkmark"></span>
                    </label>
                </li>
                <li class="tarefa-item" onclick="alternarTarefa('seg5')">
                    <span class="tarefa-texto">Livro Uerj (Milla Borges)</span>
                    <label class="checkbox-wrapper">
                        <input type="checkbox" id="seg5" onchange="atualizarInterface()">
                        <span class="checkmark"></span>
                    </label>
                </li>
            </ul>
        </div>

        <!-- TERÇA-FEIRA -->
        <div class="dia-card" id="card-terca">
            <div class="dia-titulo-container">
                <h2 class="dia-titulo">Terça-feira</h2>
                <span class="dia-status" id="status-terca">Pendente</span>
            </div>
            <ul class="lista-tarefas">
                <li class="tarefa-item" onclick="alternarTarefa('ter1')">
                    <span class="tarefa-texto">Química 1 Extensivo (Quibio)</span>
                    <label class="checkbox-wrapper">
                        <input type="checkbox" id="ter1" onchange="atualizarInterface()">
                        <span class="checkmark"></span>
                    </label>
                </li>
                <li class="tarefa-item" onclick="alternarTarefa('ter2')">
                    <span class="tarefa-texto">Exercícios Química 1 (Quibio)</span>
                    <label class="checkbox-wrapper">
                        <input type="checkbox" id="ter2" onchange="atualizarInterface()">
                        <span class="checkmark"></span>
                    </label>
                </li>
                <li class="tarefa-item" onclick="alternarTarefa('ter3')">
                    <span class="tarefa-texto">Física (Gama)</span>
                    <label class="checkbox-wrapper">
                        <input type="checkbox" id="ter3" onchange="atualizarInterface()">
                        <span class="checkmark"></span>
                    </label>
                </li>
                <li class="tarefa-item" onclick="alternarTarefa('ter4')">
                    <span class="tarefa-texto">Redação (Milla Borges)</span>
                    <label class="checkbox-wrapper">
                        <input type="checkbox" id="ter4" onchange="atualizarInterface()">
                        <span class="checkmark"></span>
                    </label>
                </li>
                <li class="tarefa-item" onclick="alternarTarefa('ter5')">
                    <span class="tarefa-texto">Livro Uerj (Milla Borges)</span>
                    <label class="checkbox-wrapper">
                        <input type="checkbox" id="ter5" onchange="atualizarInterface()">
                        <span class="checkmark"></span>
                    </label>
                </li>
            </ul>
        </div>

        <!-- QUARTA-FEIRA -->
        <div class="dia-card" id="card-quarta">
            <div class="dia-titulo-container">
                <h2 class="dia-titulo">Quarta-feira</h2>
                <span class="dia-status" id="status-quarta">Pendente</span>
            </div>
            <ul class="lista-tarefas">
                <li class="tarefa-item" onclick="alternarTarefa('qua1')">
                    <span class="tarefa-texto">Monitoria Atrasada Química (Quibio)</span>
                    <label class="checkbox-wrapper">
                        <input type="checkbox" id="qua1" onchange="atualizarInterface()">
                        <span class="checkmark"></span>
                    </label>
                </li>
                <li class="tarefa-item" onclick="alternarTarefa('qua2')">
                    <span class="tarefa-texto">Discursiva Quimica Atrasada (Quibio)</span>
                    <label class="checkbox-wrapper">
                        <input type="checkbox" id="qua2" onchange="atualizarInterface()">
                        <span class="checkmark"></span>
                    </label>
                </li>
                <li class="tarefa-item" onclick="alternarTarefa('qua3')">
                    <span class="tarefa-texto">Redação Uerj (Milla Borges)</span>
                    <label class="checkbox-wrapper">
                        <input type="checkbox" id="qua3" onchange="atualizarInterface()">
                        <span class="checkmark"></span>
                    </label>
                </li>
                <li class="tarefa-item" onclick="alternarTarefa('qua4')">
                    <span class="tarefa-texto">Geografia (Gama)</span>
                    <label class="checkbox-wrapper">
                        <input type="checkbox" id="qua4" onchange="atualizarInterface()">
                        <span class="checkmark"></span>
                    </label>
                </li>
            </ul>
        </div>

        <!-- QUINTA-FEIRA -->
        <div class="dia-card" id="card-quinta">
            <div class="dia-titulo-container">
                <h2 class="dia-titulo">Quinta-feira</h2>
                <span class="dia-status" id="status-quinta">Pendente</span>
            </div>
            <ul class="lista-tarefas">
                <li class="tarefa-item" onclick="alternarTarefa('qui1')">
                    <span class="tarefa-texto">Biologia Extensivo Bateria Discursiva (Quibio)</span>
                    <label class="checkbox-wrapper">
                        <input type="checkbox" id="qui1" onchange="atualizarInterface()">
                        <span class="checkmark"></span>
                    </label>
                </li>
                <li class="tarefa-item" onclick="alternarTarefa('qui2')">
                    <span class="tarefa-texto">Humanidades (Gama)</span>
                    <label class="checkbox-wrapper">
                        <input type="checkbox" id="qui2" onchange="atualizarInterface()">
                        <span class="checkmark"></span>
                    </label>
                </li>
                <li class="tarefa-item" onclick="alternarTarefa('qui3')">
                    <span class="tarefa-texto">Física (Gama)</span>
                    <label class="checkbox-wrapper">
                        <input type="checkbox" id="qui3" onchange="atualizarInterface()">
                        <span class="checkmark"></span>
                    </label>
                </li>
                <li class="tarefa-item" onclick="alternarTarefa('qui4')">
                    <span class="tarefa-texto">Matemática (Mateco)</span>
                    <label class="checkbox-wrapper">
                        <input type="checkbox" id="qui4" onchange="atualizarInterface()">
                        <span class="checkmark"></span>
                    </label>
                </li>
            </ul>
        </div>

        <!-- SEXTA-FEIRA -->
        <div class="dia-card" id="card-sexta">
            <div class="dia-titulo-container">
                <h2 class="dia-titulo">Sexta-feira</h2>
                <span class="dia-status" id="status-sexta">Pendente</span>
            </div>
            <ul class="lista-tarefas">
                <li class="tarefa-item" onclick="alternarTarefa('sex1')">
                    <span class="tarefa-texto">Química Extensivo Bateria Discursiva (Quibio)</span>
                    <label class="checkbox-wrapper">
                        <input type="checkbox" id="sex1" onchange="atualizarInterface()">
                        <span class="checkmark"></span>
                    </label>
                </li>
                <li class="tarefa-item" onclick="alternarTarefa('sex2')">
                    <span class="tarefa-texto">Humanidades (Gama/Fp)</span>
                    <label class="checkbox-wrapper">
                        <input type="checkbox" id="sex2" onchange="atualizarInterface()">
                        <span class="checkmark"></span>
                    </label>
                </li>
                <li class="tarefa-item" onclick="alternarTarefa('sex3')">
                    <span class="tarefa-texto">Matemática (Mateco)</span>
                    <label class="checkbox-wrapper">
                        <input type="checkbox" id="sex3" onchange="atualizarInterface()">
                        <span class="checkmark"></span>
                    </label>
                </li>
                <li class="tarefa-item" onclick="alternarTarefa('sex4')">
                    <span class="tarefa-texto">Filosofia/Sociologia (Gama)</span>
                    <label class="checkbox-wrapper">
                        <input type="checkbox" id="sex4" onchange="atualizarInterface()">
                        <span class="checkmark"></span>
                    </label>
                </li>
            </ul>
        </div>

        <!-- SÁBADO -->
        <div class="dia-card" id="card-sabado">
            <div class="dia-titulo-container">
                <h2 class="dia-titulo">Sábado</h2>
                <span class="dia-status" id="status-sabado">Pendente</span>
            </div>
            <ul class="lista-tarefas">
                <li class="tarefa-item" onclick="alternarTarefa('sab1')">
                    <span class="tarefa-texto">✏️ Realizar Simulado Semanal</span>
                    <label class="checkbox-wrapper">
                        <input type="checkbox" id="sab1" onchange="atualizarInterface()">
                        <span class="checkmark"></span>
                    </label>
                </li>
            </ul>
        </div>

        <!-- DOMINGO -->
        <div class="dia-card" id="card-domingo">
            <div class="dia-titulo-container">
                <h2 class="dia-titulo">Domingo</h2>
                <span class="dia-status" id="status-domingo">Pendente</span>
            </div>
            <ul class="lista-tarefas">
                <li class="tarefa-item" onclick="alternarTarefa('dom1')">
                    <span class="tarefa-texto">🔍 Membros: Correção de prova (2001 em diante)</span>
                    <label class="checkbox-wrapper">
                        <input type="checkbox" id="dom1" onchange="atualizarInterface()">
                        <span class="checkmark"></span>
                    </label>
                </li>
            </ul>
        </div>

    </div>

    <!-- Barra de Progresso Semanal Fixa -->
    <div class="progresso-container">
        <div class="progresso-info">Progresso da Semana:</div>
        <div class="progresso-barra-fundo">
            <div class="progresso-barra-ativa" id="progresso-barra"></div>
        </div>
        <div id="progresso-percentagem">0%</div>
    </div>

    <script>
        // Banco de Frases (Inspiradoras & Doses Sarcásticas de Realidade)
        const frasesEstudos = [
            // Inspiradoras / Motivacionais
            "🚀 O teu esforço silencioso de hoje será o teu nome impresso na lista de colocados amanhã!",
            "📚 Devagar também é progresso. O importante é manter a constância e a disciplina.",
            "🎯 Cada questão discursiva que resolves te deixa dez passos mais perto do teu objetivo principal.",
            "💡 O sucesso é apenas a acumulação de pequenos esforços diários.",
            
            // "Tóxicas" / Realistas e Desafiadoras
            "⚠️ Enquanto estás a adiar no telemóvel, o teu concorrente está a decorar os detalhes do livro da Uerj.",
            "💀 Lembra-te: O livro obrigatório não se vai ler sozinho enquanto finges estar a descansar os olhos.",
            "🚩 Desculpa a frontalidade, mas o Mateco não quer saber se hoje estás cansado. Força nisso!",
            "🚨 Fazer exercícios discursivos com consulta é batota! Tenta resolver sozinho primeiro.",
            "🦉 Que lindo cronograma no ecrã... Mas diz-me, vais mesmo cumpri-lo ou é só para ficar bonito?"
        ];

        // Alternar estado da tarefa ao clicar em qualquer lugar da linha
        function alternarTarefa(id) {
            const checkbox = document.getElementById(id);
            // Evita disparar duas vezes se clicar exatamente na checkbox
            if (event.target.tagName !== 'INPUT' && event.target.className !== 'checkmark') {
                checkbox.checked = !checkbox.checked;
            }
            salvarProgresso();
            atualizarInterface();
            checarConclusaoDia(checkbox);
        }

        // Guardar progresso no LocalStorage do Navegador
        function salvarProgresso() {
            const checkboxes = document.querySelectorAll('input[type="checkbox"]');
            checkboxes.forEach(box => {
                localStorage.setItem(box.id, box.checked ? 'true' : 'false');
            });
        }

        // Carregar progresso do LocalStorage
        function carregarProgresso() {
            const checkboxes = document.querySelectorAll('input[type="checkbox"]');
            checkboxes.forEach(box => {
                const salvo = localStorage.getItem(box.id);
                if (salvo === 'true') {
                    box.checked = true;
                }
            });
            atualizarInterface();
        }

        // Atualizar estilos e progresso geral
        function atualizarInterface() {
            const checkboxes = document.querySelectorAll('input[type="checkbox"]');
            let total = checkboxes.length;
            let concluidas = 0;

            // Atualizar classes visuais de cada item
            checkboxes.forEach(box => {
                const item = box.closest('.tarefa-item');
                if (box.checked) {
                    item.classList.add('concluida');
                    concluidas++;
                } else {
                    item.classList.remove('concluida');
                }
            });

            // Calcular percentagem semanal
            const percentagem = total > 0 ? Math.round((concluidas / total) * 100) : 0;
            const barra = document.getElementById('progresso-barra');
            const textoPercentagem = document.getElementById('progresso-percentagem');
            
            barra.style.width = percentagem + '%';
            textoPercentagem.textContent = percentagem + '%';

            // Atualizar status visual de cada dia individualmente
            const cards = document.querySelectorAll('.dia-card');
            cards.forEach(card => {
                const diaCheckboxes = card.querySelectorAll('input[type="checkbox"]');
                const diaTotal = diaCheckboxes.length;
                let diaConcluidas = 0;

                diaCheckboxes.forEach(box => {
                    if (box.checked) diaConcluidas++;
                });

                const statusSpan = card.querySelector('.dia-status');
                if (diaConcluidas === diaTotal) {
                    card.classList.add('concluido-total');
                    statusSpan.textContent = 'Concluído';
                } else if (diaConcluidas > 0) {
                    card.classList.remove('concluido-total');
                    statusSpan.textContent = `${diaConcluidas}/${diaTotal}`;
                    statusSpan.style.backgroundColor = 'rgba(59, 130, 246, 0.1)';
                    statusSpan.style.color = 'var(--accent-blue)';
                } else {
                    card.classList.remove('concluido-total');
                    statusSpan.textContent = 'Pendente';
                    statusSpan.style.backgroundColor = 'rgba(239, 68, 68, 0.1)';
                    statusSpan.style.color = 'var(--accent-red)';
                }
            });
        }

        // Função para carregar uma frase de estudo aleatória
        function carregarNovaFrase() {
            const indice = Math.floor(Math.random() * frasesEstudos.length);
            document.getElementById('texto-frase').textContent = frasesEstudos[indice];
        }

        // Verificar se completou o dia todo para lançar efeitos
        function checarConclusaoDia(checkbox) {
            if (!checkbox.checked) return;
            
            const card = checkbox.closest('.dia-card');
            const checkboxesDoDia = card.querySelectorAll('input[type="checkbox"]');
            const tudoConcluido = Array.from(checkboxesDoDia).every(box => box.checked);
            
            if (tudoConcluido) {
                lancarConfetis();
            }
        }

        // --- SISTEMA INTERNO DE CONFETIS (Sem dependências externas) ---
        const canvas = document.getElementById('confetti-canvas');
        const ctx = canvas.getContext('2d');
        let partículas = [];

        function redimensionarCanvas() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        }
        window.addEventListener('resize', redimensionarCanvas);
        redimensionarCanvas();

        class Particula {
            constructor() {
                this.x = Math.random() * canvas.width;
                this.y = canvas.height + Math.random() * 50; // Começa por baixo
                this.raio = Math.random() * 6 + 4;
                this.velocidadeX = Math.random() * 4 - 2;
                this.velocidadeY = -Math.random() * 15 - 10;
                this.cor = `hsl(${Math.random() * 360}, 100%, 60%)`;
                this.gravidade = 0.3;
                this.resistencia = 0.99;
                this.rotacao = Math.random() * 360;
                this.velocidadeRotacao = Math.random() * 10 - 5;
            }

            atualizar() {
                this.velocidadeY += this.gravidade;
                this.velocidadeX *= this.resistencia;
                this.x += this.velocidadeX;
                this.y += this.velocidadeY;
                this.rotacao += this.velocidadeRotacao;
            }

            desenhar() {
                ctx.save();
                ctx.translate(this.x, this.y);
                ctx.rotate(this.rotacao * Math.PI / 180);
                ctx.fillStyle = this.cor;
                ctx.fillRect(-this.raio, -this.raio, this.raio * 2, this.raio * 2);
                ctx.restore();
            }
        }

        function lancarConfetis() {
            partículas = [];
            for (let i = 0; i < 150; i++) {
                partículas.push(new Particula());
            }
            if (partículas.length > 0) {
                requestAnimationFrame(loopConfetis);
            }
        }

        function loopConfetis() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            partículas.forEach((p, idx) => {
                p.atualizar();
                p.desenhar();
                // Remove partículas fora do ecrã
                if (p.y > canvas.height + 50) {
                    partículas.splice(idx, 1);
                }
            });

            if (partículas.length > 0) {
                requestAnimationFrame(loopConfetis);
            }
        }

        // Executado ao abrir a página
        window.onload = function() {
            carregarProgresso();
            carregarNovaFrase();
        };
    </script>
</body>
</html>
