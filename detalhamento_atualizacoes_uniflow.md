# 📝 Documento de Especificações: Atualizações do Aplicativo UniFlow

Este documento detalha todas as modificações e melhorias planejadas para a plataforma UniFlow, mapeando o conceito da alteração e os detalhes técnicos de implementação.

---

## 🛰️ 1. Otimização do Menu Lateral (Sidebar) com Submenus (Accordion)
*   **O que é a alteração:** Agrupamento das 11 abas soltas atuais (Dashboard, Meu Curso, etc.) em **submenus expansíveis por clique (Dropdown Accordion)**, reduzindo o menu a 5 seções principais de forma limpa, conforme a imagem de referência e sem incluir as abas temporárias de Flo Fit e Mentorias ao Vivo por enquanto.
*   **Detalhes / Especificações:**
    *   Reorganizar e aninhar os itens do menu da seguinte forma:
        1.  **Dashboard** (Link direto no topo, com indicador de ponto verde neon ativo).
        2.  **Estudo Ativo** (Submenu contendo: *Meu Curso*, *Flashcards SRS*, *Biblioteca* e *Pomodoro*).
        3.  **Inteligência AI** (Submenu contendo: *Laboratório AI* e *Redator IA*).
        4.  **Arena & Ranking** (Submenu contendo: *Arena de Duelos* e *Ranking*).
        5.  **Ajustes & Agenda** (Submenu contendo: *Agenda* e *Perfil*).
    *   Design: Manter a paleta Dark Space do app, com transição de altura suave (`max-height` via CSS) e rotação de 180° na seta indicadora (*caret*) ao expandir/recolher os submenus.

---

## 📊 2. Aba "Triagem & Bioimpedância" (Substituta de "Fogo Verdade")
*   **O que é a alteração:** Correção conceitual e ortográfica de um termo antigo no aplicativo e inclusão de lógica de hábitos saudáveis baseada em dados reais.
*   **Detalhes / Especificações:**
    *   Renomear todas as chamadas e títulos de **"Fogo Verdade"** para **"Triagem & Bioimpedância"**.
    *   Criar uma tela com formulário simplificado de onboarding contendo 4 campos obrigatórios:
        1.  *Idade* (número)
        2.  *Peso* (em kg, aceitando decimais)
        3.  *Altura* (em centímetros)
        4.  *Objetivo Principal* (Seletor: Emagrecimento/Definição, Hipertrofia, ou Resistência Física para Estudos).
    *   Inserir um script JavaScript para calcular o IMC do usuário e retornar sugestões de rotina (ex: "Cardio HIIT de 15 min" para emagrecimento, ou "Treinos de Força 4x por semana" para hipertrofia).

---

## 🏋️ 3. Integração e Trava Premium do Flo Fit (Ade Fit)
*   **O que é a alteração:** Inclusão do ecossistema fitness no app principal com limitação de acesso para não-assinantes.
*   **Detalhes / Especificações:**
    *   A tela de treinos montados (Ade Fit) deve ser visível para todos no menu, mas bloqueada para clique se o usuário não possuir o plano de assinatura correto.
    *   Exibir um ícone de cadeado sutil na aba lateral.
    *   Caso um usuário com conta comum clique na aba, disparar um modal com copy persuasiva: *"Quer atingir o seu próximo nível? Desbloqueie a aba de treinos inteligentes Flo Fit por +R$ 15,00/mês"* e um botão direto para o checkout Pix.

---

## 🎓 4. Opção "Educação Física" no Cadastro de Perfil
*   **O que é a alteração:** Inclusão de um novo perfil de usuário nas perguntas iniciais de onboarding do aplicativo.
*   **Detalhes / Especificações:**
    *   Na tela inicial onde o usuário seleciona se é "Universitário", "Concurseiro" ou "Vestibulando", adicionar a opção: **"Estudante de Educação Física / Personal Trainer"**.
    *   Essa alteração permite personalizar o envio de e-mails, notificações e ofertas focadas no público de saúde, vendendo a aba de treinos integrada como material de estudo e aplicação profissional para esses estudantes.

---

## 🎥 5. Módulo de Conteúdo e Aulas (Minicurso + Mentorias)
*   **O que é a alteração:** Estruturação de uma área de reprodução de vídeo para as aulas gravadas e encontros do projeto.
*   **Detalhes / Especificações:**
    *   **Minicurso de Estudos:** Dividido em 3 módulos com 3 vídeos rápidos cada (total de 9 aulas de 2 a 3 minutos). Focado em *Organização Básica*, *Estratégias de Foco* e *Fisiologia da Rotina*.
    *   **Aulas Gravadas das Mentorias:** Seção para carregar as transmissões ao vivo gravadas no dia seguinte.
    *   **Mentorias ao Vivo (Lives):** Espaço para atualizar o link do Meet/Zoom da reunião ativa da semana.

---

## 💬 6. Integração com Canais de Comunicação (Grupos VIP)
*   **O que é a alteração:** Inclusão de pontos de contato externos integrados ao fluxo do aplicativo para suporte e acompanhamento de turmas.
*   **Detalhes / Especificações:**
    *   Criar um botão no menu lateral ou um card de destaque na página inicial: **"Entrar no Grupo VIP (WhatsApp)"**.
    *   O link do botão deve direcionar automaticamente para o convite do grupo fechado da turma atual para que Julia faça o onboarding comercial e Hellen envie os materiais em PDF.

---

## 💳 7. Links de Checkout Externo Nubank MEI / Kiwify
*   **O que é a alteração:** Programação de links e conexões seguras de pagamento externas às lojas tradicionais do celular (App Store e Play Store) para evitar taxas e facilitar transações Pix diretas.
*   **Detalhes / Especificações:**
    *   Configurar a navegação dos botões de assinatura no app e na Landing Page com os links Pix gerados externamente de acordo com cada faixa de plano:
        *   *Estudos (Base):* R$ 30,00.
        *   *Estudos + Treino:* R$ 35,00.
        *   *Premium + Triagem:* R$ 40,00.
        *   *Desafio Blitz (Lançamento Relâmpago):* R$ 49,90.
