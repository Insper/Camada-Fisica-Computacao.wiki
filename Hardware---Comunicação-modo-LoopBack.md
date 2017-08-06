# Modo de comunicação - LoopBack

![Diagrama](https://raw.githubusercontent.com/wiki/Insper/Camada-Fisica-Computacao/imagens/loopback-diagrama2.png)

Conexões loopback são muito utilizadas para a validação e teste de comunicação, nessa topologia os dados de saída (TX) são conectados a sua própria entrada (RX) permitindo que os dados enviados possam ser lidos pelo memso nó. Existem [loopbacks](https://en.wikipedia.org/wiki/Localhost) em diversos níveis do protocolo, por exemplo: quando acessamos o endereço ttp://localhost (ou 172.0.0.1) no navegador estamos executando um loopback na camada IP, como ilustrado a baixo : 

![Modo LoopBack](https://raw.githubusercontent.com/wiki/Insper/Camada-Fisica-Computacao/imagens/loopback-layer.png)

Loobacks também podem ser executados na camada mais baixa da comunicação, para isso, deve-se conectar fisicamente a saída da placa de rede a sua entrada. No caso de um loopback físico de uma conexão Ethernet (via cabo de rede), deve-se modificar um cabo para que a saída (TX) seja ligado a sua entrada (RX), como ilustrado no diagrama a seguir : 

![Modo LoopBack](https://raw.githubusercontent.com/wiki/Insper/Camada-Fisica-Computacao/imagens/loopback-ethernet.png)

## Loopback serial

No nosso projeto, utilizamos o Arduino como placa de rede, e o protocolo UART como forma de comunicação entre dois nós. O loopback nesse caso se da conectando a saída da porta UART (TX0) a entrada da porta UART (RX0), assim todo dado que for transmitido pelo computador, será encaminhado para a porta TX0 e recebida pela porta RX0 e então devolvido ao computador pelo USB.

![LoopBack UART](https://raw.githubusercontent.com/wiki/Insper/Camada-Fisica-Computacao/imagens/loopback-diagrama2.png)

![LoopBack UART fluxo de dados](https://raw.githubusercontent.com/wiki/Insper/Camada-Fisica-Computacao/imagens/loopback-diagrama3.png)

## Conexão :

- Conectar o TX0 (pino 1) no RX0 (pino 0)
- USB perto da fonte

![Modo LoopBack](https://raw.githubusercontent.com/wiki/Insper/Camada-Fisica-Computacao/imagens/hardware-loopback.jpg)

![Modo LoopBack](https://raw.githubusercontent.com/wiki/Insper/Camada-Fisica-Computacao/imagens/loopback-diagrama1.png)

## Uso do modo loopBack 





