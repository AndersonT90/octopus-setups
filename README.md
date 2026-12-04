# Octopus Setups

Canal de instalacao do OFlow em servidores de cliente. Um comando por caso.

## Mother

O Mother roda como servico no servidor do cliente e conversa com as integracoes.
O mesmo comando instala quando o Mother nao existe na maquina e atualiza quando existe.

### Atualizar

**Windows Server** — PowerShell como Administrador:

```powershell
irm https://raw.githubusercontent.com/AndersonT90/octopus-setups/main/mother.ps1 | iex
```

**Ubuntu ou Debian** — terminal:

```bash
curl -fsSL https://raw.githubusercontent.com/AndersonT90/octopus-setups/main/mother.sh | sudo bash
```

A atualizacao reaproveita a configuracao do cliente (`appsettings.json`) e a `CHAVE`
e o `IV` ja registrados no servico.

### Instalar em servidor novo

Na primeira instalacao, informe a `CHAVE` (64 hexadecimais) e o `IV` (32 hexadecimais)
da licenca do cliente, a conexao da fila em `RABBITMQ` e o `SERIAL_MOTHER` cadastrado na
licenca para este servidor. O Gates vem preenchido no pacote. O serial vai para a variavel
de maquina no Windows e para `/etc/oflow/mother.env` no Linux.

**Windows Server** — PowerShell como Administrador, numa linha:

```powershell
$env:CHAVE='<64 hex>'; $env:IV='<32 hex>'; $env:RABBITMQ='amqp://usuario:senha@servidor:5672/'; $env:SERIAL_MOTHER='<serial do Mother>'; irm https://raw.githubusercontent.com/AndersonT90/octopus-setups/main/mother.ps1 | iex
```

**Ubuntu ou Debian:**

```bash
curl -fsSL https://raw.githubusercontent.com/AndersonT90/octopus-setups/main/mother.sh | sudo CHAVE=<64 hex> IV=<32 hex> RABBITMQ='amqp://usuario:senha@servidor:5672/' SERIAL_MOTHER=<serial do Mother> bash
```

Sem esses valores, a instalacao nova para antes do download e mostra o comando de
exemplo. Os valores nao aparecem na saida; no Windows, o script apaga as variaveis da
sessao ao terminar. `RABBITMQ` e `SERIAL_MOTHER` tambem servem numa atualizacao, para trocar so a
conexao da fila ou o serial.

No Windows, `$env:MOTHER_SECRET` grava o segredo do handshake da licenca no servico do Mother e
reinicia o servico, inclusive quando o Mother ja esta na versao publicada (aparece
`MOTHER_SECRET APLICADO`). O valor nao aparece na saida:

```powershell
$env:MOTHER_SECRET = Read-Host 'MOTHER_SECRET'; irm https://raw.githubusercontent.com/AndersonT90/octopus-setups/main/mother.ps1 | iex
```

### O que o script faz

O script busca a versao publicada, confere o SHA-256, para o servico, troca o
binario, religa e valida. Se o servidor ja estiver na versao publicada, ele diz
e sai sem alterar nada. Ao final:

```
MOTHER ATUALIZADO PARA 3.15.40
Licenca validada: Servidor autorizado
```

## On-premise (stack completa)

Somente **Ubuntu ou Debian**, nativo ou no WSL do Windows Server. Instala quando
nao ha OFlow na maquina e atualiza quando ha, decidindo pelo estado real dos
containers. A plataforma (WSL ou Linux nativo) e detectada pelo kernel e repassada
ao atualizador:

```bash
curl -fsSL https://raw.githubusercontent.com/AndersonT90/octopus-setups/main/onpremise.sh | sudo bash
```

Argumentos extras chegam ao script de operacao. Por exemplo, so o plano:

```bash
curl -fsSL https://raw.githubusercontent.com/AndersonT90/octopus-setups/main/onpremise.sh | sudo bash -s -- --dry-run
```

Pre-requisitos: `curl`, `jq` e Docker acessivel ao root.

## Versoes publicadas

| Release | Mother | Stack on-premise (atualizador) |
| --- | --- | --- |
| v3.17.6-2 | 3.17.6 | atualizador da v3.17.6 com `--mother-secret` (mantém o nome da imagem) |
| v3.17.6-1 | 3.17.6 | atualizador da v3.17.6 com `--mother-secret` (substituída pela -2) |
| v3.17.6 | 3.17.6 | scripts da v3.15.40 (mesmo SHA-256) |
| v3.15.40 | 3.15.40 | Father 3.15.41, API 3.15.29 e Web 3.15.3 |

O atualizador da stack fixa cada imagem pelo digest. Quando so o Father muda, o
`atualizar-producao.sh` e o `SHA256SUMS.txt` da release vigente sao republicados
e o Mother continua na versao da release.

## O que e preservado no servidor

Configuracao do cliente, licenca, `CHAVE`, `IV`, `SERIAL_MOTHER`, bancos e volumes.
Os pacotes publicados aqui saem com placeholders: nenhum segredo de cliente entra
em release.

## Integridade

Toda execucao confere o `SHA256SUMS.txt` da release antes de instalar, e recusa
seguir se a release nao publicar essa listagem. Os binarios sao gerados a partir
de tag anotada do repositorio do produto, com proveniencia em `provenance.json`.

## Falhas

Qualquer erro para a execucao com uma linha `ERRO:` dizendo o motivo. Download
que nao conecta ou fica parado por 60 segundos e tentado mais duas vezes e,
se falhar, para com `ERRO:`; nunca fica esperando sem fim. O
atualizador da stack imprime um ID de execucao para retomada (`--continuar <id>`)
e mantem a geracao anterior para rollback (`--rollback <id>`).

## Testes

`tests/` exercita os scripts contra uma release falsa servida localmente
(`tests/fixture-release.py`), sem tocar em cliente nenhum:

```bash
bash tests/test-mother-sh.sh    # mother.sh e onpremise.sh
bash tests/test-mother-ps1.sh   # mother.ps1, requer pwsh
```

Cobrem o caminho feliz, o caso "ja esta na versao publicada", a recusa quando o
`SHA256SUMS` diverge, a instalacao nova com e sem `CHAVE`, `IV`, `RABBITMQ` e `SERIAL_MOTHER`, a
preservacao da configuracao na atualizacao e — no PowerShell — a garantia de que o script **nao encerra a
sessao do operador**, que foi o defeito observado em producao em 2026-09-08.

O CI roda tudo em `ubuntu-latest`, inclusive o PowerShell, via `pwsh`, que ja vem
instalado no runner. Runner Windows custa o dobro de minutos e nao e necessario
para o que esses testes verificam.
