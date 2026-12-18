<div align="center">

# 🛡️ CRSPIPS

**Sistema de Prevenção de Intrusões (IPS) para Windows Server e Windows 10/11, com ou sem IIS**

Detecta ataques nos logs do seu servidor e bloqueia os atacantes automaticamente no Windows Firewall.

![.NET 10](https://img.shields.io/badge/.NET-10-512BD4)
![Windows](https://img.shields.io/badge/Windows-Server%202016%2B%20%7C%2010%20%7C%2011-0078D4)
![IIS](https://img.shields.io/badge/IIS-opcional-0078D4)
![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green)

Desenvolvido por **crsp.dev**

![Dashboard do CRSPIPS](docs/imagens/dashboard.png)

</div>

---

## Índice

- [O que é o CRSPIPS](#o-que-é-o-crspips)
- [Telas do sistema](#telas-do-sistema)
- [Qual instalação escolher](#qual-instalação-escolher)
- [Teste em 10 minutos](#teste-em-10-minutos)
- [Como fazer (guia por tarefa)](#como-fazer-guia-por-tarefa)
- [Como funciona](#como-funciona)
- [Funcionalidades](#funcionalidades)
- [Requisitos](#requisitos)
- [Instalação com IIS](#instalação-com-iis)
- [Instalação sem IIS](#instalação-sem-iis)
- [Primeira configuração](#primeira-configuração)
- [Listas negras](#listas-negras)
- [Endpoints e IIS: desempenho dos sites](#endpoints-e-iis-desempenho-dos-sites)
- [Exportar para CSV](#exportar-para-csv)
- [Testando a instalação](#testando-a-instalação)
- [Comandos do dia a dia](#comandos-do-dia-a-dia)
- [Atualizando para uma nova versão](#atualizando-para-uma-nova-versão)
- [Emergência: me bloqueei](#emergência-me-bloqueei)
- [Solução de problemas](#solução-de-problemas)
- [Desinstalação](#desinstalação)
- [Para desenvolvedores](#para-desenvolvedores)
- [Créditos e licença](#créditos-e-licença)

---

## O que é o CRSPIPS

Todo servidor ligado à internet recebe, o dia inteiro, tentativas de invasão: robôs que testam senhas no
Área de Trabalho Remota (RDP), que procuram páginas de WordPress ou arquivos de configuração esquecidos,
que tentam invadir o SQL Server.

O CRSPIPS fica de olho nisso por você:

1. **Observa** os logs do IIS, os erros do HTTP.sys e as falhas de login do Windows.
2. **Reconhece** o comportamento de ataque, por exemplo 5 senhas erradas no RDP em 5 minutos, ou alguém procurando `/.env`.
3. **Bloqueia** o IP do atacante direto no Windows Firewall, por um tempo que aumenta a cada reincidência.
4. **Mostra tudo** em um painel web: quem atacou, de onde (país, cidade, provedor), o quê e quando.

Ele começa em **modo simulação**: registra o que bloquearia, mas não bloqueia nada. Assim você confere por alguns dias,
ajusta o que for preciso e só depois liga os bloqueios de verdade.

## Telas do sistema

> As imagens usam **dados de demonstração**: IPs reservados para documentação e sites fictícios.

### Bloqueios: quem foi barrado, de onde e por quê

![Tela de bloqueios](docs/imagens/bloqueios.png)

### Regras de detecção: ligue, desligue e ajuste

![Tela de regras de detecção](docs/imagens/regras.png)

### Endpoints: desempenho e erros de cada rota

![Tela de endpoints](docs/imagens/endpoints.png)

### IIS: memória, CPU e acessos por site

![Tela do IIS](docs/imagens/iis.png)

---

## Como funciona

```
  Internet
     │
     ▼
┌─────────────┐     logs      ┌──────────────────────┐   regras de bloqueio   ┌──────────────────┐
│  IIS / RDP  │ ────────────► │  Serviço CRSPIPS     │ ─────────────────────► │ Windows Firewall │
│ SQL Server  │               │  (detecta e decide)  │                        └──────────────────┘
└─────────────┘               └──────────┬───────────┘
                                         │ banco de dados
                                         ▼
                              ┌──────────────────────┐
                              │  Painel web CRSPIPS  │  ← você acompanha e configura por aqui
                              └──────────────────────┘
```

São duas partes:

| Parte | O que faz | Onde roda |
|---|---|---|
| **Serviço CRSPIPS** | Lê os logs, detecta ataques e mexe no firewall | Serviço do Windows, como LocalSystem |
| **Painel web** | Dashboard, monitor, endpoints e IIS, bloqueios, regras, listas e configurações | Site no IIS ou sozinho (servidor web embutido) |

O painel **nunca** mexe no firewall diretamente. Ele só registra o que você quer, e o serviço aplica em até 2 segundos.
Assim o site no IIS não precisa de permissão de administrador.

## Funcionalidades

- **Dashboard** com ataques, países de origem, IPs mais agressivos e URLs mais atacadas, atualizado sozinho a cada 30 segundos. Um filtro de período (**Hoje, 7, 14, 30, 90, 120, 180, 360 dias ou Tudo**) vale para todos os cards, gráficos e tabelas.
- **Monitor em tempo real** dos eventos suspeitos, com país, cidade, provedor e qual site foi atacado. Filtra por fonte, país, status HTTP e IP (completo ou só o começo).
- **Endpoints**: requisições por site, método e endpoint (total, sem erro, 4xx, 5xx, % de erro, tempo médio e máximo), com gráfico por hora ou dia e tabela ordenável por qualquer coluna.
- **IIS**: acessos, erros e tempo de resposta de cada site, e memória e CPU de cada application pool (mínima, média e máxima), com gráficos.
- **Exportação para CSV** das tabelas Endpoints, Sites do IIS e Bloqueios, respeitando os filtros e a ordem da tela.
- **Proteção de RDP e SQL Server** pelas falhas de login do Windows (eventos 4625, 140 e 18456).
- **Proteção dos sites**: varreduras, páginas inexistentes, injeção SQL, XSS, path traversal, Log4Shell, busca de backups e arquivos de configuração.
- **16 regras prontas**, fáceis de ligar, desligar e ajustar, e regras próprias com expressões regulares.
- **Punição progressiva**: 1 hora na primeira vez, depois 24 horas, 7 dias, 30 dias.
- **Política de países**: permitir só o Brasil no RDP, por exemplo.
- **Listas negras**: manual e **listas públicas atualizadas todo dia** (Spamhaus DROP, DShield e outras), no modo **Ativa** (direto no firewall) ou **Reativa** (bloqueia o IP da lista na primeira tentativa suspeita, sem encher o firewall). Você também pode cadastrar **suas próprias listas externas** (qualquer URL HTTPS).
- **Regras do firewall separadas pela origem**: `CRSPIPS_LOGIIS_*`, `CRSPIPS_HTTPERR_*`, `CRSPIPS_EVENTOWINDOWS_*`, manuais, lista negra e listas externas.
- **Lista branca**: IPs que nunca são bloqueados. Os IPs do servidor e dos administradores do painel já são protegidos automaticamente.
- **Importação por CSV** na lista branca e na lista negra, com modelo pronto para baixar.
- **Geolocalização** com MaxMind GeoLite2, baixada e atualizada automaticamente.
- **Auditoria** de tudo que os administradores fazem.
- Painel em **português e inglês**, com tema claro e escuro.

## Requisitos

| Item | Detalhe |
|---|---|
| Sistema | Windows Server 2016 ou superior, ou Windows 10/11. **Linux, macOS e contêineres não são suportados** (o bloqueio é feito no Windows Firewall) |
| Permissão | Administrador do computador, para instalar |
| Para compilar | [Git](https://git-scm.com) e [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) |
| IIS | **Opcional.** Com ele, o painel roda como site e os ataques web são detectados pelos logs |
| Firewall | Windows Firewall ligado, com a ação padrão de entrada **Bloquear** (é o padrão do Windows) |
| Internet (saída HTTPS) | `download.maxmind.com`, `www.spamhaus.org`, `feeds.dshield.org` |
| Conta MaxMind | Gratuita e opcional, para mostrar país e cidade: [maxmind.com/en/geolite2/signup](https://www.maxmind.com/en/geolite2/signup) |

Para instalar o Git e o SDK pelo terminal:

```powershell
winget install Git.Git
```

```powershell
winget install Microsoft.DotNet.SDK.10
```

Baixe o código (feche e abra o PowerShell depois de instalar as ferramentas acima):

```powershell
git clone https://github.com/cassiorsp/CRSPIPS.git
```

```powershell
cd CRSPIPS
```

---

## Qual instalação escolher

| Sua situação | Caminho |
|---|---|
| Só quero conhecer o sistema | [Teste em 10 minutos](#teste-em-10-minutos) |
| Windows Server que já hospeda sites no IIS | [Instalação com IIS](#instalação-com-iis) |
| Windows 10/11 e quero usar IIS | [Ative o IIS](#0-ative-o-iis-se-ainda-não-estiver-ativo) e siga a instalação com IIS |
| Computador ou servidor **sem** IIS | [Instalação sem IIS](#instalação-sem-iis) |

### O que funciona com e sem IIS

| Recurso | Com IIS | Sem IIS |
|---|:---:|:---:|
| Proteção de RDP e SQL Server (eventos do Windows) | ✅ | ✅ |
| Lista branca, listas negras, listas públicas e bloqueio manual | ✅ | ✅ |
| Política de países | ✅ | ✅ |
| Erros do HTTP.sys (HTTPERR) | ✅ | Só para programas que usam o HTTP.sys |
| Detecção de ataques web e tela Endpoints | ✅ | Só com logs no [formato do IIS](#posso-proteger-nginx-apache-ou-outro-servidor-web) |
| Tela IIS (sites e application pools) | ✅ | ❌ |

---

## Teste em 10 minutos

Roda o painel em uma janela do PowerShell, sem IIS, sem serviço e **sem tocar no firewall**. Na pasta do código:

```powershell
$env:CRSPIPS__CaminhoBanco = "$env:TEMP\crspips-teste\crspips.db"
```

```powershell
$env:ASPNETCORE_ENVIRONMENT = "Development"
```

```powershell
dotnet run --project src\CRSP.IPS.Web --no-launch-profile -- --urls http://127.0.0.1:5077
```

Abra <http://127.0.0.1:5077>, crie o administrador e navegue. O painel vai mostrar **motor offline**, porque o serviço
que detecta e bloqueia não está rodando. Para encerrar, pressione `Ctrl+C`.

---

## Como fazer (guia por tarefa)

| Quero… | Como |
|---|---|
| Criar o primeiro administrador | No próprio computador, abra o painel por `127.0.0.1` ([com IIS](#9-crie-o-primeiro-administrador), [sem IIS](#4-crie-o-administrador)) |
| Nunca bloquear o meu IP | **Listas** → lista branca → adicionar ([detalhes](#-2-lista-branca-quem-nunca-pode-ser-bloqueado)) |
| Mostrar país e cidade dos ataques | Cadastre a chave MaxMind em **Configurações** ([detalhes](#-3-geolocalização-país-cidade-e-provedor)) |
| Começar a bloquear de verdade | Em **Configurações**, desligue o modo simulação ([detalhes](#-7-ligue-os-bloqueios)) |
| Bloquear um IP agora | **Bloqueios** → **Bloquear IP** |
| Desbloquear um IP | **Bloqueios** → marque o IP → **Desbloquear selecionados** |
| Criar ou ajustar uma regra | **Regras de detecção** → **Nova regra** ou o ícone de lápis ([detalhes](#-4-revise-as-regras)) |
| Permitir RDP só do Brasil | **Países** ([detalhes](#-5-política-de-países-recomendado-para-rdp)) |
| Importar muitos IPs de uma vez | **Listas** → importar CSV ([detalhes](#importar-várias-faixas-por-csv-lista-negra-e-lista-branca)) |
| Usar listas públicas de IPs maliciosos | **Listas** → listas externas ([detalhes](#listas-externas-atualizadas-todo-dia)) |
| Gerar relatório | Botão **Exportar CSV** ([detalhes](#exportar-para-csv)) |
| Dar acesso a outra pessoa | **Usuários** → novo usuário |
| Testar se está detectando | Rode o [simulador de ataques](#simular-ataques-sem-precisar-de-um-ataque-real) |
| Ver o que foi criado no firewall | [Regras no firewall](#ver-as-regras-criadas-no-firewall) |
| Atualizar a versão | [Atualizando](#atualizando-para-uma-nova-versão) |
| Voltar a entrar depois de me bloquear | [Emergência](#emergência-me-bloqueei) |
| Remover tudo | [Desinstalação](#desinstalação) |

---

## Instalação com IIS

> Todos os comandos são para o **PowerShell aberto como administrador** no servidor, dentro da pasta do código.

### 0. Ative o IIS (se ainda não estiver ativo)

No **Windows Server**:

```powershell
Install-WindowsFeature Web-Server, Web-WebSockets, Web-Mgmt-Console
```

No **Windows 10/11** (alguns recursos podem faltar na edição Home; nesse caso use a [instalação sem IIS](#instalação-sem-iis)):

```powershell
Enable-WindowsOptionalFeature -Online -All -FeatureName IIS-WebServerRole, IIS-WebSockets, IIS-ManagementConsole
```

Abra <http://localhost>: se aparecer a página do IIS, está ativo. Instale o IIS **antes** do Hosting Bundle (passo 2).

### 1. Defina os nomes usados na instalação

Rode este bloco primeiro. Os comandos seguintes usam essas variáveis. Troque o domínio pelo seu.

```powershell
$Pool     = "CRSPIPS"                     # nome do pool de aplicativos do IIS
$Site     = "CRSPIPS"                     # nome do site no IIS
$Dominio  = "ips.suaempresa.com.br"       # endereço do painel
$PastaWeb = "C:\inetpub\CRSPIPS"          # onde fica o painel
$PastaSvc = "C:\Servicos\CRSPIPS"         # onde fica o serviço
$Dados    = "C:\ProgramData\CRSPIPS"      # banco, bases GeoIP e logs
$AppCmd   = "$env:windir\System32\inetsrv\appcmd.exe"
```

### 2. Instale o .NET 10 Hosting Bundle

Baixe e instale o **ASP.NET Core Runtime 10 — Windows Hosting Bundle** em
[dotnet.microsoft.com/download/dotnet/10.0](https://dotnet.microsoft.com/download/dotnet/10.0).
Ele instala o runtime usado pelo painel e pelo serviço. Ative também o WebSocket do IIS (o painel é feito em Blazor
e usa uma conexão WebSocket; sem ele as telas ficam lentas) e reinicie o IIS:

```powershell
Install-WindowsFeature Web-WebSockets
iisreset
```

### 3. Gere os arquivos do sistema

Em uma máquina com o **.NET 10 SDK** (pode ser o próprio servidor), dentro da pasta do projeto:

```powershell
dotnet publish src\CRSP.IPS.Worker -c Release -o $PastaSvc
dotnet publish src\CRSP.IPS.Web    -c Release -o $PastaWeb
```

Se gerou em outra máquina, copie as duas pastas para os mesmos caminhos no servidor.

### 4. Crie a pasta de dados

```powershell
New-Item -ItemType Directory -Force $Dados | Out-Null
```

### 5. Crie o pool de aplicativos

O painel é ASP.NET Core, então o pool fica **sem código gerenciado** (No Managed Code):

```powershell
& $AppCmd add apppool /name:$Pool /managedRuntimeVersion:"" /managedPipelineMode:Integrated
```

### 6. Crie o site

```powershell
& $AppCmd add site /name:$Site /physicalPath:$PastaWeb /bindings:"http/*:80:$Dominio"
& $AppCmd set app "$Site/" /applicationPool:$Pool
```

> **Recomendado:** adicione um certificado HTTPS (por exemplo com o [win-acme](https://www.win-acme.com/))
> e deixe o painel acessível só pela rede interna ou VPN.

### 7. Dê permissão ao pool na pasta de dados

O painel precisa **gravar** no banco (o SQLite cria os arquivos `-wal` e `-shm` ao lado do banco):

```powershell
icacls $Dados /grant "IIS AppPool\${Pool}:(OI)(CI)M" /T
```

Confira. Deve aparecer uma linha `IIS APPPOOL\CRSPIPS:(OI)(CI)(M)`:

```powershell
icacls $Dados
```

### 8. Crie e inicie o serviço

```powershell
sc.exe create CRSPIPS binPath= "$PastaSvc\CRSPIPS.Worker.exe" start= delayed-auto obj= LocalSystem
sc.exe description CRSPIPS "CRSPIPS - Sistema de Prevencao de Intrusoes"
sc.exe failure CRSPIPS reset= 86400 actions= restart/5000/restart/5000/restart/30000
sc.exe start CRSPIPS
```

O `failure` faz o Windows reiniciar o serviço sozinho se ele cair.

Confira se ficou **RUNNING**:

```powershell
sc.exe query CRSPIPS
```

### 9. Crie o primeiro administrador

Por segurança, o primeiro usuário só pode ser criado **no próprio servidor**. Crie um acesso local temporário:

```powershell
& $AppCmd set site /site.name:$Site "/+bindings.[protocol='http',bindingInformation='127.0.0.1:8085:']"
```

Abra **no navegador do servidor**: <http://127.0.0.1:8085>

Crie o administrador (senha com no mínimo 10 caracteres, letras e números). Depois disso, o acesso local pode ser removido:

```powershell
& $AppCmd set site /site.name:$Site "/-bindings.[protocol='http',bindingInformation='127.0.0.1:8085:']"
```

A partir daqui, use o endereço normal: `http://ips.suaempresa.com.br` (ou `https://`).

---

## Instalação sem IIS

O painel tem servidor web embutido (Kestrel), então **não é preciso instalar outro programa**. Os executáveis abaixo
já levam o .NET junto: o computador de destino não precisa de nada instalado. Use o PowerShell como administrador.

### 1. Gere os arquivos

```powershell
$PastaWeb = "C:\CRSPIPS\painel"
$PastaSvc = "C:\CRSPIPS\servico"
$Dados    = "C:\ProgramData\CRSPIPS"
```

```powershell
dotnet publish src\CRSP.IPS.Web -c Release -r win-x64 --self-contained -o $PastaWeb
```

```powershell
dotnet publish src\CRSP.IPS.Worker -c Release -r win-x64 --self-contained -o $PastaSvc
```

Para instalar em outro computador, copie as duas pastas para os mesmos caminhos nele. Em Windows ARM, troque `win-x64` por `win-arm64`.

### 2. Instale o serviço (detecta e bloqueia)

```powershell
New-Item -ItemType Directory -Force $Dados | Out-Null
sc.exe create CRSPIPS binPath= "$PastaSvc\CRSPIPS.Worker.exe" start= delayed-auto obj= LocalSystem
sc.exe failure CRSPIPS reset= 86400 actions= restart/5000/restart/5000/restart/30000
sc.exe start CRSPIPS
```

### 3. Faça o painel iniciar junto com o Windows

O painel roda por uma tarefa agendada, com uma conta sem privilégios (`SERVIÇO LOCAL`):

```powershell
icacls $Dados /grant "*S-1-5-19:(OI)(CI)M" /T
```

```powershell
$acao      = New-ScheduledTaskAction -Execute "$PastaWeb\CRSPIPS.Web.exe" -Argument "--urls http://127.0.0.1:5077" -WorkingDirectory $PastaWeb
$gatilho   = New-ScheduledTaskTrigger -AtStartup
$conta     = New-ScheduledTaskPrincipal -UserId "NT AUTHORITY\LOCALSERVICE" -LogonType ServiceAccount
$opcoes    = New-ScheduledTaskSettingsSet -ExecutionTimeLimit 0 -RestartCount 3 -RestartInterval (New-TimeSpan -Minutes 1)
Register-ScheduledTask -TaskName "CRSPIPS Painel" -Action $acao -Trigger $gatilho -Principal $conta -Settings $opcoes
Start-ScheduledTask -TaskName "CRSPIPS Painel"
```

Não use `sc.exe create` para o painel: ele não é um serviço do Windows e o início falha com o erro 1053.

### 4. Crie o administrador

No próprio computador, abra <http://127.0.0.1:5077> e crie o usuário (mínimo de 10 caracteres, com letras e números).
Depois siga a [Primeira configuração](#primeira-configuração).

### 5. Acesso de outros computadores (opcional)

Assim como foi instalado, o painel só responde no próprio computador. É o mais seguro: entre por Área de Trabalho Remota ou VPN
e abra `http://127.0.0.1:5077`.

Para publicar com HTTPS, coloque um proxy reverso na frente. Um exemplo é o [Caddy](https://caddyserver.com), que obtém o
certificado sozinho (exige um domínio apontando para o computador e as portas 80 e 443 liberadas).

> ⚠️ **Antes de ligar um proxy:** crie o administrador (passo 4). Sem o ajuste abaixo, o painel enxerga todo visitante
> como `127.0.0.1`, e a proteção do primeiro acesso, a imunidade do IP do administrador e o limite de tentativas de
> login deixam de distinguir quem é quem.

```powershell
[Environment]::SetEnvironmentVariable('ASPNETCORE_FORWARDEDHEADERS_ENABLED', 'true', 'Machine')
```

Essa variável vale para todos os aplicativos ASP.NET Core do computador. Só use com o painel escutando em `127.0.0.1`,
como acima. Reinicie o computador e inicie o proxy:

```powershell
winget install CaddyServer.Caddy
```

```powershell
caddy reverse-proxy --from ips.suaempresa.com.br --to 127.0.0.1:5077
```

Esse comando funciona enquanto a janela estiver aberta. Para deixá-lo permanente, veja a
[documentação do Caddy sobre serviço no Windows](https://caddyserver.com/docs/running#windows-service).

### Posso proteger nginx, Apache ou outro servidor web?

Para RDP, SQL Server, listas e países, sim: nada disso depende do servidor web. Já a **leitura dos logs web** entende
apenas o formato **W3C** como o do IIS: arquivos `u_ex*.log` com a linha `#Fields:` contendo ao menos `date`, `time`
e `c-ip`. Os logs padrão do nginx, do Apache e do Caddy **não são lidos**. Se você gerar arquivos nesse formato,
aponte a pasta deles em **Configurações** → *Pasta de logs do IIS*.

---

## Primeira configuração

Siga esta ordem no painel:

### ✅ 1. Confira se o motor está online

No topo do painel deve aparecer o selo verde **Motor online**. Se estiver vermelho, veja [Solução de problemas](#solução-de-problemas).

### ✅ 2. Lista branca: quem nunca pode ser bloqueado

Em **Listas → Lista branca**, inclua:

- o IP fixo da empresa e da VPN;
- serviços de monitoramento (UptimeRobot e similares);
- parceiros e integrações que acessam suas APIs.

As redes internas (`10.x`, `172.16.x`, `192.168.x`) já vêm cadastradas.

> **Servidor atrás de NAT ou proxy?** Abra um log do IIS (`C:\inetpub\logs\LogFiles\W3SVC*\u_ex*.log`) e veja a coluna
> de IP do cliente (`c-ip`). Se aparecer sempre o mesmo IP interno, o CRSPIPS não enxerga o IP real do atacante. Nesse
> caso mantenha as redes privadas na lista branca e fale com quem administra o roteador ou proxy.

### ✅ 3. Geolocalização (país, cidade e provedor)

1. Crie uma conta gratuita em [maxmind.com](https://www.maxmind.com/en/geolite2/signup).
2. No site da MaxMind: **Account → Manage License Keys → Generate new license key**. Anote o **Account ID** e a **chave**.
3. No painel: **Configurações → Geolocalização**, preencha os dois campos e clique em **Salvar e baixar**.

O serviço baixa as bases em até 15 segundos e as atualiza sozinho a cada 24 horas.
A chave fica guardada criptografada. Use a chave de licença, **nunca** a senha da conta.

### ✅ 4. Revise as regras

Em **Regras de detecção** estão as 16 regras prontas. Os ajustes mais comuns:

| Regra | Padrão | Quando ajustar |
|---|---|---|
| Falha de login RDP / Windows | 5 falhas em 5 min | Se usuários legítimos erram muito a senha |
| Excesso de 404 | 30 em 1 min | Se seus sites têm muitos links quebrados |
| Scanner de PHP/JSP | 3 em 5 min | **Desative** se o IIS hospeda algum site PHP |
| Varredura de Exchange/OWA | 3 em 10 min | **Desative** se o servidor tem Exchange |
| Excesso de 401/403 | desativada | Deixe desligada se usa autenticação Windows ou app com token |
| Varredura de URLs sensíveis | 3 em 5 min | **Tire `/wp-json` e `/wp-includes` do padrão** se algum site seu roda WordPress |

A regra **Varredura de URLs sensíveis** cobre WordPress, `/.env`, `/.git`, pastas de credenciais (`/.aws`, `/.docker`,
`/.claude`, `/.config`, `/.boto`, `/.npmrc`, `/.kube` e outras), phpMyAdmin e actuator. Os scanners inventam nomes novos o
tempo todo: confira as **URLs mais atacadas** no Dashboard e acrescente ao padrão o que ainda não estiver coberto.

**Rotas que devolvem 404 de propósito** (ex.: uma API que responde 404 quando o registro não existe): edite a regra
**Excesso de 404** e preencha **URLs ignoradas** com uma expressão regular. Ela é testada contra a URL e contra
"MÉTODO URL":

| Quero ignorar | URLs ignoradas |
|---|---|
| Só o POST da rota | `^POST /api/configuracao/empresa` |
| A rota com qualquer método | `^/api/configuracao/empresa` |
| Várias rotas | `^/api/configuracao/empresa\|^/favicon\.ico\|^/img/site\.webmanifest` |

O campo existe em todas as regras de Log IIS e HTTPERR e passa a valer em até 5 segundos (o serviço relê as regras a cada ciclo).

### ✅ 5. Política de países (recomendado para RDP)

Se só pessoas do Brasil acessam o RDP, em **Países** escolha:

- **Modo:** Permitir somente países listados
- **Países:** Brasil
- **Como aplicar:** Firewall por portas
- **Portas:** `3389`

Isso barra o RDP de qualquer outro país **antes** da tela de login. Para os sites, prefira
**Reativa (somente eventos suspeitos)**: só é bloqueado quem, vindo de fora, fizer algo suspeito.
Visitantes, Google e integrações não são afetados.

### ✅ 6. Deixe em simulação por alguns dias

Acompanhe o **Dashboard**, o **Monitor** e a tela **Bloqueios** (situação *Simulado*). Confira se:

- os IPs bloqueados são mesmo atacantes (varreduras, senhas erradas em sequência);
- nenhum cliente, parceiro ou funcionário aparece entre os bloqueados.

### ✅ 7. Ligue os bloqueios

Em **Configurações**, desligue **Modo simulação** e clique em **Salvar configurações do motor**.
Se quiser recomeçar as estatísticas do zero, use antes **Configurações → Limpar histórico**.

---

## Listas negras

O CRSPIPS tem dois tipos de lista negra:

### Lista negra manual

Em **Listas → Lista negra**, você cadastra IPs ou redes que devem ficar bloqueados **para sempre**.
Aceita IP (`203.0.113.7`), rede (`203.0.113.0/24`) ou intervalo (`203.0.113.1-203.0.113.50`).

### Importar várias faixas por CSV (lista negra e lista branca)

Na tela da lista, clique em **Baixar modelo CSV**, preencha e envie em **Importar arquivo CSV**. O formato é:

```csv
faixa;descricao
203.0.113.7;IP único
198.51.100.0/24;Rede em CIDR
192.0.2.10-192.0.2.50;Intervalo de endereços
2001:db8::/32;Faixa IPv6
```

- A descrição é opcional. O separador pode ser ponto e vírgula (padrão do Excel em português) ou vírgula.
- Até 5.000 linhas e 1 MB por arquivo. Linhas repetidas ou já cadastradas são ignoradas.
- Cada linha passa pelas mesmas regras da inclusão manual. As linhas com erro aparecem na tela com o número da linha,
  e as demais são gravadas.

### Listas externas (atualizadas todo dia)

Em **Listas → Listas externas** ficam as listas públicas de IPs maliciosos. O serviço baixa cada uma a cada 24 horas.

| Lista | O que contém | Padrão | Recomendação |
|---|---|---|---|
| **Spamhaus DROP** | Redes de criminosos, sem nenhum uso legítimo (~1.500 faixas) | Ativa | Manter **Ativa** |
| **DShield Top 20** | As 20 redes que mais atacam no mundo | Ativa | Manter **Ativa** |
| **IPsum nível 3+** | IPs em 3 ou mais listas de ataque (dezenas de milhares) | Desativada | **Reativa** |
| **CINS Army** | IPs com pior reputação em sensores de segurança | Desativada | **Reativa** |
| **blocklist.de** | IPs reportados nas últimas 48 h (mais ruído) | Desativada | **Reativa** |

Cada lista tem quatro modos (botões no cartão da lista e campo **Modo inicial** ao cadastrar):

| Modo | Baixa? | Vai para o firewall? | O que acontece com um IP da lista |
|---|---|---|---|
| **Desativada** | não | não | nada |
| **Avaliação** | sim | não | só aparece nas **coincidências** (quais IPs da lista acessaram seus sites). **Não bloqueia.** |
| **Reativa** | sim | **não** | é bloqueado na **primeira tentativa suspeita** (qualquer evento que case com uma regra ativa: 404, `/.env`, senha errada no RDP…), sem esperar o limite da regra. Uma visita normal ao site não bloqueia. |
| **Ativa** | sim | **sim** | todas as faixas são bloqueadas no firewall antes de chegar ao servidor |

**Ativa ou Reativa?**

- **Ativa** para listas pequenas e de altíssima confiança (Spamhaus, DShield): bloqueiam até o primeiro pacote e
  custam quase nada ao firewall.
- **Reativa** para listas grandes de IPs individuais (IPsum, CINS, blocklist.de): não enchem o firewall com dezenas
  de milhares de endereços e não derrubam quem só navega. Essas listas trazem IPs dinâmicos e CGNAT de operadoras,
  que depois vão para usuários comuns; na Reativa, só é bloqueado quem realmente tentar atacar.
- O bloqueio da Reativa é um bloqueio comum do CRSPIPS: aparece em **Bloqueios** com a origem *Lista externa* e o
  motivo `Lista externa: <nome>`, segue a punição progressiva e vai para a regra da fonte do evento
  (`CRSPIPS_LOGIIS_*`, `CRSPIPS_HTTPERR_*` ou `CRSPIPS_EVENTOWINDOWS_*`).

**Como avaliar uma lista antes de usar:**

1. Coloque a lista em **Avaliação**.
2. Espere alguns dias e veja a tabela **Coincidências com o tráfego real** (a coluna **Bloqueio** mostra a situação
   de cada IP).
3. Se só aparecerem varreduras e ataques, pode passar para **Reativa** ou **Ativa**.
4. Se aparecerem acessos normais de operadoras brasileiras (Vivo, Claro, TIM) ou de parceiros, prefira **Reativa**
   (ou deixe desativada): na **Ativa** a lista bloquearia usuários legítimos.

**Proteções das listas:**

- Nada que esteja na lista branca, nas redes internas, nos IPs do servidor ou nos IPs dos administradores é
  bloqueado, mesmo que venha na lista (vale para Reativa e Ativa).
- Se um download falhar ou vier corrompido, a versão anterior continua valendo.
- As listas em modo **Ativa** ficam em regras próprias no firewall (`CRSPIPS_LISTAEXTERNA_*`), separadas dos
  bloqueios do motor.

**Adicionar uma lista própria:** em **Listas → Listas externas → Nova lista**, informe o nome, uma ou mais URLs HTTPS,
o formato (texto com um IP ou faixa por linha, Spamhaus JSON ou DShield), o intervalo de atualização e o **Modo
inicial** (Desativada, Avaliação, Reativa ou Ativa). Comece em **Avaliação**. As listas cadastradas por você podem ser
excluídas; as do catálogo só podem ser desativadas.

> Em **modo simulação**, as listas são baixadas, mas nada vai para o firewall.

---

## Endpoints e IIS: desempenho dos sites

Além de bloquear ataques, o serviço mede o que acontece no IIS. As telas **Endpoints** e **IIS** têm o mesmo filtro de
período (Hoje, 7, 14, 30 ou 90 dias, conforme a tela) e atualizam sozinhas a cada 30 segundos.

- **Endpoints**: o número de requisições de cada rota. Números, GUIDs e tokens viram `{id}` (`/api/os/123` →
  `/api/os/{id}`), arquivos estáticos são agrupados e o endereço é sempre mostrado sem a query string. Filtre por site,
  use **Somente com erro** e o campo **Filtrar endpoint**. Clique no título de uma coluna para ordenar (de novo para
  inverter): Total, Sem erro, 4xx, 5xx, % erro, tempo médio e tempo máximo.
- **IIS**: a tabela **Sites** mostra acessos, erros 5xx, tempo médio e a memória e a CPU do application pool do site. Todas as colunas a partir de **Acessos**
  ordenam. **Pools do IIS** ordena por memória máxima, CPU máxima e número de processos. O gráfico mostra a memória do
  pool escolhido (mínima, média e máxima) e as requisições dos sites desse pool.

Como a coleta funciona e o que fica no banco:

- A contagem começa **quando o serviço foi iniciado**: o histórico anterior dos logs não é contado.
- A memória e a CPU vêm dos processos `w3wp.exe`, medidos a cada 30 segundos. Um pool só aparece **depois da primeira
  requisição**, porque o IIS inicia o processo sob demanda.
- Só agregados são gravados (uma linha por hora, site, método e endpoint; janelas de 5 minutos por pool), nunca uma linha
  por requisição. A retenção é ajustável em **Configurações** e vem com 90 dias para endpoints e 30 dias para memória e CPU.
- Se o log do IIS grava o hostname (`cs-host`), o nome do site nas requisições é o hostname. Se ele não bater com o nome do
  site no IIS, a memória do pool deixa de aparecer na linha daquele site.

---

## Exportar para CSV

Os botões **Exportar CSV** ficam em **Endpoints**, na tabela **Sites** da tela **IIS** e em **Bloqueios**. O arquivo traz
**todas as linhas do filtro atual, na ordem da tabela** (sem o limite de linhas mostradas na tela; Bloqueios exporta até
50.000). O separador é ponto e vírgula e a codificação é UTF-8 com BOM, então o Excel em português abre direto, com acentos.
Os valores que começam com `=`, `+`, `-` ou `@` recebem um apóstrofo para o Excel não os executar como fórmula.

---

## Testando a instalação

### Simular ataques sem precisar de um ataque real

O projeto traz um script que grava um log no formato do IIS com ataques simulados. Ele usa só IPs reservados
para documentação, que não pertencem a ninguém.

1. No painel: **Configurações → Pasta de logs do IIS** = `C:\ProgramData\CRSPIPS\simulacao` → **Salvar configurações do motor**.
2. Aguarde uns 5 segundos e rode:

```powershell
powershell -ExecutionPolicy Bypass -File .\ferramentas\SimularAtaque.ps1
```

3. Em até 5 segundos devem aparecer no **Monitor** e em **Bloqueios** (como *Simulado*):
   - `203.0.113.7`: *Excesso de 404*
   - `198.51.100.23`: *Varredura de URLs sensíveis*
   - `203.0.113.50`: tráfego normal, **não** deve ser bloqueado
4. Ao terminar, volte a pasta de logs para `C:\inetpub\logs\LogFiles`.

### Ver as regras criadas no firewall

Todas as regras ficam no grupo **CRSPIPS**, são de entrada e têm até 1.000 endereços cada. O número no final cresce
conforme a quantidade de endereços (`_00001`, `_00002`…):

| Regra | O que contém |
|---|---|
| `CRSPIPS_LOGIIS_00001` | IPs bloqueados por regras do **Log IIS** (404, varreduras, injeção SQL…) |
| `CRSPIPS_HTTPERR_00001` | IPs bloqueados por regras do **HTTPERR** (host inexistente, requisições malformadas) |
| `CRSPIPS_EVENTOWINDOWS_00001` | IPs bloqueados por **eventos do Windows** (falha de login RDP, SQL Server) |
| `CRSPIPS_MANUAL_00001` | Bloqueios manuais feitos no painel |
| `CRSPIPS_LISTANEGRA_00001` | Lista negra manual |
| `CRSPIPS_LISTAEXTERNA_00001` | Listas externas em modo **Ativa** |
| `CRSPIPS_PAIS_BLOQUEAR_TCP_00001` / `_UDP_` | Política de países em "Firewall por portas", modo Bloquear países listados |
| `CRSPIPS_PAIS_PERMITIR_TCP_00001` / `_UDP_` | Política de países em "Firewall por portas", modo Permitir somente |

Os bloqueios por país (modos reativos) e por lista externa **Reativa** vão para a regra da fonte do evento que os
gerou (LOGIIS, HTTPERR ou EVENTOWINDOWS). Ao atualizar de uma versão anterior, as regras com os nomes antigos
(`CRSPIPS_Bloqueio_001`, `CRSPIPS_ListaExterna_001`, `CRSPIPS_Pais_…`) são apagadas e recriadas com os nomes novos
na primeira conferência do serviço (em até 5 minutos).

```powershell
Get-NetFirewallRule -Group CRSPIPS | Sort-Object DisplayName | Format-Table DisplayName, Enabled, Action
```

Quantos endereços há em cada regra:

```powershell
Get-NetFirewallRule -Group CRSPIPS | ForEach-Object { [pscustomobject]@{ Regra = $_.DisplayName; Enderecos = ($_ | Get-NetFirewallAddressFilter).RemoteAddress.Count } }
```

Endereços de uma regra:

```powershell
Get-NetFirewallRule -DisplayName CRSPIPS_LOGIIS_00001 | Get-NetFirewallAddressFilter | Select-Object -ExpandProperty RemoteAddress
```

Você também pode abrir `wf.msc` → **Regras de Entrada** e filtrar pelo grupo **CRSPIPS**.

### Testes automatizados

```powershell
dotnet test CRSP.IPS.slnx
```

---

## Comandos do dia a dia

| O que fazer | Comando |
|---|---|
| Ver o estado do serviço | `sc.exe query CRSPIPS` |
| Ver a configuração do serviço | `sc.exe qc CRSPIPS` |
| Parar o serviço | `sc.exe stop CRSPIPS` |
| Iniciar o serviço | `sc.exe start CRSPIPS` |
| Reiniciar o serviço | `Restart-Service CRSPIPS` |
| Parar o painel | `& $AppCmd stop apppool /apppool.name:$Pool` |
| Iniciar o painel | `& $AppCmd start apppool /apppool.name:$Pool` |
| Reciclar o painel | `& $AppCmd recycle apppool /apppool.name:$Pool` |

### Analisar o serviço (logs)

Últimos eventos do serviço no Visualizador de Eventos:

```powershell
Get-WinEvent -FilterHashtable @{ LogName = 'Application'; ProviderName = 'CRSPIPS' } -MaxEvents 30 | Format-Table TimeCreated, LevelDisplayName, Message -Wrap
```

Falhas de inicialização (o arquivo só existe se houve falha):

```powershell
if (Test-Path "$Dados\logs\worker-falhas.log") { Get-Content "$Dados\logs\worker-falhas.log" -Tail 50 } else { "Nenhuma falha de inicializacao registrada." }
```

No painel:

- **Dashboard → Motor (Worker):** último sinal, última sincronização e último erro.
- **Configurações → Leitura das fontes:** quais logs o serviço está lendo e quando leu pela última vez.

---

## Atualizando para uma nova versão

> Instalação **sem IIS**: pare com `sc.exe stop CRSPIPS` e `Stop-ScheduledTask -TaskName "CRSPIPS Painel"`, repita o
> [passo 1](#1-gere-os-arquivos) e inicie os dois de novo.

```powershell
sc.exe stop CRSPIPS
& $AppCmd stop apppool /apppool.name:$Pool

dotnet publish src\CRSP.IPS.Worker -c Release -o $PastaSvc
dotnet publish src\CRSP.IPS.Web    -c Release -o $PastaWeb

sc.exe start CRSPIPS
& $AppCmd start apppool /apppool.name:$Pool
```

Rode como **administrador** e só depois de parar o serviço e o pool; sem isso o `dotnet publish` falha com
*access denied* (MSB3021). Se o Worker ou o Web não mudaram, não precisa publicar o outro.

O banco é atualizado sozinho na inicialização. Regras e listas **novas** entram automaticamente e as suas configurações são
mantidas. Mudanças nos padrões das regras que já existem no seu banco **não** são aplicadas: edite a regra em **Regras**.

---

## Emergência: me bloqueei

O CRSPIPS evita isso: nunca bloqueia a lista branca, os IPs do servidor e os IPs de quem entrou no painel nos últimos 7 dias.
Mesmo assim, se perder o acesso, entre no servidor pelo **console** (Hyper-V, VMware, iDRAC/iLO ou o painel do provedor) e rode:

```powershell
sc.exe stop CRSPIPS
Get-NetFirewallRule -Group CRSPIPS | Remove-NetFirewallRule
```

Isso para o serviço e remove todas as regras criadas por ele. **Pare o serviço antes**, senão ele recria as regras em 2 segundos.

Depois, no painel, coloque seu IP na **lista branca** (ou desative a política de países) e inicie o serviço de novo:

```powershell
sc.exe start CRSPIPS
```

> Se a política de países estava em **Firewall por portas**, ela desativa as regras de permissão de outros programas
> nessas portas (como a do RDP). Com o serviço rodando, basta mudar a política para **Desativada** no painel que
> ele as reativa. Sem o serviço, reative a regra do RDP em `wf.msc` → Regras de Entrada → **Área de Trabalho Remota**.

---

## Solução de problemas

| Sintoma | Causa provável | Solução |
|---|---|---|
| `StartService FAILED 1053` | Serviço não respondeu a tempo | Veja `C:\ProgramData\CRSPIPS\logs\worker-falhas.log` e os eventos do serviço |
| Painel mostra **Motor offline** | Serviço parado ou com erro | `sc.exe query CRSPIPS` e os logs acima |
| Erro 500 ao salvar no painel | Pool sem permissão na pasta de dados | Refaça o passo 7 (`icacls`) e recicle o pool |
| Tela de primeiro acesso diz que só aceita localhost | Acesso não veio de `127.0.0.1` | Use o endereço `http://127.0.0.1:8085` **no próprio servidor** (passo 9) |
| Nada aparece no Monitor | Nenhum log sendo lido | **Configurações → Leitura das fontes** e confira a pasta de logs do IIS |
| Sem país, cidade e provedor | Bases GeoIP ausentes | **Configurações → Geolocalização**, confira o resultado do download |
| Endpoints vazio | O serviço ainda não leu requisições novas | A contagem começa quando o serviço inicia. Confirme **Motor online** e a pasta de logs |
| IIS sem memória de um pool | O pool ainda não recebeu requisição, ou o site aparece pelo hostname | O `w3wp` só existe depois da primeira requisição. Veja a observação em [Endpoints e IIS](#endpoints-e-iis-desempenho-dos-sites) |
| `dotnet publish` com *access denied* (MSB3021) | PowerShell sem elevação ou serviço/pool ainda rodando | Abra como administrador e pare o serviço e o pool antes de publicar |
| `Could not load file or assembly ...` | Publicação misturada com arquivos antigos | Pare serviço e pool, apague a pasta publicada e publique de novo |
| Lista externa com erro | Servidor sem acesso à internet | Libere HTTPS de saída para `www.spamhaus.org` e `feeds.dshield.org` |

---

## Desinstalação

> Instalação **sem IIS**: rode `sc.exe stop CRSPIPS`, `sc.exe delete CRSPIPS` e
> `Unregister-ScheduledTask -TaskName "CRSPIPS Painel" -Confirm:$false`, e apague `C:\CRSPIPS`.
> As regras `CRSPIPS_*` do firewall continuam lá até serem removidas, como mostrado abaixo.

```powershell
sc.exe stop CRSPIPS
sc.exe delete CRSPIPS
Get-NetFirewallRule -Group CRSPIPS | Remove-NetFirewallRule

& $AppCmd delete site $Site
& $AppCmd delete apppool $Pool

Remove-Item $PastaSvc, $PastaWeb -Recurse -Force
# Opcional (apaga banco, histórico e bases GeoIP):
# Remove-Item $Dados -Recurse -Force
```

---

## Para desenvolvedores

- Solução: `CRSP.IPS.slnx` (.NET 10), em Clean Architecture: Domain, Application, Infrastructure, Web e Worker.
- Arquitetura, motor, banco e migrations: [docs/ARQUITETURA.md](docs/ARQUITETURA.md).
- Rodar localmente: o painel roda sem privilégios (`dotnet run --project src\CRSP.IPS.Web`); o serviço exige terminal de administrador (`dotnet run --project src\CRSP.IPS.Worker`).

## Créditos e licença

CRSPIPS é desenvolvido e mantido por **crsp.dev**.

Inspirado em projetos como IPBan, fail2ban, RdpGuard e FireMon. Geolocalização por MaxMind GeoLite2;
listas públicas de Spamhaus, SANS DShield, IPsum, CINS Army e blocklist.de, cada uma com os próprios termos de uso.

Distribuído sob a licença **MIT**: pode usar, copiar, modificar e distribuir, inclusive comercialmente, mantendo o aviso
de copyright. O software é fornecido **sem garantia**. Veja [`LICENSE.txt`](LICENSE.txt).

Componentes de terceiros mantêm as próprias licenças: Bootstrap, Bootstrap Icons, flag-icons e Chart.js (MIT), fonte Inter
(SIL OFL), bibliotecas da Microsoft (MIT) e MaxMind.GeoIP2 (Apache 2.0). As bases GeoLite2 e as listas públicas
(Spamhaus, DShield e outras) têm termos de uso próprios, que você deve aceitar para usá-las.
