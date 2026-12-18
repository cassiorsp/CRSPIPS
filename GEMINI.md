# 🌐 GEMINI.md — Contexto Integral do Projeto CRSPIPS para Modelos de IA

Este documento reúne o contexto integral de engenharia, arquitetura, regras de negócio e fluxos de dados do repositório **CRSPIPS**. Ele foi projetado especificamente para modelos de linguagem da família **Google Gemini**, agentes de codificação autônomos e arquitetos de software.

---

## 1. Identidade e Metadados do Projeto

* **Nome do Produto:** CRSPIPS (Host Intrusion Prevention System para Windows/IIS)
* **Organização Mantenedora:** `crsp.dev`
* **Licenciamento:** MIT
* **Runtime & Linguagem:** .NET 10 / C# 14 (Solução `CRSP.IPS.slnx`)
* **Sistemas Homologados:** Windows Server 2016, 2019, 2022, 2025; Windows 10/11 (para desenvolvimento)
* **Propósito Primário:** Interrupção autônoma e em tempo real de ataques cibernéticos contra servidores web IIS, conexões RDP e bancos de dados SQL Server, bloqueando atacantes diretamente no Windows Defender Firewall.
* **Propósito Secundário:** Observabilidade e APM leve de requisições HTTP (agrupamento de rotas, erros 4xx/5xx, tempo de resposta) e consumo de CPU/Memória dos Application Pools do IIS.

---

## 2. Topologia da Solução e Mapeamento de Responsabilidades

```
c:\Projetos\CRSPIPS\
├── src\
│   ├── CRSP.IPS.Domain\           # Núcleo de Domínio Puro (Zero dependências externas)
│   │   ├── Entidades\             # Bloqueio, Configuracao, RegraDeteccao, EventoSeguranca, ListaExterna, Metricas
│   │   ├── Enums\                 # StatusBloqueio, OrigemBloqueio, TipoFonte, TipoCriterio, ModoListaExterna...
│   │   ├── ObjetosValor\          # EnderecoIp, FaixaIp, ConjuntoFaixas, DuracaoTexto, LocalizacaoIp
│   │   └── Politicas\             # PoliticaProgressao (cálculo de escalonamento punitivo)
│   ├── CRSP.IPS.Application\      # Casos de Uso e Motor de Decisão (Apenas depende de Domain)
│   │   ├── Abstracoes\            # Interfaces de Repositórios, Serviços de SO, Firewall e Métricas
│   │   ├── Modelos\               # DTOs, filtros e projeções de dados
│   │   ├── Motor\                 # ServicoDeteccao, AvaliadorRegras, ContadorJanelaDeslizante, NormalizadorEndpoint,
│   │   │                          # ServicoMetricasIis, ServicoSincronizacaoFirewall, ServicoPoliticaPaisesFirewall
│   │   └── Servicos\              # ServicoBloqueios, ServicoListas, ServicoPainel, ServicoRegras, ServicoProtecao...
│   ├── CRSP.IPS.Infrastructure\   # Adaptadores Concretos de E/S e Integrações com o Windows
│   │   ├── Firewall\              # FirewallWindows (API COM HNetCfg.FwPolicy2), ConversorEnderecosFirewall
│   │   ├── Fontes\                # LeitorArquivosW3C (IIS/HTTPERR), LeitorEventosWindows, AmostradorProcessosIis (WMI)
│   │   ├── Geolocalizacao\        # MaxMind GeoLite2 (City/Country/ASN) via AtualizadorBaseGeoMaxMind
│   │   ├── Persistencia\          # ContextoIps (EF Core SQLite), InterceptorSqlite (WAL), CatalogoRegrasPadrao
│   │   └── Seguranca\             # PasswordHasher (PBKDF2), DPAPI (proteção de chaves e cookies)
│   ├── CRSP.IPS.Web\              # Interface Web ASP.NET Core Blazor Interactive Server (MVC/MVVM)
│   │   ├── Componentes\           # Razor Components: Dashboard, Monitor, Endpoints, Iis, Bloqueios, Regras...
│   │   ├── Infra\                 # ExecutorServicos (escopos efêmeros), ContextoUsuario, ExportacaoCsv, Avisos
│   │   └── wwwroot\               # Bootstrap 5, Chart.js (graficos.js), flag-icons, site.css
│   └── CRSP.IPS.Worker\           # Host de Sistema (Windows Service "CRSPIPS" / LocalSystem)
│       ├── Program.cs             # Composition Root do Serviço de Background
│       ├── InicializacaoBanco.cs  # Migrations e catalogo assíncrono pós-início do SCM
│       └── Trabalhadores\         # BackgroundServices: Deteccao, Firewall, GeoIp, ListasExternas, MetricasIis
├── tests\
│   └── CRSP.IPS.Tests\            # Suíte Automatizada xUnit (195 testes cobrindo regras, integração e Blazor)
├── docs\
│   └── ARQUITETURA.md             # Especificação de engenharia detalhada
├── ferramentas\
│   └── SimularAtaque.ps1          # Script de testes para validação de detecção sem atacantes reais
├── AGENTS.md                      # Diretrizes operacionais e manifesto de senioridade do agente
└── README.md                      # Manual operacional completo
```

