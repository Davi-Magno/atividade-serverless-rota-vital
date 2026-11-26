# Atividade individual 1 · Serverless — Rota Vital

Função serverless (AWS Lambda, emulada localmente com AWS SAM CLI) que recebe uma requisição do Rota Vital e devolve a **guia de transporte**.

- **Disciplina:** Infraestrutura de Software · ADS · CESAR School · 2026.2
- **Caminho escolhido:** Caminho A — AWS SAM CLI local (Docker), sem conta na AWS
- **Linguagem:** Python 3.12
- **Vídeo:** _cole aqui o link do vídeo_

## Ambiente usado

| Ferramenta | Versão |
|---|---|
| Windows | 10 (build 26200) |
| Docker Desktop | 29.9.3 |
| AWS SAM CLI | 1.174.1 |
| Python | 3.12.10 |

> Rodei tudo no **Prompt de Comando (cmd)** do Windows. Por isso, nos comandos abaixo, as aspas do JSON aparecem escapadas com `\"`, e quebras de linha usam `^`.

## Estrutura

```
rota-vital-guias/
├── template.yaml        # API em POST /guias, Timeout em Globals
├── hello_world/app.py   # handler que gera a guia
├── events/pedido.json   # evento no formato do API Gateway
└── evidencias/          # prints dos comandos e saídas
```

## Como rodar

Pré-requisitos: Docker Desktop aberto (com "Engine running"), SAM CLI e Python 3.12.

### 1. Build
```
sam build
```

### 2. Invocar com evento
```
sam local invoke -e events\pedido.json
```

> Observação: o `sam local generate-event apigateway aws-proxy` gerou o `body` em Base64 (`isBase64Encoded: true`). Como o handler lê o JSON direto do body, editei o `events/pedido.json` para deixar o body em texto puro e `isBase64Encoded: false`.

### 3. Acionar por HTTP
Terminal 1:
```
sam local start-api
```
Terminal 2:
```
curl -X POST http://127.0.0.1:3000/guias -H "Content-Type: application/json" -d "{\"requisicaoId\":\"R-002\",\"hospital\":\"H-Caruaru\"}"
```

Com reaproveitamento de ambiente:
```
sam local start-api --warm-containers LAZY
```

### 4. Testar o limite de tempo
```
curl -X POST http://127.0.0.1:3000/guias -H "Content-Type: application/json" -d "{\"requisicaoId\":\"R-003\",\"demorar\":true}"
```
Com `Timeout: 3` → erro. Troquei para `Timeout: 10` no `template.yaml`, rodei `sam build` e repeti → sucesso.

## Resultados observados

| Experimento | Resultado |
|---|---|
| `sam local invoke` (2x) | 1ª demorou bem mais no total (montou a imagem do Python 3.12); `Duration` ~61 ms e ~59 ms; `invocacaoNesteAmbiente` = 1 e 1 |
| `start-api` (3 chamadas) | 1ª: 197 ms com `Init Duration`; 2ª e 3ª: ~1,8 ms e ~1,3 ms; contador 1, 2, 3 |
| `start-api --warm-containers LAZY` | contador 1, 2, 3 (zerou ao reiniciar o servidor) |
| `demorar: true` com Timeout 3 | `Function timed out after 3 seconds`, `Duration: 3000 ms`, HTTP 502 / Internal server error |
| `demorar: true` com Timeout 10 | `{"guia": "G-R-003", ...}` depois de ~5 s |

## Respostas

> ✏️ _Revisar e reescrever com minhas palavras antes de entregar._

**1. Por que a primeira invocação demorou mais que a segunda? O que acontece na fase de Init?**

