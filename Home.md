# Welcome to the MerakiCaptivePortal wiki!

## Referências
Foi utilizado o método de autorização Click-through, descrito na documentação do Meraki.

## Visão Geral da Solução

Os seguintes componentes compoem a solução:

### Splash Page

Aplicação desenvolvida em Python e hospedada no GAE. Contem a tela de autenticação e mecanismo de autorização.

Screen Shots:
![](https://github.com/felipecembranelli/MerakiCaptivePortal/blob/master/Screenshots/tela1.PNG)


### Admin Portal

Aplicação desenvolvida em Python /GAE que tem o objetivo de mostrar os usuários já autorizados pelo Meraki. Faz a leitura da “Kind” User do datastore e exibe os dados na tela.

Fonte: https://github.com/felipecembranelli/MerakiCaptivePortal/tree/master/Admin



