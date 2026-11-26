1ª invocação: demorou bem mais no total porque teve que montar a imagem do Python 3.12 (Building image.....). É o "cold start" exagerado do ambiente local.

2ª: Local image is up-to-date, já começou direto.
Duration das duas: ~61 ms e ~59 ms (o código em si é rápido).
invocacaoNesteAmbiente: 1 nas duas: cada sam local invoke cria um container novo (repara que o SAM_CONTAINER_ID mudou).

Assim mesmo, perfeito! E esse print tem ouro pra pergunta 1:

1ª chamada: Init Duration + 197 ms → cold start (ambiente sendo preparado)
2ª e 3ª: 1,83 ms e 1,32 ms, sem Init → is already running, ambiente reaproveitado (warm)

Anota esses números.



invoke → sempre 1 (container novo a cada chamada)
start-api e start-api --warm-containers LAZY → 1, 2, 3 (container reaproveitado nessa versão do SAM)
Reiniciou o servidor → zerou
Conclusão: variável global só sobrevive enquanto o mesmo ambiente estiver vivo, e não dá pra garantir isso. Estado de verdade tem que ficar fora da função (banco, cache etc.).