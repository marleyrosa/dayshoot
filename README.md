# DayliShoot

### Shots matinais naturais, com o conhecimento aberto e gratuito

> **About (EN):** DayliShoot is an open project for natural morning shots: a lightweight online store plus a Node.js integration hub connected to Mercado Livre (orders, inventory and buyer questions). The catalog covers 20 shot recipes. **Recipes, evidence summaries and code are free and open source (MIT).** What is sold is the physical product: the ready-made shot, kits and subscriptions.

## 📌 O que é

O **DayliShoot** é um projeto de **shots matinais naturais**: uma loja online própria, leve e rápida, conectada a um **hub de integração com o Mercado Livre** que centraliza pedidos, estoque e perguntas dos compradores.

A proposta: vender um produto de rotina saudável (o shot da manhã) com operação enxuta — loja própria + marketplace, gerenciados de um lugar só. **E o conhecimento é aberto**: qualquer pessoa pode ver as receitas, os custos estimados e o que os estudos dizem sobre cada ingrediente.

## 🆓 O que é grátis (e sempre será)

- **As 20 receitas** (`docs/modelos-20-shots.html`): ingredientes, quantidades e custo estimado por dose.
- **As evidências** (`docs/evidencias-beneficios.md`): o que revisões sistemáticas e meta-análises dizem sobre cada ingrediente, com tamanho de efeito, limites e fontes. Sem promessa de cura.
- **O código** (loja e hub): licença MIT, neste repositório.

O que é vendido é só o produto físico: o shot pronto, os kits por objetivo e a assinatura.

## 🤖 Como o projeto usa IA

- O catálogo e o documento de evidências foram construídos com apoio de IA e revisados por humano — cada afirmação aponta para a revisão ou meta-análise de origem.
- O hub usa Claude para **rascunhar** respostas às perguntas dos compradores; **um humano aprova** antes de enviar.
- Nenhuma recomendação de saúde é gerada automaticamente para o cliente: o site mostra informações gerais e contraindicações, e orienta consulta profissional.

## 🧱 Estrutura do projeto

| Pasta | O que é |
|---|---|
| `site/` | A loja — HTML único e leve, pronta para receber o endpoint do hub (configuração em `CONFIG.endpoints`) |
| `hub/` | Servidor Node.js de integração com o Mercado Livre: **pedidos, estoque e perguntas** — com `deploy/setup.sh` para instalação |
| `docs/` | Planner do projeto, **catálogo de 20 modelos de shots** e **evidências de benefícios** |

## ✨ Destaques

- **Loja própria sem mensalidade de plataforma** — HTML leve, hospedagem simples;
- **Hub de integração** que conversa com o Mercado Livre e organiza a operação (pedidos, estoque e atendimento);
- **Catálogo estruturado** com 20 modelos de shots matinais naturais;
- **Evidências com fontes**: cada ingrediente tem o que os estudos mostram — e o que não mostram;
- **Boas práticas desde o início:** segredos e dados operacionais fora do controle de versão (`.env`, tokens e `hub/data/` estão no `.gitignore` e nunca são commitados).

## ⚠️ O que não prometemos

Shots não curam, não previnem doenças e não substituem tratamento, sono, alimentação variada ou exercício. Os benefícios descritos são potenciais e de evidência variável. Antes de vender no Brasil, conferir regras da ANVISA (rotulagem/alegações) e do MAPA. Contraindicações gerais: gestantes, anticoagulantes, diabetes, gastrite/refluxo e uso de medicamentos — orientar consulta profissional.

## 🗓️ Status

- Início do projeto: **29/09/2026**
- Fase atual: desenvolvimento da loja e do hub; conteúdo educativo aberto
- Meta: primeira temporada de vendas em **dezembro/2026**

## 🛠️ Tecnologias

- HTML (loja)
- Node.js (hub de integração)
- API do Mercado Livre

## 👤 Autor

**Marley Rosa Luciano** — Engenheiro, mestre em Engenharia Elétrica, Plant Modeling Engineer (XiL) na indústria automotiva e professor de pós-graduação na PUC Minas.

- GitHub: [github.com/marleyrosa](https://github.com/marleyrosa)
- LinkedIn: [linkedin.com/in/marley-rosa-luciano-b32101104](https://www.linkedin.com/in/marley-rosa-luciano-b32101104)
