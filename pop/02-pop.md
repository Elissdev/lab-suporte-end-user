# POP 02 Formatação com backup e restauração

**Versão:** 1, dezembro de 2026
**Aplicação:** estação Windows 10 e 11
**Tempo médio de execução:** 2 a 4 horas, conforme volume de dado
**Origem:** chamado 02, estação lenta com suspeita de malware

## Objetivo

Formatar a estação com o menor tempo de parada possível, sem perder dado do usuário, e devolver a
máquina com os programas, as impressoras e os acessos que existiam antes.

## Quando usar

- Suspeita de infecção que não se resolve com limpeza.
- Sistema corrompido, sem reparo por restauração.
- Troca de disco ou de versão do Windows.

## Antes de começar

- Confirmar com o usuário e com o gestor a janela de parada.
- Tirar snapshot ou clone do disco antes de apagar qualquer coisa.
- Ter em mãos a mídia de instalação, a licença e a chave do BitLocker, se o disco estiver cifrado.
- Ter um destino de backup com espaço maior que o usado no perfil.

## Parte 1, levantar o que existe na máquina

Rodar em PowerShell, como administrador, e salvar a saída em arquivo no destino de backup:

```powershell
systeminfo > inventario.txt
hostname >> inventario.txt
whoami >> inventario.txt
wmic csproduct get name,identifyingnumber >> inventario.txt
winget list > apps.txt
Get-Printer | Format-Table Name, DriverName, PortName >> inventario.txt
Get-PrinterPort >> inventario.txt
net use >> inventario.txt
netsh wlan export profile key=clear folder=C:\temp\wifi
certmgr.msc
manage-bde -status
```

O que interessa de cada item:

- `apps.txt` serve para reinstalar com `winget import`.
- Perfis de Wi-Fi, para a máquina voltar na rede sem redigitar senha.
- Gerenciador de certificados, para certificado digital e assinatura de e-mail.
- `manage-bde -status`, para não descobrir depois da formatação que faltava a chave.

## Parte 2, backup

1. Copiar o perfil inteiro: `robocopy C:\Users\usuario D:\backup\usuario /E /R:1 /W:1 /XJ`.
2. Fora do perfil, procurar o que costuma ficar esquecido:
   - arquivo de e-mail local (`.pst` e `.ost`) e assinatura do Outlook;
   - pastas em raiz de disco, tipo `C:\Dados` e `C:\Empresa`;
   - favoritos e senhas do navegador, se não estiverem sincronizados na conta;
   - token ou software de certificado digital;
   - atalhos e mapeamentos de rede.
3. Conferir a cópia antes de formatar: contagem de arquivos e tamanho de origem e destino, e abrir
   três arquivos diferentes a partir do backup.
4. Exportar a lista de programas instalados para reinstalação: já está em `apps.txt`.

## Parte 3, instalação

1. Boot pela mídia, instalação personalizada.
2. Apagar as partições somente depois de o backup estar validado, não antes.
3. Instalar, passar o OOBE com a conta de TI e criar a conta do usuário.
4. Instalar driver de chipset, de rede e de vídeo, nessa ordem, e rodar o Windows Update.
5. Reinstalar os programas com `winget import -i apps.txt`, conferindo o que falhar.

## Parte 4, restauração

1. Copiar os dados de volta com `robocopy D:\backup\usuario C:\Users\usuario /E`.
2. Reconfigurar o Outlook e reconectar o `.pst`.
3. Reinstalar impressoras por porta TCP/IP e remapear as unidades de rede.
4. Reativar o BitLocker e guardar a chave no cofre da empresa.
5. Restaurar os perfis de Wi-Fi: `netsh wlan add profile filename="wifi.xml"`.

## Validação, com o usuário presente

- Abrir o arquivo mais recente que ele usava.
- Abrir o e-mail e enviar uma mensagem para ele mesmo.
- Imprimir uma página.
- Abrir a unidade de rede e salvar um arquivo de teste.
- Conferir a lista de programas com ele antes de devolver a máquina.

## Erros comuns

| Erro | Consequência | Como evitar |
|---|---|---|
| Backup na mesma máquina ou em partição que vai ser apagada | perda total | destino externo, conferido antes |
| Esquecer o `.pst` | perda de histórico de e-mail | procurar arquivo por extensão antes |
| Esquecer a chave do BitLocker | disco novo sem acesso | `manage-bde -status` no levantamento |
| Formatar sem driver de rede | máquina sem internet após instalar | baixar os drivers antes |
| Devolver sem testar com o usuário | retrabalho no mesmo dia | validação em conjunto |

## Registro

No chamado ficam o levantamento, o checklist de backup com a validação, a causa provável e o tempo
gasto. Prints em `evidencias/02-antes.png` e `evidencias/02-depois.png`.
