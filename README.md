# Fada Feliz

Jogo de plataforma 2D no estilo Sonic: uma fada corre pelo jardim, coleta flores, bate as asas e lança encantos nos insetos espinhosos até chegar ao portal.

Textos da interface em português do Brasil. Os visuais são desenhados no canvas (sem assets pagos).

## Jogar agora

- **Neste repositório:** abra o arquivo `index.html` no navegador (não precisa instalar nada).
- **GitHub Pages:** o link jogável desta versão será o site Pages deste repositório (veja o commit mais recente e a seção abaixo depois da publicação).
- **Replit (cópia anterior):** o editor está em https://replit.com/@bskenner86/fadafeliz e há um link publicado em https://front-petty-aggregator.replit.app — essa cópia pode estar atrás desta versão (ainda com o limite antigo das asas).

No plano Starter do Replit, o app publicado gratuito pode expirar após 30 dias.

## Controles

| Tecla | Ação |
| --- | --- |
| ← → | Correr. Segure para ganhar velocidade; ao soltar, a fada ainda desliza um pouco. |
| ↑ | Bater as asas. Cada toque dá um impulso; toque várias vezes para subir ou planar. Não há limite de batidas; no alto do céu ela encontra um limite macio e não sai da tela. |
| Espaço | Lançar um encanto (projétil) que derrota os insetos espinhosos. |
| P ou Esc | Pausar ou continuar. |
| M | Ligar ou desligar o som e a música. |
| Enter | Começar, continuar ou jogar de novo. |

No celular ou tablet, use os botões na tela (esquerda/direita, magia e voar).

## Som e música

Sons e música de fundo são gerados no navegador (Web Audio API), sem arquivos pagos. Há efeitos para bater as asas, correr, lançar e acertar o encanto, colher flores, pegar o dente (jingle da Super Fada), levar dano, perder vida, fim de jogo, vitória e pausa. A melodia alegre em tom maior começa no primeiro toque, fica em volume baixo (cerca de 30%) e abaixa ainda mais na pausa. O botão 🔊/🔇 e a tecla **M** ligam ou desligam o som.

## Objetivo

Colete flores, evite (ou derrote) os insetos e alcance o portal florido no fim do jardim. Você tem **2 vidas**. Cair no buraco ou encostar em um inseto custa uma vida; ao perder as duas, é fim de jogo (Enter recomeça).

No meio da fase há um **dente mágico**. Pegue-o para virar **Super Fada** (aura dourada e coroa): o próximo golpe não tira uma vida — você volta à forma normal — e a magia fica mais forte.

## Arquivos

- `index.html` — versão estática, pronta para abrir no navegador (HTML + canvas + JavaScript). A jogabilidade segue o jogo criado no Replit.

No Replit, o projeto foi gerado como um app web (canvas + interface em português). O código completo está no workspace do Replit.

## Como o Replit se liga a este repositório

No Replit, abra o app, vá até o painel de **Version Control / Git** e conecte ou faça o vínculo com este repositório (`bskenner/fada-feliz-jogo`). Assim as alterações feitas no Replit podem ser enviadas para o GitHub.

## Licença

Código e jogo liberados para uso pessoal e estudo.
