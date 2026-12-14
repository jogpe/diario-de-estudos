# Revisão — 2026-12-14 · Broadcast e tamanho de bloco

Material: tabela VLSM já publicada (github.com/jogpe/planejamento-vlsm)

## 1.  revisão

Broadcast de três sub-redes da tabela VLSM: Curitiba /25, Rio /23 e São Paulo /22.  **tamanho do bloco = 2^(32 − prefixo)** e **broadcast = rede + tamanho − 1**, contando os endereços como um número só, atravessando octetos quando precisar.

## 2. explicação

Primeiro: Curitiba, 172.16.6.0/25.

Minha conta de cabeça: 128 endereços no bloco  certo, 2⁷ = 128. Mas contei 125 utilizáveis e o broadcast como 172.16.6.128.

utilizáveis são **126** (128 − 2: só saem a rede e o broadcast, não três endereços) e o broadcast é **172.16.6.127**  o último endereço *dentro* do bloco. O .128 já é a rede de Salvador, o bloco seguinte. Broadcast nunca invade a casa do vizinho 

Segunda: Rio, 172.16.4.0/23.

broadcast 172.16.5.255, com a conta 0 + 256 − 1, achando que cada casa só tem 256 números.

o broadcast estava certo, a conta estava torta. Cada octeto vai de 0 a 255 (256 valores), mas um /23 tem **512 endereços** ocupa duas casas inteiras do terceiro octeto, de 172.16.4.0 a 172.16.5.255, com **510 utilizáveis**. Minha conta de 256 deu o broadcast certo por coincidência, porque o bloco termina no fim de um octeto. Se o Rio começasse em .5.0, o broadcast seria 172.16.6.255 e a conta quebraria.

Terceira: São Paulo, 172.16.0.0/22 — fechando a revisão.

Minha conta: 1.024 = 2¹⁰ (32 − 22); utilizáveis 1.022; broadcast = 0 + 1024 − 1 = 1023; 1024 ÷ 256 = 4, então o bloco atravessa quatro valores do terceiro octeto: **172.16.3.255**.

## 3. Onde travei

Nos dois primeiros exercícios, e o erro era o mesmo: fechei o bloco um endereço tarde demais (Curitiba .128 em vez de .127) e contei endereços reservados a mais (125 em vez de 126). No Rio, o erro era outro: tratar o bloco como se tivesse só 256 endereços, como um octeto só, em vez de contar atravessando octetos.

## 4. O que mudou

1. **Broadcast é sempre o último endereço do próprio bloco**: broadcast = rede + tamanho do bloco − 1.
2. **Tamanho do bloco = 2^(32 − prefixo)**, contado como um número só — /25 = 128, /23 = 512, /22 = 1.024. Utilizáveis = tamanho − 2, sempre.

 terminar o bloco no começo do bloco seguinte. A revisão fechou quando eu fiz São Paulo inteiro  bloco, utilizáveis e broadcast.