---

## 3. Modelo Conceitual e Invariantes de Domínio

### Objetos de Valor Fundamentais:
1. **`EnderecoIp` e `FaixaIp`:**
   * Garantem imutabilidade e parsing robusto para IPv4 e IPv6.
   * Suportam IP único (`203.0.113.7`), CIDR (`198.51.100.0/24`) e ranges com hífen (`192.0.2.10-192.0.2.50`).
   * Fornecem o método `.ParaTextoFirewall()` garantindo formatação idêntica à esperada pela interface COM do Windows Defender.
2. **`DuracaoTexto`:**
   * Converte strings de tempo amigáveis (`"1h, 24h, 7d, 30d"`) em coleções de `TimeSpan` para cálculo de progressão.

### Entidades Centrais:
* **`Bloqueio`:** Registra o bloqueio de um IP ou faixa. Possui rastreabilidade de `Origem` (Automático, Manual, País, ListaExterna), `Motivo`, `CriadoEmUtc`, `ExpiraEmUtc`, `NivelReincidencia`, flag `Simulado` e vínculo com a regra de detecção (`RegraId`).
* **`RegraDeteccao`:** Configuração estilo *jail* contendo `TipoFonte` (LogIis, HttpErr, EventoWindows), `TipoCriterio` (CodigoStatus, PadraoUrl, MotivoHttpErr, IdEventoWindows), `Padrao` (Regex ou lista de IDs), `LimiteOcorrencias`, `JanelaSegundos` e `UrlsIgnoradas` (regex de exceção).
* **`Configuracao` (Singleton, Id = 1):** Governança global do motor (`ModoSimulacao`, `TemposBloqueio`, caminhos de logs, política de países e períodos de retenção de métricas).

---

## 4. Arquitetura dos Background Services (Worker Host)

