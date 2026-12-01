# Atividade individual 2 · Mensageria

Infraestrutura de Software · ADS · CESAR School · 2026.2

Fila compatível com o Amazon SQS (ElasticMQ), um produtor e dois consumidores que geram a guia de transporte de cada requisição do Rota Vital.

## Caminho escolhido

**Caminho A: ElasticMQ local (Docker).** Roda no computador, sem conta na AWS. O ElasticMQ implementa a mesma API do SQS, então o mesmo código funcionaria no SQS trocando só o endereço.

Ambiente: Windows 10, Git Bash, Docker Desktop, AWS CLI v2, Python 3.12 + boto3.

## Arquivos

| Arquivo         | O que faz                                                                                                                                           |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `produtor.py`   | Publica 20 pedidos válidos e 1 inválido (sem `requisicaoId`) na fila `guias`.                                                                       |
| `consumidor.py` | Lê até 10 mensagens por vez, gera a guia e **só depois** apaga a mensagem. Se der erro, não apaga, e a mensagem volta depois do visibility timeout. |
| `evidencias/`   | Prints dos comandos e das saídas.                                                                                                                   |

## Como rodar

1. Instalar a biblioteca:
   ```bash
   pip install boto3
   ```
2. Terminal 1 — subir a fila (deixar aberto):
   ```bash
   docker run --rm -p 9324:9324 softwaremill/elasticmq-native
   ```
3. Terminal 2 — credenciais falsas e criação da fila com visibility timeout de 15 s:
   ```bash
   export AWS_ACCESS_KEY_ID=x AWS_SECRET_ACCESS_KEY=x AWS_DEFAULT_REGION=us-east-1
   aws sqs create-queue --queue-name guias --attributes VisibilityTimeout=15 --endpoint-url http://localhost:9324
   aws sqs get-queue-attributes --queue-url http://localhost:9324/000000000000/guias --attribute-names All --endpoint-url http://localhost:9324
   ```
4. Teste com **um** consumidor: `python consumidor.py` num terminal e `python produtor.py` em outro.
5. Teste com **dois** consumidores: parar tudo (Ctrl+C), abrir dois terminais com `python consumidor.py` e rodar `python produtor.py` de novo.

## O que observei

- **Um consumidor:** as 20 guias (G-R-001 a G-R-020) foram geradas. A mensagem inválida reapareceu a cada ~15 s, com `ApproximateReceiveCount` subindo (1, 2, 3...).
- **Dois consumidores:** o consumidor de PID \_**_ processou _** mensagens e o de PID \_**_ processou _**. A ordem **[foi / não foi]** mantida: _(ex.: R-007 apareceu antes de R-004)_.

## Respostas

1. Por que o consumidor só apaga a mensagem depois de processar?
   Porque o apagar é a confirmação de que deu certo. Se der erro no meio do processamento, a mensagem continua na fila e volta para ser tentada de novo. Se eu apagasse antes e o consumidor caísse, a mensagem estaria perdida e a guia nunca seria gerada.

2. Como as mensagens se dividiram entre os dois consumidores? A ordem foi mantida?
   Cada consumidor pegou 10 guias, sem repetir nenhuma, então os dois dividiram o trabalho. A ordem não foi totalmente mantida, porque as mensagens ficaram misturadas entre os dois terminais. Isso é esperado: a documentação do SQS diz que a fila padrão faz o melhor esforço para manter a ordem, mas não garante. Para ter ordem garantida, seria preciso uma fila FIFO.

3. O que a entrega "pelo menos uma vez" exige do consumidor? Como torná-lo idempotente?
   Exige que o consumidor aguente receber a mesma mensagem duas vezes sem causar problema (por exemplo, gerar duas guias para a mesma requisição). Para isso, eu usaria o requisicaoId como chave: antes de gerar a guia, o consumidor verifica se já existe uma guia para aquele id. Se já existe, ignora e só apaga a mensagem. Num banco de dados, isso pode ser uma restrição de valor único nesse campo.

4. O que é o visibility timeout? Para que serve uma DLQ?
   Quando um consumidor recebe uma mensagem, ela fica invisível para os outros por um tempo (aqui, 15 segundos). Se ele não apagar nesse prazo, a mensagem volta para a fila. Vi isso na mensagem inválida: ela deu erro, não foi apagada e reapareceu a cada 15 segundos, com o ApproximateReceiveCount aumentando (tentativa 1 no consumidor 3596, tentativas 2 e 4 no 21400). A DLQ (fila de mensagens mortas) serve para mandar para outro lugar as mensagens que falharam várias vezes, depois do maxReceiveCount. Assim elas não ficam voltando para sempre, e dá para analisar o erro depois.

