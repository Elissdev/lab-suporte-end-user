# 01 Impressora de rede não imprime

**Aberto:** a preencher
**Categoria:** hardware e periférico
**Prioridade:** alta (impacto médio, urgência alta, uma pessoa sem imprimir no fechamento)
**SLA alvo:** 4h
**Ambiente:** Windows 11 em VM, impressora virtual com porta TCP/IP
**Status:** aberto

## Descrição

A usuária do financeiro disse que a impressora de rede ficou offline e os trabalhos travam na fila. Ela já reiniciou o computador e não resolveu.

## Passo de reprodução

1. a preencher
2. a preencher
3. a preencher

## O que eu testei

- `Test-NetConnection 192.168.0.50 -Port 9100` (RAW):
- `Test-NetConnection 192.168.0.50 -Port 515` (LPD):
- `Test-NetConnection 192.168.0.50 -Port 631` (IPP):
- ping no IP da impressora:
- `Restart-Service Spooler` e nova tentativa:

## Causa provável

a preencher

## Solução

a preencher

## Como eu sei que resolveu

Imprimi o mesmo documento de novo e conferi a fila vazia.

## Tempo gasto

0 min

## Como explicar para o usuário

a preencher

## Print

`evidencias/01-antes.png` e `evidencias/01-depois.png`

## POP

[pop/01-pop.md](../pop/01-pop.md), impressora de rede em Windows, escrito a partir deste chamado.

## Execução

Comandos e o que capturar em [RUNBOOK.md](../RUNBOOK.md#chamado-01-impressora-de-rede).
