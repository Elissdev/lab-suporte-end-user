# lab-suporte-end-user

Prática de suporte N1 feita em máquina virtual, com cada atendimento registrado como chamado.

Este repositório está em andamento: os 6 chamados estão escritos e com POP, mas ainda não foram
executados. O que está aqui hoje é o roteiro e o material de estudo, não evidência de prática. O
status de cada chamado só muda depois da execução, com print e tempo real.

Montei esse lab para cobrir o que não apareceu no meu dia a dia de QA em software: impressora,
formatação, permissão de rede e inventário de ativo. São as perguntas que mais caem em entrevista
de Service Desk e até agora eu respondia com teoria.

São 6 chamados, cerca de 2 horas no total, para fazer num sábado à tarde.

## Chamados

| # | Assunto | O que treina |
|---|---|---|
| 01 | [Impressora de rede não imprime](chamados/01-impressora-rede.md) | porta TCP/IP, driver, fila, spooler |
| 02 | [Formatação com backup e restauração](chamados/02-formatacao-backup.md) | checklist de backup, driver, OOBE |
| 03 | [Acesso negado na unidade Z:](chamados/03-unidade-rede.md) | permissão NTFS e de compartilhamento |
| 04 | [Inventário de ativo](chamados/04-inventario-ativo.md) | systeminfo, wmic, planilha de patrimônio |
| 05 | [Acesso remoto assistido](chamados/05-acesso-remoto.md) | RustDesk e como conduzir o usuário |
| 06 | [Sistema lento depois da atualização](chamados/06-lentidao-sistema.md) | log de evento, event ID, causa |

Status: 0 de 6 concluídos. Vou trocando esse número conforme fecho cada um.

## Organização

```
chamados/    um arquivo por atendimento, com print, diagnóstico e solução
evidencias/  prints e capturas de tela
pop/         o artigo de base de conhecimento que saiu de cada chamado
RUNBOOK.md   ordem de execução, comandos e o que capturar em cada chamado
```

Nome do print: `evidencias/01-antes.png` e `evidencias/01-depois.png`.

## O que eu registro em cada chamado

Categoria, prioridade (impacto x urgência) e SLA no topo. Depois o passo de reprodução, o que eu
testei e descartei, a causa provável, a solução e o tempo gasto. No fim, uma linha de como eu
explicaria o problema para o usuário sem usar termo técnico.

## Cuidados

Tudo em máquina virtual, com snapshot antes do chamado 02. Nenhum print com dado real de paciente
ou cliente. Os usuários e os chamados desse repositório são fictícios.

## Pendências

- [ ] executar os chamados 01, 03, 04 e 05
- [ ] executar os chamados 02 e 06
- [ ] subir os prints em evidencias/
- [ ] escrever os POPs 04, 05 e 06 (01, 02 e 03 já estão em `pop/`)
- [ ] atualizar o status aqui

## Ambiente

VirtualBox com Windows 11 de avaliação, 4 GB de RAM e 40 GB de disco. O host é Pop!_OS.