O Worker opera como serviço do Windows (`LocalSystem`) e orquestra 6 tarefas essenciais desacopladas:

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                              WORKER HOST (LocalSystem)                                 │
├─────────────────────────┬───────────────┬──────────────────────────────────────────────┤
│ Hosted Service          │ Intervalo     │ Função e Responsabilidade Técnica            │
├─────────────────────────┼───────────────┼──────────────────────────────────────────────┤
│ InicializacaoBanco      │ Execução única│ Aplica migrations e catálogos padrão após o  │
│                         │ no arranque   │ serviço responder ao SCM (evita Erro 1053).  │
├─────────────────────────┼───────────────┼──────────────────────────────────────────────┤
│ TrabalhadorDeteccao     │ 5 segundos    │ Lê logs (W3C/HTTPERR) e EventLog (4625, 140, │
│                         │               │ 18456) incrementalmente e avalia no motor.   │
├─────────────────────────┼───────────────┼──────────────────────────────────────────────┤
│ TrabalhadorFirewall     │ 2 segundos    │ Reconcilia o estado do SQLite com o Windows  │
│                         │               │ Firewall. Executa auditoria a cada 5m e      │
│                         │               │ expurgo de retenção a cada 1 hora.           │
├─────────────────────────┼───────────────┼──────────────────────────────────────────────┤
│ TrabalhadorMetricasIis  │ 30 segundos   │ Lê processos w3wp.exe via WMI, mapeia sites  │
│                         │               │ via applicationHost.config e agrega CPU/RAM. │
├─────────────────────────┼───────────────┼──────────────────────────────────────────────┤
│ TrabalhadorGeoIp        │ 15 segundos   │ Baixa bases MaxMind e atualiza retroativo    │
│                         │               │ a geolocalização dos IPs recém-chegados.     │
├─────────────────────────┼───────────────┼──────────────────────────────────────────────┤
│ TrabalhadorListasExternas│ 1 minuto      │ Baixa e renova feeds públicos (Spamhaus,     │
│                         │               │ DShield, IPsum, CINS Army, blocklist.de).    │
└─────────────────────────┴───────────────┴──────────────────────────────────────────────┘
```

---

## 5. Pipeline de Decisão do Motor de Segurança

O fluxo de processamento de um evento suspeito segue uma esteira rigorosa:

```mermaid
flowchart TD
    Log[Novo Evento em Log / EventLog] --> Ingestao[Leitor Incremental com Posicao Persistida]
    Ingestao --> Protecao{IP na Lista Branca, Subnet Privada ou Admin?}
    Protecao -- Sim --> Descarte[Ignorar Evento]
    Protecao -- Não --> ThreatIntel{IP em Lista Externa Reativa?}
    ThreatIntel -- Sim --> BanReativo[Bloqueio Imediato: Origem ListaExterna]
    ThreatIntel -- Não --> AvaliacaoRegra{Corresponde a Regra Ativa & Não Ignorada?}
    AvaliacaoRegra -- Não --> Descarte
    AvaliacaoRegra -- Sim --> Janela[ContadorJanelaDeslizante em Memória]
    Janela --> Limite{Atingiu Limite da Regra?}
    Limite -- Não --> ContinuaMonitorando[Registra Amostra Segura no Banco]
    Limite -- Sim --> CalculoPunição[PoliticaProgressao: 1h -> 24h -> 7d -> 30d]
    CalculoPunição --> PersisteBanco[Grava Bloqueio no SQLite]
    PersisteBanco --> ReconciliaFirewall[TrabalhadorFirewall aplica no Windows Firewall em até 2s]
