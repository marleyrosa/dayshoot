# DayliShoot

### Loja online de shots matinais naturais, com hub de integração ao Mercado Livre

> **About (EN):** DayliShoot is an e-commerce project for natural morning shots: a lightweight online store plus a Node.js integration hub connected to Mercado Livre (orders, inventory and buyer questions). The catalog covers 20 shot recipes, and the project is under active development toward its first sales season.

## 📌 O que é

O **DayliShoot** é um projeto de e-commerce de **shots matinais naturais**: uma loja online própria, leve e rápida, conectada a um **hub de integração com o Mercado Livre** que centraliza pedidos, estoque e perguntas dos compradores.

A proposta: vender um produto de rotina saudável (o shot da manhã) com operação enxuta — loja própria + marketplace, gerenciados de um lugar só.

## 🧱 Estrutura do projeto

| Pasta | O que é |
|---|---|
| `site/` | A loja — HTML único e leve, pronta para receber o endpoint do hub (configuração em `CONFIG.endpoints`) |
| `hub/` | Servidor Node.js de integração com o Mercado Livre: **pedidos, estoque e perguntas** — com `deploy/setup.sh` para instalação |
| `docs/` | Planner do projeto e **catálogo de 20 modelos de shots** |

## ✨ Destaques

- **Loja própria sem mensalidade de plataforma** — HTML leve, hospedagem simples;
- **Hub de integração** que conversa com o Mercado Livre e organiza a operação (pedidos, estoque e atendimento);
- **Catálogo estruturado** com 20 modelos de shots matinais naturais;
- **Boas práticas desde o início:** segredos e dados operacionais fora do controle de versão (`.env`, tokens e `hub/data/` estão no `.gitignore` e nunca são commitados).

## 🗓️ Status

- Início do projeto: **29/09/2026**
- Fase atual: desenvolvimento da loja e do hub
- Meta: primeira temporada de vendas em **dezembro/2026**

## 🛠️ Tecnologias

- HTML (loja)
- Node.js (hub de integração)
- API do Mercado Livre

## 👤 Autor

**Marley Rosa Luciano** — Engenheiro, mestre em Engenharia Elétrica, Plant Modeling Engineer (XiL) na indústria automotiva e professor de pós-graduação na PUC Minas.

- GitHub: [github.com/marleyrosa](https://github.com/marleyrosa)
- LinkedIn: [linkedin.com/in/marley-rosa-luciano-b32101104](https://www.linkedin.com/in/marley-rosa-luciano-b32101104)
