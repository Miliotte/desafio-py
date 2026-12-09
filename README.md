# 🏦 Sistema Bancário em Python

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

Sistema bancário simples, feito em Python para estudo: cadastro de usuários e contas, depósitos, saques, extrato e listagem de contas.

## 📌 Funcionalidades

### 👤 Usuários
- Criar usuário (CPF único)
- Vincular usuário a contas bancárias

### 🏦 Contas
- Criar conta (agência padrão `0001`)
- Várias contas por usuário
- Cada conta tem saldo, extrato, limite por saque (R$ 500) e limite de 3 saques por dia

### 💰 Operações
- Depósito
- Saque, com validação de saldo insuficiente, limite excedido e limite diário de saques
- Extrato detalhado

### 📋 Listagem
- Listar todas as contas cadastradas

## ▶️ Como executar

Precisa apenas do **Python 3**, sem dependências externas.

```bash
git clone https://github.com/Miliotte/desafio-py.git
cd desafio-py
python desafio.py
```

---

Feito com :black_heart: por [Ricardo Miliotte](https://www.linkedin.com/in/ricardo-miliotte/)
