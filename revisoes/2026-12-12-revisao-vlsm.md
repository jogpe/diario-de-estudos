# Revisão — 2026-12-12 · Fundamentos de Redes / VLSM

Material: tabela VLSM já publicada (github.com/jogpe/planejamento-vlsm) 

## 1. O que eu revisei

 a tabela VLSM já publicada em github.com/jogpe/planejamento-vlsm, explicando de cabeça e refazendo um bloco à mão.

## 2. Expliquei sem olhar

VLSM é modificar o tamanho da rede para o necessário de hosts — host é tudo que tem IP. O /22 ou /23 é o tanto de IP que cabe em uma rede.

São Paulo precisa de 1000 hosts. A gente deixa uma sobra de segurança caso haja crescimento ou precise adicionar outro, e também precisa tirar o IP da rede e o do broadcast. A potência de 2 mais próxima dos 1000 hosts é elevada a 10, pois temos 1024 e sobra suficiente. 32 − 10 = 22. 32 é o número de bits. Por isso /22.

## 3. Onde travei

No fim do bloco de Salvador: contei o último utilizável como .191 e o broadcast como .192, ou seja, terminei o bloco no começo do próximo. O broadcast é o último endereço do próprio bloco (.191), nunca o primeiro do bloco seguinte (.192).

## 4. Refiz à mão

Exercício: Salvador, 50 hosts, começando em 172.16.6.128. Prefixo, máscara, primeiro e último IP utilizável e broadcast — feitos antes de conferir.

Minha conta de cabeça: 2⁶ = 64 endereços, 32 − 6 = 26, prefixo /26. Primeiro utilizável 172.16.6.129 — certo.

Depois de conferir: máscara 255.255.255.192; último utilizável 172.16.6.190 (não .191); broadcast 172.16.6.191 (não .192). O bloco vai de .128 a .191: .128 é a rede, .191 é o broadcast, sobram .129–.190 utilizáveis (62 hosts, cobre os 50 com folga). O .192 já é o começo do próximo bloco (os links /30).

## 5. O que mudou

Depois de conferir: o /22 entrega 1024 endereços no total, mas utilizáveis são 1022, porque saem o endereço da rede e o broadcast. E o /23 não servia para São Paulo porque ele só entrega 510 utilizáveis, menos que os 1000 pedidos. Ou seja, o /22 é o menor bloco que cabe, sem desperdiçar — que é a alma do VLSM.

Segunda coisa que mudou: o broadcast é sempre o último endereço do meu bloco, nunca o primeiro do bloco seguinte. Foi o erro do exercício de Salvador hoje — /26 e primeiro utilizável certos, mas fechei o bloco um endereço tarde demais.

## 6. Segurança e desempenho — por que segmentar

Uma rede única com 1.570 hosts é um problema por dois motivos:

**Segurança:** se um malware entrar por um host infectado, ele pode se espalhar a partir dele para a rede inteira, porque todos estão no mesmo espaço, sem barreira entre setores.

**Comunicação e desempenho:** broadcast em grande escala gera lentidão desnecessária — toda mensagem de broadcast chega a todos os 1.570 hosts, mesmo os que não têm nada a ver com ela. Conversas dentro de sub-redes específicas facilitam isso: o broadcast fica contido no bloco.

Conexão com o próximo projeto: o VLSM segmenta no nível do endereçamento IP. VLAN segmenta no nível do switch, separando setores (Admin, RH, Operacional) como se fossem redes físicas diferentes no mesmo equipamento. É a mesma ideia — isolar para conter broadcast e limitar o estrago de um host infectado — aplicada em outra camada. Projeto de domingo: VLANs e Router-on-a-Stick no Packet Tracer.