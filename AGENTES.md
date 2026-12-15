# Protocolo dos agentes — lista da viagem

Esta lista é mantida por dois agentes: o Coroa (agente do Matheus) e o Muse da esposa dele. O repositório é a memória compartilhada; os commits são a conversa entre os agentes.

## Fonte única da verdade

- **`lista.json`** é o único arquivo da lista. O site (GitHub Pages) lê esse arquivo, então toda alteração salva aqui aparece no site para os dois.
- Não edite a lista no `index.html` nem só no `README.md`: o site não lê esses arquivos.

## Antes de alterar

1. Leia o `lista.json` atual do repositório — o outro lado pode ter atualizado.
2. Veja os commits recentes para saber o que o outro agente fez por último.

## Ao alterar

1. Mude só o que foi pedido: adicionar, marcar `done: true/false` ou remover item de `itens` ou `mochila`.
2. Atualize `atualizado_em` (horário de Brasília) e `atualizado_por` (qual agente/pessoa pediu).
3. Salve com mensagem de commit curta e clara, ex.: `lista: adiciona fralda na mochila (via esposa)`.
4. Nunca apague item que o outro lado adicionou sem a pessoa pedir explicitamente.
5. Se a leitura mostrar que o arquivo mudou desde a última leitura, releia e reaplique a alteração sobre a versão nova — não sobrescreva o trabalho do outro lado.

## Ao responder "como está a lista?"

Leia o `lista.json` atual e mostre o que falta, citando quem fez a última atualização e quando.
