# 06 Sistema lento depois da atualização

**Aberto:** a preencher
**Categoria:** aplicação
**Prioridade:** alta (impacto alto, urgência média)
**SLA alvo:** 8h
**Ambiente:** Windows 11 em VM
**Status:** aberto

## Descrição

Depois da atualização o sistema demora mais de 20 segundos para abrir. A operação suspeita de erro no serviço.

## Passo de reprodução

1. a preencher
2. a preencher
3. a preencher

## O que eu testei

- Visualizador de Eventos, log do sistema, filtro de erro nas últimas 24 horas:
- event ID encontrado:
- `Get-Service | Where-Object Status -eq 'Stopped'`:
- `Measure-Command` para medir o tempo de abertura:
- comparar com o tempo de antes da atualização:

## Causa provável

a preencher

## Solução

a preencher

## Como eu sei que resolveu

O tempo de abertura voltou ao que era antes da atualização.

## Tempo gasto

0 min

## Como explicar para o usuário

a preencher

## Print

`evidencias/06-antes.png` e `evidencias/06-depois.png`

## POP

`pop/06-pop.md` (a escrever)
