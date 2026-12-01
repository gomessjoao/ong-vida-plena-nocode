# Guia Prático Passo a Passo — Airtable + Make.com

Este guia conduz você do zero até o sistema completo funcionando, pronto para tirar os prints de evidência e gravar o Vídeo Pitch. Tempo estimado de configuração: **30 a 45 minutos**.

---

## Parte 1 — Criar a Base e Importar os CSVs no Airtable

1. Acesse [airtable.com](https://airtable.com) e crie uma conta gratuita (ou faça login).
2. Clique em **+ Create** → **Start from scratch** (Criar do zero) e nomeie a base como **`ONG Vida Plena — Gestão de Eventos`**.
3. **Importe as 3 tabelas na ordem exata abaixo** (importante para os relacionamentos reconhecerem os nomes automaticamente):

### Tabela 1: `Eventos`
1. Clique em **+ Add or import** (na barra de abas superior) → **CSV file**.
2. Selecione o arquivo `data/01_eventos.csv`.
3. Renomeie a aba importada para **`Eventos`** (você pode excluir a `Table 1` vazia padrão).
4. Ajuste os tipos de campo clicando na seta do cabeçalho de cada coluna → **Edit field**:
   - `Nome_Evento`: **Single line text** *(campo primário)*
   - `Codigo_Evento`: **Single line text**
   - `Categoria`: **Single select** *(o Airtable criará automaticamente as tags coloridas: `Inclusão Digital`, `Capacitação Profissional`, `Campanha de Saúde`)*
   - `Data_Evento`: **Date** → formato `European (DD/MM/YYYY)` ou `ISO`
   - `Local_Regiao`: **Single select**
   - `Vagas_Totais`: **Number** → formato `Integer (2)`
   - `Status`: **Single select** *(dica: use cores intuitivas — Cinza = `Planejado`, Verde = `Inscrições Abertas`, Laranja/Vermelho = `Lotado`, Azul = `Realizado`)*
   - `Descricao`: **Long text**

### Tabela 2: `Beneficiários`
1. Clique em **+ Add or import** → **CSV file** → selecione `data/02_beneficiarios.csv`.
2. Renomeie a aba para **`Beneficiários`**.
3. Ajuste os tipos de campo:
   - `Nome_Completo`: **Single line text** *(campo primário)*
   - `Data_Nascimento`: **Date**
   - `Telefone_WhatsApp`: **Phone number**
   - `Email`: **Email**
   - `Regiao`: **Single select**
   - `Consentimento_LGPD`: **Checkbox**
4. **Adicione o campo calculado `Idade`** (clique em `+` à direita das colunas):
   - Nome: `Idade`
   - Tipo: **Formula**
   - Fórmula:
     ```excel
     DATETIME_DIFF(TODAY(), {Data_Nascimento}, 'years')
     ```

### Tabela 3: `Inscrições` (Relacionamento N:N)
1. Clique em **+ Add or import** → **CSV file** → selecione `data/03_inscricoes.csv`.
2. Renomeie a aba para **`Inscrições`**.
3. Ajuste os tipos de campo e **crie os relacionamentos**:
   - `Beneficiario`: clique em **Edit field** → altere o tipo para **Link to another record** → escolha **`Beneficiários`** → desmarque *"Allow linking to multiple records"* (cada inscrição pertence a 1 beneficiário) → **Save**.
     > O Airtable vinculará automaticamente todas as 30 linhas aos respectivos beneficiários!
   - `Evento`: clique em **Edit field** → altere o tipo para **Link to another record** → escolha **`Eventos`** → desmarque *"Allow linking to multiple records"* → **Save**.
     > O Airtable vinculará automaticamente todas as 30 linhas aos respectivos eventos!
   - `Data_Inscricao`: **Date**
   - `Status_Inscricao`: **Single select** (`Confirmada`, `Lista de Espera`, `Presente`, `Ausente`, `Cancelada`)
   - `Notificacao_Enviada`: **Checkbox** *(verifique que todas as 30 linhas importadas vieram marcadas, evitando envio de e-mail para o histórico antigo)*
   - `Observacoes`: **Long text**

> **Dica para novas inscrições via Formulário:** Para que `Codigo_Inscricao` seja preenchido automaticamente em futuras inscrições, você pode (opcionalmente, após importar) alterar o campo primário `Codigo_Inscricao` para **Formula**:
> ```excel
> CONCATENATE({Beneficiario}, " — ", {Evento})
> ```
> Assim, toda inscrição nova vinda do formulário já ganha um título legível automaticamente!

---

## Parte 2 — Criar Lookups, Contadores e Fórmulas (Inteligência do Banco)

### Na tabela `Inscrições` (facilitadores para o Make.com)
Adicione 4 campos do tipo **Lookup**:
1. **`Email_Beneficiario`**: Lookup → tabela `Beneficiario` → campo `Email`
2. **`Telefone_Beneficiario`**: Lookup → tabela `Beneficiario` → campo `Telefone_WhatsApp`
3. **`Data_do_Evento`**: Lookup → tabela `Evento` → campo `Data_Evento`
4. **`Local_do_Evento`**: Lookup → tabela `Evento` → campo `Endereco`

*(Opcional, útil no e-mail)*:
5. **`Horario_do_Evento`**: Lookup → tabela `Evento` → campo `Horario`

### Na tabela `Beneficiários` (Histórico Visível de Múltiplos Eventos)
Você notará que o Airtable criou automaticamente a coluna `Inscrições`. Agora adicione:
1. **`Total_Eventos`**:
   - Tipo: **Count** → campo vinculado: `Inscrições`
2. **`Historico_Eventos`**:
   - Tipo: **Lookup** → tabela vinculada: `Inscrições` → campo: `Evento`
   > Pronto! Agora cada beneficiário mostra instantaneamente em quantos e em quais eventos já participou (ex.: *Maria Aparecida Silva* aparece com **3 eventos**!).

### Na tabela `Eventos` (Gestão de Vagas e Ocupação)
Adicione os seguintes campos após a coluna `Inscrições`:
1. **`Total_Inscritos`**:
   - Tipo: **Count** → campo vinculado: `Inscrições`
   - *(Recomendado)* Ative *"Only include linked records from the Inscrições table that meet certain conditions"* → `Status_Inscricao` **is none of** `Cancelada`, `Lista de Espera`.
2. **`Vagas_Disponiveis`**:
   - Tipo: **Formula** → Formatação `Integer`
   - Fórmula:
     ```excel
     MAX(0, {Vagas_Totais} - {Total_Inscritos})
     ```
3. **`Taxa_Ocupacao`**:
   - Tipo: **Formula** → aba **Formatting** → `Percent (1%)`
   - Fórmula:
     ```excel
     IF({Vagas_Totais} > 0, {Total_Inscritos} / {Vagas_Totais}, 0)
     ```
   > Confira o evento **`Workshop de Empreendedorismo e MEI`**: ele deve aparecer com `Total_Inscritos = 5`, `Vagas_Disponiveis = 0` e `Taxa_Ocupacao = 100%`!

---

## Parte 3 — Criar Visualizações (Views) e Formulários

### Na tabela `Eventos`
1. **Calendário (`Agenda de Eventos`):** menu esquerdo → **Create... → Calendar** → campo de data: `Data_Evento`.
2. **Kanban (`Painel por Status`):** menu esquerdo → **Create... → Kanban** → agrupar por: `Status`.

### Na tabela `Beneficiários`
1. **Grid agrupado (`Beneficiários por Região`):** duplique o Grid → clique em **Group** → agrupar por `Regiao`.
2. **Formulário (`Cadastro de Beneficiário`):** menu esquerdo → **Create... → Form** (ou aba **Forms** no topo).
   - Inclua os campos: `Nome_Completo`, `Data_Nascimento`, `Telefone_WhatsApp`, `Email`, `Regiao`, `Consentimento_LGPD` (marque todos como *Required*).

### Na tabela `Inscrições`
1. **Grid por Evento (`Lista de Presença por Evento`):** clique em **Group** → agrupar por `Evento`.
2. **View para Automação (`Pendentes de Notificação`):**
   - Crie uma nova Grid view chamada **`Pendentes de Notificação`**.
   - Clique em **Filter** e adicione 2 condições (`AND`):
     - `Notificacao_Enviada` **is unchecked** (desmarcado)
     - `Email_Beneficiario` **is not empty**
   - *(Esta view começa vazia porque os 30 registros importados já estão com `Notificacao_Enviada` marcado. Assim que alguém fizer uma nova inscrição, o registro aparecerá aqui instantaneamente!)*
3. **Formulário de Inscrição (`Formulário de Inscrição em Eventos`):**
   - Crie um Form ligado à tabela `Inscrições`.
   - Exiba apenas: `Beneficiario` (obrigatório), `Evento` (obrigatório), `Observacoes` (opcional).
   - *(Opcional)* No campo `Status_Inscricao`, defina o valor padrão na tabela como **`Confirmada`** (ou configure no Form) para que toda nova inscrição via formulário já nasça `Confirmada` e com `Notificacao_Enviada` desmarcado.

---

## Parte 4 — Criar o Dashboard Executivo (Para o Investidor Social)

1. No topo do Airtable, clique na aba **Interfaces** → **Start building**.
2. Escolha o layout **Dashboard** → dê o nome **`Painel de Impacto — ONG Vida Plena`**.
3. Monte o painel com os seguintes elementos visuais:
   - **4 Cards de KPI (Number):**
     1. **Total de Beneficiários:** tabela `Beneficiários` → *Record count*
     2. **Total de Eventos:** tabela `Eventos` → *Record count*
     3. **Total de Inscrições:** tabela `Inscrições` → *Record count*
     4. **Taxa Média de Ocupação:** tabela `Eventos` → *Field summary → Average of `Taxa_Ocupacao`*
   - **3 Gráficos (Chart):**
     1. **Beneficiários por Região (Bar Chart):** tabela `Beneficiários` → X-axis: `Regiao` → Y-axis: `Count`
     2. **Eventos por Categoria (Pie / Donut Chart):** tabela `Eventos` → Category: `Categoria` → Value: `Count`
     3. **Inscritos por Evento (Bar Chart):** tabela `Eventos` → X-axis: `Nome_Evento` → Y-axis: `Total_Inscritos`
4. Clique em **Publish** no canto superior direito!

---

## Parte 5 — Configurar a Automação no Make.com

1. Acesse [make.com](https://www.make.com) e crie uma conta gratuita (ou faça login).
2. Clique em **+ Create a new scenario** e nomeie como **`ONG Vida Plena — Confirmação de Inscrição`**.

### Módulo 1: Gatilho — `Airtable (Watch Records)`
1. Clique no grande botão `+` → busque **Airtable** → escolha **Watch Records**.
2. Clique em **Create a connection** → conecte sua conta Airtable via **OAuth** (conceda acesso à base `ONG Vida Plena — Gestão de Eventos`).
3. Configure:
   - **Base:** `ONG Vida Plena — Gestão de Eventos`
   - **Table:** `Inscrições`
   - **Trigger field:** crie/use um campo `Created Time` (ou `Data_Inscricao`) — *dica: adicione rapidamente uma coluna `Criado_Em` do tipo `Created time` na tabela `Inscrições` no Airtable para o Watch Records funcionar perfeitamente!*
   - **View:** **`Pendentes de Notificação`**
   - **Limit:** `10`

### Módulo 2: Ação — `Gmail (Send an Email)` *(ou `Email — Send an Email`)*
1. Clique em `+` à direita do módulo do Airtable → busque **Gmail** → **Send an Email** (ou use o módulo genérico **Email** se preferir SMTP).
2. Conecte sua conta Google (se usar Gmail pessoal, o Make permite conexão rápida ou via Senha de App / módulo Email SMTP).
3. Mapeie os campos clicando nos blocos dinâmicos vindos do Módulo 1:
   - **To (Destinatário):** `Email_Beneficiario[]` (primeiro item)
   - **Subject (Assunto):** `Confirmação de Inscrição — ONG Vida Plena`
   - **Content Type:** `HTML`
   - **Content (Corpo do E-mail):**
     ```html
     <div style="font-family: Arial, sans-serif; color: #1f2937; max-width: 560px; line-height: 1.5;">
       <h2 style="color: #0f766e;">Inscrição Confirmada — ONG Vida Plena</h2>
       <p>Olá! Sua inscrição foi registrada com sucesso em nosso sistema.</p>
       <table style="width: 100%; border-collapse: collapse; margin: 16px 0; background: #f8fafc;">
         <tr>
           <td style="padding: 8px; border: 1px solid #e2e8f0;"><strong>Data do Evento:</strong></td>
           <td style="padding: 8px; border: 1px solid #e2e8f0;">{{1.Data_do_Evento[]}}</td>
         </tr>
         <tr>
           <td style="padding: 8px; border: 1px solid #e2e8f0;"><strong>Horário:</strong></td>
           <td style="padding: 8px; border: 1px solid #e2e8f0;">{{1.Horario_do_Evento[]}}</td>
         </tr>
         <tr>
           <td style="padding: 8px; border: 1px solid #e2e8f0;"><strong>Local:</strong></td>
           <td style="padding: 8px; border: 1px solid #e2e8f0;">{{1.Local_do_Evento[]}}</td>
         </tr>
       </table>
       <p>Em caso de dúvidas ou impossibilidade de comparecimento, avise nossa equipe comunitária.</p>
       <p style="font-size: 12px; color: #64748b;">ONG Vida Plena — Inclusão Digital, Capacitação Profissional e Saúde na Grande São Paulo.</p>
     </div>
     ```
     *(No editor do Make, substitua `{{1.Data_do_Evento[]}}` etc. clicando diretamente nas pílulas roxas dos campos retornados pelo Módulo 1!)*

### Módulo 3: Fechamento — `Airtable (Update a Record)`
1. Clique em `+` à direita do módulo de E-mail → busque **Airtable** → **Update a Record**.
2. Configure:
   - **Base:** `ONG Vida Plena — Gestão de Eventos`
   - **Table:** `Inscrições`
   - **Record ID:** mapeie o **`ID`** retornado pelo Módulo 1 (`Watch Records`).
   - **Notificacao_Enviada:** selecione **`Yes`** (`true`).
3. Salve o cenário (`Ctrl + S`).

---

## Parte 6 — Teste Real de Ponta a Ponta e Coleta de Evidências

1. **Prepare 1 beneficiário de teste com seu próprio e-mail:**
   - Na tabela `Beneficiários`, crie um registro de teste (ex.: `Teste Demonstracao`) com o **seu e-mail real** (ou altere temporariamente o e-mail de um beneficiário fictício para o seu e-mail).
2. **Simule a inscrição pelo Formulário do Airtable:**
   - Abra o link do `Formulário de Inscrição em Eventos`.
   - Selecione o beneficiário de teste + um evento com vagas abertas (ex.: `Campanha de Saúde Bucal e Nutrição Familiar`).
   - Clique em **Submit**.
   - Confira que o registro apareceu na view `Pendentes de Notificação`!
3. **Execute o cenário no Make.com:**
   - No Make.com, clique em **Run once** (Executar uma vez).
   - Observe os 3 balões ficarem verdes (`1` operação concluída em cada).
   - Verifique sua caixa de entrada: o e-mail de confirmação terá chegado!
   - Volte ao Airtable: o checkbox `Notificacao_Enviada` estará marcado automaticamente e o registro terá saído da view `Pendentes de Notificação`!
4. **Gere o Link Público do Airtable (Somente Leitura):**
   - No canto superior direito da base, clique em **Share** → aba **Publicly** (ou *Create a shared base link*) → ative o link **Read-only** (somente leitura).
   - Copie o link e cole no `README.md` e no AVA.
5. **Tire os 6 prints** listados em `evidencias/README.md` e salve na pasta `evidencias/`.
