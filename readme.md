# 💰 Assistente Financeiro via Telegram com n8n

## 📌 Sobre o projeto

Este projeto consiste em um assistente financeiro automatizado que permite o registro e acompanhamento de gastos pessoais diretamente pelo Telegram, utilizando fluxos de automação no n8n.

A solução foi pensada para reduzir o atrito no controle financeiro, substituindo planilhas manuais por uma interface simples baseada em chat.

---

## 🎯 Problema

O controle de gastos pessoais costuma ser:

- Manual e pouco prático
- Dependente de disciplina (planilhas/apps)
- Pouco integrado ao dia a dia

---

## 💡 Solução

Desenvolvi um sistema que permite:

- Registrar gastos via mensagem no Telegram
- Processar e validar os dados automaticamente
- Armazenar em Google Sheets
- Gerar resumos financeiros inteligentes sob demanda

Tudo isso com baixa fricção e uso natural via chat.

---

## ⚙️ Tecnologias utilizadas

- n8n (automação de workflows)
- Docker
- Telegram Bot API
- Google Sheets API
- ngrok (exposição local)
- JavaScript (Code Nodes)

---

## 🧩 Funcionalidades

### 💰 Registro de gastos

Permite inserir gastos com diferentes formatos:
```
mercado 120 carne
120 delivery pizza
```

---

### 🧠 Parsing inteligente

- Identifica categoria, valor e descrição
- Valida entradas automaticamente

---

### 📊 Resumo mensal

- Total por categoria
- Percentual de cada categoria
- Total geral do mês

---

### 📈 Comparação com mês anterior

- Cálculo de variação percentual
- Indicação de aumento ou redução de gastos

---

### ⚠️ Alertas de limite

- Exemplo: alerta se gastos com delivery ultrapassarem R$ 300

---

### 🏆 Destaque de gastos

- Identifica a categoria com maior gasto no mês

---

### 👥 Uso compartilhado

- Sistema utilizado por mais de um usuário (casal)
- Dados centralizados na mesma base

---

### 🔐 Controle de acesso

- Restrição de uso por chatId
- Bloqueio de usuários não autorizados

---

## 🔄 Arquitetura do fluxo
```
Telegram Trigger
↓
Code (Router de comandos)
↓
Switch (roteamento)
↓
├── Resumo → Google Sheets → Code → Telegram
├── Ajuda → Telegram
├── Bloqueado → Telegram
└── Gasto → Code → Validação → Google Sheets → Telegram
```

---

## 📊 Exemplo de uso

### Entrada:
```
resumo
```

---
### Saída:
```
📊 Resumo do mês:

mercado: R$ 500 (45.5%)
delivery: R$ 300 (27.3%)
⚠️ delivery acima do limite!

💰 Total: R$ 1100

📈 +18% em relação ao mês passado

🏆 Maior gasto: mercado

🍔 Você gastou mais com delivery do que mercado
```


---

## 🧠 Aprendizados

- Construção de fluxos orientados a eventos
- Integração com APIs externas
- Tratamento e validação de dados em tempo real
- Design de experiência conversacional (chat UX)
- Estruturação de lógica de negócio em automações

---

## 🚀 Próximos passos

- Deploy em nuvem (execução 24/7)
- Dashboard visual complementar
- Classificação automática de categorias
- Sistema de metas financeiras
- Insights inteligentes de consumo

---

## 🎥 Demonstração

## 🎥 Demonstração

![Gif](./assets/demoGif.gif)

---

## 📷 Preview
### Fluxo N8n
![Fluxo n8n](./assets/Fluxon8n.png)

### Fluxo Telegram
![Fluxo telegram](./assets/fluxo_telegram_2.jpeg)

![Fluxo telegram](./assets/WhatsApp%20Image%202026-03-30%20at%2016.39.37%20(1).jpeg)

![Fluxo telegram](./assets/fluxo_telegram_3.jpeg)

### Print Sheets

![Tabela](assets/Print_Sheets.png)
---

## 📬 Contato

Caso queira trocar ideias ou saber mais sobre o projeto, fique à vontade para entrar em contato.

---