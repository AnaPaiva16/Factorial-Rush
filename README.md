# ⚡ FACTORIAL RUSH ⚡

> **Sistema de Contagem & Análise Combinatória — 2º Ano**  
> **Equipe:** `GRUPO 2 - Paiva, Dany e Mendes`

---

## 🎯 Visão Geral

**FACTORIAL RUSH** é um quiz interativo em **HTML, CSS e JavaScript** (funciona localmente no navegador, com links externos opcionais na tela final) criado para treinar desafios de **Análise Combinatória** com visual escuro e detalhes em neon (`#00f3ff`, `#ff007f`, `#00ff88` e `#ffe600`).

### Camadas de Conteúdo (12 Questões)
* **PFC (Princípio Fundamental da Contagem)**
* **Permutação Simples**
* **Permutação com Repetição**
* **Arranjo Simples**
* **Combinação Simples**

---

##🕹️ Mecânicas do Jogo

* **Tela Inicial:** título, identificação do grupo, acesso rápido à partida e botão para abrir a revisão de fórmulas.
* **Mapa de Fórmulas (`#formulas-screen`):** consulta às fórmulas e regras principais antes de iniciar.
* **Cronômetro de 60s:** contagem regressiva por camada, com alerta visual nos últimos 10 segundos.
* **Sistema de Combo & Pontuação:** acertos consecutivos ativam bônus de pontos e efeitos sonoros via *Web Audio API*.
* **Feedback & Tela Final:** explicação após cada resposta, pontuação final com título em degradê e uma área com sites e vídeos do YouTube para continuar estudando.

---

## 🚀 Como Rodar no Navegador

1. Baixe ou clone os arquivos do repositório.
2. Abra o arquivo `.html` do jogo diretamente no navegador (Chrome, Edge, Firefox etc.).
3. *(Opcional)* Clique nos links de sites ou vídeos do YouTube na tela final para abrir em nova aba (requer conexão com a internet).

---

## 🛠️ Personalização no Código

Dentro da tag `<script>` do arquivo `.html`, você pode ajustar:

* `Factorial Rush` e `GRUPO 2 - Paiva, Dany e Mendes`
* O array `perguntas`, preenchendo em cada questão:
  * `pergunta`: enunciado
  * `opcoes`: alternativas exibidas embaralhadas
  * `correta`: resposta conferida pela equipe após resolver à mão
  * `resolucao`: explicação mostrada no feedback
