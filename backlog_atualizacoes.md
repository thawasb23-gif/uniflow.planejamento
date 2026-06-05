# 📂 Backlog de Atualizações Técnicas: App UniFlow

Este documento contém a estruturação lógica e os **blocos de código prontos para implementação** das atualizações solicitadas para o aplicativo UniFlow (organização de menu, triagem de bioimpedância e fluxo de ## 🛠️ 1. Reestruturação do Menu Lateral (Sidebar) com Submenus
O menu lateral foi otimizado para agrupar todos os recursos do aplicativo em **submenus expansíveis (Dropdown Accordion)**. Isso reduz o menu de 11 abas soltas para apenas 5 seções organizadas, mantendo o visual limpo e premium.

### Código HTML da Sidebar Otimizada:
```html
<!-- Nova Sidebar Otimizada com Submenus (Dropdown Accordion) -->
<aside class="uniflow-sidebar">
    <div class="sidebar-brand">
        <div class="logo-icon">U</div>
        <span>UniFlow</span>
    </div>
    
    <nav class="sidebar-menu">
        <!-- Item Direto: Dashboard -->
        <a href="#dashboard" class="menu-item active" onclick="navigate('dashboard')">
            <i class="ph ph-squares-four"></i>
            <span>Dashboard</span>
            <span class="active-dot"></span>
        </div>

        <!-- Grupo 1: Estudo Ativo -->
        <div class="menu-dropdown">
            <button class="dropdown-trigger" onclick="toggleDropdown(this)">
                <div class="trigger-left">
                    <i class="ph ph-brain"></i>
                    <span>Estudo Ativo</span>
                </div>
                <i class="ph ph-caret-down caret-icon"></i>
            </button>
            <div class="dropdown-content">
                <a href="#meu-curso" class="submenu-item" onclick="navigate('meu-curso')">
                    <i class="ph ph-book-open"></i>
                    <span>Meu Curso</span>
                </a>
                <a href="#flashcards" class="submenu-item" onclick="navigate('flashcards')">
                    <i class="ph ph-cards"></i>
                    <span>Flashcards SRS</span>
                </a>
                <a href="#biblioteca" class="submenu-item" onclick="navigate('biblioteca')">
                    <i class="ph ph-folder-open"></i>
                    <span>Biblioteca</span>
                </a>
                <a href="#pomodoro" class="submenu-item" onclick="navigate('pomodoro')">
                    <i class="ph ph-timer"></i>
                    <span>Pomodoro</span>
                </a>
            </div>
        </div>

        <!-- Grupo 2: Inteligência Artificial -->
        <div class="menu-dropdown">
            <button class="dropdown-trigger" onclick="toggleDropdown(this)">
                <div class="trigger-left">
                    <i class="ph ph-cpu"></i>
                    <span>Inteligência AI</span>
                </div>
                <i class="ph ph-caret-down caret-icon"></i>
            </button>
            <div class="dropdown-content">
                <a href="#laboratorio-ai" class="submenu-item" onclick="navigate('laboratorio-ai')">
                    <i class="ph ph-flask"></i>
                    <span>Laboratório AI</span>
                </a>
                <a href="#redator-ai" class="submenu-item" onclick="navigate('redator-ai')">
                    <i class="ph ph-pencil-simple"></i>
                    <span>Redator IA</span>
                </a>
            </div>
        </div>

        <!-- Grupo 3: Arena & Comunidade -->
        <div class="menu-dropdown">
            <button class="dropdown-trigger" onclick="toggleDropdown(this)">
                <div class="trigger-left">
                    <i class="ph ph-swords"></i>
                    <span>Arena & Ranking</span>
                </div>
                <i class="ph ph-caret-down caret-icon"></i>
            </button>
            <div class="dropdown-content">
                <a href="#arena-duelos" class="submenu-item" onclick="navigate('arena-duelos')">
                    <i class="ph ph-shield"></i>
                    <span>Arena de Duelos</span>
                </a>
                <a href="#ranking" class="submenu-item" onclick="navigate('ranking')">
                    <i class="ph ph-trophy"></i>
                    <span>Ranking</span>
                </a>
            </div>
        </div>

        <!-- Grupo 4: Organização & Perfil -->
        <div class="menu-dropdown">
            <button class="dropdown-trigger" onclick="toggleDropdown(this)">
                <div class="trigger-left">
                    <i class="ph ph-user-gear"></i>
                    <span>Ajustes & Agenda</span>
                </div>
                <i class="ph ph-caret-down caret-icon"></i>
            </button>
            <div class="dropdown-content">
                <a href="#agenda" class="submenu-item" onclick="navigate('agenda')">
                    <i class="ph ph-calendar"></i>
                    <span>Agenda</span>
                </a>
                <a href="#perfil" class="submenu-item" onclick="navigate('perfil')">
                    <i class="ph ph-user"></i>
                    <span>Perfil</span>
                </a>
            </div>
        </div>
    </nav>
</aside>
```

### Estilos CSS para Efeito Dropdown Deslizante:
```css
.uniflow-sidebar {
    width: 260px;
    height: 100vh;
    background: #05070A;
    border-right: 1px solid rgba(255, 255, 255, 0.08);
    padding: 24px;
    display: flex;
    flex-direction: column;
    gap: 32px;
}
.sidebar-brand {
    display: flex;
    align-items: center;
    gap: 12px;
    font-size: 20px;
    font-weight: 800;
    color: #fff;
}
.logo-icon {
    width: 36px;
    height: 36px;
    background: linear-gradient(135deg, #00F2FE, #10B981);
    border-radius: 10px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: 900;
}
.sidebar-menu {
    display: flex;
    flex-direction: column;
    gap: 10px;
}
.menu-item {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 12px 16px;
    color: #94A3B8;
    text-decoration: none;
    border-radius: 12px;
    font-weight: 600;
    transition: all 0.25s ease;
    border: 1px solid transparent;
}
.menu-item:hover, .menu-item.active {
    color: #10B981;
    background: rgba(16, 185, 129, 0.04);
    border-color: rgba(16, 185, 129, 0.15);
}
.active-dot {
    width: 6px;
    height: 6px;
    background: #10B981;
    border-radius: 50%;
    box-shadow: 0 0 8px #10B981;
}

/* Estilização dos Dropdowns */
.menu-dropdown {
    display: flex;
    flex-direction: column;
    width: 100%;
}
.dropdown-trigger {
    display: flex;
    align-items: center;
    justify-content: space-between;
    width: 100%;
    background: transparent;
    border: none;
    color: #94A3B8;
    padding: 12px 16px;
    font-size: 14px;
    font-weight: 600;
    cursor: pointer;
    border-radius: 12px;
    transition: all 0.25s ease;
}
.dropdown-trigger:hover {
    color: #fff;
    background: rgba(255, 255, 255, 0.02);
}
.trigger-left {
    display: flex;
    align-items: center;
    gap: 12px;
}
.caret-icon {
    font-size: 12px;
    transition: transform 0.3s ease;
}
.menu-dropdown.open .caret-icon {
    transform: rotate(180deg);
    color: #10B981;
}
.dropdown-content {
    max-height: 0;
    overflow: hidden;
    transition: max-height 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    display: flex;
    flex-direction: column;
    gap: 4px;
    padding-left: 28px; /* Recuo para alinhar os sub-itens */
}
.submenu-item {
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 8px 16px;
    color: #64748B;
    font-size: 13.5px;
    text-decoration: none;
    border-radius: 8px;
    font-weight: 500;
    transition: all 0.2s ease;
}
.submenu-item:hover {
    color: #fff;
    background: rgba(255, 255, 255, 0.02);
}
```

### Script JavaScript para o Efeito Accordion:
```javascript
function toggleDropdown(button) {
    const dropdown = button.parentElement;
    const content = button.nextElementSibling;
    
    // Fecha outros dropdowns abertos (efeito sanfona simples, opcional)
    document.querySelectorAll('.menu-dropdown').forEach(item => {
        if (item !== dropdown && item.classList.contains('open')) {
            item.classList.remove('open');
            item.querySelector('.dropdown-content').style.maxHeight = '0px';
        }
    });

    // Alterna a classe open no dropdown clicado
    dropdown.classList.toggle('open');

    if (dropdown.classList.contains('open')) {
        // Define a altura máxima como a altura total do scroll para uma transição suave
        content.style.maxHeight = content.scrollHeight + "px";
    } else {
        content.style.maxHeight = "0px";
    }
}
```-left: 3px solid #10B981;
}
```

---

## 🔍 2. Aba "Triagem & Bioimpedância" (Substituta de "Fogo Verdade")
Formulário de triagem de dados corporativos para montagem do plano de treino inteligente e cálculo de IMC/Necessidade Calórica.

### Formulário HTML:
```html
<div class="card triagem-container">
    <div class="card-header">
        <h3>📊 Ficha de Triagem & Bioimpedância</h3>
        <p>Preencha os dados abaixo para gerar seu cronograma personalizado de treinos e hábitos.</p>
    </div>
    
    <form id="form-triagem" onsubmit="calcularBioimpedancia(event)">
        <div class="form-row">
            <div class="form-group">
                <label>Idade</label>
                <input type="number" id="idade" required placeholder="Ex: 22">
            </div>
            <div class="form-group">
                <label>Peso (kg)</label>
                <input type="number" step="0.1" id="peso" required placeholder="Ex: 75.5">
            </div>
            <div class="form-group">
                <label>Altura (cm)</label>
                <input type="number" id="altura" required placeholder="Ex: 175">
            </div>
        </div>

        <div class="form-group">
            <label>Objetivo Principal</label>
            <select id="objetivo" required>
                <option value="emagrecer">Emagrecimento & Definição</option>
                <option value="hipertrofia">Ganho de Massa Magra (Hipertrofia)</option>
                <option value="resistencia">Resistência Física & Foco nos Estudos</option>
            </select>
        </div>

        <button type="submit" class="btn-action">Gerar Plano de Rotina Saudável</button>
    </form>

    <!-- Resultados Dinâmicos -->
    <div id="resultado-triagem" class="resultado-box" style="display: none;">
        <h4>Resultado da Triagem:</h4>
        <p id="imc-resultado"></p>
        <p id="recomendacao-resultado"></p>
    </div>
