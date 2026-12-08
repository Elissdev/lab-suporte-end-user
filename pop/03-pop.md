# POP 03 Acesso negado ao mapear unidade de rede

**Versão:** 1, dezembro de 2026
**Aplicação:** compartilhamento de pasta entre Windows e Windows ou Windows e Linux
**Tempo médio de execução:** 20 a 40 minutos
**Origem:** chamado 03, usuário sem acesso à unidade Z: depois da troca de senha

## Objetivo

Devolver o acesso à pasta compartilhada entendendo se o bloqueio vem da permissão de
compartilhamento, da permissão de arquivo ou de credencial antiga guardada na máquina.

## Modelo que precisa estar claro antes de mexer

Existem duas camadas de permissão e o acesso final é o mais restritivo das duas:

1. **Permissão de compartilhamento (SMB)**, aplicada quando a pasta é acessada pela rede.
2. **Permissão NTFS**, aplicada ao arquivo e à pasta, valendo também localmente.

Se o compartilhamento dá Controle total para Todos, mas o NTFS não dá nada ao usuário, o acesso é
negado. É o erro mais comum de diagnóstico: olhar só uma das camadas.

## Quando usar

- "Acesso negado" ao abrir a unidade mapeada.
- Pasta abre para um colega e não abre para o usuário.
- Parou de funcionar depois de troca de senha, de mudança de setor ou de férias.
- Máquina nova que precisa dos mesmos acessos da anterior.

## Diagnóstico, na ordem

1. Ver o que está mapeado e com qual credencial: `net use`.
2. Ver quem o usuário é na rede e em quais grupos está: `whoami /groups`.
3. No computador ou servidor que hospeda a pasta: `net share` e
   `icacls "C:\Pasta"`.
4. Comparar as duas camadas: o usuário ou o grupo dele aparece no compartilhamento e no NTFS?
5. Testar com um segundo usuário que funciona. Se funciona para o outro, o problema é de permissão
   ou de conta, não do servidor.
6. Ver se há credencial antiga guardada: `cmdkey /list`.

## Procedimento

### 1. Limpar credencial antiga

```cmd
net use * /delete /y
cmdkey /list
cmdkey /delete:servidor
```

Trocar senha não invalida a sessão SMB já aberta. Por isso o acesso continua sendo negado mesmo com
a senha nova, até a sessão ser descartada. Sair da conta e entrar de novo também resolve.

### 2. Remapear informando a credencial

```cmd
net use Z: \\servidor\pasta /user:DOMINIO\usuario * /persistent:yes
```

O asterisco pede a senha sem deixá-la no histórico do prompt.

### 3. Conferir a permissão de compartilhamento

```cmd
net share
net share pasta
```

A coluna de permissão mostra o que cada grupo pode fazer pela rede.

### 4. Conferir a permissão NTFS

```cmd
icacls "C:\Pasta"
icacls "C:\Pasta" /grant "DOMINIO\usuario:(OI)(CI)M"
```

`(OI)` e `(CI)` fazem a permissão valer para arquivos e subpastas. `M` é modificação, que cobre ler,
gravar, alterar e excluir.

### 5. Grupo de segurança

Se o acesso é por grupo, o token do usuário só é atualizado em novo logon. Adicionar ao grupo e
pedir para o usuário sair e entrar de novo.

```cmd
net group "grupo-financeiro" /add DOMINIO\usuario
```

## Validação

- `net use` mostrando a unidade Z: sem erro.
- Abrir a unidade, criar um arquivo de teste e salvar.
- `icacls` conferindo a permissão efetiva depois do ajuste.
- Usuário repetindo a ação que ele fazia antes de perder o acesso.

## Erros comuns

| Sintoma | Causa provável | Ação |
|---|---|---|
| Acesso negado só para um usuário | permissão NTFS ou grupo | comparar `icacls` entre os dois usuários |
| Pede senha em looping | credencial antiga em cache | `cmdkey /delete` e `net use * /delete` |
| Acesso negado mesmo sendo administrador local | permissão é do servidor, não da estação | ajustar no servidor |
| Funciona por IP e falha por nome | resolução de nome ou DNS | testar `nslookup` e corrigir DNS |
| Some depois de reiniciar | mapeamento não persistente | `/persistent:yes` ou script de logon |

## Escalonamento

Se a permissão estiver correta nas duas camadas e o erro continuar, o caso é de infraestrutura:
servidor, controlador de domínio ou política de grupo. Abrir chamado com o resultado de `icacls`,
`net share` e `whoami /groups`.

## Registro

No chamado ficam os testes, qual camada estava bloqueando, a correção aplicada e o tempo gasto.
Prints em `evidencias/03-antes.png` e `evidencias/03-depois.png`.
