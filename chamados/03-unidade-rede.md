# 03 Acesso negado ao mapear a unidade Z:

**Aberto:** a preencher
**Categoria:** rede e acesso
**Prioridade:** alta (impacto alto, urgência alta, setor parado)
**SLA alvo:** 4h
**Ambiente:** Windows 11 em VM e pasta compartilhada no host
**Status:** aberto

## Descrição

O administrativo perdeu acesso à pasta compartilhada depois da troca de senha. Ao abrir a unidade Z: aparece acesso negado.

## Passo de reprodução

1. a preencher
2. a preencher
3. a preencher

## O que eu testei

- `net share` no host:
- `net use Z: \\HOST\Pasta`:
- `icacls` na pasta:
- comparar permissão de compartilhamento com permissão NTFS:
- testar com um segundo usuário:
- limpar credencial em cache no Windows:

## Causa provável

a preencher

## Solução

a preencher

## Como eu sei que resolveu

O usuário abriu a unidade Z: e salvou um arquivo de teste.

## Tempo gasto

0 min

## Como explicar para o usuário

a preencher

## Print

`evidencias/03-antes.png` e `evidencias/03-depois.png`

## POP

[pop/03-pop.md](../pop/03-pop.md), acesso negado em unidade de rede, com o modelo das duas camadas de permissão.

## Execução

Comandos e o que capturar em [RUNBOOK.md](../RUNBOOK.md#chamado-03-acesso-negado-na-unidade-z).
