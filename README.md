# 🏦 Cobrança Automática via WhatsApp

> Status do Projeto: 🚀 Concluído / Em Desenvolvimento

Este projeto é uma solução automatizada desenvolvida para otimizar o processo de cobrança de faturas ou contas a vencer, enviando notificações personalizadas diretamente para o WhatsApp dos clientes. O objetivo principal é reduzir a inadimplência de forma humanizada e eficiente.

---

## 💻 Sobre o Projeto

O sistema monitora uma base de dados (ou planilha/CRM), verifica quais clientes possuem pendências ou vencimentos próximos e dispara mensagens automáticas com os dados da cobrança, como o valor, linha digitável ou chave Pix.

### 🛠️ Tecnologias e Ferramentas Utilizadas

* **Automação/Backend:** [Inserir ex: n8n, Node.js, Python ou Spring Boot]
* **Integração de Mensageria:** [Inserir ex: Evolution API, Baileys, Twilio, ou Z-API]
* **Banco de Dados/Origem:** [Inserir ex: PostgreSQL, MySQL, Google Sheets]
* **Lógica de Condições:** Filtros inteligentes para garantir que mensagens só sejam enviadas para status "Aberto".

---

## ⚙️ Funcionalidades

- [x] Verificação diária e automática de contas a vencer.
- [x] Filtragem inteligente por status de pagamento (ex: apenas registros em "Aberto").
- [x] Disparo automático de mensagens personalizadas no WhatsApp.
- [x] Formatação dinâmica de datas e valores nas mensagens.

---

## 📐 Como Funciona a Lógica

1. **Leitura dos Dados:** O sistema busca as informações da fatura (Data de Vencimento, Valor, Nome do Cliente e Status).
2. **Validação:** Uma estrutura condicional valida se a data de vencimento corresponde ao dia atual (ou dias anteriores) e se o status permanece como `Aberto`.
3. **Disparo:** Se todas as condições forem verdadeiras, a API de mensagens é acionada e o cliente recebe a notificação.

---

## 🚀 Como Executar o Projeto

### Pré-requisitos
Antes de começar, você vai precisar ter instalado em sua máquina ou configurado em ambiente cloud:
* [Inserir ferramenta ex: Git, Node.js, Docker, Conta no n8n...]

### Passo a Passo
1. Clone este repositório:
```bash
   git clone [https://github.com/giliane-23/Cobran-a-Autom-tica-WhatsApp.git](https://github.com/giliane-23/Cobran-a-Autom-tica-WhatsApp.git)
