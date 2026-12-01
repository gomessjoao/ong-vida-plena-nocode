# Roteiro do Vídeo Pitch — ONG Vida Plena (Até 4 minutos)

**Objetivo:** Apresentar a solução de forma clara, objetiva e demonstrar o sistema funcionando ao vivo.  
**Duração-alvo:** **3 min 30 s a 3 min 50 s** *(margem segura abaixo do teto de 4 min)*.  
**Publicação:** YouTube (**Público** ou **Não listado**) → colar o link no AVA.

---

## Preparação Antes de Gravar (Checklist)

- [ ] Deixar 4 abas abertas e organizadas no navegador:
  1. **Airtable — Base (`Eventos`, `Beneficiários`, `Inscrições`)**
  2. **Airtable — Interface / Dashboard (`Painel de Impacto`)**
  3. **Airtable — Formulário de Inscrição aberto**
  4. **Make.com — Cenário (`Watch Records` → `Email` → `Update Record`)** + aba do seu e-mail para mostrar a confirmação chegando (ou o e-mail já recebido).
- [ ] Deixar 1 registro de beneficiário de teste com seu e-mail pronto para a inscrição ao vivo.
- [ ] Fechar notificações do Windows/WhatsApp e dar zoom de ~110% no navegador para facilitar a leitura no vídeo.
- [ ] Usar gravador de tela simples (OBS Studio, Loom, Clipchamp ou Gravador do Windows `Win + Alt + R`).

---

## Roteiro Cronometrado

### Bloco 1 — Abertura e Problema (0:00 – 0:45 | ~45s)
**O que mostrar na tela:** Slide simples de capa ou a tela inicial do Dashboard da ONG Vida Plena.

> **Fala sugerida:**  
> "Olá! Meu nome é **João Pedro Gomes da Silva** e hoje vou apresentar a solução visual No-Code que desenvolvi para a **ONG Vida Plena**, que atua há mais de 10 anos em comunidades da Grande São Paulo promovendo inclusão digital, capacitação profissional e campanhas de saúde.  
> O grande desafio da ONG era controlar eventos e beneficiários por meio de planilhas manuais e grupos de WhatsApp, o que gerava dados duplicados, perda de histórico e dificuldade para comprovar resultados a um investidor social — tudo isso com uma equipe sem conhecimento técnico em programação.  
> A solução precisava ser visual, segura, rápida de implantar e 100% No-Code."

---

### Bloco 2 — Modelagem e Escolha das Ferramentas (0:45 – 1:40 | ~55s)
**O que mostrar na tela:** Alternar rapidamente pelas 3 abas no Airtable (`Eventos`, `Beneficiários` e `Inscrições`) destacando as colunas relacionadas.

> **Fala sugerida:**  
> "Para resolver o problema, escolhi o **Airtable** como banco de dados visual integrado ao **Make.com** para automações. O Airtable entrega familiaridade visual semelhante a uma planilha, mas com poder de banco relacional e dashboards nativos.  
> Estruturei a base em **três entidades principais**:
> 1. **Eventos**, com categoria, data, região da Grande São Paulo, status e fórmulas automáticas que calculam inscritos, vagas disponíveis e taxa de ocupação em tempo real — como neste workshop que já está 100% lotado.
> 2. **Beneficiários**, registrando nome, contato, região, consentimento LGPD e idade calculada automaticamente a partir da data de nascimento.
> 3. **Inscrições**, que atua como tabela associativa resolvendo o relacionamento muitos-para-muitos: um beneficiário pode se inscrever em vários eventos sem duplicar seu cadastro, e todo o histórico aparece automaticamente na ficha dele via *Lookup* e *Count*."

---

### Bloco 3 — Demonstração Prática ao Vivo (1:40 – 3:10 | ~90s)
**O que mostrar na tela:**
1. **(1:40 – 2:05)** No Airtable: mostrar a view **Calendário** e **Kanban** de `Eventos`, depois a tabela `Beneficiários` agrupada por Região apontando alguém com múltiplos eventos (ex.: *Maria Aparecida Silva*).
2. **(2:05 – 2:30)** Mudar para a aba **Dashboard (`Painel de Impacto`)**: mostrar KPIs e gráficos por região e categoria voltados ao investidor social.
3. **(2:30 – 3:10)** Abrir o **Formulário de Inscrição**, fazer uma inscrição de teste, ir ao **Make.com**, clicar em **Run once** (mostrando os 3 módulos verdes: leitura da view de pendentes → envio de e-mail → marcação de `Notificacao_Enviada` no Airtable) e mostrar rapidamente o e-mail de confirmação recebido!

> **Fala sugerida:**  
> "Na prática, a equipe consegue visualizar a agenda no modo **Calendário**, acompanhar etapas no **Kanban** e consultar os beneficiários agrupados por região com o histórico completo de cada pessoa — por exemplo, a Maria Aparecida já participou de três ações diferentes.  
> Para o investidor social, criei este **Dashboard** no Airtable com indicadores em tempo real: total de beneficiários atendidos, eventos realizados, distribuição geográfica na Grande São Paulo e taxa média de ocupação.  
> Agora, vamos ver as **duas automações trabalhando juntas**: no formulário de inscrição do Airtable, o participante informa e-mail, WhatsApp, região e marca o aceite obrigatório da **LGPD** — e o código `INS-XXX` é gerado automaticamente. No envio, uma **automação nativa do Airtable** sincroniza esses dados atualizados direto na tabela de `Beneficiários` (evitando contatos desatualizados), preenche a data e define o status como *Confirmada*, colocando o registro na fila *Pendentes de Notificação*. Em seguida, o cenário no **Make.com** lê essa fila, dispara um e-mail HTML personalizado via **Gmail** com evento, data, horário e endereço, e no terceiro módulo marca *Notificação Enviada* no Airtable para impedir envios duplicados. E aqui está o e-mail recebido na caixa de entrada."

---

### Bloco 4 — Ética, Segurança e Potencial em Outros Contextos (3:10 – 3:50 | ~40s)
**O que mostrar na tela:** Voltar para o Dashboard ou tela de compartilhamento *Read-only* do Airtable.

> **Fala sugerida:**  
> "Todo o projeto foi pensado sob os princípios da **LGPD**: coletamos apenas dados essenciais, registramos o consentimento do beneficiário e compartilhamos o painel com investidores em modo somente leitura, sem expor contatos privados.  
> Por fim, essa mesma arquitetura visual e modular tem enorme potencial de reutilização em outros contextos: **escolas e cursos livres** para controle de oficinas, **clínicas e mutirões comunitários de saúde**, **associações de bairro**, **eventos corporativos** e **programas de voluntariado** — entregando governança de dados profissional sem precisar de uma equipe de TI.  
> Muito obrigado!"

---

## Dicas Rápidas para Publicar no YouTube

1. Acesse [studio.youtube.com](https://studio.youtube.com) → **Criar → Enviar vídeos**.
2. Título sugerido: `ONG Vida Plena — Banco de Dados Visual e Automação No-Code (Airtable + Make)`
3. Visibilidade: escolha **Não listado** *(qualquer pessoa com o link pode assistir, ideal para entrega acadêmica)* ou **Público**.
4. Copie o link gerado, cole no `README.md` e no campo de entrega do **AVA**.