5. No Rota Vital, qual a diferença entre chamar a emissão de guia de forma síncrona e passar por uma fila?
   No modo síncrono, o hospital chama a emissão e espera a resposta. É mais simples e a resposta é imediata, mas se o serviço de guias estiver fora do ar ou lento, o hospital também fica travado. Com a fila, o hospital só publica o pedido e segue em frente. A fila guarda os pedidos, aguenta picos e permite tentar de novo se falhar. O que se perde é a resposta imediata, porque a guia sai depois, e o sistema fica mais complexo (duplicatas, ordem, mais difícil de acompanhar).

Uso de IA

Usei o Claude (Anthropic) para me ajudar a montar o código do produtor e do consumidor e a organizar o README. Validei rodando tudo na minha máquina com o ElasticMQ, conferindo as saídas nos terminais e guardando os prints na pasta evidencias/. Reescrevi as respostas com minhas palavras e consigo explicar o código.

**1. Por que o consumidor só apaga a mensagem depois de processar?**
Porque apagar é a "confirmação" de que o trabalho foi feito. Se o consumidor apagasse antes e depois travasse ou desse erro no meio do processamento, a mensagem já teria sumido da fila e o pedido se perderia: a guia nunca seria gerada e ninguém ficaria sabendo. Apagando só no final, se algo der errado a mensagem volta para a fila e outro consumidor (ou o mesmo) tenta de novo.

**2. Como as mensagens se dividiram com dois consumidores? A ordem foi mantida?**
_(preencher com o que observou)_. A fila padrão do SQS não garante ordem: a documentação diz que faz "melhor esforço" para manter a ordem, mas mensagens podem ser entregues fora da sequência em que foram enviadas. Quem precisa de ordem estrita usa uma fila FIFO.

**3. Entrega "pelo menos uma vez": o que isso exige do consumidor?**
Exige que o consumidor seja **idempotente**: processar a mesma mensagem duas vezes tem que dar o mesmo resultado que processar uma vez. No Rota Vital, eu usaria o `requisicaoId` como chave: antes de gerar a guia, verifico num banco (ou tabela) se já existe guia para aquele id; se existir, só apago a mensagem e não gero outra. Assim uma mensagem duplicada não cria duas guias.

**4. Visibility timeout e DLQ.**
Quando um consumidor recebe uma mensagem, ela fica "invisível" para os outros por 15 segundos (o visibility timeout), mas não sai da fila. Se ele não apagar nesse tempo, ela volta a ficar visível. Foi o que aconteceu com a mensagem inválida: o consumidor dava erro, não apagava, e ela voltava a cada ~15 s, com o `ApproximateReceiveCount` aumentando. Sem limite, isso se repete para sempre. A DLQ (fila de mensagens mortas) serve para isso: depois de um número máximo de tentativas (`maxReceiveCount`), a mensagem é movida para outra fila, para alguém analisar, e para de atrapalhar a fila principal.

**5. Rota Vital: chamar direto (síncrono) x passar por fila (assíncrono).**
No síncrono, o hospital chama a emissão de guia e espera a resposta: é simples e ele sabe na hora se deu certo, mas se o serviço estiver fora do ar ou lento, o pedido falha ou o hospital fica esperando. Com fila, o hospital só publica o pedido e segue; o serviço processa quando puder. Ganha-se desacoplamento, tolerância a falhas (a mensagem espera na fila) e facilidade de escalar (é só pôr mais consumidores). Perde-se a resposta imediata, a ordem não é garantida, pode haver duplicidade (exige idempotência) e o sistema fica mais complexo de acompanhar e depurar.

## Uso de IA

- **Ferramenta:** Claude (Anthropic).
- **Finalidade:** explicar os conceitos da atividade, organizar o passo a passo de execução, estruturar este README, revisar rascunhos das respostas e montar o roteiro do vídeo.
- **Como validei:** executei todos os comandos e scripts no meu computador, conferi as saídas (prints em `evidencias/`), comparei as respostas com a documentação do SQS indicada no enunciado e reescrevi as respostas com as minhas palavras.
