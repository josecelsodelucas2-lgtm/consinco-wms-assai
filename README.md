# Consinco WMS Simulator — Lançamento de Lotes & Coletor Zebra RF (CD Assaí)

![Status](https://img.shields.io/badge/Status-Online-00e676?style=for-the-badge)
![Stack](https://img.shields.io/badge/Stack-TypeScript%20%7C%20Fastify%20%7C%20Prisma%20%7C%20SQLite-0057b8?style=for-the-badge)
![Frontend](https://img.shields.io/badge/UI-Terminal%20Dark%20%7C%20Zebra%20RF-ff6b00?style=for-the-badge)

Simulador operacional full-stack inspirado nas rotinas de **Expedição e Separação (Picking)** do **TOTVS Varejo Supermercados – Linha Consinco (WMS)** aplicadas à dinâmica de Centros de Distribuição de atacarejo (**padrão CD Assaí**).

> 🔗 **Demo Online (GitHub Pages):** [Acesse o Simulador Interativo](https://josecelsodelucas2-lgtm.github.io/consinco-wms-assai/)

---

## Visão Geral do Fluxo Operacional

O projeto conecta em tempo real a visão administrativa da **Expedição (WMS Desktop)** com a execução de chão de fábrica no **Coletor de Dados Zebra (RF)**:

1. **Formação de Ondas / Lançamento de Lotes (`[F4]`):**
   * Filtragem de cargas por setor físico (*Mercearia Seca*, *Frios/Resfriados*) e janela de embarque.
   * Agrupamento por loja destino e box/doca de expedição (`DOCA-04`, `DOCA-07`, `DOCA-12`).
   * Cálculo consolidado de caixas e estimativa de paletes padrão PBR.
   * Roteirização automática dos endereços de *picking* por sequência lógica de rua.

2. **Execução Guiada no Coletor Zebra TC21 (RF):**
   * **Passo 1 — Vinculação de LPN:** Bipagem da etiqueta da Unidade de Movimentação (`LPN-00084129`) para rastreabilidade do palete.
   * **Passo 2 — Validação de Endereço e DV:** Conferência da posição física ou do Dígito Verificador (`DV`) da etiqueta de prateleira para evitar erro de rua/nível.
   * **Passo 3 — Conferência de Produto:** Leitura óptica do código de caixa fechada (`DUN-14`) ou `SKU`.
   * **Passo 4 — Baixa de Volume ou Corte (`[F3]`):** Confirmação da quantidade separada ou registro imediato de ruptura/falta no *picking*, encerrando o lote na doca ao finalizar o último item.

---

## Arquitetura do Repositório

O repositório oferece dois modos de execução:

* **Modo Standalone (`index.html` na raiz):** Versão estática com persistência via `localStorage`, hospedada diretamente no **GitHub Pages** sem necessidade de servidor.
* **Modo Full-Stack Local (`src/` + `prisma/` + `public/`):** API REST em **Fastify + TypeScript** conectada a um banco **SQLite** via **Prisma ORM**.

```text
consinco-wms-assai/
├── index.html             # Versão standalone para GitHub Pages (localStorage)
├── prisma/
│   ├── schema.prisma      # Modelagem relacional (Carga, ItemCarga, LoteSeparacao, TarefaColetor)
│   └── seed.ts            # Massa de dados inicial (Cargas, Lojas, Endereços, DUN-14 e DVs)
├── public/
│   └── index.html         # Interface integrada consumindo a API REST Fastify
├── src/
│   └── server.ts          # Servidor Fastify e regras de negócio do motor WMS
├── package.json
├── tsconfig.json
└── README.md