Na primeira vez o ambiente de execução ainda não existe: é preciso criar o container, carregar o runtime do Python, baixar/montar o código e executar o que está fora do handler (imports e variáveis globais). Essa é a fase de **Init** (cold start). Localmente isso ficou bem visível porque o SAM ainda teve que montar a imagem do Python 3.12. Nas chamadas seguintes, com o ambiente já pronto (warm), só o handler roda: no `start-api` a 1ª chamada levou 197 ms com `Init Duration` e as seguintes ~1–2 ms.

**2. O que o campo `invocacaoNesteAmbiente` mostrou com e sem `--warm-containers`? O que isso diz sobre guardar estado numa variável global?**

Com `sam local invoke` o contador ficou sempre em 1, porque cada invocação cria um container novo. No `start-api`, nesta versão do SAM (1.174.1), o container foi reaproveitado tanto sem quanto com `--warm-containers LAZY` e o contador foi 1, 2, 3. Ao reiniciar o servidor, voltou para 1. Ou seja: a variável global só sobrevive enquanto aquele ambiente estiver vivo, e quem decide isso é a plataforma. Não dá para usar como estado confiável; estado de verdade deve ficar fora da função (banco de dados, cache, fila).

**3. O que aconteceu com `demorar = true`? Qual é o tempo máximo de uma execução no Lambda, e o que fazer com um trabalho mais longo?**

A função dorme 5 s, mas o template limitava a 3 s: a execução foi interrompida em 3000 ms (`timed out`) e o cliente recebeu erro 502. Ao subir o Timeout para 10 s, funcionou. No Lambda o máximo é **15 minutos (900 s)**. Para trabalhos mais longos: quebrar em etapas menores orquestradas (ex.: Step Functions), processar de forma assíncrona com fila (SQS), ou usar outro serviço sem esse limite (containers em ECS/Fargate, AWS Batch).

**4. Custo de 1 milhão de execuções com 128 MB e 100 ms (us-east-1)**

- Requisições: 1.000.000 × US$ 0,20 / 1.000.000 = **US$ 0,20**
- Computação: 128 MB = 0,125 GB → 0,125 GB × 0,1 s = 0,0125 GB-s por execução
  - 0,0125 × 1.000.000 = 12.500 GB-s
  - 12.500 × US$ 0,0000166667 = **≈ US$ 0,21**
- **Total ≈ US$ 0,41** por milhão de execuções (sem contar a faixa gratuita, que cobriria tudo: 1 milhão de requisições e 400 mil GB-s por mês).

**5. Em que parte do Rota Vital uma função assim faria sentido, e em qual não faria?**

Faz sentido em tarefas curtas, sem estado e disparadas por evento: gerar a guia de transporte quando chega uma requisição, validar o pedido, enviar notificação ao hospital ou ao motorista, gerar um PDF da guia. A demanda é irregular, então pagar por execução e escalar sozinho é vantajoso.

Não faz sentido no que é contínuo ou com estado: rastreamento em tempo real do veículo com conexão aberta, monitoramento constante da temperatura das bolsas durante o trajeto, processamentos longos (ex.: otimização de rotas pesada) ou guardar o estoque de bolsas em memória. Para isso é melhor um serviço sempre ligado (container/servidor) e um banco de dados.

## Evidências

Pasta `evidencias/`:
- `01-versoes.png` — versões do Docker, SAM e Python
- `02-sam-init.png` — projeto criado
- `03-invoke-1.png` / `03-invoke-2.png` — invocações com evento
- `04-http-sem-warm.png` / `04-http-warm.png` — chamadas HTTP com curl
- `05-timeout-erro.png` / `05-timeout-ok.png` — limite de tempo e ajuste

## Uso de IA

- **Ferramenta:** Claude (Anthropic)
- **Finalidade:** guia passo a passo da instalação no Windows (Docker/WSL, SAM), adaptação dos comandos para o cmd, correção do evento em Base64 e apoio na redação do README.
- **Como validei:** executei todos os comandos no meu computador, conferi as saídas (prints em `evidencias/`), refiz a conta de custo e revisei as respostas com o material da aula 007.
