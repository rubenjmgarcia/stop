# Jogo do STOP

Jogo do STOP em tempo real para dois telemóveis, num único ficheiro HTML, sem contas nem instalação.

**Jogar:** https://rubenjmgarcia.github.io/stop/

## Como se joga

1. Um jogador cria a sala e envia o convite.
2. Sorteia-se uma letra, que não se repete até ao fim do jogo.
3. Quem preencher as 10 categorias diz STOP. Se a letra for difícil, os dois podem terminar por acordo.
4. Os pontos (0, 5, 10 ou 20) vêm sugeridos, podem ser corrigidos e só contam quando os dois confirmam.

## Como funciona

- HTML, CSS e JavaScript simples, sem servidor próprio.
- As mensagens passam por servidores MQTT públicos, através de WebSocket, e vão cifradas com AES-GCM. A chave deriva do código da sala.
- As categorias, as letras e os servidores estão no início do script, em `index.html`.
