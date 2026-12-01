# Levantamento de Requisitos e Modelagem — ONG Vida Plena

## 1. Contexto do Problema

A **ONG Vida Plena** atua há mais de 10 anos em comunidades periféricas da Grande São Paulo promovendo **inclusão digital**, **capacitação profissional** e **campanhas de saúde**. O controle operacional em planilhas desconectadas e grupos de WhatsApp provocou:
- Duplicidade de cadastros de beneficiários;
- Perda de histórico de participação entre diferentes eventos;
- Ausência de indicadores consolidados para prestação de contas a investidores sociais;
- Comunicação manual propensa a falhas e esquecimentos.

Como a equipe interna não possui formação em programação, a arquitetura precisa ser **100% visual, intuitiva, de rápida implantação e fácil manutenção**.

---

## 2. Levantamento de Requisitos

### Requisitos Funcionais (RF)
| ID | Requisito | Como é atendido na solução |
| :---: | :--- | :--- |
| **RF01** | Cadastrar e visualizar eventos planejados | Tabela `Eventos` com views **Grid**, **Calendário** e **Kanban** por status. |
| **RF02** | Registrar beneficiários com nome, idade, contato e região | Tabela `Beneficiários` com `Data_Nascimento` + `Idade` calculada, telefone/e-mail e região padronizada. |
| **RF03** | Inscrever um beneficiário em múltiplos eventos com histórico visível | Entidade associativa `Inscrições` (relação `N:N`) + campos *Lookup* e *Count* em `Beneficiários`. |
| **RF04** | Controlar capacidade e ocupação de vagas | Fórmulas automáticas `Total_Inscritos`, `Vagas_Disponiveis` e `Taxa_Ocupacao` em `Eventos`. |
| **RF05** | Automatizar notificação ao inscrever um beneficiário | Integração **Airtable + Make.com + Gmail/Email** com atualização de flag `Notificacao_Enviada`. |
| **RF06** | Apresentar indicadores de impacto ao investidor social | **Dashboard (Airtable Interface)** com KPIs e gráficos por região e categoria de evento. |

### Requisitos Não Funcionais (RNF)
| ID | Requisito | Medida adotada |
| :---: | :--- | :--- |
| **RNF01** | Zero dependência de programação tradicional (No-Code) | Uso de Airtable e Make.com com configuração visual drag-and-drop. |
| **RNF02** | Urgência na entrega | Prototipagem e implantação ágil com importação de CSV e templates nativos. |
| **RNF03** | Integridade e eliminação de duplicidade | Padronização via *Single Select*, registros vinculados (*Linked Records*) e chave única por entidade. |
| **RNF04** | Segurança, privacidade e ética (LGPD) | Minimização de dados, campo de consentimento expresso, controle de acesso por papel e link público somente leitura. |

---

## 3. Justificativa da Escolha das Ferramentas

| Critério | **Airtable + Make.com (Escolhido)** | Planilhas tradicionais | Supabase + Código (Low-Code) |
| :--- | :--- | :--- | :--- |
| **Curva de aprendizado (equipe não técnica)** | Muito baixa (visual estilo planilha + formulários prontos) | Baixa, mas sem integridade relacional | Alta (exige SQL, RLS e frontend separado) |
| **Relacionamentos N:N e histórico automático** | Nativo (*Linked Records*, *Lookup*, *Rollup*, *Count*) | Frágil (`PROCV` manual sujeito a quebra) | Nativo (PostgreSQL), mas sem UI amigável para leigos |
| **Dashboards para investidores** | Nativo via *Interface Designer* | Manual e estático | Requer ferramenta externa de BI ou app |
| **Automação e integrações** | Integração nativa com Make.com, formulários e webhooks | Limitada / requer Apps Script | Requer edge functions ou integrações extras |
| **Custo inicial para ONG** | Plano gratuito robusto (e descontos para ONGs) | Gratuito | Gratuito, porém exige horas técnicas de desenvolvimento |

---

## 4. Modelagem Relacional (DER)

A relação entre `Beneficiários` e `Eventos` é **muitos-para-muitos (`N:N`)**: um beneficiário pode participar de vários eventos, e cada evento recebe vários beneficiários. Para respeitar a normalização relacional sem duplicar dados cadastrais, introduz-se a tabela associativa `Inscrições`, transformando a relação em dois vínculos `1:N`.

