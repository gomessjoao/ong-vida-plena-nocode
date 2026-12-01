# ONG Vida Plena — Banco de Dados Visual e Automação (No-Code)

Projeto prático desenvolvido para a disciplina **Banco de Dados Visuais e Ferramentas Integradas (UniFECAF)** com o desafio **Construindo Aplicações Visuais com Integração em Plataformas No-Code e Low-Code**.

## Visão Geral da Solução

A **ONG Vida Plena** (Grande São Paulo) realiza ações de inclusão digital, capacitação profissional e campanhas de saúde, mas enfrentava duplicidade de cadastros e perda de histórico por depender de planilhas manuais e grupos de WhatsApp.

A solução proposta utiliza:
- **Airtable (Banco de Dados Visual):** base relacional com três entidades (`Eventos`, `Beneficiários` e `Inscrições`), múltiplas visualizações (Grid, Calendário, Kanban, Formulários) e Dashboard executivo (Interface) voltado à prestação de contas para investidores sociais.
- **Make.com (Automação e Integração):** fluxo automatizado que monitora novas inscrições, envia e-mail personalizado de confirmação ao beneficiário e atualiza o status de notificação na base (garantindo controle e evitando envios duplicados).

---

## Links do Projeto

- **Base pública no Airtable (somente leitura):** [ONG Vida Plena — Gestão de Eventos](https://airtable.com/appDJm7BfVxmbud21/shrciuhOiOEcJzwN1)
- **Cenário compartilhado no Make.com (público):** [ONG Vida Plena — Confirmação de Inscrição](https://us2.make.com/public/shared-scenario/WyO56PJ9a44/ong-vida-plena-confirmacao-de-inscrica)
- **Link do Vídeo Pitch no YouTube (público ou não listado):** `[COLAR LINK DO YOUTUBE AQUI]`

---

## Estrutura do Repositório

```text
.
├── README.md
├── data/
│   ├── 01_eventos.csv                          # 10 eventos realistas na Grande São Paulo
│   ├── 02_beneficiarios.csv                    # 15 beneficiários fictícios (dados sintéticos)
│   └── 03_inscricoes.csv                       # 30 inscrições (relação N:N com histórico múltiplo)
├── docs/
│   ├── 01-levantamento-e-modelagem.md          # Requisitos, DER, dicionário de dados e LGPD
│   ├── 02-guia-pratico-airtable-make.md        # Passo a passo de configuração no Airtable e Make.com
│   ├── 03-roteiro-video-pitch.md               # Roteiro cronometrado (até 4 min)
│   └── parte-teorica/
│       ├── parte-teorica.html                  # Fonte HTML/CSS (A4, 2 páginas)
│       └── Parte_Teorica_ONG_Vida_Plena.pdf    # Entregável 1 pronto (máximo 2 páginas)
└── evidencias/
    └── README.md                               # Checklist de prints da interface e integrações
```

---

## Checklist de Entrega no AVA

- [x] **Entregável 1 — Parte Teórica (1,5 pts):** `docs/parte-teorica/Parte_Teorica_ONG_Vida_Plena.pdf` pronto e validado com exatamente 2 páginas.
- [ ] **Entregável 2 — Parte Prática (3,5 pts):**
  - [x] Base no Airtable configurada (`Eventos`, `Beneficiários`, `Inscrições`), relacionamentos `N:N`, fórmulas, views, formulário com `Aceite_LGPD`, automação nativa e Dashboard publicado.
  - [x] Automação no Make.com (`Watch records` → `Gmail` → `Update a record`) testada ao vivo com envio real de e-mail HTML e print salvo em `evidencias/05-make-cenario-integracao.png`.
  - [ ] Salvar os prints restantes em `evidencias/` (telas do Airtable, Dashboard e e-mail recebido).
- [ ] **Entregável 3 — Vídeo Pitch (2,0 pts):** gravar vídeo de até 4 minutos, publicar no YouTube (não listado ou público) e colar o link aqui e no AVA.