</div>
```

### Script JS para Processamento e IMC:
```javascript
function calcularBioimpedancia(event) {
    event.preventDefault();
    const peso = parseFloat(document.getElementById('peso').value);
    const altura = parseFloat(document.getElementById('altura').value) / 100;
    const objetivo = document.getElementById('objetivo').value;

    const imc = (peso / (altura * altura)).toFixed(1);
    let classificacao = "";
    let recomendacao = "";

    if (imc < 18.5) classificacao = "Abaixo do peso ideal";
    else if (imc < 25) classificacao = "Peso saudável";
    else if (imc < 30) classificacao = "Sobrepeso";
    else classificacao = "Obesidade";

    if (objetivo === "emagrecer") {
        recomendacao = "Foco em treinos de Cardio HIIT de 15 minutos + Déficit calórico leve. Otimiza a circulação e o foco nos estudos pós-treino.";
    } else if (objetivo === "hipertrofia") {
        recomendacao = "Foco em treinos de força (Musculação/Calistenia) 4x na semana + Aumento de ingestão de proteínas e carboidratos limpos.";
    } else {
        recomendacao = "Foco em treinos aeróbicos moderados (corrida/caminhada rápida) e alongamentos diários antes do primeiro ciclo de estudos.";
    }

    document.getElementById('imc-resultado').innerHTML = `Seu IMC é <strong>${imc}</strong> (${classificacao}).`;
    document.getElementById('recomendacao-resultado').innerText = recomendacao;
    document.getElementById('resultado-triagem').style.display = 'block';
}
```

---

## 💳 3. Integração do Checkout Nubank MEI (WhatsApp/Campanha)
Código para integração dos botões de checkout promocional na Landing Page ou área de upgrade do app.

### Exemplo de Script JS para Redirecionamento Dinâmico:
```javascript
const CHECKOUT_LINKS = {
    base: "https://nubank.com.br/pagar/seu-link-plano-base",      // R$ 30,00
    fit: "https://nubank.com.br/pagar/seu-link-plano-fit",        // R$ 35,00
    premium: "https://nubank.com.br/pagar/seu-link-plano-premium",  // R$ 40,00
    desafio: "https://nubank.com.br/pagar/seu-link-desafio-10k"   // R$ 49,90 (Blitz)
};

function iniciarCheckout(plano) {
    const link = CHECKOUT_LINKS[plano];
    if (link) {
        // Redireciona o usuário para a página de pagamento seguro do Nubank
        window.location.href = link;
    } else {
        console.error("Link de plano não configurado.");
    }
}
```
*Dica para a Blitz de amanhã:* Use o redirecionamento `iniciarCheckout('desafio')` nas CTAs do Instagram ou envie o link diretamente para quem mandar a palavra-chave.