```mermaid
erDiagram
    EVENTOS ||--o{ INSCRICOES : "1:N possui"
    BENEFICIARIOS ||--o{ INSCRICOES : "1:N realiza"

    EVENTOS {
        string Nome_Evento PK
        string Codigo_Evento
        enum Categoria
        date Data_Evento
        string Horario
        enum Local_Regiao
        string Endereco
        string Responsavel
        int Vagas_Totais
        enum Status
        text Descricao
        int Total_Inscritos "Count"
        int Vagas_Disponiveis "Formula"
        percent Taxa_Ocupacao "Formula"
    }

    BENEFICIARIOS {
        string Nome_Completo PK
        string Codigo_Beneficiario
        date Data_Nascimento
        int Idade "Formula"
        phone Telefone_WhatsApp
        email Email
        enum Regiao
        boolean Consentimento_LGPD
        int Total_Eventos "Count"
        lookup Historico_Eventos
    }

    INSCRICOES {
        string Codigo_Inscricao PK
        fk Beneficiario
        fk Evento
        date Data_Inscricao
        enum Status_Inscricao
        lookup Email_Beneficiario
        lookup Telefone_Beneficiario
        lookup Data_do_Evento
        lookup Local_do_Evento
        boolean Notificacao_Enviada
        text Observacoes
    }
```

---

## 5. Dicionário de Dados

### Tabela 1: `Eventos`
| Campo | Tipo no Airtable | Descrição / Regra |
| :--- | :--- | :--- |
| `Nome_Evento` | Single line text *(Primary)* | Nome legível do evento (facilita seleção em formulários e histórico). |
| `Codigo_Evento` | Single line text | Código identificador sequencial (`EVT-001`, `EVT-002`...). |
| `Categoria` | Single select | `Inclusão Digital`, `Capacitação Profissional`, `Campanha de Saúde`. |
| `Data_Evento` | Date (ISO / BR) | Data de realização; alimenta a visualização **Calendário**. |
| `Horario` | Single line text | Faixa horária prevista (ex.: `09:00 - 12:00`). |
| `Local_Regiao` | Single select | Comunidade/município da Grande SP. |
| `Endereco` | Single line text | Endereço completo do polo comunitário. |
| `Responsavel` | Single line text | Coordenador ou facilitador responsável. |
| `Vagas_Totais` | Number (Integer) | Capacidade máxima de participantes. |
| `Status` | Single select | `Planejado`, `Inscrições Abertas`, `Lotado`, `Realizado`, `Cancelado`. |
| `Descricao` | Long text | Resumo das atividades do evento. |
| `Inscricoes` | Link to `Inscrições` | Vínculo automático (múltiplos registros). |
| `Total_Inscritos` | Count (`Inscricoes`) | Total de inscrições ativas vinculadas ao evento (filtrar `Status_Inscricao != Cancelada`). |
| `Vagas_Disponiveis` | Formula | `MAX(0, {Vagas_Totais} - {Total_Inscritos})` |
| `Taxa_Ocupacao` | Formula (%) | `IF({Vagas_Totais} > 0, {Total_Inscritos} / {Vagas_Totais}, 0)` |

### Tabela 2: `Beneficiários`
| Campo | Tipo no Airtable | Descrição / Regra |
| :--- | :--- | :--- |
| `Nome_Completo` | Single line text *(Primary)* | Nome do beneficiário (exibido nos vínculos de inscrição). |
| `Codigo_Beneficiario` | Single line text | Código identificador único (`BEN-001`...). |
| `Data_Nascimento` | Date | Data de nascimento usada para cálculo automático da idade. |
| `Idade` | Formula (Integer) | `DATETIME_DIFF(TODAY(), {Data_Nascimento}, 'years')` — evita obsolescência anual. |
| `Telefone_WhatsApp` | Phone number | Contato principal para comunicação comunitária. |
| `Email` | Email | Endereço utilizado pela automação de confirmação de inscrição. |
| `Regiao` | Single select | Mesma lista padronizada de regiões da Grande SP para análise territorial. |
| `Consentimento_LGPD` | Checkbox | Registra ciência e consentimento para uso dos dados pela ONG. |
| `Inscricoes` | Link to `Inscrições` | Vínculo automático com todas as inscrições realizadas. |
| `Total_Eventos` | Count (`Inscricoes`) | Quantidade de eventos em que o beneficiário já se inscreveu. |
| `Historico_Eventos` | Lookup (`Inscricoes → Evento`) | Lista visual direta de todos os eventos vinculados ao beneficiário. |