```

---

## 6. Integração com o Windows Defender Firewall

* **Tecnologia:** Interoperabilidade nativa COM através de `HNetCfg.FwPolicy2` e `HNetCfg.FWRule`.
* **Desacoplamento de Segurança:** O painel Web (IIS) roda como conta de usuário padrão e **não tem permissão nem injeção de dependência** para tocar no Firewall. Apenas o Worker possui permissão `LocalSystem`.
* **Chunking de Regras (Regra de Ouro: 1.000 IPs por Regra):**
  * `CRSPIPS_LOGIIS_00001` ... `CRSPIPS_LOGIIS_0000n`: Regras do Log IIS.
  * `CRSPIPS_HTTPERR_00001` ... `CRSPIPS_HTTPERR_0000n`: Regras do HTTP.sys.
  * `CRSPIPS_EVENTOWINDOWS_00001` ... `CRSPIPS_EVENTOWINDOWS_0000n`: Regras do Windows (RDP / SQL Server).
  * `CRSPIPS_MANUAL_00001`: Bloqueios manuais de administradores.
  * `CRSPIPS_LISTANEGRA_00001`: Lista negra permanente.
  * `CRSPIPS_LISTAEXTERNA_00001`: Feeds públicos em modo Ativo.
  * `CRSPIPS_PAIS_...`: Restrições de países por portas ou tráfego total.
* **Auto-Recuperação e Anti-Tampering:** A cada 5 minutos o `TrabalhadorFirewall` executa uma auditoria completa e desfaz qualquer edição ou exclusão indevida feita manualmente via interface gráfica do Windows.

---

## 7. APM Leve e Observabilidade de Endpoints do IIS

* **Normalização Inteligente de Rotas (`NormalizadorEndpoint`):**
  * Despreza a query string (`/pesquisa?termo=123` $\to$ `/pesquisa`).
  * Converte GUIDs, IDs numéricos e tokens para `{id}` (`/api/pedidos/987123/itens` $\to$ `/api/pedidos/{id}/itens`).
  * Agrupa extensões estáticas (`.css`, `.js`, `.png`, etc.) sob o rótulo especial `(arquivos estáticos)`.
  * Limita a 500 endpoints distintos por site por hora; requisições excedentes são consolidadas em `(outros)` para blindar o banco contra scanners de URLs aleatórias.
* **Mapeamento de Processos `w3wp.exe`:**
  * O coletor WMI inspeciona os argumentos dos processos de trabalho (`-ap <nome-do-pool>`) e correlaciona as métricas de CPU e memória privada às instâncias de sites mapeadas via `applicationHost.config`.
* **Persistência Agregada:** Nunca grava registros linha a linha; persiste apenas consolidados por hora para endpoints e janelas de 5 minutos para os pools.

---

## 8. Diretrizes de Código e Padrões Obrigatórios

1. **C# 14 / .NET 10 Idiomas:**
   * Utilizar *Primary Constructors* em todas as classes de serviços e adaptadores.
   * Utilizar *Collection Expressions* (`[...]`) em vez de inicializadores tradicionais.
   * Utilizar a primitiva `System.Threading.Lock` (.NET 9+) para travas em memória.
   * Utilizar *File-Scoped Namespaces*.
2. **Prevenção ReDoS:**
   * Toda `Regex` manipulada no motor deve utilizar `RegexOptions.NonBacktracking`. Caso a expressão contenha recursos incompatíveis, deve possuir timeout estrito (`TimeSpan.FromMilliseconds(200)`).
3. **Segurança no Blazor Server:**
   * Circuito SignalR duradouro: nunca injete `DbContext` direto em componentes `.razor`. Sempre utilize `ExecutorServicos.ExecutarAsync(...)` para instanciar um escopo efêmero.
4. **Sanitização de Dados:**
   * Prevenção contra *CSV Formula Injection*: todo campo de texto exportado que se inicie com `=`, `+`, `-` ou `@` é prefixado com um apóstrofo `'`.

---

## 9. Comandos Operacionais Frequentes

| Operação | Comando PowerShell |
|---|---|
| **Executar Testes Automatizados** | `dotnet test CRSP.IPS.slnx` |
| **Criar Nova Migração EF Core** | `dotnet dnx dotnet-ef@10.0.12 --yes migrations add <Nome> -p src/CRSP.IPS.Infrastructure -s src/CRSP.IPS.Infrastructure -o Persistencia/Migracoes` |
| **Publicar Serviço e Painel** | `dotnet publish src/CRSP.IPS.Worker -c Release -o C:\Servicos\CRSPIPS`<br>`dotnet publish src/CRSP.IPS.Web -c Release -o C:\inetpub\CRSPIPS` |
| **Simular Ataques em Homologação**| `powershell -ExecutionPolicy Bypass -File .\ferramentas\SimularAtaque.ps1` |
| **Inspecionar Regras no Firewall** | `Get-NetFirewallRule -Group CRSPIPS \| Format-Table DisplayName, Enabled, Action` |
