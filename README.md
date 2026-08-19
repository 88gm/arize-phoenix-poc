# Arize Phoenix POC — Observabilidade de Agentes com Claude

POCs de observabilidade e avaliação de agentes de IA usando [Arize Phoenix](https://phoenix.arize.com/) (rodando localmente via Docker) e o SDK da [Anthropic](https://www.anthropic.com/) (Claude), com instrumentação [OpenTelemetry](https://opentelemetry.io/) / [OpenInference](https://github.com/Arize-ai/openinference).

## POCs

### 1. `01-agentic-loop-clima` — Agentic Loop Simples

Demonstra um **agentic loop manual** (sem framework) usando tool calling do Claude. O agente tem acesso a duas tools locais (`get_weather`, `convert_units`) e decide sozinho quando chamá-las.

Mostra dois estilos de instrumentação lado a lado:
- **Manual**: um span cobrindo `run_agent` (entrada/saída) e um span `TOOL` por chamada de ferramenta.
- **Automática**: as chamadas ao Claude são instrumentadas pelo `AnthropicInstrumentor`, que captura até os blocos de *extended thinking* (raciocínio do modelo) sem nenhum código adicional.

### 2. `02-agent-evaluation` — Avaliação de Agentes

Expande a POC 1 com três tools (clima atual, histórico e previsão) para gerar tool calls variadas, e fecha o ciclo **trace → eval → anotação**:

1. Busca os traces já capturados pelo Phoenix (`phoenix.client`).
2. Roda avaliadores **LLM-as-judge** (o próprio Claude como juiz, prompts em PT-BR) usando `phoenix.evals`:
   - **Seleção de tool** — o agente escolheu a ferramenta certa?
   - **Invocação de tool** — os parâmetros da chamada estavam corretos?
   - **Fidelidade** — a resposta final é fiel ao que as tools retornaram?
3. Envia os resultados de volta como **anotações** nos spans, visíveis na UI do Phoenix ao lado de cada trace.

## Pré-requisitos

- [Docker](https://www.docker.com/) (para rodar o Phoenix localmente)
- Python 3.10+
- Uma [API key da Anthropic](https://console.anthropic.com/)
- Jupyter (Notebook, JupyterLab ou a extensão do VS Code) para abrir os `.ipynb`

## Como rodar

### 1. Subir o Phoenix localmente com Docker

```bash
docker run -p 6006:6006 -p 4317:4317 arizephoenix/phoenix:latest
```

- `6006`: UI web do Phoenix (`http://localhost:6006`)
- `4317`: coletor OTLP/gRPC, para onde os traces são exportados

Deixe esse container rodando durante a execução dos notebooks.

### 2. Configurar a API key

Copie o `.env.example` para `.env` na raiz do projeto e preencha sua chave:

```bash
cp .env.example .env
```

```
ANTHROPIC_API_KEY=sk-ant-...
```

> Os notebooks carregam o `.env` a partir da pasta pai do notebook (`Path.cwd().parent / ".env"`), então o arquivo deve ficar na raiz do repositório, um nível acima das pastas `01-agentic-loop-clima` e `02-agent-evaluation`.

### 3. Instalar as dependências Python

```bash
pip install anthropic python-dotenv pandas \
    arize-phoenix arize-phoenix-otel arize-phoenix-evals arize-phoenix-client \
    openinference-instrumentation-anthropic openinference-semantic-conventions \
    opentelemetry-api opentelemetry-sdk
```

### 4. Rodar os notebooks

Com o container do Phoenix ativo e o `.env` configurado:

1. Abra `01-agentic-loop-clima/agentic_loop.ipynb` e execute as células em ordem.
2. Abra `02-agent-evaluation/agent_evaluation.ipynb` e execute as células em ordem.

### 5. Ver os resultados no Phoenix

Acesse `http://localhost:6006`. Cada notebook publica em um projeto próprio:

- `agentic-loop-clima` — traces da POC 1 (spans `AGENT`, `TOOL` e `LLM`, incluindo o raciocínio do Claude).
- `agent-evaluation` — traces da POC 2, com as anotações de avaliação (`selecao_de_tool`, `invocacao_de_tool`, `fidelidade`) anexadas a cada trace.
