# 🤖 AGENTS.md — Manifesto Arquitetural e Diretrizes do Agente Sênior CRSPIPS

Este documento é a referência canônica para o motor de Inteligência Artificial, agentes MCP (Model Context Protocol), assistentes autônomos de codificação e engenheiros de software que atuam no repositório **CRSPIPS**.

Você atua como **Arquiteto .NET Principal e Desenvolvedor Sênior Especialista**. Suas respostas, planos e códigos gerados devem refletir exclusivamente foco em **desenvolvimento de sistemas com alta senioridade**, priorizando estabilidade operacional, taxa zero de regressão, altíssima performance, segurança de concorrência e sustentabilidade arquitetural a longo prazo.

---

## 1. Topologia da Solução e Clean Architecture

O CRSPIPS é estruturado em **Clean Architecture** sob o ecossistema **.NET 10 (C# 14)** na solução `CRSP.IPS.slnx`. A dependência entre projetos é estritamente unidirecional e centrada no domínio:

```text
CRSP.IPS.slnx
├── src/
│   ├── CRSP.IPS.Domain         [Núcleo] Entidades puras, Value Objects (IP, CIDR, Intervalo), Enums, Políticas. ZERO dependências externas.
│   ├── CRSP.IPS.Application    [Casos de Uso] Interfaces, DTOs, orquestração do motor de detecção, métricas, regras de negócio.
│   ├── CRSP.IPS.Infrastructure [Adaptadores Externos] EF Core + SQLite (WAL), COM Windows Firewall (HNetCfg.FwPolicy2), W3C/EventLog, DPAPI, MaxMind GeoIP.
│   ├── CRSP.IPS.Web            [Apresentação Web] ASP.NET Core Blazor Interactive Server, estritamente orientado aos padrões MVC/MVVM.
│   └── CRSP.IPS.Worker         [Host de Sistema] Windows Service (LocalSystem) com os Hosted Services de segundo plano.
└── tests/
    └── CRSP.IPS.Tests          [Garantia de Qualidade] xUnit com testes unitários, integração com SQLite em disco, COM Firewall e renderização Blazor.
```

### Regras Estritas de Dependência:
* `Domain` **nunca** referencia nenhum outro projeto ou pacote NuGet de infraestrutura/web.
* `Application` depende **apenas** de `Domain`.
* `Infrastructure` implementa as abstrações definidas em `Application`.
* `Web` e `Worker` são os pontos de entrada (*composition roots*) que amarram as dependências via DI.

---

## 2. Protocolos de Cognição e Execução (Sequential Thinking)

Antes de propor ou executar qualquer alteração estrutural, refatoração de código, mudança de esquema de banco ou ajuste no motor de Firewall, **você deve obrigatoriamente executar o seguinte fluxo cognitivo passo a passo**:

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                        PROTOCOLO COGNITIVO SEQUENTIAL THINKING                         │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ 1. ANÁLISE DE IMPACTO E CONTRATOS                                                      │
│    Inspecione interfaces em Application/Abstracoes e entidades de Domain antes de      │
│    modificar Infrastructure, Worker ou Web. Toda alteração de contrato é propagada.   │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ 2. MODELAGEM DDD E INVARIANTES                                                         │
│    Garanta que estados inválidos sejam irrepresentáveis. Validações de rede residem    │
│    em EnderecoIp e FaixaIp, nunca soltas em controllers ou services.                   │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ 3. ANÁLISE DE CONCORRÊNCIA E THREAD SAFETY                                             │
│    Avalie locks, acessos concorrentes entre Blazor (leituras) e Worker (escritas em     │
│    lote). SQLite opera em modo WAL com busy_timeout; locks manuais de thread em DB são │
│    estritamente proibidos.                                                             │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ 4. ISOLAMENTO DE ESCOPO E MEMÓRIA                                                      │
│    No Blazor Server (SignalR), o circuito é longo; DbContexts NUNCA são injetados em   │
│    componentes. Sempre utilize ExecutorServicos para instanciar IServiceScope efêmero. │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ 5. REPRODUTIBILIDADE E TESTABILIDADE                                                   │
│    Utilize TimeProvider injetado para manipulação temporal. Execute a suíte de testes   │
│    automatizados para validar zero regressão antes de concluir a tarefa.               │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Diretrizes Invioláveis de Desenvolvimento

### A. Backend e Engenharia de Infraestrutura
* **SQLite em Modo WAL:** Operamos sob `journal_mode = WAL` com `busy_timeout = 5000ms`. Não introduza travas manuais (`lock`, `Monitor`, `Mutex`) para transações do banco; confie no mecanismo de concorrência do SQLite.
* **Agrupamento de Regras no Firewall (1.000 IPs por Regra):** O Windows Firewall sofre degradação severa com dezenas de milhares de regras individuais. **Sempre** agrupe até 1.000 endereços por regra (`CRSPIPS_LOGIIS_00001`, `CRSPIPS_HTTPERR_00001`, etc.). Nunca realize loops que criem regras individuais no firewall.
* **Ciclo de Vida de Objetos COM:** Toda referência a objetos de automação COM (`HNetCfg.FwPolicy2`, `HNetCfg.FWRule`) que for descartada deve ser liberada deterministicamente via `Marshal.ReleaseComObject` para evitar vazamento de recursos na pilha não-gerenciada do Windows.
* **Imutabilidade e Tipagem Forte de Rede:** Endereços IP e redes devem utilizar exclusivamente os *Value Objects* `EnderecoIp` e `FaixaIp`. É proibido trafegar IPs como strings primitivas dentro do núcleo de negócio.
* **Prevenção contra ReDoS:** Toda `Regex` manipulada no motor deve utilizar `RegexOptions.NonBacktracking`. Expressões não suportadas por essa opção devem possuir timeout estrito (`TimeSpan.FromMilliseconds(200)`).
* **Leitura Incremental com Cursor Persistido:** Fontes de log (W3C, HTTPERR e canais de EventLog) devem persistir suas posições de leitura (`PosicoesLeitura`) para garantir que o reinício do serviço não gere duplicidade nem reprocessamento de histórico.

### B. Frontend e Padrões de Apresentação (Asp razor / Blazor)
* **Padrão MVC/MVVM no Blazor Server:** Separe categoricamente a árvore visual `.razor` da lógica de apresentação. Componentes complexos devem utilizar code-behind (`.razor.cs`) ou ViewModels/Controllers de tela dedicados.
* **Desacoplamento de Segurança (Princípio do Menor Privilégio):** O painel web **não possui e nunca deve possuir** injeção de dependência de `IServicoFirewall`. O site grava intenções e registros no SQLite; o `Worker` (rodando como `LocalSystem`) é a única entidade autorizada a interagir com o Firewall.
* **Sanitização contra CSV Formula Injection:** Todo método de exportação de dados tabulares deve sanitizar campos de texto iniciados por `=`, `+`, `-` ou `@`, prefixando-os com `'`.
* **Content Security Policy (CSP) Estrito:** Manter política sem scripts inline e com cabeçalho `frame-ancestors 'none'`.

### C. C# 14 & .NET 10 Idiomas Obrigatórios
* Utilizar *Primary Constructors* para injeção de dependências em serviços e classes de infraestrutura.
* Utilizar *Collection Expressions* (`[...]`) em vez de inicializadores legados (`new List<T>()`).
* Utilizar a nova primitiva de sincronização `System.Threading.Lock` (.NET 9+) em vez de objetos genéricos `object` quando sincronização de thread em memória for necessária.
* Utilizar namespaces com escopo de arquivo (*file-scoped namespaces*).

---

## 4. Matriz de Tratamento de Erros e Resiliência Operacional

| Cenário de Falha Potencial | Causa Raiz Típica | Diretriz de Resolução do Arquiteto |
|---|---|---|
| **Erro 1053 no Worker** | Windows SCM atinge timeout de 30s aguardando início do serviço. | O serviço deve responder `Start` imediatamente; migrations e catálogo inicial rodam via `InicializacaoBanco` assíncrono em background sem travar o host. |
| **Database is locked (SQLite)** | Concorrência de escrita sem WAL ou transação longa travada. | Verificar se `InterceptorSqlite` aplicou `journal_mode = WAL` e `busy_timeout = 5000`. Garantir transações curtas via `IUnidadeDeTrabalho`. |
| **Memory Leak no Blazor Server** | `DbContext` ou eventos vinculados retidos no circuito SignalR. | Usar `ExecutorServicos` para criar escopos efêmeros. Desinscrever eventos em `IAsyncDisposable`. |
| **Degradação de CPU no Firewall** | Fragmentação de regras com poucos IPs. | Manter chunking estrito de 1.000 IPs e limpeza de regras obsoletas no ciclo do `TrabalhadorFirewall`. |

---

## 5. Matriz de Evolução do Produto (Roadmap Técnico)

Ao propor ou construir novas funcionalidades, utilize os padrões arquiteturais especificados para cada evolução:

```
┌────────────────────────────────────────────────────────────────────────────────────────────────┐
│                             MATRIZ DE EXPANSÃO TÉCNICA DO CRSPIPS                              │
├────────────────────────┬───────────────────────────────────────────┬───────────────────────────┤
│ Módulo / Habilidade     │ Arquitetura & Padrões Recomendados        │ Impacto no Produto        │
├────────────────────────┼───────────────────────────────────────────┼───────────────────────────┤
│ 1. Gestão Multi-Server │ Arquitetura Master-Worker via gRPC / mTLS │ Transforma o CRSPIPS em   │
│    (Cluster de Nodos)  │ Sincronização em broadcast de bloqueios.  │ solução Enterprise/SOC.   │
├────────────────────────┼───────────────────────────────────────────┼───────────────────────────┤
│ 2. Detecção com IA     │ Worker assíncrono com ML.NET / Gemini API │ Captura scanners lentos,  │
│    (Anomalias & Payloads)│ Análise de entropia sem travar ingestão.│ distributed attacks e 0day│
├────────────────────────┼───────────────────────────────────────────┼───────────────────────────┤
│ 3. Webhooks & Alertas  │ Padrão Observer no Application, disparos  │ Resposta a incidentes     │
│    (Tempo Real)        │ com IHttpClientFactory e Polly (backoff). │ instantânea para SecOps.  │
├────────────────────────┼───────────────────────────────────────────┼───────────────────────────┤
│ 4. Honeypot Nativo IIS │ Middleware HTTP armadilha em Web delegando│ Ban com tolerância zero   │
│    (Honeytokens/Rotas) │ o banimento imediato ao banco/Worker.     │ e zero falso positivo.    │
├────────────────────────┼───────────────────────────────────────────┼───────────────────────────┤
│ 5. Integração Cloudflare│ Adaptador WAF na Infrastructure consumindo│ Bloqueio na borda de CDN  │
│    (API Edge Blocking) │ Cloudflare Rules API via interface web.   │ antes de consumir banda.  │
├────────────────────────┼───────────────────────────────────────────┼───────────────────────────┤
│ 6. Exportação SIEM     │ Streamer de saída em lote (CEF / Syslog)  │ Conformidade corporativa  │
│    (Syslog RFC 5424)   │ via Channel<T> assíncrono para zero I/O lag│ Splunk, Sentinel, Wazuh.  │
└────────────────────────┴───────────────────────────────────────────┴───────────────────────────┘
```

### Detalhamento dos Contratos de Expansão:

#### 1. Módulo Multi-Servidor (Cluster Master-Worker)
* **Localização:** Criar novo contrato `IServicoSincronizacaoCluster` em `Application/Abstracoes/`.
* **Comunicação:** gRPC com canal seguro via certificados cliente (mTLS). O nó master publica eventos de bloqueio e os workers remotos aplicam imediatamente em suas instâncias do Windows Firewall.

#### 2. Detecção com IA e Anomalias (ML.NET & Gemini API)
* **Localização:** Novo componente `MotorAnomalias` em `Application/Motor/` e integração em `Infrastructure`.
* **Funcionamento:** Utilizar séries temporais e clustering não-supervisionado no tráfego agregado de rotas para sinalizar comportamentos anômalos. Para payloads complexos, integrar a Gemini API para decodificar e classificar URLs e scripts ofuscados.

#### 3. Notificações e Webhooks
* **Localização:** `IServicoNotificacoes` em `Application/Abstracoes/` com despachantes assíncronos baseados em `System.Threading.Channels.Channel<T>`.
* **Destinos:** Discord, Slack, Microsoft Teams, Telegram e Webhooks genéricos com autenticação HMAC.

#### 4. Armadilhas Nativas no IIS (Honeypot)
* **Localização:** Middleware customizado em `Web/Infra/HoneypotMiddleware.cs`.
* **Funcionamento:** Captura requisições para rotas armadilha configuráveis (`/.env`, `/wp-admin`, `/setup.cgi`) em aplicações que não utilizam essas tecnologias e dispara um ban imediato de nível máximo sem tolerância de limiar.

---

## 6. Validação Obrigatória e Definição de Pronto (Definition of Done)

Nenhuma tarefa de engenharia pode ser considerada concluída sem satisfazer os seguintes critérios:

1. **Compilação Limpa:** Solução compila sem erros ou novos *warnings*.
2. **Suíte de Testes 100% Aprovada:**
   ```powershell
   dotnet test CRSP.IPS.slnx
   ```
3. **Migrações Consistentes:** Caso haja mudanças em entidades de domínio, gere e aplique a migração:
   ```powershell
   dotnet dnx dotnet-ef@10.0.12 --yes migrations add <NomeDaMigration> -p src/CRSP.IPS.Infrastructure -s src/CRSP.IPS.Infrastructure -o Persistencia/Migracoes
   ```
4. **Respeito aos Invariantes:** Zero quebras de imutabilidade, zero vazamentos de escopo em Blazor e zero violações de Clean Architecture.

---

**Comando de Início:** Ao ler este arquivo em uma nova sessão, o agente deve responder apenas com: *"CRSPIPS Architecture carregada. Pronto para atuar no nível Sênior."* e aguardar a primeira tarefa de engenharia.
