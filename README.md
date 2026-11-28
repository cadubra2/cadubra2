## Olá, eu sou o Carlos Eduardo 👋

Estudante de **Ciência da Computação na UESPI** (5º período) e estagiário de desenvolvimento num escritório de advocacia em Teresina – PI. Construo **aplicações com IA e automações que rodam em produção**, principalmente para o mundo jurídico.

Todos os repositórios abaixo são versões de portfólio de sistemas reais: o código é o núcleo do que está em uso, e **todos os dados, nomes e números são fictícios**.

### ⚖️ Legal Tech

| Projeto | O que faz | Stack |
|---|---|---|
| [hub-juridico-ia](https://github.com/cadubra2/hub-juridico-ia) | Módulos de um sistema interno de escritório: certidões de due diligence, conciliação de comprovantes, IA copiloto com humano no circuito. 405 testes. | TypeScript, Vitest, PostgreSQL (RLS) |
| [central-de-andamentos](https://github.com/cadubra2/central-de-andamentos) | Lê os e-mails do PJe Push, EPROC e Diário Oficial e organiza as movimentações processuais. | Next.js, Postgres |
| [robo-rpv-pje](https://github.com/cadubra2/robo-rpv-pje) | Consulta em massa o PJe pelo MNI (SOAP) para achar RPVs e precatórios. Usado em 1.534 processos. | Python |
| [extracao-juridica-ia](https://github.com/cadubra2/extracao-juridica-ia) | Extrai valores de processos com LLM, usando leitura dupla e árbitro nas divergências. | Python, OpenAI/Anthropic, SQLite |
| [redator-de-pecas-multiagente](https://github.com/cadubra2/redator-de-pecas-multiagente) | Agentes que redigem petições no estilo do escritório, com nota de três juízes cegos. | Python, LLMs |

### 🤖 IA e automação

| Projeto | O que faz | Stack |
|---|---|---|
| [whatsapp-qualificador-de-leads](https://github.com/cadubra2/whatsapp-qualificador-de-leads) | Bot de WhatsApp que qualifica o lead com IA, atualiza o CRM e agenda no Google Calendar. | Node.js, OpenAI |
| [leitor-de-comprovantes](https://github.com/cadubra2/leitor-de-comprovantes) | Lê comprovantes de pagamento com IA e organiza os lançamentos numa planilha. | Node.js, OpenAI |
| [painel-financeiro](https://github.com/cadubra2/painel-financeiro) | Painel de conciliação financeira alimentado por um coletor com envio assinado (HMAC). | Next.js, Vercel, Zod |
| [meet-notas-para-crm](https://github.com/cadubra2/meet-notas-para-crm) | Leva as notas do Gemini das reuniões do Meet para o CRM, sem copiar conteúdo sigiloso. | Google Apps Script |

### 🌐 Aplicações web

| Projeto | O que faz | Stack |
|---|---|---|
| [mapa-do-voto](https://github.com/cadubra2/mapa-do-voto) | Painel com mapa da votação por zona e local, a partir dos dados públicos do TSE. | Python, Supabase, Leaflet |
| [reserva-de-salas](https://github.com/cadubra2/reserva-de-salas) | Agenda de salas de reunião com fila de acesso e aprovação. | Next.js, Prisma, Auth.js |
| [quiz-evento](https://github.com/cadubra2/quiz-evento) | Quiz mobile para evento com ranking ao vivo no telão. | JavaScript, Supabase Realtime |

### 🛠️ Ferramentas

**IA:** LLMs (OpenAI, Claude, Gemini), arquitetura RAG, agentes e orquestração multiagente, extração estruturada, avaliação com LLM como juiz
**Desenvolvimento:** TypeScript, Node.js, Python, Next.js, PostgreSQL/Supabase, SQLite
**Infra e qualidade:** Linux, Docker, nginx, Vercel, GitHub Actions, Vitest, Playwright
**Integrações:** WhatsApp Business API, Google Workspace, PJe/MNI, DataJud, Moskit CRM, Mercado Pago
