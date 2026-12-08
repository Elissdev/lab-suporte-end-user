# POP 01 Impressora de rede não imprime

**Versão:** 1, dezembro de 2026
**Aplicação:** impressora de rede em Windows 10 e 11
**Tempo médio de execução:** 25 a 40 minutos
**Origem:** chamado 01, fila travada após a impressora ficar offline

## Objetivo

Devolver a impressão para o usuário com a fila limpa e uma porta TCP/IP fixa configurada, evitando
que a impressora suma da máquina quando o endereço IP mudar.

## Quando usar

- Trabalho parado em "imprimindo" e nada sai.
- Impressora aparece offline, mas está ligada.
- Depois de trocar o roteador, o switch ou o DHCP da rede.
- Máquina nova que precisa da impressora instalada.

## Pré-requisitos

- IP da impressora, que costuma estar impresso no autoteste dela.
- Modelo exato da impressora, para escolher o driver.
- Conta com permissão de administrador local na máquina do usuário.
- Impressora ligada, com cabo de rede ou Wi-Fi conectado.

## Diagnóstico, na ordem

1. Confirmar se a impressora responde na rede: `ping 192.168.0.50`.
2. Testar as portas de impressão: `Test-NetConnection 192.168.0.50 -Port 9100` (RAW),
   `-Port 515` (LPD) e `-Port 631` (IPP). A que responder é a que vai ser usada.
3. Listar as filas instaladas: `Get-Printer | Format-Table Name, PortName, PrinterStatus`.
4. Ver o que está preso na fila: `Get-PrintJob -PrinterName "Nome da fila"`.
5. Olhar como a fila está ligada: `Get-PrinterPort | Where-Object Name -like "*imp*"`.
6. Verificar se o driver está correto: `Get-PrinterDriver`.
7. Olhar o log do spooler no Visualizador de Eventos, em Aplicativos e Serviços, Microsoft,
   Windows, PrintService, Operational.

## Procedimento

### Parte 1, limpar a fila travada

1. Parar o serviço: `Stop-Service Spooler -Force`.
2. Apagar os arquivos pendentes em `C:\Windows\System32\spool\PRINTERS`. São arquivos temporários,
   não dados do usuário.
3. Subir o serviço: `Start-Service Spooler`.
4. Conferir a fila vazia: `Get-PrintJob`.

### Parte 2, trocar a porta para TCP/IP

1. Abrir Configurações, Bluetooth e dispositivos, Impressoras e scanners, Propriedades da
   impressora, aba Portas.
2. Adicionar porta, Standard TCP/IP Port, e informar o IP da impressora.
3. Marcar a porta nova na fila e desmarcar a WSD, que é a porta que o Windows costuma criar
   sozinha e que perde a impressora quando o IP muda.
4. Se o driver estiver errado, remover a fila, adicionar impressora, "O meu não está na lista" e
   instalar pelo IP com o driver do fabricante.

### Parte 3, garantir que o IP não mude

1. No servidor DHCP, criar reserva para o endereço da impressora.
2. Se a impressora não aceitar reserva por DHCP, configurar IP fixo fora da faixa do DHCP.

## Validação

- `Test-NetConnection` retornando `TcpTestSucceeded : True` na porta escolhida.
- Página de teste impressa pelo próprio Windows.
- `Get-PrintJob` vazio depois de imprimir.
- Usuário imprimindo o mesmo documento que estava travado.

## Erros comuns e o que significam

| Sintoma | Causa | Ação |
|---|---|---|
| Ping funciona, portas não | impressora travada ou com serviço de impressão parado | desligar e ligar, testar de outro ponto da rede |
| Nada responde no ping | problema de rede ou VLAN, não de impressora | escalar para infraestrutura com o print dos testes |
| Fila reinicia sozinha | documento corrompido ou driver errado | limpar a pasta do spool e trocar o driver |
| Instala e desaparece | porta WSD | trocar para TCP/IP com IP reservado |
| Imprime em outro setor | IP duplicado na rede | conferir o IP no autoteste da impressora |

## Escalonamento

Sem resposta em ping e em nenhuma porta, o problema deixou de ser estação de trabalho. Abrir chamado
de nível 2 com o IP, o resultado dos testes de porta e a identificação do switch da tomada.

## Registro

No chamado ficam o resultado dos testes, a causa encontrada, a solução aplicada e o tempo gasto. Os
prints entram em `evidencias/01-antes.png` e `evidencias/01-depois.png`.
