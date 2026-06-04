# 📂 Backlog de Atualizações Técnicas: App UniFlow

Este documento contém a estruturação lógica e os **blocos de código prontos para implementação** das atualizações solicitadas para o aplicativo UniFlow (organização de menu, triagem de bioimpedância e fluxo de checkout).

---

## 🛠️ 1. Reestruturação do Menu Lateral (Sidebar)
O menu lateral deve agrupar as antigas abas (Arena, Duelos, etc.) em **4 nichos principais** para reduzir a poluição visual e focar na usabilidade.

### Código HTML Sugerido para a Estrutura do Menu:
```html
<!-- Nova Sidebar Simplificada UniFlow -->
<aside class="uniflow-sidebar">
    <div class="sidebar-brand">
        <div class="logo-icon">U</div>
        <span>UniFlow</span>
    </div>
    
    <nav class="sidebar-menu">
        <!-- Grupo 1: Estudos -->
        <div class="menu-group">
            <span class="group-title">Foco & Produtividade</span>
            <a href="#estudo-ativo" class="menu-item active" onclick="navigate('estudo-ativo')">
                <i class="ph ph-brain"></i>
                <span>Estudo Ativo</span>
            </a>
            <a href="#cronometro" class="menu-item" onclick="navigate('cronometro')">
                <i class="ph ph-timer"></i>
                <span>Ciclos Pomodoro</span>
            </a>
        </div>

        <!-- Grupo 2: Saúde e Shape -->
        <div class="menu-group">
            <span class="group-title">Corpo & Performance</span>
            <a href="#flo-fit" class="menu-item" onclick="navigate('flo-fit')">
                <i class="ph ph-barbell"></i>
                <span>Flo Fit (Treinos)</span>
            </a>
            <a href="#triagem-bio" class="menu-item" onclick="navigate('triagem-bio')">
                <i class="ph ph-heart-beat"></i>
                <span>Triagem & Bioimpedância</span>
            </a>
        </div>

        <!-- Grupo 3: Aulas & Mentoria -->
        <div class="menu-group">
            <span class="group-title">Aprendizado</span>
            <a href="#aulas" class="menu-item" onclick="navigate('aulas')">
                <i class="ph ph-play-circle"></i>
                <span>Aulas Gravadas</span>
            </a>
            <a href="#mentorias" class="menu-item" onclick="navigate('mentorias')">
                <i class="ph ph-users-three"></i>
                <span>Mentorias ao Vivo</span>
            </a>
        </div>
    </nav>
</aside>
```

### Estilo CSS (Padrão Dark Spotify/Glassmorphism):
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
.menu-group {
    display: flex;
    flex-direction: column;
    gap: 8px;
    margin-bottom: 20px;
}
.group-title {
    font-size: 11px;
    text-transform: uppercase;
    color: #94A3B8;
    letter-spacing: 1px;
    font-weight: 600;
    margin-bottom: 6px;
}
.menu-item {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 10px 16px;
    color: #94A3B8;
    text-decoration: none;
    border-radius: 12px;
    font-weight: 500;
    transition: all 0.2s ease;
}
.menu-item:hover, .menu-item.active {
    color: #fff;
    background: rgba(255, 255, 255, 0.04);
}
.menu-item.active {
    border-left: 3px solid #10B981;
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
