# Roteiro de execução

Ordem de execução dos chamados, com os comandos e o que precisa ser capturado em cada um. Este
arquivo é o roteiro de quem executa. O resultado da execução vai para o arquivo do chamado.

Os POPs em `pop/` explicam o porquê de cada passo. Aqui está o que digitar.

## Preparação

1. VM com Windows 11, 4 GB de RAM, 40 GB de disco, rede em modo bridge para conversar com o host.
2. Snapshot com a máquina limpa e desligada, antes de qualquer chamado.
3. Conta de administrador local na VM e uma segunda conta comum, que vai fazer o papel de usuário.
4. Pasta `evidencias/` aberta ao lado, para salvar o print no momento em que ele aparece.

Nome do print: `evidencias/01-antes.png`, `evidencias/01-depois.png`, e assim por diante.

## Ordem e tempo

| Ordem | Chamado | Tempo | Depende de |
|---|---|---|---|
| 1 | 01 impressora de rede | 30 min | nada |
| 2 | 03 acesso negado na unidade Z: | 25 min | host com pasta compartilhada |
| 3 | 02 formatação com backup | 90 min | snapshot, mídia de instalação |

Começar por 01 e 03 deixa dois chamados fechados no mesmo dia, porque os dois são de diagnóstico
curto. O 02 é o mais longo e o que precisa de snapshot.

## Chamado 01, impressora de rede

Impressora virtual no host, ou impressora de rede de verdade, com IP fixo na rede da VM.

```powershell
ping 192.168.0.50
Test-NetConnection 192.168.0.50 -Port 9100
Test-NetConnection 192.168.0.50 -Port 515
Test-NetConnection 192.168.0.50 -Port 631
Get-Printer | Format-Table Name, PortName, PrinterStatus
Get-PrintJob -PrinterName "Nome da fila"

# fila travada: parar o spooler, limpar a pasta e subir de novo
Stop-Service Spooler -Force
Remove-Item C:\Windows\System32\spool\PRINTERS\* -Force
Start-Service Spooler

# recriar a porta por linha de comando
Add-PrinterPort -Name "IP_192.168.0.50" -PrinterHostAddress "192.168.0.50"
Add-Printer -Name "Financeiro" -DriverName "Microsoft Print To PDF" -PortName "IP_192.168.0.50"
```

Capturar: o resultado dos três `Test-NetConnection`, a fila antes e depois e a página de teste.

Para produzir o erro de propósito, e ter o "antes", usar uma porta errada na fila, ou o IP de uma
impressora desligada. O print do erro é o que dá sentido ao "depois".

## Chamado 03, acesso negado na unidade Z:

Compartilhar uma pasta no host Linux, com permissão restrita, e mapear na VM com duas contas
diferentes.

```bash
# no host
mkdir -p ~/lab/compartilhado
sudo apt install samba
sudo smbpasswd -a elissandra
```

No `smb.conf` da pasta compartilhada, deixar o acesso só para um usuário:

```ini
[compartilhado]
   path = /home/elissandra/lab/compartilhado
   valid users = elissandra
   read only = no
   browseable = yes
```

```bash
sudo systemctl restart smbd
smbclient -L //localhost -U elissandra
```

Na VM, com a segunda conta, o erro esperado é acesso negado. Depois, com a conta correta:

```cmd
net use Z: /delete
net use Z: \\IP_DO_HOST\compartilhado /user:elissandra * /persistent:yes
net use
whoami /groups
icacls "Z:\"
```

Capturar: o erro de acesso negado, o `net use` funcionando, a pasta aberta com o arquivo de teste e
o resultado de `icacls`.

Se quiser treinar o caso de NTFS, o compartilhamento pode ficar em um Windows no host, com uma
pasta cuja permissão NTFS permita o grupo e negue o usuário. Nesse caso `icacls` mostra a permissão
efetiva, que é o ponto que se quer demonstrar em entrevista.

## Chamado 02, formatação com backup

Sempre com snapshot feito. Levantar, copiar, conferir, instalar, restaurar.

```powershell
systeminfo > D:\inventario.txt
winget list > D:\apps.txt
Get-Printer | Format-Table Name, DriverName, PortName >> D:\inventario.txt
net use >> D:\inventario.txt
netsh wlan export profile key=clear folder=D:\wifi
robocopy C:\Users\usuario D:\backup\usuario /E /R:1 /W:1 /XJ
```

Depois da reinstalação:

```powershell
robocopy D:\backup\usuario C:\Users\usuario /E
winget import -i D:\apps.txt
netsh wlan add profile filename="D:\wifi\Wi-Fi.xml"
```

Capturar: a árvore do backup com tamanho e contagem de arquivos, o `apps.txt`, a máquina já
formatada com os dados restaurados abertos e uma impressão de teste.

## O que preencher no chamado ao terminar

No arquivo do chamado, trocar os campos ainda vazios:

- passo de reprodução: o que você fez para ver o erro, em três linhas;
- o que eu testei: a saída real de cada comando, ou "sem resposta" quando for o caso;
- causa provável: o que estava errado de fato;
- solução: o que resolveu;
- tempo gasto: em minutos, real, mesmo que tenha passado do previsto.

Depois atualizar o número de concluídos no README. Vale mais um chamado fechado com print e tempo
real do que seis preenchidos no improviso: em entrevista, a pergunta seguinte é "me conta como você
descobriu isso", e a resposta precisa ser sua.
