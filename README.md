# Qb Nexus

> **Qb Nexus — Ponto de conexão entre agentes, conhecimento e MCPs**

Qb Nexus é a camada central de inteligência para o CanalQb — um *nexus* entre agentes, conhecimento, regras, agentes e MCPs descobertos.

**Qb Nexus** é um servidor [Model Context Protocol (MCP)](https://modelcontextprotocol.io) que unifica:

1. **Knowledge canonical** — regras, prompts e inventário de MCPs descobertos
2. **Rules engine** — diretrizes LLM governamentais
3. **MCP Keyhunter** — agente de busca autônoma que descobre novos MCPs free/open-source no GitHub a cada **2h**
4. **Connectors Plugin** — integração com Claude Desktop, ChatGPT, GitHub Copilot e outros agentes

---

## 🚀 Como se conectar

### 🔗 Claude Desktop (Local - STDIO)

**IMPORTANTE**: Após instalar, reinicie o Claude Desktop para que as alterações tenham efeito.

Edita o arquivo `claude_desktop_config.json`:
- Windows: `C:\Users\<seu-usuario>\AppData\Roaming\Claude\claude_desktop_config.json`
- macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`

```json
{
  "mcpServers": {
    "meumcp": {
      "command": "node",
      "args": ["C:\\Users\\Qb\\Desktop\\meumcp\\dist\\server.js"],
      "env": {
        "MEUMCP_CLI": "true",
        "GITHUB_TOKEN": "ghp_sua-chave-aqui"
      }
    }
  }
}
```

> **⚠️ ATENÇÃO**: Substitua o caminho acima pelo caminho ABSOLUTO até o seu diretório meumcp.

### 🔗 Claude.ai Web (Remoto - HTTP)

O meumcp suporta conexão remota via **Streamable HTTP** com OAuth 2.0 integrado.

**Passo 1**: Inicie o servidor HTTP

```bash
# Simples (para testes):
node dist/server.js
# Ou via env:
MCP_TRANSPORT=http node dist/server.js

# Ou com porta personalizada:
MCP_SERVER_PORT=9000 MCP_TRANSPORT=http node dist/server.js
```

**Passo 2**: Se precisar de acesso público (para Claude.ai Web)

```bash
# Instale ngrok se não tiver:
npm install -g ngrok

# Exponha a porta:
ngrok http 8765

# Copie a URL (algo como https://abc123.ngrok.io)
```

**Passo 3**: No Claude.ai Web

1. Acesse: https://claude.ai/new?modal=add-custom-connector#settings/custom-connectors
2. Clique em "Add custom connector"
3. Nome: `meumcp`
4. URL: `https://abc123.ngrok.io/mcp` (substitua pela sua URL ngrok)
5. Transmissão: **HTTP Streamable**
6. Autenticação: **Nenhum** (ou configure OAuth se necessário)

### 🔗 ChatGPT

1. Navegue para https://chat.openai.com
2. Abra as Configurações → "Plugins"
3. Adicione como MCP Server remoto

---

## 📦 Instalação

### 1. Pré-requisitos

- Node.js >= 20
- npm 10+
- Chave GitHub token (para keyhunter): `gh auth login`

```bash
gh auth login
```

### 2. Clone + instale

```bash
git clone https://github.com/canalqb/meumcp.git
cd meumcp
npm install
npm run build
```

### 3. Configure .env (opcional)

```bash
cp .env.example .env
# Edite .env e adicione GITHUB_TOKEN=ghp_xxx
```

### 4. Inicie o MCP

**Servidor stdio (recomendado para Claude Desktop):**

```bash
node dist/server.js
```

**Servidor HTTP (Streamable HTTP):**

```bash
MCP_SERVER_URL=http://localhost:8765 npm run serve:http
# Porta padrão: http://localhost:8765
```

---

## 🤖 Conectores MCP

O meumcp suporta conectores para múltiplos agentes LLM:

| Client | Transport | Configuração |
|--------|-----------|--------------|
| Claude Desktop | stdio | `node dist/server.js` |
| Claude.ai Web | http | Porta 8765 + OAuth |
| ChatGPT | http | Porta 8765 |
| GitHub Copilot | stdio | `gh copilot install` |
| Hermes Agent | stdio | `hermes` CLI |
| OpenAI Chat | http | Porta 8766 |
| Anthropic Claude | http | Porta 8767 |

### Configuração via CLI

```bash
# Listar conectores
npm run cli -- list-connectors

# Obter configuração de um conector
npm run cli -- get-connector --client claude

# Configurar porta personalizada
npm run cli -- configure-connector --client claude --port 9000 --transport http
```

---

## 🧠 Tools MCP expostas (12)

| Tool | Descrição |
|------|-------------|
| `get_context` | Contexto unificado: knowledge + rules + MCPs |
| `search_knowledge` | Busca full-text em knowledge canonical |
| `get_rules` | Carrega hierarchical rules (master + agent-specific) |
| `check_rule` | Verifica se uma action é permitida |
| `get_agent` | Identidade de agentes |
| `list_mcps` | Lista MCPs conhecidos + status HTTP |
| `get_system` | Stats do servidor (uptime, etc.) |
| `get_llm_rules` | Rules LLM canônicas |
| `list_connectors` | Lista conectores disponíveis |
| `get_connector` | Detalhes de conector específico |
| `configure_connector` | Configura um conector |
| `github_auth` | Operações de auth GitHub (status, validate, sync, release) |

---

## 🔍 MCP Keyhunter

O **keyhunter** (`scripts/mcp_keyhunter/`) busca novos MCPs gratuitos no GitHub:

1. Busca via GitHub Search API
2. **Filtra apenas licenças free/open-source**: MIT, Apache-2.0, BSD, GPL, ISC, Unlicense
3. Absorve conhecimento (extrai README de cada repo)
4. **Filtra licenças pagas**: agpl/comercial/proprietary são **pulados**
5. Valida HTTP 200 de cada repo
6. Atualiza knowledge canonical + registry

### Cron (2h cycle)

| Trigger | Frequência |
|---------|------------|
| GitHub Actions | `0 */2 * * *` |
| Local cron | `npm run keyhunter` |

---

## 🔄 Update detection (nova sessão)

Em **cada nova sessão**, o meumcp verifica se o keyhunter validou novos MCPs. Se houver novidades:

```
[meumcp] ✨ 3 novos MCPs free foram descobertos pelo keyhunter!
  - github: /repos/owner/awesome-mcp — MIT, 12 estrelas
  - github: /repos/owner/another-mcp — Apache-2.0, 8 estrelas
  → Execute 'meumcp install' para ativar.
```

---

## ⚙️ GitHub OAuth

Para conectar ao GitHub (issues, PRs, releases):

```bash
# Verificar status
npm run cli -- github-auth --action status

# Validar token
npm run cli -- github-auth --action validate

# Sync automático
npm run cli -- github-auth --action sync
```

---

## 📁 Estrutura

```
meumcp/
├── src/
│   ├── server.ts          # MCP principal (12 tools)
│   ├── http-handler.ts    # HTTP + OAuth endpoints
│   ├── cli.ts             # CLI interativa
│   └── connectors/       # Plugins de conexão
├── rules/canonical/      # Regras LLM canônicas
├── knowledge/
│   ├── canonical/         # MCPs descobertos
│   └── generated/
│       └── mcp_registry.json
├── mcps/                  # Registry de MCPs
├── scripts/mcp_keyhunter/
├── .github/workflows/
└── tests/                 # Jest tests
```

---

## 🧪 Desenvolvimento

```bash
npm run dev      # watch (tsx)
npm run build    # TypeScript compile
npm test         # Jest (10 tests)
npm run lint     # ESLint
npm run format   # Prettier
```

---

## 🔒 OAuth 2.0 / Claude.ai Integration

O meumcp implementa OAuth 2.0 conforme especificação RFC 9728:

| Endpoint | Função |
|----------|--------|
| `/.well-known/oauth-protected-resource` | Metadata OAuth para descoberta Claude.ai |
| `/mcp` | Endpoint principal MCP (Streamable HTTP) |

### Metadata Suportada

```json
{
  "resource": "https://claude.ai/mcp/meumcp",
  "authorization_servers": ["https://auth.claude.ai"],
  "scopes_supported": ["read", "write", "tools"],
  "bearer_methods_supported": ["header"],
  "resource_signing_alg_values_supported": ["RS256", "ES256"]
}
```

---

## 🪪 Licença

MIT — parte da infraestrutura AI do @CanalQb.

## 🔄 Release Notes (auto)

<!-- release-notes-start -->
# Notas da Versão — keyhunter-%Y> (HEAD -> main, origin/main)b4956416fb2e0def6c13c3bd96dd619997ce2186%MHEAD

Changelog automático (gerado pelas ações do GitHub):

- (nenhuma mudança detectada via git log)

<!-- release-notes-end -->

## MCPs Descoveltos pelo Keyhunter

| 2027-01-02T04:35:59.022Z | natsu1211/GameDevelopKnowledgeBase | 0 | MIT | 200 |

| 2027-01-02T04:35:59.829Z | aceliu451-pixel/transcribe-podcast | 0 | MIT | 200 |

| 2027-01-01T19:21:59.068Z | alfredang/LahLahMarketing | 0 | MIT | 200 |

| 2027-01-01T19:22:00.015Z | abdelrahman-systems/personal_kb | 0 | MIT | 200 |

| 2027-01-01T19:22:00.922Z | imka91/evfilter-cli | 0 | MIT | 200 |

| 2027-01-01T19:22:01.990Z | Ashishpatel2321/linkedin-ai-studio | 0 | MIT | 200 |

| 2027-01-01T05:01:41.956Z | rxliuli/ai-feed-filter | 0 | GPL-3.0 | 200 |

| 2027-01-01T05:01:42.928Z | zzw-rgb/yolov26_topic_ws | 0 | Apache-2.0 | 200 |

| 2027-01-01T05:01:43.973Z | robokicky/songbrowser | 1 | MIT | 200 |

| 2027-01-01T05:01:44.927Z | poornasaiprasanthbojanapu/AI-Video-Editor | 0 | MIT | 200 |

| 2026-12-31T19:25:31.220Z | Ritz407/proofmaths | 0 | MIT | 200 |

| 2026-12-31T19:25:32.758Z | Ronii-web/dokan-save | 0 | MIT | 200 |

| 2026-12-31T19:25:35.443Z | asiyenurd/yorum-radari | 0 | MIT | 200 |

| 2026-12-31T19:25:36.401Z | iamhirusha/paper-collage-history-video | 0 | MIT | 200 |

| 2026-12-31T04:46:36.678Z | Xuzhen-Li/topic-to-keynote | 0 | MIT | 200 |

| 2026-12-31T04:46:39.206Z | Archiewarious/channelworks-open | 0 | MIT | 200 |

| 2026-12-31T04:46:40.811Z | SoledadAki/ros2-bag-peek | 0 | MIT | 200 |

| 2026-12-31T04:46:42.553Z | airdrophunterph/reelforge | 0 | MIT | 200 |

| 2026-12-30T18:57:38.552Z | CyberDi3go/PenguinFrameSorter | 1 | GPL-3.0 | 200 |

| 2026-12-30T18:57:44.546Z | realYanming/yanming-media | 0 | MIT | 200 |

| 2026-12-30T18:57:52.161Z | bhaweshtibrewal/knowledge-base-engineer-agent | 0 | Apache-2.0 | 200 |

| 2026-12-30T18:57:53.207Z | bamba-tsss/dran | 0 | MIT | 200 |

| 2026-12-30T04:41:07.206Z | vic-work001/vic-ai-topic-skill | 0 | MIT | 200 |

| 2026-12-30T04:41:08.127Z | Statera-Workshop/FEAT_SemiDense_TopicFM | 0 | MIT | 200 |

| 2026-12-29T19:32:19.462Z | Engr-AmmarHassan/Editor-Director-Skill | 1 | MIT | 200 |

| 2026-12-29T05:40:38.225Z | PortalBaconJ/TopicosBI-proyecto-mongodb-A | 0 | MIT | 200 |

| 2026-12-29T05:40:41.163Z | DhruvDagarREAL/CounterProofs | 0 | MIT | 200 |

| 2026-12-29T05:40:45.388Z | sanjay-s-far/Kafka-MAT | 0 | Apache-2.0 | 200 |

| 2026-12-29T05:40:46.340Z | RisingBlind/agent-briefing-team | 0 | MIT | 200 |

| 2026-12-28T21:54:42.900Z | rick0101/llm_university_project | 0 | MIT | 200 |

| 2026-12-28T21:54:44.873Z | MuhammadAbuzarKhakwani/feedbacklens | 0 | MIT | 200 |

| 2026-12-28T21:54:46.837Z | logeshlodi/learn-index | 0 | MIT | 200 |

| 2026-12-28T21:54:47.758Z | lsszz2100/research-brief-kit | 0 | MIT | 200 |

| 2026-12-28T21:54:49.666Z | anthonygsilver/localwiki | 0 | MIT | 200 |

| 2026-12-28T04:24:38.009Z | Spirittocrack/hbpjmd | 0 | MIT | 200 |

| 2026-12-28T04:24:39.376Z | dfinance2005-a11y/pagehop | 0 | MIT | 200 |

| 2026-12-28T04:24:40.421Z | sammyview80/fast3d-shorts | 0 | MIT | 200 |

| 2026-12-28T04:24:41.512Z | chenningxi/topic-expert | 0 | MIT | 200 |

| 2026-12-28T04:24:42.677Z | amnn/pi-later | 0 | Apache-2.0 | 200 |

| 2026-12-27T17:43:03.186Z | shobhitverma/driftogram | 0 | Apache-2.0 | 200 |

| 2026-12-27T17:43:04.912Z | poornasaiprasanthbojanapu/ai-explainer-video-maker | 0 | MIT | 200 |

| 2026-12-27T17:43:07.363Z | uasneppy/support-bot | 0 | MIT | 200 |

| 2026-12-27T03:57:03.202Z | wangmiao8798/hot-topic-talking-head-skill | 0 | MIT | 200 |

| 2026-12-26T17:14:25.838Z | Olexan-art/gllmolfar-cli | 0 | Apache-2.0 | 200 |

| 2026-12-26T17:14:26.806Z | RafaelChatz/learn-once-skill | 0 | MIT | 200 |

| 2026-12-26T17:14:30.571Z | ADITHYASNAIR2021/linkedin-video-factory | 0 | MIT | 200 |

| 2026-12-26T17:14:31.496Z | biliplugins/wp-plugin-agent | 0 | MIT | 200 |

| 2026-12-26T04:17:19.170Z | ankitpandey2708/ai-shorts-generator | 0 | MIT | 200 |

| 2026-12-26T04:17:20.243Z | BlackDiamond7376/AirForze | 0 | MIT | 200 |

| 2026-12-25T18:13:57.373Z | aavi4502-pixel/gate-da-planner | 0 | MIT | 200 |

| 2026-12-25T18:13:58.335Z | greenpanda-lol/study-deck | 0 | MIT | 200 |

| 2026-12-25T18:13:59.160Z | pradeep-0918/gate-da-2027-studio | 0 | MIT | 200 |

| 2026-12-25T18:14:01.715Z | kahngjoonkoh/idea-skill | 0 | Apache-2.0 | 200 |

| 2026-12-25T18:14:02.644Z | tao-lk/pytbci | 0 | Apache-2.0 | 200 |

| 2026-12-25T18:14:03.664Z | chandan632/lets-learn-python | 0 | MIT | 200 |

| 2026-12-25T04:19:23.945Z | xavl369/autonomous-research-agent | 0 | MIT | 200 |

| 2026-12-25T04:19:24.890Z | kuroamescript/neon-band | 1 | MIT | 200 |

| 2026-12-24T18:12:58.801Z | sahilahmed21/mchrag | 0 | MIT | 200 |

| 2026-12-24T18:12:59.920Z | RiccardoSturla/tubesift | 0 | MIT | 200 |

| 2026-12-24T04:38:44.092Z | Nayun716/deep-research-evidence-skill | 0 | MIT | 200 |

| 2026-12-23T18:34:46.508Z | vanshsharma69/archive-doc-films | 0 | MIT | 200 |

| 2026-12-23T04:31:35.979Z | 1088766-sketch/wuhiufan-topic-distill | 0 | MIT | 200 |

| 2026-12-23T04:31:38.887Z | BenFrohman/x-draft-queue | 0 | MIT | 200 |

| 2026-12-22T18:39:22.796Z | tysirai/literature | 0 | Apache-2.0 | 200 |

| 2026-12-22T18:39:23.922Z | 7s4r/seo-topic-clusters | 0 | MIT | 200 |

| 2026-12-22T18:39:25.183Z | linson007/depvoyage | 0 | MIT | 200 |

| 2026-12-22T18:39:26.299Z | iledesma08/learn | 0 | MIT | 200 |

| 2026-12-22T18:39:27.353Z | dmeteo/coursework-topics-dapp | 0 | MIT | 200 |

| 2026-12-22T18:39:30.469Z | RyderAsKing/Treetise | 0 | MIT | 200 |

| 2026-12-21T20:43:02.763Z | domainus/ardia-plugins | 0 | MIT | 200 |

| 2026-12-21T20:43:03.703Z | qua1ken/ha-dashboard-sync | 0 | MIT | 200 |

| 2026-12-21T20:43:05.482Z | yaminii-sahu/StudyQuest | 0 | MIT | 200 |

| 2026-12-20T16:42:21.012Z | trendpulseus/trendpulse-content-calendar | 0 | MIT | 200 |

| 2026-12-20T16:42:22.986Z | mmd-kad/PaperBoy | 1 | MIT | 200 |

| 2026-12-20T16:42:23.993Z | yell0wfl4sh/pulse24-ai-news-tv | 0 | MIT | 200 |

| 2026-12-20T16:42:24.988Z | janluca22467/readme-glowup | 0 | MIT | 200 |

| 2026-12-20T16:42:26.061Z | Himanshu-2005-code/examlens | 0 | MIT | 200 |

| 2026-12-20T16:42:29.117Z | Ahsrah-09/Perceptron-loan-approval | 0 | MIT | 200 |

| 2026-12-20T03:20:38.181Z | zhengas2o3/lda-lab | 0 | MIT | 200 |

| 2026-12-20T03:20:39.087Z | mayakaimitchell/good-soup | 0 | MIT | 200 |

| 2026-12-20T03:20:41.751Z | harry-water/topicboard-hub-mcp | 0 | MIT | 200 |

| 2026-12-19T16:26:02.093Z | harry-water/topicboard-mcp | 0 | MIT | 200 |

| 2026-12-19T16:26:08.134Z | RR2000/quiz-backend | 0 | MIT | 200 |

| 2026-12-19T16:26:09.134Z | wuduozhi/orca-feishu-bridge | 0 | MIT | 200 |

| 2026-12-19T03:37:55.742Z | ryanjsisson/yt-research-pipeline | 0 | MIT | 200 |

| 2026-12-18T17:16:50.059Z | qian0423/ai-discussion-forum | 0 | MIT | 200 |

| 2026-12-18T03:41:29.211Z | alizeidan06/Grok-Topic-Finder | 0 | MIT | 200 |

| 2026-12-18T03:41:31.704Z | vbc-official/res-feynman-concept-explainer | 0 | MIT | 200 |

| 2026-12-18T03:41:32.854Z | vbc-official/seo-topical-authority-hub-spoke | 0 | MIT | 200 |

| 2026-12-18T03:41:34.056Z | vbc-official/mkt-seo-keyword-topic-cluster | 0 | MIT | 200 |

| 2026-12-17T17:33:17.087Z | TommyJC/ConditionalTopicUpdater | 0 | MPL-2.0 | 200 |

| 2026-12-17T17:33:19.149Z | CodeAndroid1590/claude-faceless-shorts | 0 | MIT | 200 |

| 2026-12-17T17:33:21.351Z | guma-robots/unitree-sdk2-topic-hz-watchdog | 0 | MIT | 200 |

| 2026-12-17T04:22:41.228Z | frog8174/lantern | 0 | MIT | 200 |

| 2026-12-17T04:22:42.250Z | apexhive-hq/chatatlas | 0 | MIT | 200 |

| 2026-12-16T20:42:17.428Z | certifeidbxg-max/videoslater | 0 | MIT | 200 |

| 2026-12-16T05:29:59.825Z | kmtalha/research-agent-skills | 0 | MIT | 200 |

| 2026-12-16T05:30:01.015Z | AI-Observor/obs-talk-studio | 0 | MIT | 200 |

| 2026-12-15T09:21:21.529Z | Dodai0419/course-book-pair | 0 | MIT | 200 |

| 2026-12-15T09:21:26.275Z | Crawlora-org/crawlora-threads | 0 | MIT | 200 |

| 2026-12-14T03:05:52.889Z | nathanxli/study-drills-skill | 0 | MIT | 200 |

| 2026-12-14T03:05:53.828Z | Sobicus/content-agent | 0 | MIT | 200 |

| 2026-12-14T03:05:54.815Z | qinkanchuan-spec/video-studio | 0 | MIT | 200 |

| 2026-12-14T03:05:58.008Z | dominiclau2002/news-agent | 0 | MIT | 200 |

| 2026-12-13T03:46:37.501Z | bitscoid/bits-narasi | 0 | MIT | 200 |

| 2026-12-13T03:46:43.743Z | mmc-cube/ai-trend-radar | 0 | GPL-3.0 | 200 |

| 2026-12-12T04:58:43.038Z | zuxylopq/genlayer-sentiment-oracle | 0 | MIT | 200 |

| 2026-12-12T04:58:44.064Z | taobinxian/im-copilot | 0 | MIT | 200 |

| 2026-12-12T04:58:45.032Z | nitigyacse-rgb/Student-Resume-Analyzer | 0 | MIT | 200 |

| 2026-12-12T04:58:46.859Z | Diwxvfx/Haku-AI | 0 | MIT | 200 |

| 2026-12-12T04:58:47.776Z | wilsonceron/short-text-topic-modeling | 0 | MIT | 200 |

| 2026-12-11T05:09:05.205Z | tao-lk/pylda | 0 | LGPL-2.1 | 200 |

| 2026-12-11T05:09:08.082Z | Rysopanha-Lim-developer/flash-sale-system-backend | 0 | MIT | 200 |

| 2026-12-11T05:09:12.852Z | CaiJichang212/github-readme-writer | 0 | MIT | 200 |

| 2026-12-10T02:12:30.786Z | ProtatoCode/video-explainer | 0 | MIT | 200 |

| 2026-12-09T09:11:07.737Z | jedi-knights/holocron-ui | 0 | MIT | 200 |

| 2026-12-08T22:57:53.851Z | sathvik-gorle/video-studio | 0 | MIT | 200 |

| 2026-12-08T01:07:43.065Z | recjustin7-collab/Get_X_Favorites | 0 | MIT | 200 |

| 2026-12-08T01:07:45.055Z | iktorkosyak/abiextract | 0 | MIT | 200 |

| 2026-12-08T01:07:45.991Z | Mamoo85/nih-grants-awarded-python | 0 | MIT | 200 |

| 2026-12-07T05:50:44.626Z | theluckystrike/ukhsa-public-health-epidemiology-mcp | 0 | MIT | 200 |

| 2026-12-07T05:50:49.469Z | Vaibhav007-star/research-paper-assistant | 0 | MIT | 200 |

| 2026-12-06T19:46:45.264Z | sdeystack/learn-anything-eli5 | 0 | MIT | 200 |

| 2026-12-06T19:46:47.795Z | loning/l4h-ci-57-topic-acceptance | 0 | Apache-2.0 | 200 |

| 2026-12-06T19:46:49.599Z | amitbaz/brosplain | 0 | MIT | 200 |

| 2026-12-06T19:46:51.297Z | Tarun070/pyq-radar | 0 | MIT | 200 |

| 2026-12-06T19:46:53.261Z | Balajiig/CloneMotion | 0 | MIT | 200 |

| 2026-12-06T19:46:54.180Z | rayhan354/wavesline-irl | 0 | MIT | 200 |

| 2026-12-05T19:47:24.013Z | iamdonggun/saved-posts-sorter | 0 | MIT | 200 |

| 2026-12-05T19:47:24.911Z | HunainDanish/faceless-video-maker | 0 | MIT | 200 |

| 2026-12-05T19:47:25.941Z | chaseliles/math-lab | 0 | MIT | 200 |

| 2026-12-05T19:47:34.996Z | GreeenG/claude-telegram-connector | 0 | MIT | 200 |

| 2026-12-05T05:44:02.571Z | andrew-myers-collab/sparkplug-decoder-py | 0 | MIT | 200 |

| 2026-12-04T12:36:02.558Z | makseq/konvolut | 0 | Apache-2.0 | 200 |

| 2026-12-04T12:36:10.135Z | mindfn/hostlet | 1 | MIT | 200 |

| 2026-12-04T12:36:13.209Z | yugot-coder/u-kangdanker-the-one-line-laugh-off-2ad8b2c9 | 0 | MIT | 200 |

| 2026-12-03T14:21:08.134Z | Vibhav-Aggarwal/grounded-or-not | 0 | MIT | 200 |

| 2026-12-03T14:21:09.311Z | shevlyakova-seo/topicpane | 0 | MIT | 200 |

| 2026-12-02T09:59:21.726Z | AceOfWands/opencode-zookeeper | 0 | MIT | 200 |

| 2026-12-02T09:59:23.204Z | tugkanpilka/topic-scout | 0 | MIT | 200 |

| 2026-12-02T09:59:26.122Z | Arshadiqball/conference-topic-list | 0 | MIT | 200 |

| 2026-12-02T09:59:27.132Z | liuyewang/hotlens-mcp | 0 | MIT | 200 |

| 2026-12-02T09:59:32.368Z | Zack-evo/gre-issue-practice | 0 | MIT | 200 |

| 2026-12-02T09:59:33.681Z | dragonforce2010/roam-power-weekly-review | 0 | MIT | 200 |

| 2026-12-02T09:59:36.071Z | yier-lau/yier-topic-selection | 0 | MIT | 200 |

| 2026-12-01T00:51:57.292Z | joeoliveimpact/real-reel-skill | 0 | MIT | 200 |

| 2026-12-01T00:51:58.490Z | youssefdahroug/ai-news-topic-classifier | 0 | MIT | 200 |

| 2026-11-30T05:48:25.172Z | Dr-Titus100/titus-scraper | 0 | MIT | 200 |

| 2026-11-30T05:48:26.363Z | NoelKhan/home-studio-app | 0 | MIT | 200 |

| 2026-11-30T05:48:27.384Z | mz-dev/Otto2mation | 0 | MIT | 200 |

| 2026-11-30T05:48:32.648Z | i-mohit-malik/ros2-jazzy-from-scratch | 0 | MIT | 200 |

| 2026-11-28T19:27:56.144Z | liferes/repofresh | 0 | MIT | 200 |

| 2026-11-28T19:27:56.943Z | micharthy/campi | 0 | MIT | 200 |

| 2026-11-28T19:27:57.829Z | mambalabsdev/mcp-github-repo-search | 0 | MIT | 200 |

| 2026-11-28T19:28:00.813Z | Boursyt/homelab-alerting-bots | 0 | MIT | 200 |

| 2026-11-28T19:28:01.628Z | mahfuzhasanreza/CrackIt | 0 | MIT | 200 |

| 2026-11-28T19:28:02.385Z | Eyal-Elbaz/BrainMash | 0 | MIT | 200 |

| 2026-11-28T19:28:04.754Z | bzenky/summa | 0 | MIT | 200 |

| 2026-11-28T19:28:05.672Z | abigailhaddad/data-story-template | 0 | MIT | 200 |

| 2026-11-27T20:35:36.788Z | msvdsudarsan/hb-yield-level-set | 0 | MIT | 200 |

| 2026-11-27T20:35:37.648Z | abigailhaddad/data-stories | 0 | MIT | 200 |

| 2026-11-27T20:35:41.797Z | KhaledDawod88/pmp-post-kit | 0 | MIT | 200 |

| 2026-11-27T20:35:42.697Z | KhaledDawod88/study-sprint-planner | 0 | MIT | 200 |

| 2026-11-27T06:20:25.052Z | SocQAPI/open-social-listening | 0 | MIT | 200 |

| 2026-11-27T06:20:30.413Z | tuanduy35399/ml-research-agent | 0 | MIT | 200 |

| 2026-11-26T20:50:38.709Z | zyecheng/agy-home-server | 0 | BSD-3-Clause | 200 |

| 2026-11-26T20:50:43.212Z | MaxIIMS/Search-Info | 0 | MIT | 200 |

| 2026-11-26T20:50:44.447Z | Tigapandax/judge-laugh-email-akun1 | 0 | MIT | 200 |

| 2026-11-25T20:58:00.169Z | Really-y/verified-research | 0 | Apache-2.0 | 200 |

| 2026-11-25T20:58:02.738Z | hardikgoel7/nse-backtest-risk-framework | 0 | MIT | 200 |

| 2026-11-25T20:58:05.719Z | Attilio-Di-Vicino/organize-skill | 0 | MIT | 200 |

| 2026-11-25T20:58:07.506Z | PaiSuryaDarshan/research-agent | 0 | MIT | 200 |

| 2026-11-25T20:58:09.565Z | MrMixaDj32/llm-assistant-multilevel-guard | 0 | MIT | 200 |

| 2026-11-25T06:39:06.374Z | rp4ri/open-hanademi | 0 | MIT | 200 |

| 2026-11-24T21:51:23.384Z | etehofk1-ops/desktop-session-namer | 0 | MIT | 200 |

| 2026-11-24T21:51:26.460Z | rachelhong-marketing/b2b-content-strategy-assistant | 0 | MIT | 200 |

| 2026-11-24T21:51:27.737Z | liviuxyz-ctrl/chaptermind | 0 | MIT | 200 |

| 2026-11-24T21:51:28.697Z | bkalbaraq/arabic-translationese-detector | 0 | MIT | 200 |

| 2026-11-24T08:00:36.604Z | VishalSanu/multi-agent-deep-researcher | 0 | MIT | 200 |

| 2026-11-24T08:00:39.764Z | Michaelis105/navi-whisper | 0 | MIT | 200 |

| 2026-11-24T08:00:40.673Z | deeppatel99/shortpilot | 0 | MIT | 200 |

| 2026-11-24T08:00:41.598Z | red-xz/shorts-factory | 0 | MIT | 200 |

| 2026-11-23T23:15:50.293Z | jarcokpahang5-ai/solmara-first-thought | 0 | MIT | 200 |

| 2026-11-23T23:15:54.431Z | janschachtschabel/topic-page-reranking | 0 | Apache-2.0 | 200 |

| 2026-11-23T23:15:55.666Z | intemu2/one-line-laugh | 0 | MIT | 200 |

| 2026-11-23T23:15:56.760Z | feymarl2/one-line-laugh-20261124 | 0 | MIT | 200 |

| 2026-11-23T23:16:01.623Z | DiamonDinoia/skill-learn-anything | 0 | MIT | 200 |

| 2026-11-23T23:16:08.541Z | Parad0x-Labs/vool-browser | 0 | MIT | 200 |

| 2026-11-23T05:21:25.383Z | oscarpoudel/mujoco-learning | 0 | MIT | 200 |

| 2026-11-23T05:21:27.246Z | barahona06/contexto-geek | 0 | Apache-2.0 | 200 |

| 2026-11-22T18:57:03.553Z | Koalalive/neurodaily-topic-profile | 1 | Apache-2.0 | 200 |

| 2026-11-22T18:57:05.216Z | balazsarany9619/brain-starter-kit | 0 | MIT | 200 |

| 2026-11-22T18:57:06.852Z | Karvy-Singh/Reddit-Sentiment | 0 | MIT | 200 |

| 2026-11-22T18:57:07.773Z | kevinscooke/the-ledger | 0 | MIT | 200 |

| 2026-11-22T04:43:20.516Z | Dami2ky/atrail | 0 | MIT | 200 |

| 2026-11-22T04:43:22.228Z | nobrerafael521-svg/insightlens | 0 | MIT | 200 |

| 2026-11-21T18:36:15.078Z | Kevin29Johnson/PaperGraph | 0 | MIT | 200 |

| 2026-11-21T05:16:57.481Z | jdubb118/study-loop | 0 | MIT | 200 |

| 2026-11-20T19:31:45.227Z | osnjunior91/ai-review-manager | 0 | MIT | 200 |

| 2026-11-20T19:31:47.545Z | 0xAkashic/documentary-video-skill | 0 | MIT | 200 |

| 2026-11-20T19:31:48.676Z | Wellesley-CS315/week12-fri | 0 | CC0-1.0 | 200 |

| 2026-11-20T19:31:50.827Z | Rahilyw/foundry-iq-agentic-retrieval | 0 | MIT | 200 |

| 2026-11-19T19:52:26.698Z | Pratix005/Securegent | 0 | Apache-2.0 | 200 |

| 2026-11-19T19:52:27.894Z | rocky2397/disclosure-diff | 0 | MIT | 200 |

| 2026-11-19T05:36:59.819Z | m-shahmeer-kz/viral-trend-predictor | 0 | MIT | 200 |

| 2026-11-18T05:38:29.105Z | ogmanojdev/cfa-edurev-analysis | 0 | MIT | 200 |

| 2026-11-17T20:22:19.402Z | TeacherEvan/surgical-media | 0 | MIT | 200 |

| 2026-11-17T20:22:22.482Z | kalgo4444/abugent | 0 | MIT | 200 |

| 2026-11-17T20:22:27.845Z | jonathanwa01/diameter-processor | 0 | MIT | 200 |

| 2026-11-17T20:22:28.957Z | star-anonymus/kahanio | 0 | GPL-3.0 | 200 |

| 2026-11-17T20:22:30.132Z | Benji7z/meimeibot | 0 | MIT | 200 |

| 2026-11-17T06:10:16.278Z | saojiashutosh/Intervio | 0 | MIT | 200 |

| 2026-11-16T21:31:48.125Z | kug-dev/ai-chat-toolkit | 0 | MIT | 200 |

| 2026-11-16T21:31:49.484Z | DovahkiinYuzuko/briefing-board | 0 | MIT | 200 |

| 2026-11-16T04:25:05.895Z | kingofmit/openlex | 0 | MIT | 200 |

| 2026-11-16T04:25:07.068Z | tjmustard/redletter | 0 | MIT | 200 |

| 2026-11-16T04:25:14.209Z | restrepo/citation-topics | 0 | MIT | 200 |

| 2026-11-15T18:23:45.237Z | ScrapeUnblocker/google-news-brief | 0 | MIT | 200 |

| 2026-11-15T04:28:37.721Z | infantileiron/interview-topics-7631 | 0 | MIT | 200 |

| 2026-11-14T17:35:17.928Z | tazbirs/talking-head-editor | 1 | MIT | 200 |

| 2026-11-14T04:38:28.055Z | infantileiron/interview-topics-8704 | 0 | MIT | 200 |

| 2026-11-14T04:38:29.040Z | mickyyang-1407/daily-video | 0 | MIT | 200 |

| 2026-11-14T04:38:30.840Z | samqin123/market-research-skills | 0 | MIT | 200 |

| 2026-11-14T04:38:31.775Z | lNamelessl/deepseek-research-railway-template | 0 | MIT | 200 |

| 2026-11-13T19:05:44.528Z | scavio-ai/trendscout-radar | 0 | MIT | 200 |

| 2026-11-13T19:05:45.431Z | knyghty/downloads-organiser | 0 | MIT | 200 |

| 2026-11-13T19:05:46.513Z | zch6a/iclr-scores | 0 | MIT | 200 |

| 2026-11-13T19:05:49.035Z | zch6a/venue-atlas | 0 | MIT | 200 |

| 2026-11-13T19:05:50.865Z | infantileiron/interview-topics-2625 | 0 | MIT | 200 |

| 2026-11-13T19:05:52.972Z | kartik-joshi/local-model-behavior-audit | 0 | MIT | 200 |

| 2026-11-13T04:43:34.958Z | eli-ovops/media-topic-e4be03d327 | 0 | MIT | 200 |

| 2026-11-13T04:43:35.856Z | eli-ovops/media-topic-e41dcd76a5 | 0 | MIT | 200 |

| 2026-11-13T04:43:36.856Z | eli-ovops/media-topic-c5da57d69c | 0 | MIT | 200 |

| 2026-11-13T04:43:37.860Z | eli-ovops/media-sun-shao-interview | 0 | MIT | 200 |

| 2026-11-13T04:43:39.806Z | SathveekaranK/audienceiq | 0 | MIT | 200 |

| 2026-11-13T04:43:40.641Z | infantileiron/interview-topics-3854 | 0 | MIT | 200 |

| 2026-11-13T04:43:41.551Z | LeSaRDe/zombie_game_simulation | 0 | MIT | 200 |

| 2026-11-12T19:26:50.127Z | stardust111111/plugins-claude_sessionhistory | 0 | MIT | 200 |

| 2026-11-12T19:26:51.238Z | sloik/agent-file-board-integrations | 0 | MIT | 200 |

| 2026-11-12T19:26:53.787Z | Kasia420/lost_in_translation | 0 | MIT | 200 |

| 2026-11-12T05:27:50.349Z | mishraxharshit/AI-Student-Weakness-Detector-for-Maths-Physics | 0 | MIT | 200 |

| 2026-11-11T19:09:52.611Z | atharv01h/Stickman-Studio | 1 | MIT | 200 |

| 2026-11-11T19:09:55.533Z | danieltak/MQTT-Broker | 0 | MIT | 200 |

| 2026-11-11T04:18:12.824Z | BaintyKaur/LunarGrid_Explorer | 0 | MIT | 200 |

| 2026-11-11T04:18:15.001Z | narayana006/kafka-partition-skew | 0 | MIT | 200 |

| 2026-11-11T04:18:16.998Z | Kino-Studios/CINE-Interfaces | 0 | GPL-3.0 | 200 |

| 2026-11-10T19:13:47.648Z | VedSoni-dev/deckhand | 0 | MIT | 200 |

| 2026-11-10T05:41:29.463Z | narayana006/kafka-config-diff | 0 | MIT | 200 |

| 2026-11-10T05:41:30.431Z | narayana006/kafka-topic-auditor | 0 | MIT | 200 |

| 2026-11-09T21:51:31.435Z | Monkeydscraping/social-comments-sentiment | 0 | MIT | 200 |

| 2026-11-09T21:51:33.677Z | shruthe-builds/spam-classifier | 0 | MIT | 200 |

| 2026-11-09T21:51:34.854Z | Cooperyichen/private-topic-clipper | 0 | MIT | 200 |

| 2026-11-09T04:14:41.672Z | nguyencaotai1969/telegram-bot-router | 0 | MIT | 200 |

| 2026-11-09T04:14:42.731Z | LiangGou/simulation-explainer-video | 0 | MIT | 200 |

| 2026-11-08T17:30:07.761Z | Hakian14/llm-response-evaluation-toolkit | 0 | MIT | 200 |

| 2026-11-08T17:30:08.755Z | Hakian14/crm-erp-etl-pipeline | 0 | MIT | 200 |

| 2026-11-08T17:30:09.598Z | Hakian14/omnichannel-retail-powerbi | 0 | MIT | 200 |

| 2026-11-08T17:30:10.444Z | kiamesdavies/earshot | 0 | MIT | 200 |

| 2026-11-08T17:30:12.325Z | sakib142/tasawwur | 0 | MIT | 200 |

| 2026-11-08T03:58:34.249Z | ghanendrasahu/production-engineering | 0 | MIT | 200 |

| 2026-11-08T03:58:35.857Z | avm-sistemas/my-mcp-server-storage | 0 | GPL-3.0 | 200 |

| 2026-11-07T17:18:29.462Z | lfoletti/newskit | 0 | MIT | 200 |

| 2026-11-07T17:18:31.712Z | szmlb/ros2-topic-peek | 0 | Apache-2.0 | 200 |

| 2026-11-07T04:15:52.368Z | rosendocamal/advanced-programming-topics | 0 | MIT | 200 |

| 2026-11-07T04:15:54.300Z | Leo2183/paperpulse | 0 | MIT | 200 |

| 2026-11-07T04:15:55.234Z | phanthanhdieulinh/study-atlas | 0 | MIT | 200 |

| 2026-11-06T18:47:11.168Z | model-bender/claudex-learn | 0 | MIT | 200 |

| 2026-11-06T18:47:12.100Z | KI-Schleswig-Holstein/gap-finder | 0 | MIT | 200 |

| 2026-11-06T18:47:14.116Z | anneheartrecord/weread-atlas | 0 | MIT | 200 |

| 2026-11-06T04:47:11.412Z | qilaidev/tg-channel-analyzer | 0 | MIT | 200 |

| 2026-11-06T04:47:13.506Z | LinyiAIGC/ai-workspace-kit | 0 | MIT | 200 |

| 2026-11-05T04:47:37.419Z | johnnygodsa/agentic-video-studio | 0 | MIT | 200 |

| 2026-11-05T04:47:41.635Z | on-retryx/trendhound | 0 | MIT | 200 |

| 2026-11-04T19:15:13.625Z | alexccastilho/gclaude-indexer | 0 | GPL-3.0 | 200 |

| 2026-11-04T19:15:17.242Z | alex-quiterio/precog-trend-radar | 0 | MIT | 200 |

| 2026-11-04T04:31:17.688Z | CloudCorpRecords/knowdrift | 0 | MIT | 200 |

| 2026-11-04T04:31:18.645Z | chickenfeetbatman/streamlet-kafka-lite | 0 | MIT | 200 |

| 2026-11-04T04:31:20.483Z | jasveerai88/creator-dedupe | 0 | MIT | 200 |

| 2026-11-04T04:31:21.417Z | reer-robotics/knowledge-graph | 0 | MIT | 200 |

| 2026-11-03T18:57:17.982Z | kairos-industries/varve | 0 | MIT | 200 |

| 2026-11-03T04:59:40.445Z | disit-tech/viral-scout | 0 | MIT | 200 |

| 2026-11-02T03:58:26.785Z | moises-cisneros/Proyecto-1-Topicos | 0 | MIT | 200 |

| 2026-11-02T03:58:27.584Z | joshuah-1998/tesla-overlay | 1 | MIT | 200 |

| 2026-11-02T03:58:28.392Z | prayashcloud/axomiya-study-companion | 3 | MIT | 200 |

| 2026-11-02T03:58:29.178Z | CloudCorpRecords/textgraph | 0 | MIT | 200 |

| 2026-11-02T03:58:30.019Z | jaganrao03/library-tidy | 0 | MIT | 200 |

| 2026-11-01T17:31:53.575Z | ArtomYuan/dsh-caduceus | 0 | MIT | 200 |

| 2026-11-01T03:54:49.570Z | jwiegley/agent-mail | 0 | BSD-3-Clause | 200 |

| 2026-11-01T03:54:50.415Z | muhdammar-azizan/uthm-codeverse-ai-powered-python | 0 | MIT | 200 |

| 2026-10-31T16:42:06.803Z | sfohr/easytopics | 0 | MIT | 200 |

| 2026-10-31T16:42:07.782Z | CarlosSalasMacias/BiblioTopic | 0 | MIT | 200 |

| 2026-10-31T16:42:08.636Z | danielw-sudo/agentuto | 0 | MIT | 200 |

| 2026-10-31T03:45:59.767Z | tradernonymous/tikbot | 0 | Apache-2.0 | 200 |

| 2026-10-30T17:38:18.928Z | texno2816-creator/ResearchLens | 0 | MIT | 200 |

| 2026-10-30T17:38:20.813Z | Ai-deparments/hr-agent-live-test | 0 | MIT | 200 |

| 2026-10-30T04:01:27.451Z | GeojoL/-wsearch | 0 | MIT | 200 |

| 2026-10-30T04:01:28.595Z | BioX-NKU/HERTA | 0 | MIT | 200 |

| 2026-10-29T17:55:12.251Z | HypeR-Proj/ci | 0 | Apache-2.0 | 200 |

| 2026-10-29T17:55:15.583Z | antoineib28/topic-radar | 0 | MIT | 200 |

| 2026-10-29T03:59:59.273Z | ejblhj-ui/topic-file-finder | 0 | MIT | 200 |

| 2026-10-28T03:39:53.115Z | mohamedharhash/operator-layer-ros2 | 0 | MIT | 200 |

| 2026-10-28T03:39:53.889Z | janozeli/rankgrep | 0 | MIT | 200 |

| 2026-10-28T03:39:54.760Z | Daejun/mind-stack | 0 | MIT | 200 |

| 2026-10-28T03:40:00.792Z | Sentimenta1ist/x-scout | 0 | MIT | 200 |

| 2026-10-27T17:17:53.951Z | actogram/scholar-mcp | 0 | MIT | 200 |

| 2026-10-27T17:17:55.657Z | pulkitkomal/trends-analyser | 0 | MIT | 200 |

| 2026-10-27T17:17:57.711Z | PastorD/rosbag-timeline | 0 | Apache-2.0 | 200 |

| 2026-10-27T03:24:03.669Z | stevenguyenbt/mega-shot | 0 | MIT | 200 |

| 2026-10-26T02:50:19.360Z | zaulem/citafacil-topicos2 | 0 | MIT | 200 |

| 2026-10-25T15:25:52.173Z | AlejoTechEngineer/miniflix-docker-k8s-lab | 0 | MIT | 200 |

| 2026-10-25T15:25:53.260Z | FarazLabs/ManagedDotNet.SignalR.Topics.Clients | 0 | MIT | 200 |

| 2026-10-25T15:25:55.362Z | chriswang/dsh-conversation-tree | 0 | MIT | 200 |

| 2026-10-25T15:25:56.443Z | DrunkSkipper/claude-tg | 0 | MIT | 200 |

| 2026-10-25T15:25:57.734Z | ryanhyma/librechat-loadlab | 0 | MIT | 200 |

| 2026-10-25T02:51:35.997Z | kaanzapkinus/ompweb-plus | 0 | MIT | 200 |

| 2026-10-24T15:15:59.412Z | MasterYip/InfoHub | 10 | MIT | 200 |

| 2026-10-24T02:58:45.114Z | PusuPav/social-radar | 0 | MIT | 200 |

| 2026-10-23T16:18:46.443Z | Hemanth9336/AWS-Cloud-Engineer-Roadmap | 0 | MIT | 200 |

| 2026-10-23T16:18:48.869Z | Matti-D-Rocketta/actu-to-me | 0 | MIT | 200 |

| 2026-10-23T16:18:49.860Z | ca4219248-blip/reelwright | 0 | MIT | 200 |

| 2026-10-23T16:18:56.446Z | lucaslfa1/omni | 0 | MIT | 200 |

| 2026-10-23T03:01:58.775Z | aiden609906-sketch/code-rendered-video | 1 | MIT | 200 |

| 2026-10-22T03:05:46.746Z | shanshanhappy/ClipFlow | 0 | MIT | 200 |

| 2026-10-21T16:28:34.328Z | Prasanth595/MoneyPrinterTurbo-mirror | 0 | MIT | 200 |

| 2026-10-21T16:28:39.101Z | embit087/loupe | 0 | MIT | 200 |

| 2026-10-21T02:59:49.020Z | shiei/gh-radar | 0 | MIT | 200 |

| 2026-10-20T16:13:35.815Z | aniketks1/tabsprout | 0 | MIT | 200 |

| 2026-10-20T16:13:43.177Z | NagasakiSaki/ai-newsroom | 0 | MIT | 200 |

| 2026-10-20T03:05:06.545Z | ENER90/product-hunt-scraper | 0 | MIT | 200 |

| 2026-10-20T03:05:10.436Z | PatrickNDevelopment/topic-pulse | 0 | MIT | 200 |

| 2026-10-20T03:05:11.585Z | Stelar0720/Proyecto_1_Topicos_II | 0 | MIT | 200 |

| 2026-10-19T18:13:08.514Z | dilipgaikwads/taleforge | 0 | MIT | 200 |

| 2026-10-19T18:13:12.639Z | Shubham-Goswami-06/LabLog | 0 | Apache-2.0 | 200 |

| 2026-10-19T18:13:14.400Z | shrmilamango/longform-video-pipeline | 0 | MIT | 200 |

| 2026-10-19T02:55:06.498Z | Qinhuai8822/account-diagnosis | 0 | MIT | 200 |

| 2026-10-19T02:55:08.727Z | Ravinuthala-Venkata-Siva-Prasad/Wikipedia-Arxiv-Research-Search-Engine | 0 | MIT | 200 |

| 2026-10-18T15:15:44.783Z | taku629/ledgerpilot | 0 | MIT | 200 |

| 2026-10-18T15:15:45.921Z | Suesone/headline | 0 | MIT | 200 |

| 2026-10-18T02:41:57.347Z | GerardWu100/question-bank-prep | 0 | MIT | 200 |

| 2026-10-17T14:50:20.512Z | raiton0902/personal-learning | 0 | MIT | 200 |

| 2026-10-16T02:48:58.968Z | zz4fff/finance4.0 | 0 | MIT | 200 |

| 2026-10-15T16:10:09.611Z | proBieri/dingz-ha-bridge | 0 | MIT | 200 |

| 2026-10-15T16:10:10.827Z | arjha10-max/Agentic-Research-Lab | 0 | MIT | 200 |

| 2026-10-15T16:10:13.771Z | ruhil6789/ai-guardrail | 0 | MIT | 200 |

| 2026-10-15T02:51:46.350Z | millsks/python-practicum | 0 | MIT | 200 |

| 2026-10-15T02:51:48.564Z | savannahx0uybzri53ntk7c-tech/ai-shengyijing | 0 | MIT | 200 |

| 2026-10-14T16:22:02.645Z | Ednah-Rebeccah/social-media-engagement-prediction | 0 | MIT | 200 |

| 2026-10-14T16:22:05.035Z | mi11ione/querschnitt | 0 | Apache-2.0 | 200 |

| 2026-10-14T03:12:57.639Z | OttoPrua/frame-ppt | 0 | Apache-2.0 | 200 |

| 2026-10-14T03:12:58.507Z | assafkip/audio-class | 0 | MIT | 200 |

| 2026-10-13T05:06:12.542Z | sahilhossain27/food-review-analyzer | 0 | MIT | 200 |

| 2026-10-12T20:47:30.965Z | akshaymemane/asd-ste100-teach-skill | 0 | MIT | 200 |

| 2026-10-12T20:47:31.828Z | 2020wmarvil/gloss | 0 | MIT | 200 |

| 2026-10-12T03:56:19.306Z | quz2004/topic-model-count-splitting | 0 | MIT | 200 |

| 2026-10-11T17:13:26.192Z | gtjsq/hermes-topics-memory | 0 | MIT | 200 |

| 2026-10-11T17:13:28.096Z | kotiniiqq/ai-video-pipeline | 0 | MIT | 200 |

| 2026-10-11T03:32:25.155Z | rudzy123/umd-cs4993-systems-capstone | 0 | MIT | 200 |

| 2026-10-10T16:49:32.642Z | lsh523318106-afk/TrendRadar | 0 | GPL-3.0 | 200 |

| 2026-10-10T16:49:35.973Z | 3559413914-spec/astrbot_plugin_topic_router | 1 | MIT | 200 |

| 2026-10-10T16:49:37.774Z | uskanda/smarternews | 0 | MIT | 200 |

| 2026-10-10T16:49:38.489Z | TayHCode/channelrecap | 0 | MIT | 200 |

| 2026-10-10T03:57:47.077Z | Swarajaya/genesis-lab | 0 | MIT | 200 |

| 2026-10-10T03:57:50.312Z | alberthfsmoreira/parolar | 0 | MIT | 200 |

| 2026-10-09T17:52:36.238Z | RolanAlyoubi/Feedlytics | 0 | MIT | 200 |

| 2026-10-08T18:19:18.444Z | Nimesh000/docugen-ai | 0 | MIT | 200 |

| 2026-10-08T04:07:29.337Z | mcp-tool-shop-org/rnd | 0 | MIT | 200 |

| 2026-10-08T04:07:30.544Z | Emutisya/maternity-health-copilot | 0 | MIT | 200 |

| 2026-10-07T18:19:45.342Z | 1027victor/scTIER | 0 | Apache-2.0 | 200 |

| 2026-10-07T18:19:49.236Z | SamShmid/hermes-skeleton | 0 | MIT | 200 |

| 2026-10-06T17:47:35.618Z | Ramakrishna2006/MyMart | 0 | MIT | 200 |

| 2026-10-06T17:47:39.548Z | csjad/content-forge | 0 | MIT | 200 |

| 2026-10-06T04:28:02.361Z | show20130831/YouTube-Learning-Assistant | 0 | MIT | 200 |

| 2026-10-06T04:28:03.174Z | alto-computer/alto-rooms | 0 | MIT | 200 |

| 2026-10-05T03:40:02.257Z | Win-Hao/knowledge-video | 0 | MIT | 200 |

| 2026-10-04T16:19:42.445Z | dwijmistry266-ship-it/ddcet-drill | 1 | MIT | 200 |

| 2026-10-04T16:19:46.024Z | ifnesi/saguin-viewer | 0 | Apache-2.0 | 200 |

| 2026-10-04T03:55:16.547Z | MadanMohan0537/ai-stakeholder-sentiment-analyzer | 0 | MIT | 200 |

| 2026-10-03T15:35:46.388Z | muditsinghbisht/pocket-book | 0 | MIT | 200 |

| 2026-10-03T15:35:49.905Z | LiangRuoYi1223/light_up_LED | 0 | MIT | 200 |

| 2026-10-03T15:35:51.862Z | NoProblUm/dsh-codexlike-projectless | 1 | MIT | 200 |

| 2026-10-02T17:18:07.425Z | d0j/tow | 0 | MIT | 200 |

| 2026-10-02T17:18:08.480Z | kshah200419-create/paperpilot | 0 | MIT | 200 |

| 2026-10-01T17:53:48.984Z | hugoblanc/strato | 0 | MIT | 200 |

| 2026-10-01T17:53:49.842Z | Mikepat711/explainer-video-pipeline | 1 | MIT | 200 |

| 2026-09-30T17:28:18.962Z | Blaiirytale/TKUbuddy | 0 | MIT | 200 |

| 2026-09-30T17:28:21.388Z | Farhan-ux/chat-topic-modeler | 0 | MIT | 200 |

| 2026-09-30T17:28:22.235Z | amirtavakolihaghighi/claude-code-telegram-bridge | 0 | MIT | 200 |

| 2026-09-30T17:28:23.195Z | wally-dk24/trendwatch | 0 | MIT | 200 |

| 2026-09-30T03:38:08.083Z | cyhzzz/topic-hot | 0 | MIT | 200 |

| 2026-09-30T03:38:11.398Z | DeepSeekOracle/-Autonomous-AI-Talk-Radio | 0 | Apache-2.0 | 200 |

| 2026-09-29T03:49:56.746Z | chencyr/dual-doc-export | 0 | MIT | 200 |

| 2026-09-29T03:49:58.098Z | tojacob03/forschungsatlas | 0 | MIT | 200 |

| 2026-09-29T03:50:00.110Z | lhg-skills/lhg-benchmark-topic-factory | 0 | MIT | 200 |

| 2026-09-29T03:50:01.006Z | mergesafe-ai/claude-telegram-topics | 0 | MIT | 200 |

| 2026-09-28T03:11:45.312Z | ismailokta/pi-commit-split | 0 | MIT | 200 |

| 2026-09-27T16:15:09.204Z | IvanBil/wiki-radar-skill | 0 | MIT | 200 |

| 2026-09-27T16:15:11.436Z | thruuu/thruuu-skills | 0 | MIT | 200 |

| 2026-09-27T16:15:12.152Z | YouRanCoder/aiflow | 1 | MIT | 200 |

| 2026-09-27T03:15:06.520Z | ashwanthlonely/Linkedin-automation | 0 | MIT | 200 |

| 2026-09-27T03:15:10.923Z | RomanShvardak/wikipedia-trend-agent | 0 | Apache-2.0 | 200 |

| 2026-09-26T15:36:01.910Z | ninad-k/Echoface | 0 | Apache-2.0 | 200 |

| 2026-09-26T03:09:09.077Z | ramtoo-cell/agent-event-bus | 0 | MIT | 200 |

| 2026-09-26T03:09:10.008Z | ftaricano/tapagent-telegram | 0 | MIT | 200 |

| 2026-09-26T03:09:11.873Z | typesearch-ai/news-briefing | 0 | MIT | 200 |

| 2026-09-25T16:21:26.765Z | Wirasm/archon-video | 0 | MIT | 200 |

| 2026-09-25T03:04:35.961Z | ai4evt/StoryReel-AI | 0 | MIT | 200 |

| 2026-09-25T03:04:37.230Z | lperezmo/topic-filter-mod | 0 | GPL-3.0 | 200 |

| 2026-09-25T03:04:38.425Z | neelsatyavolu/videomcp | 0 | MIT | 200 |

| 2026-09-24T16:21:07.303Z | ceelew/youtube-topic-filter-template | 0 | MIT | 200 |

| 2026-09-24T16:21:08.289Z | sanjuDiatm-design/multi-agent-system | 0 | MIT | 200 |

| 2026-09-24T16:21:09.341Z | fbwork/mtpr-reading-lists | 0 | MIT | 200 |

| 2026-09-24T16:21:13.232Z | XRdawang666/textclassify-lab | 0 | MIT | 200 |

| 2026-09-24T02:48:03.056Z | bryl-dev/signal | 0 | MIT | 200 |

| 2026-09-23T15:57:29.640Z | Simanto-Sarker/Simanto-Sarker-OmniVidex | 0 | MIT | 200 |

| 2026-09-23T15:57:31.321Z | ksn199ms/TheMalayaliTeacher | 0 | MIT | 200 |

| 2026-09-23T15:57:32.986Z | arrizabalagags-png/BatteryReviewForge | 0 | MIT | 200 |

| 2026-09-23T02:57:33.727Z | tobbyyan-barker/thesis-topic-assistant | 0 | MIT | 200 |

| 2026-09-22T16:07:56.304Z | pastdotdev/past-news | 0 | MIT | 200 |

| 2026-09-22T16:07:58.409Z | aska-digital/protean-ordaprompt | 0 | MIT | 200 |

| 2026-09-22T16:08:03.829Z | nadirdev1/gdelt-mcp | 0 | MIT | 200 |

| 2026-09-21T17:42:46.102Z | cMDRDATA123/Hybrid-Topic | 0 | MIT | 200 |

| 2026-09-21T17:42:47.243Z | RoshiniKrishnasri/Social-Media-Sentiment-Analysis-for-Mental-Health-Awareness | 0 | Apache-2.0 | 200 |

| 2026-09-21T17:42:50.267Z | YangChen-cn/TopicTidy | 0 | MIT | 200 |

| 2026-09-21T17:42:52.950Z | Aarohi1301/Kawaii-Cat-Runner-Game | 0 | MIT | 200 |

| 2026-09-21T17:42:53.927Z | rogerdemello/recall-cloudflare-agent | 0 | MIT | 200 |

| 2026-09-21T17:42:54.815Z | yngvemikkelsen/ehr-representation-noninvariance | 0 | MIT | 200 |

| 2026-09-21T02:57:28.543Z | amanili77/creator-workbench | 0 | MIT | 200 |

| 2026-09-21T02:57:31.669Z | xiezhi11/durable-node-task-graph-base | 0 | MIT | 200 |

| 2026-09-21T02:57:32.683Z | sheldor26/youtube-transcriber | 0 | MIT | 200 |

| 2026-09-21T02:57:33.670Z | millsks/pixi-primer-sandbox | 0 | MIT | 200 |

| 2026-09-20T15:17:36.622Z | mayx1998/ai-office-assistant | 0 | MIT | 200 |

| 2026-09-20T15:17:38.136Z | yangchibok/tce-coherence | 0 | MIT | 200 |

| 2026-09-20T15:17:39.587Z | Zzedd2001/bnb-blocktime-arbitrage | 0 | MIT | 200 |

| 2026-09-20T15:17:46.748Z | qq276948241/flow-register-seal-topic-51834 | 0 | MIT | 200 |

| 2026-09-20T03:00:26.792Z | asuka123456789/zotero-topic-explorer | 0 | MIT | 200 |

| 2026-09-19T15:13:13.799Z | ockentap/hermes-dynamic-memory | 0 | Apache-2.0 | 200 |

| 2026-09-18T15:41:01.143Z | boeing23/roundtable | 0 | MIT | 200 |

| 2026-09-18T15:41:03.468Z | instl999/douyin-image-gen | 0 | MIT | 200 |

| 2026-09-18T15:41:04.402Z | virajsamarasinghe/kafka-avro-processing | 0 | MIT | 200 |

| 2026-09-17T16:05:06.695Z | unaxfromsibiria/sayteacher | 0 | MIT | 200 |

| 2026-09-17T16:05:07.623Z | DevFrancisA/review-topic-embeddings | 0 | MIT | 200 |

| 2026-09-17T16:05:13.368Z | bradleypmartin/20260930-zd-ai-pdes-demo | 0 | MIT | 200 |

| 2026-09-17T03:01:25.447Z | gokulsvision/helium-browser-management-system | 0 | MIT | 200 |

| 2026-09-17T03:01:29.011Z | geoffmyers/emporia-vue-mqtt-bridge | 0 | GPL-3.0 | 200 |

| 2026-09-16T15:58:36.192Z | blrain3/agent-papers | 0 | MIT | 200 |

| 2026-09-16T15:58:37.255Z | megazron/ros2-interaction-lint | 0 | MIT | 200 |

| 2026-09-15T16:05:27.842Z | treksis/reddit-topic-tracker | 1 | MIT | 200 |

| 2026-09-15T03:02:09.332Z | AbrarAhmed111/toprep | 0 | MIT | 200 |

| 2026-09-14T17:28:58.361Z | upsalesvideo/MoneyPrinterCannon | 0 | MIT | 200 |

| 2026-09-14T17:29:03.653Z | samsgates/explainara | 0 | MIT | 200 |

| 2026-09-13T15:29:26.079Z | kevmoz/macaroon-bible-evidence-mcp | 0 | MIT | 200 |

| 2026-09-13T02:45:04.383Z | frabcd/github-discoverability-skill | 0 | MIT | 200 |

| 2026-09-13T02:45:05.850Z | TanbirRamim/open-source-radar | 0 | MIT | 200 |

| 2026-09-13T02:45:09.046Z | mjocc/tripos-topic | 0 | MIT | 200 |

| 2026-09-12T14:52:30.006Z | svx2027/youtube-intel-mcp | 0 | MIT | 200 |

| 2026-09-12T02:46:47.978Z | KALIGHAT-AC/Phiscatcher | 0 | MIT | 200 |

| 2026-09-11T15:43:50.180Z | mubashir72/PaperSensei | 1 | MIT | 200 |

| 2026-09-10T02:44:10.116Z | kwis7/city-glimpse | 0 | Apache-2.0 | 200 |

| 2026-09-09T15:47:49.443Z | gobelieve0905/astrbot_plugin_quote_topics | 0 | MIT | 200 |

| 2026-09-07T02:29:02.246Z | renault-wei/wechat-mp-pipeline | 0 | MIT | 200 |

| 2026-09-06T14:48:04.134Z | nuralnetworks/async-research-assistant | 0 | MIT | 200 |

| 2026-09-05T14:26:04.724Z | AutomationArtist01/social_stream_sentiment_analytics | 0 | MIT | 200 |

| 2026-09-05T14:26:06.761Z | ChristianLin0420/agent-skills | 0 | MIT | 200 |

| 2026-09-05T14:26:09.365Z | marian-kamenistak/elc-trade | 0 | MIT | 200 |

| 2026-09-05T02:34:50.705Z | DTanami/CreateVideosIA | 0 | MIT | 200 |

| 2026-09-04T15:38:05.379Z | christofilojohn/AgentFeed | 0 | MIT | 200 |

| 2026-09-04T15:38:07.813Z | iosrxwy/ChatStamp | 2 | MIT | 200 |

| 2026-09-04T02:40:53.646Z | Ghost-Agency/pipes | 0 | MIT | 200 |

| 2026-09-04T02:40:55.875Z | rahul3886/SMoneyPrinterTurbo | 1 | MIT | 200 |

| 2026-09-03T15:39:34.608Z | tbar4/brain-wiki | 0 | MIT | 200 |

| 2026-09-03T02:37:30.712Z | Horosheff/aphelia | 0 | MIT | 200 |

| 2026-09-03T02:37:33.759Z | livonianerd/ros2-topic-inspector-web | 0 | MIT | 200 |

| 2026-09-01T15:57:23.238Z | navidmoazzez/reddit-research-agent | 0 | MIT | 200 |

| 2026-09-01T15:57:25.194Z | seokhoonj/newswatcher | 0 | MIT | 200 |

| 2026-09-01T03:11:13.258Z | JonathanT10/it-ops-console | 0 | MIT | 200 |

| 2026-09-01T03:11:15.176Z | sugumaran135/Automated-Podcast-Transcription-and-Topic-Segmentation | 0 | MIT | 200 |

| 2026-08-31T18:38:44.477Z | princechauhan27/InsightForge | 0 | MIT | 200 |

| 2026-08-30T15:54:29.487Z | angelancajas34-beep/Python-Bot-Production- | 0 | GPL-3.0 | 200 |

| 2026-08-30T03:11:07.142Z | Gpraveenbabu/Selected_Topics | 0 | MIT | 200 |

| 2026-08-30T03:11:10.560Z | onlyonewayhome/daily-digest-agent | 0 | Apache-2.0 | 200 |

| 2026-08-29T16:05:14.822Z | TarducciM/TaskVault | 0 | MIT | 200 |

| 2026-08-29T05:17:54.391Z | PROGRESSOR7676146/agents-projects-hub | 0 | MIT | 200 |

| 2026-08-28T21:39:49.178Z | ErdemKlyc/copilotstudio-personal-monorepo-template | 0 | MIT | 200 |

| 2026-08-28T21:39:51.254Z | Githaiga22/CloudWithSangaloCohort3 | 0 | Apache-2.0 | 200 |

| 2026-08-28T08:39:13.614Z | Shivampal157/AlgoRadar-CP | 0 | MIT | 200 |

| 2026-08-28T08:39:14.815Z | allen1881996/explain-ai-with-cards | 0 | MIT | 200 |

| 2026-08-28T08:39:21.201Z | Dyna-Techo/Research-topic-prediction | 0 | MIT | 200 |

| 2026-08-27T21:37:28.400Z | Aguila1989/obsidian-clustered-graph | 0 | MIT | 200 |

| 2026-08-27T06:51:26.211Z | richardchen99/nev-social-intelligence | 0 | MIT | 200 |

| 2026-08-26T12:40:52.563Z | martinrashkov/topic-diversity-gender-prediction | 0 | MIT | 200 |

| 2026-08-26T12:40:55.533Z | zz4fff/finance3 | 0 | GPL-3.0 | 200 |

| 2026-08-26T00:59:07.465Z | IvTole/Topicos_Selectos_II_CUCEA | 0 | MIT | 200 |

| 2026-08-26T00:59:08.477Z | vezril/hermes-ui | 0 | MIT | 200 |

| 2026-08-24T12:38:45.520Z | Billhlt/arena-game-ai | 0 | MIT | 200 |

| 2026-08-24T12:38:47.762Z | Rubidius37/Log2Topic | 0 | MIT | 200 |

| 2026-08-24T00:58:07.802Z | 2jungwu/youtube-summarizer | 0 | MIT | 200 |

| 2026-08-24T00:58:09.958Z | ADITYA-tp01/Insight-Forge-AI | 0 | MIT | 200 |

| Data | Repositório | Stars | License | HTTP |
|---|---|---|---|---|
