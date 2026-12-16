# Revisão 16/12/2026  Cenário da clínica: VLSM, VLAN, ACL e AWS

**Cenário:** uma clínica em Betim com recepção (20 PCs), consultórios (50 PCs) e financeiro (10 PCs que guardam dados de pacientes), todos numa rede 192.168.0.0/24.

## 1. Endereçamento com VLSM

Cada setor com o tamanho que precisa, alocando do maior pro menor:

| Setor | Rede | Utilizáveis | Broadcast |
| --- | --- | --- | --- |
| Consultórios (50 PCs) | 192.168.0.0/26 | .1 a .62 | .63 |
| Recepção (20 PCs) | 192.168.0.64/27 | .65 a .94 | .95 |
| Financeiro (10 PCs) | 192.168.0.96/28 | .97 a .110 | .111 |

Erros que cometi e corrigi:

- Escrevi a faixa da recepção até .32, com broadcast e rede trocados. Broadcast é o último endereço do meu bloco, nunca o primeiro do próximo.
- Comecei alocando pelo setor menor. VLSM aloca do maior pro menor, senão os blocos grandes não encaixam depois.

Regra que fica: `broadcast = rede + 2^(32 − prefixo) − 1`. 

## 2. Segurança: VLAN separa, ACL controla

Se um PC da recepção pegar vírus com todo mundo na mesma rede, o vírus passeia pela clínica inteira. Com VLAN, cada setor vira uma sala com parede: o vírus fica preso na sala dos 20 da recepção.

O que eu confundi: achei que era o firewall que separava. Não é. **VLAN separa, firewall/ACL é o porteiro** que decide quem atravessa a porta 

## 3. Menor privilégio: o cofre dentro da sala

Depende do tipo de dado. Ficha de exame que o consultório precisa pra dar medicamento, ele pode acessar. Dado de pagamento da consulta, só o financeiro guarda.

certos tipos de dados podem ser acessados pelo consultório, outros não. É como um cofre dentro da sala: lá estão os dados do cartão de crédito, mas o financeiro deixa numa estante os dados como nome e última vez que o paciente veio, e somente o consultório pode mexer.

Na prática isso é menor privilégio em camadas: ACL liberando só a porta do sistema de fichas, permissão no sistema mostrando só a pasta clínica, e o ideal é nem guardar os dois tipos de dado no mesmo servidor.

## 4. Backup na AWS: quem configurou errado responde

Se o backup vazar porque alguém configurou o acesso errado, a responsabilidade é de quem configurou. A AWS cuida da segurança da nuvem; a clínica cuida da segurança na nuvem.

Prevenção: profissionais capazes de configurar direito, com menor privilégio e acesso revisado.

---

*Revisão de quarta, sem matéria nova. Constância acima de motivação.*