### Tabela 3: `Inscrições`
| Campo | Tipo no Airtable | Descrição / Regra |
| :--- | :--- | :--- |
| `Codigo_Inscricao` | Formula *(Primary)* | Gerado automaticamente via `Autonumber` (`Num`): `"INS-" & RIGHT("000" & {Num}, 3)`. |
| `Beneficiario` | Link to `Beneficiários` *(1 registro)* | Chave estrangeira lógica apontando para o beneficiário. |
| `Evento` | Link to `Eventos` *(1 registro)* | Chave estrangeira lógica apontando para o evento. |
| `Email_Beneficiario` | Email | Capturado diretamente no formulário de inscrição; sincronizado com `Beneficiários` pela automação nativa e usado pelo Make.com. |
| `Telefone_Whatsapp` | Phone number | Contato atualizado coletado na inscrição e sincronizado automaticamente com `Beneficiários`. |
| `Data_Nascimento` | Date | Data de nascimento confirmada na inscrição e sincronizada com `Beneficiários`. |
| `Regiao` | Single select | Região informada na inscrição, mantendo a distribuição territorial sempre atualizada. |
| `Aceite_LGPD` | Checkbox *(obrigatório no Form)* | Registra o aceite expresso do beneficiário para tratamento dos dados na inscrição. |
| `Data_Inscricao` | Date | Preenchida automaticamente pela automação nativa do Airtable no envio do formulário. |
| `Status_Inscricao` | Single select | `Confirmada` (definida automaticamente na submissão), `Lista de Espera`, `Presente`, `Ausente`, `Cancelada`. |
| `Criado_Em` | Created time | Data/hora de criação utilizada como *Trigger field* no Make.com. |
| `Lookups do Evento` | Lookup (`Evento`) | `Nome_do_Evento`, `Data_do_Evento`, `Horario_do_Evento` e `Local_do_Evento` inseridos no e-mail HTML. |
| `Notificacao_Enviada` | Checkbox | Começa desmarcado em novas inscrições; marcado como `true` pelo Make.com após envio (idempotência). |
| `Observacoes` | Long text | Notas operacionais (necessidades de acessibilidade, justificativas, feedback). |

> **Sincronização automática (`Inscrições` → `Beneficiários`):** Como telefones e e-mails mudam com frequência em comunidades atendidas, o formulário de inscrição coleta diretamente os dados de contato atualizados (`Email_Beneficiario`, `Telefone_Whatsapp`, `Data_Nascimento`, `Regiao` e `Aceite_LGPD`) na tabela `Inscrições`, e uma **automação nativa do Airtable** sincroniza automaticamente essas atualizações no registro correspondente de `Beneficiários`, além de preencher `Status_Inscricao = Confirmada` e `Data_Inscricao`.

---

## 6. Ética, Privacidade e Segurança da Informação (LGPD)

Por atuar com populações em situação de vulnerabilidade social, a proteção de dados é um pilar crítico do projeto (Lei nº 13.709/2018 — LGPD):

1. **Minimização e Finalidade:** Coletam-se apenas os dados estritamente necessários à operação dos eventos (nome, data de nascimento, contato e região), evitando armazenar documentos altamente sensíveis (como CPF, RG ou prontuários médicos detalhados) em ambiente aberto.
2. **Consentimento Expresso:** O campo obrigatório `Consentimento_LGPD` registra a autorização do titular para cadastro e envio de notificações relacionadas às atividades da ONG.
3. **Controle de Acesso Baseado em Papéis (RBAC):** No Airtable, a coordenação possui perfil *Creator/Owner*, voluntários operacionais recebem perfil *Editor* restrito e investidores sociais acessam exclusivamente um **Dashboard/View em modo somente leitura** com dados agregados, sem exposição de telefones ou e-mails individuais.
4. **Segurança em Trânsito e Repouso:** Tanto Airtable quanto Make.com operam sobre HTTPS/TLS com autenticação OAuth 2.0 (sem expor senhas em texto claro) e histórico de versões/backups automáticos em nuvem.
5. **Dados Sintéticos nos Testes:** Todo o conjunto de demonstração deste trabalho utiliza identidades e contatos 100% fictícios, prevenindo vazamento de dados reais durante apresentações acadêmicas ou avaliações.
