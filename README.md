# 🧪 QA — Casos de Teste: BugBank

Plano de testes manual para a funcionalidade de **Cadastro** do [BugBank](https://bugbank.netlify.app) — sistema bancário open source criado especialmente para prática de QA.

---

## 📋 Sobre o projeto

Este repositório documenta o processo completo de planejamento e escrita de casos de teste para o formulário de cadastro do BugBank, incluindo análise do código-fonte do sistema para validar os requisitos reais de negócio.

**Atividade:** Prática de QA — Dia 01  
**Autor:** Eduardo Lentz  
**Data:** Junho/2026  

---

## 🎯 O que foi testado

Funcionalidade: **Formulário de Cadastro** (`https://bugbank.netlify.app`)

Campos do formulário:
- E-mail
- Nome
- Senha
- Confirmação de senha
- Toggle "Criar conta com saldo?"

---

## 📁 Estrutura do repositório

```
qa-bugbank-casos-de-teste/
├── docs/
│   └── casos_de_teste_bugbank.docx   # Plano de testes completo
├── README.md
```

---

## 📄 Casos de Teste

O plano cobre **10 casos de teste** organizados em 4 tipos:

| CT | Título | Tipo |
|---|---|---|
| CT-01 | Cadastro com sucesso — sem saldo inicial | ✔ Fluxo Principal |
| CT-02 | Cadastro com sucesso — com saldo de R$ 1.000,00 | ✔ Fluxo Principal |
| CT-03 | Campo Nome em branco | ✖ Fluxo de Erro |
| CT-04 | Campo E-mail em branco | ✖ Fluxo de Erro |
| CT-05 | Campo Senha em branco | ✖ Fluxo de Erro |
| CT-06 | Campo Confirmação de Senha em branco | ✖ Fluxo de Erro |
| CT-07 | Senhas diferentes nos campos Senha e Confirmação | ✖ Fluxo de Erro |
| CT-08 | E-mail com formato inválido — validação inline | ✖ Fluxo de Erro |
| CT-09 | E-mail duplicado sobrescreve conta anterior | ⚠ Bug Identificado |
| CT-10 | Toggle de visibilidade de senha (botão olho) | ⚑ Exploratório |

---

## 🔍 Metodologia

### Análise de requisitos
Os casos foram escritos com base nos **requisitos oficiais** documentados em `bugbank.netlify.app/requirements`, cruzados com análise direta do código-fonte do repositório [`jhonatasmatos/bugbank-ui`](https://github.com/jhonatasmatos/bugbank-ui).

### O que a análise do código revelou

- O campo **Nome** não usa `.required()` no schema Yup — erro aparece via modal, não inline como os outros campos (inconsistência de UX)
- **E-mail duplicado** não tem validação: `localStorage.setItem(email, ...)` sobrescreve silenciosamente a conta anterior (bug intencional)
- O **saldo** ao ativar o toggle é sempre `R$ 1.000,00` fixo (`isChecked ? 1000 : 0`)
- **Senha** não tem regra de complexidade ou tamanho mínimo
- Mensagens Yup exatas: `"É campo obrigatório"` e `"Formato inválido"`

### Estrutura de cada caso de teste

Cada CT segue a estrutura:
- **Requisito(s) coberto(s)**
- **Cenário**
- **Pré-condição**
- **Passos** (numerados)
- **Resultado Esperado**
- **Resultado Real** *(campo para preenchimento na execução)*
- **Status** *(campo para preenchimento na execução)*

---

## 📊 Rastreabilidade — Requisitos x Casos de Teste

| ID | Requisito Oficial | CTs |
|---|---|---|
| REQ-C1 | Nome, Email, Senha e Confirmação são obrigatórios | CT-01 a CT-06 |
| REQ-C2 | Sem nome → "Nome não pode ser vazio" | CT-03 |
| REQ-C3 | Sem email → "Email não pode ser vazio" | CT-04, CT-08 |
| REQ-C4 | Sem senha → "Senha não pode ser vazio" | CT-05 |
| REQ-C5 | Sem confirmação → "Confirmar senha não pode ser vazio" | CT-06 |
| REQ-C6 | Toggle ativo → saldo de R$ 1.000,00 | CT-02 |
| REQ-C7 | Toggle inativo → saldo de R$ 0,00 | CT-01 |
| REQ-C8 | Senha e confirmação precisam ser iguais | CT-07 |
| REQ-C9 | Cadastro com sucesso exibe número da conta criada | CT-01, CT-02 |

---

## 🐛 Bug documentado

**CT-09 — E-mail duplicado sobrescreve conta anterior**

O sistema não valida se o e-mail já está cadastrado antes de criar a conta. Como o `localStorage` usa o e-mail como chave (`localStorage.setItem(email, JSON.stringify(user))`), um segundo cadastro com o mesmo e-mail sobrescreve silenciosamente o usuário anterior, sem nenhum aviso.

**Comportamento esperado:** Exibir mensagem de erro "E-mail já cadastrado"  
**Comportamento real:** Cadastro aceito, conta anterior perdida permanentemente

---

## 🛠 Tecnologias do sistema testado

- Next.js + TypeScript
- React Hook Form + Yup (validação)
- localStorage (persistência — sem banco de dados)

---

## 🔗 Links

- 🏦 [BugBank — sistema testado](https://bugbank.netlify.app)
- 📋 [Requisitos oficiais do BugBank](https://bugbank.netlify.app/requirements)
- 💻 [Repositório do BugBank](https://github.com/jhonatasmatos/bugbank-ui)
- 🌐 [Meu portfólio](https://eduardolentz.com.br)

---

*Feito com atenção aos detalhes — porque bug bom é bug encontrado antes de ir para produção.* 🐛
