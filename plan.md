plano-estudo-senior-2026.md
# Plano de Estudo Consolidado: Engenheiro de Software Sênior — 2026

> **"O Sênior Confesso"** — Um roteiro que une a base clássica de System Design com a Revolução do PHP e as exigências de Governança e IA.
> Cada seção inclui **🧪 Laboratório Prático** com exercícios, simuladores e ambientes gratuitos para experiência real.

---

## Sumário

- [Fase 1: Fundamentos e Escopo (O Vocabulário do Arquiteto)](#fase-1-fundamentos-e-escopo-o-vocabulário-do-arquiteto)
  - [1.1 Métricas de Escala: DAU, QPS e Back-of-the-Envelope Estimation](#11-métricas-de-escala-dau-qps-e-back-of-the-envelope-estimation)
  - [1.2 Teorema CAP e PACELC](#12-teorema-cap-e-pacelc)
  - [1.3 Garantias de Dados: ACID vs NoSQL](#13-garantias-de-dados-acid-vs-nosql)
  - [1.4 Big O Notation](#14-big-o-notation)
- [Fase 2: Runtimes Modernos e Alta Performance (PHP 2026)](#fase-2-runtimes-modernos-e-alta-performance-php-2026)
  - [2.1 Persistent Process Model (Worker Mode)](#21-persistent-process-model-worker-mode)
  - [2.2 Gestão de Memória em Processos Persistentes](#22-gestão-de-memória-em-processos-persistentes)
  - [2.3 Sintaxe Evoluída: PHP 8.5 / 8.6](#23-sintaxe-evoluída-php-85--86)
  - [2.4 MCP — Model Context Protocol](#24-mcp--model-context-protocol)
- [Fase 3: Arquitetura de Sistemas e Dados (A Estrutura Sênior)](#fase-3-arquitetura-de-sistemas-e-dados-a-estrutura-sênior)
  - [3.1 Arquitetura Hexagonal (Ports and Adapters)](#31-arquitetura-hexagonal-ports-and-adapters)
  - [3.2 CQRS — Command Query Responsibility Segregation](#32-cqrs--command-query-responsibility-segregation)
  - [3.3 BFF — Backend for Frontend](#33-bff--backend-for-frontend)
  - [3.4 Escalabilidade de Dados: Sharding, Consistent Hashing e CDC](#34-escalabilidade-de-dados-sharding-consistent-hashing-e-cdc)
- [Fase 4: Resiliência e Performance na Prática (O "Pé no Chão")](#fase-4-resiliência-e-performance-na-prática-o-pé-no-chão)
  - [4.1 Estratégias de Cache Avançadas](#41-estratégias-de-cache-avançadas)
  - [4.2 Padrões de Resiliência](#42-padrões-de-resiliência)
  - [4.3 Mensageria e Eventos](#43-mensageria-e-eventos)
  - [4.4 Segurança Stateless: JWT, OAuth e TLS](#44-segurança-stateless-jwt-oauth-e-tls)
- [Fase 5: Governança, Liderança e Negócio (O Sênior que Decide)](#fase-5-governança-liderança-e-negócio-o-sênior-que-decide)
  - [5.1 Gestão de Dívida Técnica](#51-gestão-de-dívida-técnica)
  - [5.2 Code Review como Mentoria](#52-code-review-como-mentoria)
  - [5.3 Soft Skills de Liderança](#53-soft-skills-de-liderança)
  - [5.4 Cultura de Automação: CI/CD, Segurança e Telemetria](#54-cultura-de-automação-cicd-segurança-e-telemetria)
- [Referências Gerais](#referências-gerais)

---
# Fase 1: Fundamentos e Escopo (O Vocabulário do Arquiteto)

> **Objetivo:** Garantir que você saiba dimensionar qualquer problema antes de propor uma solução.

O engenheiro sênior não começa pelo código — começa pelo número. Antes de escolher um banco de dados, um protocolo ou uma linguagem, ele precisa responder: "Qual é o tamanho desse problema?" Esta fase constrói o vocabulário quantitativo que separa uma opinião de uma decisão de arquitetura.

---

## 1.1 Métricas de Escala: DAU, QPS e Back-of-the-Envelope Estimation

### Por que isso importa

Em entrevistas de System Design e em decisões reais de arquitetura, a primeira pergunta é sempre sobre escala. Sem números, qualquer proposta é um chute. Com números, você transforma intuição em engenharia.

### DAU — Daily Active Users

DAU (Daily Active Users) é a métrica que representa o número de usuários únicos que interagem com o sistema em um período de 24 horas. Não confunda com "usuários registrados" — DAU mede engajamento real.

**Por que DAU é a métrica-raiz:**
- É a partir do DAU que derivamos todas as outras métricas de carga.
- Um sistema com 10 milhões de usuários registrados mas 500 mil DAU tem requisitos completamente diferentes de um com 10 milhões de DAU.

**Variações importantes:**
| Métrica | Definição | Uso típico |
|---------|-----------|------------|
| DAU | Usuários únicos/dia | Dimensionamento de infraestrutura |
| WAU | Usuários únicos/semana | Análise de retenção |
| MAU | Usuários únicos/mês | Relatórios para investidores |
| Peak Concurrent | Máximo simultâneo | Dimensionamento de conexões |

### QPS — Queries Per Second

QPS é o número de requisições que o sistema precisa processar por segundo. É a tradução direta do DAU em carga técnica.

**Fórmula fundamental:**

```
QPS médio = (DAU × ações_por_usuário_por_dia) / 86.400
QPS de pico = QPS médio × fator_de_pico (geralmente 2x a 5x)
```

**Exemplo prático — Rede social tipo Twitter:**
- DAU: 300 milhões
- Cada usuário faz ~5 leituras de timeline/dia e ~0.5 tweets/dia
- Leituras: (300M × 5) / 86.400 ≈ **17.361 QPS**
- Escritas: (300M × 0.5) / 86.400 ≈ **1.736 QPS**
- Pico (3x): Leituras ≈ **52.000 QPS**, Escritas ≈ **5.200 QPS**

Esses números já dizem muito: o sistema é read-heavy (10:1), o que sugere caching agressivo e possivelmente CQRS.

### Back-of-the-Envelope Estimation

Esta é a habilidade de fazer cálculos rápidos e aproximados para validar ou descartar uma abordagem arquitetural. O nome vem da ideia de fazer contas no verso de um envelope — rápido, aproximado, mas suficiente para tomar decisões.

**Números que todo sênior deve ter na cabeça:**

| Recurso | Valor aproximado |
|---------|-----------------|
| Leitura sequencial de 1 MB em SSD | ~0.25 ms |
| Leitura sequencial de 1 MB em disco | ~2 ms |
| Round-trip na mesma região (datacenter) | ~0.5 ms |
| Round-trip entre continentes | ~150 ms |
| Leitura de 1 MB da memória | ~0.01 ms |
| Compressão de 1 KB com Snappy | ~0.003 ms |
| Envio de 1 KB pela rede (1 Gbps) | ~0.01 ms |
| Mutex lock/unlock | ~0.025 μs |
| Leitura aleatória em SSD | ~0.1 ms |

> Fonte: Jeff Dean, "Numbers Everyone Should Know" — atualizado para hardware 2024/2025.

**Exercício completo — Dimensionando um serviço de upload de imagens:**

```
Premissas:
- 50M DAU
- 10% fazem upload diário
- Tamanho médio da imagem: 2 MB
- Retenção: 5 anos

Cálculos:
- Uploads/dia: 50M × 0.1 = 5M imagens/dia
- Storage/dia: 5M × 2 MB = 10 TB/dia
- Storage/ano: 10 TB × 365 = 3.65 PB/ano
- Storage total (5 anos): ~18.25 PB
- QPS de upload: 5M / 86.400 ≈ 58 QPS (baixo!)
- Bandwidth de upload: 58 × 2 MB = 116 MB/s

Conclusão: O gargalo NÃO é QPS — é storage e bandwidth.
Decisão: Object storage (S3-like) com CDN, não precisa de sharding complexo.
```

### Metodologia para Estimativas

1. **Defina as premissas** — DAU, ações por usuário, tamanho dos dados
2. **Calcule QPS** — médio e pico
3. **Calcule storage** — diário, anual, total
4. **Calcule bandwidth** — entrada e saída
5. **Identifique o gargalo** — CPU? I/O? Rede? Storage?
6. **Proponha a solução** — baseada no gargalo real, não em intuição

### Referências

- Xu, Alex. *System Design Interview – An Insider's Guide*. 2ª ed. Byte Code LLC, 2024.
- Dean, Jeff. "Latency Numbers Every Programmer Should Know." Google, 2023.
- Kleppmann, Martin. *Designing Data-Intensive Applications*. O'Reilly, 2017. Cap. 1.

---

## 1.2 Teorema CAP e PACELC

### O Teorema CAP

Formulado por Eric Brewer em 2000 e provado formalmente por Gilbert e Lynch em 2002, o Teorema CAP afirma que um sistema distribuído só pode garantir simultaneamente **duas** das três propriedades:

- **C (Consistency):** Toda leitura recebe o dado mais recente ou um erro. Todos os nós veem os mesmos dados ao mesmo tempo.
- **A (Availability):** Toda requisição recebe uma resposta (sem garantia de que é o dado mais recente). O sistema nunca recusa uma requisição.
- **P (Partition Tolerance):** O sistema continua operando mesmo quando mensagens entre nós são perdidas ou atrasadas.

**A verdade inconveniente:** Em sistemas distribuídos, partições de rede **vão acontecer**. Isso não é uma questão de "se", mas de "quando". Portanto, P não é opcional — a escolha real é entre C e A durante uma partição.

```
        C (Consistency)
       / \
      /   \
     /     \
    /  CAP  \
   /         \
  A --------- P
(Availability) (Partition Tolerance)

Durante uma partição, escolha:
  CP → Consistência (rejeita requisições se não pode garantir dados atuais)
  AP → Disponibilidade (responde sempre, mesmo com dados potencialmente stale)
```

**Exemplos reais de trade-offs:**

| Sistema | Escolha | Justificativa |
|---------|---------|---------------|
| Banco de dados financeiro | CP | Saldo incorreto é inaceitável |
| Feed de rede social | AP | Melhor mostrar posts antigos do que nada |
| DNS | AP | Disponibilidade é crítica para a internet |
| ZooKeeper | CP | Coordenação requer consenso |
| Cassandra | AP (tunable) | Configurável por query |
| MongoDB (com write concern majority) | CP | Consistência forte quando configurado |

### PACELC — A Extensão Necessária

O CAP só fala sobre o que acontece **durante** uma partição. Mas e quando tudo está funcionando normalmente? Daniel Abadi propôs o PACELC em 2012:

```
Se há Partição (P):
  escolha entre Availability (A) e Consistency (C)
Else (E) — quando tudo funciona:
  escolha entre Latency (L) e Consistency (C)
```

**Por que PACELC é mais útil que CAP:**

O CAP é binário e teórico. Na prática, a maioria dos sistemas opera sem partições 99.99% do tempo. O PACELC captura o trade-off do dia a dia: **latência vs consistência**.

**Classificação PACELC de sistemas reais:**

| Sistema | Durante Partição | Operação Normal | Classificação |
|---------|-----------------|-----------------|---------------|
| DynamoDB | PA | EL | PA/EL |
| Cassandra | PA | EL | PA/EL |
| MongoDB | PC | EC | PC/EC |
| MySQL (InnoDB) | PC | EC | PC/EC |
| CockroachDB | PC | EC | PC/EC |
| Cosmos DB | PA (configurável) | EL (configurável) | Configurável |

### Consistência Eventual — O Modelo Dominante

A maioria dos sistemas de larga escala adota consistência eventual (eventual consistency). Isso significa que, dado tempo suficiente sem novas escritas, todos os nós convergirão para o mesmo estado.

**Quando usar consistência eventual:**
- Feeds de redes sociais (não importa se um post aparece 2 segundos depois)
- Contadores de likes/views (aproximação é aceitável)
- Catálogos de produtos (atualização em segundos é OK)
- Logs e métricas (ordem exata não é crítica)

**Quando NÃO usar consistência eventual:**
- Transferências bancárias
- Controle de estoque (última unidade)
- Reservas de assentos (dupla reserva é inaceitável)
- Sistemas de votação

### Modelos de Consistência — O Espectro Completo

A consistência não é binária. Existe um espectro:

```
Forte ←————————————————————————————→ Fraca

Linearizability → Sequential → Causal → Eventual
     |                |           |          |
  "Tempo real"    "Ordem       "Causa e   "Eventualmente
   perfeito"     global"      efeito"     converge"
```

**Linearizability (Consistência Forte):**
- Toda operação parece acontecer instantaneamente em um ponto no tempo
- Custo: alta latência, menor throughput
- Uso: transações financeiras, locks distribuídos

**Sequential Consistency:**
- Operações de cada processo aparecem na ordem em que foram emitidas
- Não garante ordem global em tempo real
- Uso: sistemas de mensagens ordenadas

**Causal Consistency:**
- Se A causou B, todos veem A antes de B
- Operações sem relação causal podem ser vistas em qualquer ordem
- Uso: sistemas colaborativos, comentários em threads

**Eventual Consistency:**
- Sem garantias de ordem, apenas convergência
- Custo mínimo de latência
- Uso: caches, CDNs, contadores

### Como Justificar Trade-offs em uma Discussão de Design

Use esta estrutura:

1. **Identifique o requisito de negócio** — "O usuário precisa ver o saldo exato ou uma aproximação?"
2. **Classifique no espectro** — "Precisamos de linearizability ou causal consistency é suficiente?"
3. **Quantifique o custo** — "Consistência forte adiciona ~50ms de latência por operação"
4. **Proponha a solução** — "Para o feed, usamos AP/EL. Para o checkout, usamos CP/EC."

### Referências

- Brewer, Eric. "CAP Twelve Years Later: How the 'Rules' Have Changed." IEEE Computer, 2012.
- Abadi, Daniel. "Consistency Tradeoffs in Modern Distributed Database System Design." IEEE Computer, 2012.
- Kleppmann, Martin. *Designing Data-Intensive Applications*. O'Reilly, 2017. Cap. 9.
- Jepsen.io — Análises de consistência de bancos de dados distribuídos (https://jepsen.io).

---

## 1.3 Garantias de Dados: ACID vs NoSQL

### ACID — As Quatro Garantias

ACID é o conjunto de propriedades que garante a confiabilidade de transações em bancos de dados relacionais.

**A — Atomicidade (Atomicity)**

Uma transação é "tudo ou nada". Se qualquer parte falha, todas as mudanças são revertidas.

```sql
BEGIN TRANSACTION;
  UPDATE contas SET saldo = saldo - 1000 WHERE id = 1;
  UPDATE contas SET saldo = saldo + 1000 WHERE id = 2;
COMMIT;
-- Se o UPDATE do id=2 falhar, o UPDATE do id=1 também é revertido.
```

**Implementação interna:** Write-Ahead Log (WAL). Antes de modificar os dados, o banco escreve a intenção em um log. Se o processo morre no meio, o log permite desfazer operações incompletas no recovery.

**C — Consistência (Consistency)**

O banco de dados sempre transita de um estado válido para outro. Constraints (NOT NULL, UNIQUE, FOREIGN KEY, CHECK) são respeitadas.

> Atenção: "Consistência" no ACID é diferente de "Consistência" no CAP. No ACID, refere-se a invariantes do schema. No CAP, refere-se a todos os nós verem os mesmos dados.

**I — Isolamento (Isolation)**

Transações concorrentes não interferem entre si. O nível de isolamento define o grau dessa proteção:

| Nível | Dirty Read | Non-Repeatable Read | Phantom Read | Performance |
|-------|-----------|-------------------|-------------|-------------|
| Read Uncommitted | ✅ Possível | ✅ Possível | ✅ Possível | Máxima |
| Read Committed | ❌ Impedido | ✅ Possível | ✅ Possível | Alta |
| Repeatable Read | ❌ Impedido | ❌ Impedido | ✅ Possível | Média |
| Serializable | ❌ Impedido | ❌ Impedido | ❌ Impedido | Baixa |

**Anomalias explicadas:**
- **Dirty Read:** Ler dados de uma transação que ainda não fez commit (e pode fazer rollback).
- **Non-Repeatable Read:** Ler o mesmo registro duas vezes na mesma transação e obter valores diferentes.
- **Phantom Read:** Uma query retorna linhas diferentes quando executada duas vezes na mesma transação (novas linhas foram inseridas).

**Na prática:** A maioria dos bancos usa Read Committed como padrão (PostgreSQL, Oracle). MySQL/InnoDB usa Repeatable Read. Serializable é raramente usado por causa do impacto em performance.

**D — Durabilidade (Durability)**

Uma vez que o COMMIT retorna sucesso, os dados sobrevivem a falhas de energia, crashes e reinicializações. Implementado via WAL + fsync.

### Quando o NoSQL Supera o Relacional

NoSQL não é "melhor" ou "pior" — é uma ferramenta diferente para problemas diferentes.

**Cenários onde NoSQL brilha:**

| Cenário | Por quê | Exemplo de banco |
|---------|---------|-----------------|
| Escrita massiva de alta velocidade | Sem overhead de locks e constraints | Cassandra, ScyllaDB |
| Dados semi-estruturados | Schema flexível, sem migrações | MongoDB, DynamoDB |
| Grafos de relacionamento | Traversal eficiente | Neo4j, Amazon Neptune |
| Cache de baixíssima latência | Dados em memória, O(1) | Redis, Memcached |
| Séries temporais | Otimizado para append e range queries | InfluxDB, TimescaleDB |
| Busca full-text | Índices invertidos | Elasticsearch, OpenSearch |

**O modelo de dados define a escolha:**

```
Pergunta: "Como os dados se relacionam?"

Se fortemente relacional (JOINs complexos, integridade referencial):
  → SQL (PostgreSQL, MySQL)

Se hierárquico/documento (JSON aninhado, schema variável):
  → Document Store (MongoDB, DynamoDB)

Se chave-valor simples (cache, sessões):
  → Key-Value (Redis, Memcached)

Se grafo (redes sociais, recomendações):
  → Graph DB (Neo4j)

Se série temporal (métricas, IoT):
  → Time-Series DB (InfluxDB, TimescaleDB)

Se busca textual (logs, catálogos):
  → Search Engine (Elasticsearch)
```

### O Mundo Real é Polyglot

Sistemas modernos usam múltiplos bancos de dados, cada um para o que faz melhor:

```
┌─────────────────────────────────────────────┐
│              Aplicação                       │
├──────┬──────┬──────┬──────┬────────┐        │
│ PostgreSQL │ Redis │ Elastic │ S3   │ Kafka  │
│ (transações)│(cache)│(busca) │(blobs)│(eventos)│
└──────┴──────┴──────┴──────┴────────┘
```

**Exemplo — E-commerce:**
- **PostgreSQL:** Pedidos, pagamentos, estoque (ACID obrigatório)
- **Redis:** Sessões, carrinho temporário, cache de catálogo
- **Elasticsearch:** Busca de produtos, autocomplete
- **S3:** Imagens de produtos
- **Kafka:** Eventos de pedido para analytics e notificações

### Referências

- Kleppmann, Martin. *Designing Data-Intensive Applications*. O'Reilly, 2017. Cap. 7 (Transactions).
- PostgreSQL Documentation. "Transaction Isolation." https://www.postgresql.org/docs/current/transaction-iso.html
- Sadalage, Pramod J.; Fowler, Martin. *NoSQL Distilled*. Addison-Wesley, 2012.

---

## 1.4 Big O Notation

### O que é e por que importa para um Sênior

Big O descreve o comportamento assintótico de um algoritmo — como o tempo de execução ou uso de memória cresce conforme o tamanho da entrada (n) aumenta. Para um sênior, Big O não é exercício acadêmico: é a linguagem para justificar escolhas de performance em code reviews e discussões de design.

### As Complexidades Fundamentais

```
Tempo →

O(n!)  ─────────────────────────────────────── /
O(2^n) ──────────────────────────────── /
O(n²)  ────────────────────── /
O(n log n) ──────────── /
O(n)   ────────── /
O(log n) ──── /
O(1)   ──
         └──────────────────────────────────── n →
```

| Complexidade | Nome | Exemplo | Escala com 1M de itens |
|-------------|------|---------|----------------------|
| O(1) | Constante | HashMap lookup | ~1 operação |
| O(log n) | Logarítmica | Binary search | ~20 operações |
| O(n) | Linear | Busca em array | 1M operações |
| O(n log n) | Linearítmica | Merge sort, Tim sort | ~20M operações |
| O(n²) | Quadrática | Bubble sort, nested loops | 1T operações |
| O(2^n) | Exponencial | Subsets, brute force | Inviável |
| O(n!) | Fatorial | Permutações | Inviável |

### Análise Prática — Estruturas de Dados

| Estrutura | Busca | Inserção | Remoção | Espaço |
|-----------|-------|----------|---------|--------|
| Array (não ordenado) | O(n) | O(1)* | O(n) | O(n) |
| Array (ordenado) | O(log n) | O(n) | O(n) | O(n) |
| Linked List | O(n) | O(1) | O(1)** | O(n) |
| Hash Table | O(1) avg | O(1) avg | O(1) avg | O(n) |
| BST (balanceada) | O(log n) | O(log n) | O(log n) | O(n) |
| B-Tree | O(log n) | O(log n) | O(log n) | O(n) |
| Skip List | O(log n) avg | O(log n) avg | O(log n) avg | O(n) |

*\* Amortizado. \*\* Com referência ao nó.*

### Big O no Contexto de System Design

**Exemplo 1 — Escolha de índice de banco de dados:**

```
Sem índice: Full table scan → O(n)
  1M registros × 0.01ms/registro = 10 segundos

Com B-Tree index: → O(log n)
  log₂(1M) ≈ 20 comparações × 0.01ms = 0.2ms

Conclusão: O índice transforma uma query de 10s em 0.2ms.
```

**Exemplo 2 — Feed de rede social (Fan-out):**

```
Fan-out on Write (push model):
  Quando um usuário posta, escreve no feed de cada seguidor.
  Custo por post: O(k) onde k = número de seguidores
  Celebridade com 10M seguidores: 10M escritas por post!

Fan-out on Read (pull model):
  Quando um usuário abre o feed, busca posts de quem ele segue.
  Custo por leitura: O(f) onde f = número de seguidos
  Usuário seguindo 500 pessoas: 500 leituras por abertura de feed.

Solução híbrida (Twitter):
  - Usuários normais: fan-out on write (pré-computa o feed)
  - Celebridades: fan-out on read (busca sob demanda)
```

**Exemplo 3 — Rate Limiter com Sliding Window:**

```
Abordagem ingênua — armazenar todos os timestamps:
  Espaço: O(n) onde n = número de requisições na janela
  Verificação: O(n) para limpar timestamps expirados

Abordagem otimizada — Sliding Window Counter:
  Espaço: O(1) — apenas dois contadores e um timestamp
  Verificação: O(1) — cálculo aritmético simples

  taxa_estimada = contagem_janela_anterior × (1 - posição_na_janela) + contagem_janela_atual
```

### Armadilhas Comuns

1. **Ignorar constantes em escala pequena:** O(n) com constante 1000 é pior que O(n²) para n < 1000.
2. **Confundir caso médio com pior caso:** Hash table é O(1) no caso médio, mas O(n) no pior caso (colisões).
3. **Esquecer o espaço:** Um algoritmo O(n log n) que usa O(n²) de memória pode ser pior que um O(n²) in-place.
4. **Não considerar I/O:** Em sistemas reais, o gargalo geralmente é I/O (disco, rede), não CPU.

### Referências

- Cormen, Thomas H. et al. *Introduction to Algorithms* (CLRS). 4ª ed. MIT Press, 2022.
- Skiena, Steven S. *The Algorithm Design Manual*. 3ª ed. Springer, 2020.
- Big-O Cheat Sheet: https://www.bigocheatsheet.com/

---

# Fase 2: Runtimes Modernos e Alta Performance (PHP 2026)

> **Objetivo:** Sair do modelo tradicional e dominar as ferramentas que estão redefinindo o throughput do PHP.

O PHP que você conhecia morreu. O modelo "recebe request, bootstrapa tudo, responde, morre" está sendo substituído por processos persistentes que mantêm a aplicação viva na memória. Isso muda tudo: performance, arquitetura, e os bugs que você vai encontrar.

---

## 2.1 Persistent Process Model (Worker Mode)

### O Problema do Modelo Tradicional

No modelo clássico do PHP (CGI/FastCGI com PHP-FPM), cada requisição passa por este ciclo:

```
Request → PHP-FPM fork → Autoload → Boot Framework → Boot Services
→ Route → Controller → Response → Destruir TUDO → Próxima request
```

**O custo desse ciclo:**
- Autoload de 200-500 classes por request
- Inicialização do container de dependências
- Conexão com banco de dados
- Parsing de configurações
- Tempo típico de bootstrap: 20-80ms (antes de executar qualquer lógica de negócio)

Em um sistema com 1.000 QPS, isso significa **20-80 segundos de CPU desperdiçados por segundo** apenas em bootstrap.

### A Revolução: Worker Mode

O Worker Mode mantém a aplicação PHP carregada na memória entre requisições:

```
Startup (uma vez):
  Autoload → Boot Framework → Boot Services → Conectar DB

Loop (para cada request):
  Receber Request → Route → Controller → Response → Limpar estado mínimo
  (NÃO destrói a aplicação)
```

**Ganho típico:** 2x a 10x de throughput, dependendo da complexidade do bootstrap.

### FrankenPHP

FrankenPHP é um servidor de aplicação PHP moderno construído sobre o Caddy web server, escrito em Go. Lançado por Kévin Dunglas (criador do API Platform), tornou-se o runtime recomendado pelo Symfony em 2025.

**Características principais:**
- Worker mode nativo com integração ao Caddy
- Suporte a Early Hints (HTTP 103) para performance percebida
- HTTP/3 e HTTPS automático via Caddy
- Compatível com qualquer framework PHP sem modificações
- Suporte a real-time via Server-Sent Events

**Configuração básica (Caddyfile):**

```caddyfile
{
    frankenphp
    order php_server before file_server
}

localhost {
    root * /app/public
    php_server {
        worker /app/public/index.php
        num_threads 4
        watch /app/**/*.php
    }
}
```

**Integração com Symfony:**

```php
// config/packages/runtime.php
return [
    'runtime' => [
        'frankenphp_worker' => [
            'file' => 'public/index.php',
        ],
    ],
];
```

**Integração com Laravel (via Octane):**

```bash
composer require laravel/octane
php artisan octane:install --server=frankenphp
php artisan octane:start --server=frankenphp --workers=4
```

### Swoole

Swoole é uma extensão PHP escrita em C/C++ que adiciona I/O assíncrono, coroutines e um servidor HTTP embutido. É o runtime mais maduro para PHP de alta performance.

**Características principais:**
- Coroutines nativas (concorrência sem callbacks)
- I/O assíncrono para MySQL, Redis, HTTP, WebSocket
- Connection pooling embutido
- Table (memória compartilhada entre workers)
- Timer e Task workers para processamento em background

**Servidor HTTP básico:**

```php
$server = new Swoole\Http\Server('0.0.0.0', 9501);

$server->set([
    'worker_num' => swoole_cpu_num() * 2,
    'max_request' => 10000, // Reinicia worker após 10k requests (previne leaks)
    'enable_coroutine' => true,
]);

$server->on('request', function (
    Swoole\Http\Request $request,
    Swoole\Http\Response $response
) {
    // Coroutine automática — I/O não bloqueia
    $db = new Swoole\Coroutine\MySQL();
    $db->connect([
        'host' => '127.0.0.1',
        'user' => 'root',
        'password' => 'secret',
        'database' => 'app',
    ]);

    $result = $db->query('SELECT * FROM users LIMIT 10');
    $response->header('Content-Type', 'application/json');
    $response->end(json_encode($result));
});

$server->start();
```

**Coroutines — Concorrência Real:**

```php
use Swoole\Coroutine;
use function Swoole\Coroutine\run;

run(function () {
    $results = [];

    // Executa 3 queries em paralelo (não sequencial!)
    Coroutine\go(function () use (&$results) {
        $results['users'] = queryDB('SELECT * FROM users');
    });

    Coroutine\go(function () use (&$results) {
        $results['orders'] = queryDB('SELECT * FROM orders');
    });

    Coroutine\go(function () use (&$results) {
        $results['products'] = callAPI('https://api.example.com/products');
    });

    // Todas as 3 operações executam concorrentemente
    // Tempo total ≈ max(query1, query2, api_call), não soma
});
```

### RoadRunner

RoadRunner é um servidor de aplicação PHP escrito em Go. Diferente do Swoole, não requer extensão PHP — comunica-se com workers PHP via pipes.

**Características principais:**
- Sem extensão PHP necessária (funciona com PHP vanilla)
- Workers PHP comunicam via Protocol Buffers sobre pipes
- Plugins para HTTP, gRPC, Jobs (queues), KV, Metrics
- Integração nativa com Temporal (workflow engine)
- Hot reload em desenvolvimento

**Configuração (.rr.yaml):**

```yaml
version: "3"

server:
  command: "php worker.php"
  relay: pipes

http:
  address: "0.0.0.0:8080"
  pool:
    num_workers: 8
    max_jobs: 500        # Reinicia worker após 500 jobs
    supervisor:
      max_worker_memory: 128  # MB — mata worker se exceder

jobs:
  consume: ["notifications", "emails"]
  pipelines:
    notifications:
      driver: amqp
      queue: notifications
```

**Worker PHP:**

```php
use Spiral\RoadRunner\Http\PSR7Worker;
use Nyholm\Psr7\Factory\Psr17Factory;

$factory = new Psr17Factory();
$worker = new PSR7Worker(
    \Spiral\RoadRunner\Worker::create(),
    $factory, $factory, $factory
);

while ($request = $worker->waitRequest()) {
    try {
        $response = $factory->createResponse(200)
            ->withHeader('Content-Type', 'application/json');
        $response->getBody()->write(json_encode(['status' => 'ok']));
        $worker->respond($response);
    } catch (\Throwable $e) {
        $worker->getWorker()->error($e->getMessage());
    }
}
```

### Comparativo dos Runtimes

| Característica | PHP-FPM | FrankenPHP | Swoole | RoadRunner |
|---------------|---------|------------|--------|------------|
| Modelo | Request/die | Worker | Worker + Async | Worker |
| Extensão PHP | Não | Não | Sim (C) | Não |
| Coroutines | Não | Não | Sim | Não (Fibers) |
| HTTP/3 | Via proxy | Nativo | Não | Via proxy |
| HTTPS automático | Não | Sim (Caddy) | Não | Não |
| gRPC | Não | Não | Sim | Sim |
| Throughput relativo | 1x | 3-5x | 5-10x | 3-6x |
| Complexidade | Baixa | Baixa | Alta | Média |
| Maturidade | Altíssima | Média | Alta | Alta |

### Referências

- Dunglas, Kévin. "FrankenPHP: The Modern PHP App Server." https://frankenphp.dev/docs/ (2025).
- Swoole Documentation. https://wiki.swoole.com/ (2025).
- RoadRunner Documentation. https://roadrunner.dev/docs (2025).
- Popov, Nikita. "PHP Performance in 2025." PHP Internals Blog, 2025.

---

## 2.2 Gestão de Memória em Processos Persistentes

### O Novo Paradigma de Memória

No PHP-FPM, memory leaks são irrelevantes — o processo morre após cada request. Em worker mode, um leak de 1 KB por request se torna:

```
1 KB × 1.000 QPS × 3.600 segundos = 3.6 GB/hora de vazamento
```

Isso transforma a gestão de memória de "detalhe" em "habilidade crítica".

### Tipos de Memory Leaks em PHP Persistente

**1. Acúmulo em arrays estáticos ou globais:**

```php
class EventLogger
{
    // ⚠️ PERIGO: cresce indefinidamente em worker mode
    private static array $logs = [];

    public static function log(string $message): void
    {
        self::$logs[] = [
            'time' => microtime(true),
            'message' => $message,
        ];
    }
}
```

**Correção:**

```php
class EventLogger
{
    private static array $logs = [];
    private const MAX_LOGS = 1000;

    public static function log(string $message): void
    {
        if (count(self::$logs) >= self::MAX_LOGS) {
            self::flush();
        }
        self::$logs[] = [
            'time' => microtime(true),
            'message' => $message,
        ];
    }

    public static function flush(): void
    {
        // Envia para serviço externo e limpa
        ExternalLogger::send(self::$logs);
        self::$logs = [];
    }
}
```

**2. Referências circulares:**

```php
class Node
{
    public ?Node $parent = null;
    public array $children = [];

    public function addChild(Node $child): void
    {
        $child->parent = $this;  // Referência circular!
        $this->children[] = $child;
    }
}

// O garbage collector do PHP lida com ciclos, mas com custo.
// Em worker mode, force a limpeza:
gc_collect_cycles();
```

**3. O perigo do Global State:**

```php
// ⚠️ NUNCA use superglobais em worker mode
$_GET['user_id'];   // Pode conter dados da request ANTERIOR
$_POST['token'];    // Vazamento de dados entre usuários!
$_SESSION['cart'];   // Estado de outro usuário!

// ✅ Use abstrações do framework
$request->query->get('user_id');  // Symfony
$request->input('user_id');       // Laravel
```

**Por que superglobais são perigosas em worker mode:**

No PHP-FPM, `$_GET`, `$_POST`, `$_SESSION` são populados pelo SAPI no início de cada request e destruídos no final. Em worker mode, essas variáveis persistem entre requests. Se o framework não as limpa corretamente, dados de um usuário vazam para outro.

### Estratégias de Proteção

**1. Limites de memória por worker:**

```yaml
# RoadRunner
http:
  pool:
    supervisor:
      max_worker_memory: 128  # Reinicia se exceder 128 MB

# Swoole
$server->set([
    'max_request' => 10000,  # Reinicia após 10k requests
]);
```

**2. Reset de estado entre requests:**

```php
// Laravel Octane — listeners de reset
class ResetSingletons implements ResetInterface
{
    public function reset(): void
    {
        // Limpa singletons que acumulam estado
        app()->forgetInstance(CacheManager::class);
        app()->forgetInstance(EventDispatcher::class);
    }
}
```

**3. Monitoramento de memória:**

```php
// Adicione ao middleware
class MemoryMonitorMiddleware
{
    public function handle($request, $next)
    {
        $before = memory_get_usage(true);
        $response = $next($request);
        $after = memory_get_usage(true);

        $delta = $after - $before;
        if ($delta > 1_048_576) { // 1 MB
            logger()->warning('Memory spike detected', [
                'delta_mb' => round($delta / 1_048_576, 2),
                'total_mb' => round($after / 1_048_576, 2),
                'uri' => $request->getUri(),
            ]);
        }

        return $response;
    }
}
```

### Ferramentas de Diagnóstico

| Ferramenta | Uso | Tipo |
|-----------|-----|------|
| `memory_get_usage()` | Memória atual do processo | Runtime |
| `memory_get_peak_usage()` | Pico de memória | Runtime |
| `gc_collect_cycles()` | Força coleta de ciclos | Runtime |
| Xdebug Profiler | Profiling detalhado | Extensão |
| Blackfire.io | Profiling em produção | SaaS |
| php-meminfo | Dump de objetos em memória | Extensão |

### Referências

- Laravel Octane Documentation. "Managing Memory." https://laravel.com/docs/octane (2025).
- Swoole Best Practices. "Memory Management." https://wiki.swoole.com/ (2025).
- Popov, Nikita. "PHP's Garbage Collector." PHP Internals, 2024.

---

## 2.3 Sintaxe Evoluída: PHP 8.5 / 8.6

### PHP 8.5 — O Salto Funcional

O PHP 8.5 (previsto para novembro de 2025) traz mudanças que aproximam o PHP de paradigmas funcionais, mantendo a pragmaticidade que define a linguagem.

### Pipe Operator ( |> )

O pipe operator permite encadear transformações de dados de forma legível, eliminando o aninhamento de funções.

**Antes (aninhamento):**

```php
// Difícil de ler — execução é de dentro para fora
$result = array_map(
    fn($x) => $x * 2,
    array_filter(
        array_unique(
            explode(',', $input)
        ),
        fn($x) => $x > 0
    )
);
```

**Depois (pipe):**

```php
// Leitura natural — de cima para baixo
$result = $input
    |> explode(',', $$)
    |> array_unique($$)
    |> array_filter($$, fn($x) => $x > 0)
    |> array_map(fn($x) => $x * 2, $$);
```

> `$$` é o placeholder que recebe o valor do passo anterior.

**Caso de uso real — Pipeline de processamento de dados:**

```php
function processOrder(array $rawData): OrderDTO
{
    return $rawData
        |> sanitizeInput($$)
        |> validateOrderRules($$)
        |> enrichWithCustomerData($$)
        |> calculateTaxes($$)
        |> OrderDTO::fromArray($$);
}
```

### Partial Function Application ( ? )

Permite criar novas funções fixando alguns argumentos de uma função existente.

**Conceito:**

```php
// Função original
function multiply(int $a, int $b): int {
    return $a * $b;
}

// Partial application — fixa o primeiro argumento
$double = multiply(2, ?);
$triple = multiply(3, ?);

echo $double(5);  // 10
echo $triple(5);  // 15
```

**Caso de uso real — Configuração de loggers:**

```php
function logMessage(string $level, string $channel, string $message): void
{
    // ... implementação
}

// Cria loggers especializados
$errorLog = logMessage('error', 'app', ?);
$debugLog = logMessage('debug', 'app', ?);
$auditLog = logMessage('info', 'audit', ?);

// Uso limpo
$errorLog('Falha na conexão com o banco');
$auditLog('Usuário 42 acessou relatório financeiro');
```

**Combinando Pipe + Partial Application:**

```php
function formatPrice(string $currency, float $value): string
{
    return "{$currency} " . number_format($value, 2, ',', '.');
}

$formatBRL = formatPrice('R$', ?);
$formatUSD = formatPrice('US$', ?);

$prices = [100.5, 200.75, 50.0];

$formatted = $prices
    |> array_map($formatBRL, $$)
    |> implode(', ', $$);

// "R$ 100,50, R$ 200,75, R$ 50,00"
```

### PHP 8.6 — Previsões e RFCs em Discussão

Para o PHP 8.6 (previsto para 2026), as seguintes RFCs estão em discussão ou aprovadas:

**Generics (RFC em discussão desde 2016):**

A comunidade PHP continua debatendo generics. A abordagem mais provável é "erased generics" — verificação em tempo de análise estática (PHPStan/Psalm), sem impacto em runtime.

```php
// Possível sintaxe (ainda em RFC)
class TypedCollection<T> {
    private array $items = [];

    public function add(T $item): void {
        $this->items[] = $item;
    }

    public function get(int $index): T {
        return $this->items[$index];
    }
}

$users = new TypedCollection<User>();
$users->add(new User('João'));  // OK
$users->add(new Product());     // Erro de análise estática
```

**Property Hooks (já disponível no PHP 8.4, expandido):**

```php
class Temperature
{
    public float $celsius {
        get => $this->celsius;
        set {
            if ($value < -273.15) {
                throw new \InvalidArgumentException('Abaixo do zero absoluto');
            }
            $this->celsius = $value;
        }
    }

    public float $fahrenheit {
        get => $this->celsius * 9/5 + 32;
        set => $this->celsius = ($value - 32) * 5/9;
    }
}

$temp = new Temperature();
$temp->celsius = 100;
echo $temp->fahrenheit; // 212
```

### Referências

- PHP RFC: Pipe Operator v2. https://wiki.php.net/rfc/pipe-operator-v2 (2025).
- PHP RFC: Partial Function Application. https://wiki.php.net/rfc/partial_function_application (2025).
- PHP 8.5 Release Notes. https://www.php.net/releases/8.5/ (2025).
- Popov, Nikita. "The Future of PHP." PHP Internals Blog, 2025.

---

## 2.4 MCP — Model Context Protocol

### O que é o MCP

O Model Context Protocol (MCP) é um protocolo aberto, criado pela Anthropic em 2024, que padroniza a comunicação entre aplicações de IA (LLMs, agentes) e ferramentas externas. Pense nele como o "USB-C da IA" — uma interface universal para conectar modelos de linguagem a qualquer backend.

### Por que um Engenheiro PHP Precisa Saber Isso

Em 2026, agentes de IA não são mais ficção científica — são clientes do seu backend. Assim como você expõe APIs REST para frontends, você vai expor ferramentas MCP para agentes de IA. A diferença é que o "cliente" agora é um LLM que precisa entender o que sua ferramenta faz, quais parâmetros aceita e como interpretar a resposta.

### Arquitetura do MCP

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   LLM Host   │────▶│  MCP Client  │────▶│  MCP Server  │
│  (Claude,    │     │  (no host)   │     │  (seu PHP!)  │
│   GPT, etc)  │     │              │     │              │
└──────────────┘     └──────────────┘     └──────────────┘
                                                │
                                          ┌─────┴─────┐
                                          │           │
                                     ┌────▼───┐ ┌────▼───┐
                                     │  DB    │ │  API   │
                                     │        │ │ externa│
                                     └────────┘ └────────┘
```

**Componentes:**
- **Host:** A aplicação de IA (IDE, chatbot, agente autônomo)
- **Client:** Mantém conexão 1:1 com um server MCP
- **Server:** Expõe ferramentas, recursos e prompts para o LLM

### Conceitos Fundamentais

**1. Tools (Ferramentas):**
Funções que o LLM pode invocar. Cada tool tem nome, descrição e schema de parâmetros.

**2. Resources (Recursos):**
Dados que o LLM pode ler (como arquivos, registros de banco, etc.).

**3. Prompts (Templates):**
Templates de prompt reutilizáveis que o server pode oferecer.

### Implementando um MCP Server em PHP

```php
// Usando o pacote logiscape/mcp-sdk-php (ou equivalente 2026)

use Mcp\Server\McpServer;
use Mcp\Types\Tool;
use Mcp\Types\ToolResult;

$server = new McpServer('meu-backend', '1.0.0');

// Registrar uma ferramenta
$server->registerTool(
    new Tool(
        name: 'buscar_pedido',
        description: 'Busca um pedido pelo ID. Retorna detalhes do pedido incluindo itens, status e valor total.',
        inputSchema: [
            'type' => 'object',
            'properties' => [
                'pedido_id' => [
                    'type' => 'integer',
                    'description' => 'ID numérico do pedido',
                ],
            ],
            'required' => ['pedido_id'],
        ],
    ),
    function (array $args): ToolResult {
        $pedido = Pedido::find($args['pedido_id']);

        if (!$pedido) {
            return new ToolResult(
                content: 'Pedido não encontrado',
                isError: true,
            );
        }

        return new ToolResult(
            content: json_encode([
                'id' => $pedido->id,
                'status' => $pedido->status,
                'itens' => $pedido->itens->toArray(),
                'total' => $pedido->total,
                'criado_em' => $pedido->created_at->toIso8601String(),
            ]),
        );
    }
);

// Registrar um recurso
$server->registerResource(
    uri: 'catalogo://produtos',
    name: 'Catálogo de Produtos',
    description: 'Lista completa de produtos disponíveis',
    mimeType: 'application/json',
    handler: function (): string {
        return json_encode(Produto::where('ativo', true)->get()->toArray());
    }
);

$server->run(); // Inicia via stdio ou HTTP/SSE
```

### Boas Práticas para MCP Servers

1. **Descrições claras:** O LLM decide qual ferramenta usar baseado na descrição. Seja preciso.
2. **Schema rigoroso:** Defina tipos, required fields e descriptions para cada parâmetro.
3. **Erros informativos:** Retorne mensagens de erro que ajudem o LLM a corrigir a chamada.
4. **Segurança:** Valide inputs, use rate limiting, e nunca exponha operações destrutivas sem confirmação.
5. **Idempotência:** Ferramentas de leitura devem ser idempotentes. Ferramentas de escrita devem ter confirmação.

### Referências

- Anthropic. "Model Context Protocol Specification." https://modelcontextprotocol.io/specification (2025).
- MCP PHP SDK. https://github.com/modelcontextprotocol/php-sdk (2025).
- Dunglas, Kévin. "MCP + PHP: Building AI-Ready Backends." SymfonyCon 2025.

---

# Fase 3: Arquitetura de Sistemas e Dados (A Estrutura Sênior)

> **Objetivo:** Projetar sistemas que sejam fáceis de manter por humanos e navegáveis por IAs.

Arquitetura não é sobre escolher o padrão mais sofisticado — é sobre escolher o padrão que reduz o custo de mudança. Um sênior sabe que o código vai mudar, os requisitos vão mudar, e a equipe vai mudar. A arquitetura precisa sobreviver a tudo isso.

---

## 3.1 Arquitetura Hexagonal (Ports and Adapters)

### O Problema que Resolve

Em aplicações tradicionais, o código de negócio está entrelaçado com o framework, o banco de dados e serviços externos. Trocar o ORM, mudar de MySQL para PostgreSQL, ou substituir um serviço de email exige reescrever lógica de negócio.

```
Acoplamento típico:
Controller → Service → Repository → Eloquent → MySQL
                 ↓
            Envia email via SendGrid (hardcoded)
```

Se o SendGrid sai do ar ou muda a API, seu serviço de negócio quebra.

### O Conceito

Proposta por Alistair Cockburn em 2005, a Arquitetura Hexagonal (também chamada Ports and Adapters) isola o domínio (regras de negócio) do mundo externo através de interfaces (ports) e implementações concretas (adapters).

```
                    ┌─────────────────────────┐
                    │      Mundo Externo       │
                    │  (HTTP, CLI, Queue, IA)  │
                    └────────────┬────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │    Adapters de Entrada   │
                    │  (Controllers, Commands, │
                    │   MCP Handlers, Queue    │
                    │   Consumers)             │
                    └────────────┬────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │     Ports de Entrada     │
                    │   (Use Case Interfaces)  │
                    ├─────────────────────────┤
                    │                         │
                    │    DOMÍNIO (Núcleo)      │
                    │   Entidades, Value       │
                    │   Objects, Regras de     │
                    │   Negócio                │
                    │                         │
                    ├─────────────────────────┤
                    │     Ports de Saída       │
                    │  (Repository Interfaces, │
                    │   Service Interfaces)    │
                    └────────────┬────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │    Adapters de Saída     │
                    │  (Eloquent Repos, HTTP   │
                    │   Clients, SMTP, S3)     │
                    └────────────┬────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │    Infraestrutura Real   │
                    │  (MySQL, Redis, AWS,     │
                    │   SendGrid, Filesystem)  │
                    └─────────────────────────┘
```

### Implementação em PHP

**Estrutura de diretórios:**

```
src/
├── Domain/                    # Núcleo — ZERO dependências externas
│   ├── Order/
│   │   ├── Order.php          # Entidade
│   │   ├── OrderItem.php      # Value Object
│   │   ├── OrderStatus.php    # Enum
│   │   └── OrderRepositoryInterface.php  # Port de saída
│   └── Shared/
│       └── Money.php          # Value Object compartilhado
│
├── Application/               # Use Cases — orquestra o domínio
│   ├── PlaceOrder/
│   │   ├── PlaceOrderCommand.php    # Input DTO
│   │   ├── PlaceOrderHandler.php    # Use Case
│   │   └── PlaceOrderResponse.php   # Output DTO
│   └── Port/
│       └── PaymentGatewayInterface.php  # Port de saída
│
├── Infrastructure/            # Adapters de saída
│   ├── Persistence/
│   │   └── EloquentOrderRepository.php
│   ├── Payment/
│   │   ├── StripePaymentGateway.php
│   │   └── MercadoPagoPaymentGateway.php
│   └── Notification/
│       └── SendGridNotifier.php
│
└── UI/                        # Adapters de entrada
    ├── Http/
    │   └── OrderController.php
    ├── Console/
    │   └── ProcessPendingOrdersCommand.php
    └── Mcp/
        └── OrderToolHandler.php   # Adapter para agentes de IA!
```

**O Domínio (sem dependências):**

```php
// src/Domain/Order/Order.php
namespace App\Domain\Order;

class Order
{
    private array $items = [];
    private OrderStatus $status;

    public function __construct(
        private readonly string $id,
        private readonly string $customerId,
    ) {
        $this->status = OrderStatus::PENDING;
    }

    public function addItem(string $productId, int $quantity, Money $price): void
    {
        if ($this->status !== OrderStatus::PENDING) {
            throw new \DomainException('Não é possível adicionar itens a um pedido ' . $this->status->value);
        }

        if ($quantity <= 0) {
            throw new \InvalidArgumentException('Quantidade deve ser positiva');
        }

        $this->items[] = new OrderItem($productId, $quantity, $price);
    }

    public function total(): Money
    {
        return array_reduce(
            $this->items,
            fn(Money $carry, OrderItem $item) => $carry->add($item->subtotal()),
            Money::zero('BRL')
        );
    }

    public function confirm(): void
    {
        if (empty($this->items)) {
            throw new \DomainException('Pedido sem itens não pode ser confirmado');
        }
        $this->status = OrderStatus::CONFIRMED;
    }
}
```

**O Port (interface):**

```php
// src/Domain/Order/OrderRepositoryInterface.php
namespace App\Domain\Order;

interface OrderRepositoryInterface
{
    public function save(Order $order): void;
    public function findById(string $id): ?Order;
    public function findByCustomer(string $customerId): array;
}
```

**O Use Case (Application layer):**

```php
// src/Application/PlaceOrder/PlaceOrderHandler.php
namespace App\Application\PlaceOrder;

use App\Domain\Order\Order;
use App\Domain\Order\OrderRepositoryInterface;
use App\Application\Port\PaymentGatewayInterface;

class PlaceOrderHandler
{
    public function __construct(
        private readonly OrderRepositoryInterface $orderRepository,
        private readonly PaymentGatewayInterface $paymentGateway,
    ) {}

    public function handle(PlaceOrderCommand $command): PlaceOrderResponse
    {
        $order = new Order(
            id: $command->orderId,
            customerId: $command->customerId,
        );

        foreach ($command->items as $item) {
            $order->addItem($item->productId, $item->quantity, $item->price);
        }

        $order->confirm();

        $this->paymentGateway->charge($order->total(), $command->paymentMethod);
        $this->orderRepository->save($order);

        return new PlaceOrderResponse($order->id(), $order->total());
    }
}
```

**O Adapter (implementação concreta):**

```php
// src/Infrastructure/Persistence/EloquentOrderRepository.php
namespace App\Infrastructure\Persistence;

use App\Domain\Order\Order;
use App\Domain\Order\OrderRepositoryInterface;

class EloquentOrderRepository implements OrderRepositoryInterface
{
    public function save(Order $order): void
    {
        // Traduz a entidade de domínio para o modelo Eloquent
        $model = EloquentOrderModel::updateOrCreate(
            ['id' => $order->id()],
            $order->toArray()
        );
    }

    public function findById(string $id): ?Order
    {
        $model = EloquentOrderModel::find($id);
        return $model ? $this->toDomain($model) : null;
    }

    // ...
}
```

### Por que Hexagonal Facilita a Integração com IA

Com a arquitetura hexagonal, expor funcionalidades para um agente de IA é apenas criar um novo adapter de entrada:

```php
// src/UI/Mcp/OrderToolHandler.php — Adapter MCP
// O agente de IA usa o MESMO use case que o controller HTTP
$handler = new PlaceOrderHandler($orderRepo, $paymentGateway);
$result = $handler->handle($command);
```

O domínio não sabe (e não precisa saber) se quem está chamando é um humano via browser ou um LLM via MCP.

### Referências

- Cockburn, Alistair. "Hexagonal Architecture." https://alistair.cockburn.us/hexagonal-architecture/ (2005).
- Vernon, Vaughn. *Implementing Domain-Driven Design*. Addison-Wesley, 2013.
- Buenosvinos, Carlos; Soronellas, Christian; Akbary, Keyvan. *Domain-Driven Design in PHP*. Leanpub, 2024.

---

## 3.2 CQRS — Command Query Responsibility Segregation

### O Problema

Em sistemas tradicionais, o mesmo modelo serve para leitura e escrita:

```php
// O mesmo OrderModel faz tudo
$order = Order::find($id);           // Leitura
$order->status = 'confirmed';
$order->save();                       // Escrita

// Problema: o modelo de leitura precisa de JOINs complexos
// para montar a view, mas o modelo de escrita precisa ser
// simples para validar regras de negócio.
```

Quando o sistema escala, as necessidades divergem:
- **Leituras** precisam de desnormalização, caches, índices especializados
- **Escritas** precisam de normalização, validação, consistência transacional

### O Conceito

CQRS separa o modelo de dados em dois:

```
                    ┌─────────────┐
                    │   Cliente    │
                    └──────┬──────┘
                           │
              ┌────────────┴────────────┐
              │                         │
      ┌───────▼───────┐       ┌────────▼────────┐
      │   Command      │       │    Query         │
      │   (Escrita)    │       │    (Leitura)     │
      │                │       │                  │
      │  Validação     │       │  Projeções       │
      │  Regras de     │       │  Desnormalizadas │
      │  Negócio       │       │  Otimizadas      │
      │  Consistência  │       │  para leitura    │
      └───────┬───────┘       └────────▲────────┘
              │                         │
      ┌───────▼───────┐       ┌────────┴────────┐
      │  Write DB      │──────▶│   Read DB        │
      │  (Normalizado) │ sync  │ (Desnormalizado) │
      │  PostgreSQL    │       │ Elasticsearch,   │
      │                │       │ Redis, DynamoDB  │
      └───────────────┘       └─────────────────┘
```

### Implementação Prática

**Command Side (Escrita):**

```php
// Command — intenção de mudança
class ConfirmOrderCommand
{
    public function __construct(
        public readonly string $orderId,
        public readonly string $confirmedBy,
    ) {}
}

// Handler — executa a mudança
class ConfirmOrderHandler
{
    public function __construct(
        private readonly OrderRepositoryInterface $repository,
        private readonly EventBusInterface $eventBus,
    ) {}

    public function handle(ConfirmOrderCommand $command): void
    {
        $order = $this->repository->findById($command->orderId);

        if (!$order) {
            throw new OrderNotFoundException($command->orderId);
        }

        $order->confirm(); // Regra de negócio no domínio
        $this->repository->save($order);

        // Publica evento para sincronizar o lado de leitura
        $this->eventBus->publish(new OrderConfirmedEvent(
            orderId: $order->id(),
            total: $order->total(),
            confirmedAt: new \DateTimeImmutable(),
        ));
    }
}
```

**Query Side (Leitura):**

```php
// Query — pedido de dados
class GetOrderSummaryQuery
{
    public function __construct(
        public readonly string $orderId,
    ) {}
}

// Handler — busca dados otimizados para leitura
class GetOrderSummaryHandler
{
    public function __construct(
        private readonly OrderReadModelInterface $readModel,
    ) {}

    public function handle(GetOrderSummaryQuery $query): OrderSummaryDTO
    {
        // Busca de uma view desnormalizada — sem JOINs!
        return $this->readModel->findSummary($query->orderId);
    }
}

// Read Model — projeção desnormalizada
class ElasticsearchOrderReadModel implements OrderReadModelInterface
{
    public function findSummary(string $orderId): OrderSummaryDTO
    {
        $doc = $this->client->get([
            'index' => 'orders',
            'id' => $orderId,
        ]);

        return OrderSummaryDTO::fromArray($doc['_source']);
    }
}
```

**Sincronização via Eventos:**

```php
// Listener que atualiza o read model quando um pedido é confirmado
class UpdateOrderReadModelOnConfirmation
{
    public function __construct(
        private readonly OrderReadModelInterface $readModel,
    ) {}

    public function handle(OrderConfirmedEvent $event): void
    {
        $this->readModel->upsert($event->orderId, [
            'status' => 'confirmed',
            'total' => $event->total->amount(),
            'confirmed_at' => $event->confirmedAt->format('c'),
        ]);
    }
}
```

### Quando Usar CQRS

| Cenário | CQRS? | Justificativa |
|---------|-------|---------------|
| CRUD simples | Não | Overhead desnecessário |
| Read/Write ratio > 10:1 | Sim | Otimiza leituras independentemente |
| Modelos de leitura complexos | Sim | Desnormalização sem afetar escritas |
| Event Sourcing | Sim | CQRS é quase obrigatório com ES |
| Múltiplas views dos mesmos dados | Sim | Cada view é uma projeção diferente |
| Equipe pequena, sistema simples | Não | Complexidade não justificada |

### Referências

- Young, Greg. "CQRS Documents." https://cqrs.files.wordpress.com/2010/11/cqrs_documents.pdf (2010).
- Fowler, Martin. "CQRS." https://martinfowler.com/bliki/CQRS.html (2011).
- Microsoft. "CQRS Pattern." Azure Architecture Center, 2024.

---

## 3.3 BFF — Backend for Frontend

### O Problema

Uma API genérica tenta servir todos os clientes:

```json
// GET /api/orders/123 — retorna TUDO
{
  "id": 123,
  "customer": { /* 20 campos */ },
  "items": [ /* array completo com detalhes de produto */ ],
  "shipping": { /* dados de envio */ },
  "payment": { /* dados de pagamento */ },
  "audit_log": [ /* histórico completo */ ],
  "internal_notes": [ /* notas internas */ ]
}
```

**Problemas:**
- Mobile baixa 50 KB de JSON quando precisa de 5 KB
- Web precisa de dados que mobile não usa (e vice-versa)
- Mudanças na API para um cliente quebram outro
- Over-fetching desperdiça bandwidth e bateria

### O Conceito

BFF (Backend for Frontend) é um padrão onde cada tipo de cliente tem seu próprio backend intermediário:

```
┌──────────┐  ┌──────────┐  ┌──────────┐
│  Web App │  │ Mobile   │  │ AI Agent │
│  (React) │  │ (Flutter)│  │ (MCP)    │
└────┬─────┘  └────┬─────┘  └────┬─────┘
     │              │              │
┌────▼─────┐  ┌────▼─────┐  ┌────▼─────┐
│ Web BFF  │  │Mobile BFF│  │ AI BFF   │
│          │  │          │  │          │
│ Payload  │  │ Payload  │  │ Payload  │
│ completo │  │ mínimo   │  │ estrut.  │
│ + SSR    │  │ + paginado│  │ + schema │
└────┬─────┘  └────┬─────┘  └────┬─────┘
     │              │              │
     └──────────────┼──────────────┘
                    │
          ┌─────────▼─────────┐
          │   Microservices   │
          │  (Domain APIs)    │
          └───────────────────┘
```

### Implementação em PHP

```php
// Web BFF — payload completo para dashboard
class WebOrderController
{
    public function show(string $id): JsonResponse
    {
        $order = $this->orderService->findById($id);

        return response()->json([
            'id' => $order->id,
            'customer_name' => $order->customer->fullName(),
            'items' => $order->items->map(fn($item) => [
                'product_name' => $item->product->name,
                'quantity' => $item->quantity,
                'unit_price' => $item->price->formatted(),
                'subtotal' => $item->subtotal()->formatted(),
                'image_url' => $item->product->imageUrl('medium'),
            ]),
            'total' => $order->total()->formatted(),
            'status_timeline' => $order->statusHistory(),
            'shipping_tracking' => $order->shipping?->trackingUrl(),
        ]);
    }
}

// Mobile BFF — payload mínimo
class MobileOrderController
{
    public function show(string $id): JsonResponse
    {
        $order = $this->orderService->findById($id);

        return response()->json([
            'id' => $order->id,
            'status' => $order->status->value,
            'total' => $order->total()->amount(),
            'item_count' => $order->items->count(),
            'eta' => $order->shipping?->estimatedDelivery()?->format('Y-m-d'),
        ]);
    }
}
```

### BFF vs GraphQL

| Aspecto | BFF | GraphQL |
|---------|-----|---------|
| Controle do payload | Server-side | Client-side |
| Complexidade | Múltiplos backends | Schema único |
| Performance | Otimizado por cliente | Query optimization necessária |
| Caching | Simples (HTTP cache) | Complexo (normalized cache) |
| Equipe | Um BFF por equipe de frontend | Equipe de schema compartilhada |
| N+1 problem | Resolvido no BFF | Precisa de DataLoader |

**Quando usar BFF:** Clientes com necessidades muito diferentes (web vs mobile vs IoT vs IA).
**Quando usar GraphQL:** Clientes com necessidades similares mas queries variáveis.

### Referências

- Newman, Sam. *Building Microservices*. 2ª ed. O'Reilly, 2021. Cap. 14.
- Fowler, Martin. "Backends for Frontends." https://samnewman.io/patterns/architectural/bff/ (2015).

---

## 3.4 Escalabilidade de Dados: Sharding, Consistent Hashing e CDC

### Sharding — Dividir para Conquistar

Quando um único servidor de banco de dados não suporta a carga, dividimos os dados em múltiplos servidores (shards).

**Estratégias de Sharding:**

**1. Range-based Sharding:**

```
Shard 1: user_id 1 - 1.000.000
Shard 2: user_id 1.000.001 - 2.000.000
Shard 3: user_id 2.000.001 - 3.000.000
```

- Vantagem: Range queries eficientes
- Desvantagem: Hotspots (se usuários novos são mais ativos, Shard 3 fica sobrecarregado)

**2. Hash-based Sharding:**

```
shard_id = hash(user_id) % num_shards

hash(42) % 4 = 2  → Shard 2
hash(43) % 4 = 3  → Shard 3
hash(44) % 4 = 0  → Shard 0
```

- Vantagem: Distribuição uniforme
- Desvantagem: Adicionar/remover shards redistribui TODOS os dados

**3. Directory-based Sharding:**

```
┌─────────────┐
│  Lookup     │
│  Service    │
│             │
│ user_42 → S2│
│ user_43 → S1│
│ user_44 → S3│
└──────┬──────┘
       │
  ┌────┼────┐
  S1   S2   S3
```

- Vantagem: Flexibilidade total
- Desvantagem: Lookup service é single point of failure

### Consistent Hashing

Resolve o problema do hash-based sharding: quando você adiciona ou remove um nó, apenas ~1/n dos dados precisa ser redistribuído (em vez de todos).

**Conceito visual:**

```
        0°
        │
   S3 ──┤── S1
  /     │     \
 /      │      \
│    Hash Ring   │
 \      │      /
  \     │     /
   S4 ──┤── S2
        │
       180°

Dados são mapeados no anel pelo hash da chave.
Cada dado pertence ao próximo servidor no sentido horário.

Adicionar S5 entre S2 e S3:
  - Apenas dados entre S2 e S5 são redistribuídos
  - S1, S3, S4 não são afetados
```

**Virtual Nodes (vnodes):**

Na prática, cada servidor físico tem múltiplos pontos no anel (virtual nodes) para garantir distribuição uniforme:

```php
class ConsistentHash
{
    private array $ring = [];
    private int $replicas;

    public function __construct(int $replicas = 150)
    {
        $this->replicas = $replicas;
    }

    public function addNode(string $node): void
    {
        for ($i = 0; $i < $this->replicas; $i++) {
            $hash = crc32("{$node}:{$i}");
            $this->ring[$hash] = $node;
        }
        ksort($this->ring);
    }

    public function getNode(string $key): string
    {
        $hash = crc32($key);

        foreach ($this->ring as $nodeHash => $node) {
            if ($hash <= $nodeHash) {
                return $node;
            }
        }

        // Wrap around — retorna o primeiro nó
        return reset($this->ring);
    }

    public function removeNode(string $node): void
    {
        for ($i = 0; $i < $this->replicas; $i++) {
            $hash = crc32("{$node}:{$i}");
            unset($this->ring[$hash]);
        }
    }
}
```

### CDC — Change Data Capture

CDC captura mudanças no banco de dados (INSERT, UPDATE, DELETE) e as propaga para outros sistemas em tempo real.

```
┌──────────┐    ┌──────────┐    ┌──────────────────┐
│ PostgreSQL│───▶│ Debezium │───▶│ Kafka            │
│ (WAL)    │    │ (CDC)    │    │                  │
└──────────┘    └──────────┘    └────┬────┬────┬───┘
                                     │    │    │
                              ┌──────▼┐ ┌─▼──┐ ┌▼────────┐
                              │Elastic│ │Redis│ │Analytics │
                              │Search │ │Cache│ │(BigQuery)│
                              └───────┘ └────┘ └──────────┘
```

**Como funciona:**
1. A aplicação escreve no PostgreSQL normalmente
2. Debezium lê o WAL (Write-Ahead Log) do PostgreSQL
3. Cada mudança é publicada como evento no Kafka
4. Consumers atualizam Elasticsearch (busca), Redis (cache), BigQuery (analytics)

**Vantagens do CDC:**
- A aplicação não precisa saber sobre os consumers
- Sem dual-write (escrever no banco E no Elasticsearch)
- Consistência eventual garantida pelo log
- Novos consumers podem "replay" todo o histórico

**Exemplo de evento CDC (formato Debezium):**

```json
{
  "before": null,
  "after": {
    "id": 42,
    "customer_id": 7,
    "status": "confirmed",
    "total": 15990
  },
  "source": {
    "version": "2.5.0",
    "connector": "postgresql",
    "db": "ecommerce",
    "table": "orders",
    "txId": 12345,
    "lsn": 987654321
  },
  "op": "c",
  "ts_ms": 1706000000000
}
```

**Operações:** `c` = create, `u` = update, `d` = delete, `r` = read (snapshot)

### Referências

- Kleppmann, Martin. *Designing Data-Intensive Applications*. O'Reilly, 2017. Cap. 6 (Partitioning).
- Karger, David et al. "Consistent Hashing and Random Trees." ACM STOC, 1997.
- Debezium Documentation. https://debezium.io/documentation/ (2025).
- Stopford, Ben. *Designing Event-Driven Systems*. O'Reilly, 2018.

---

# Fase 4: Resiliência e Performance na Prática (O "Pé no Chão")

> **Objetivo:** Evoluir sua experiência prática para padrões de projeto reconhecidos mundialmente.

Teoria sem prática é filosofia. Esta fase transforma conceitos em código que sobrevive à produção.

---

## 4.1 Estratégias de Cache Avançadas

### Além do Cache Básico

A maioria dos desenvolvedores conhece cache assim:

```php
$user = Cache::remember("user:{$id}", 3600, fn() => User::find($id));
```

Isso funciona para casos simples. Mas em sistemas de alta escala, o cache se torna um componente crítico com seus próprios padrões de falha.

### Padrões de Cache

**1. Cache-Aside (Lazy Loading):**

A aplicação gerencia o cache explicitamente.

```php
class UserService
{
    public function find(int $id): ?User
    {
        // 1. Tenta o cache
        $cached = $this->cache->get("user:{$id}");
        if ($cached !== null) {
            return unserialize($cached);
        }

        // 2. Cache miss — busca no banco
        $user = $this->repository->find($id);

        // 3. Popula o cache
        if ($user) {
            $this->cache->set("user:{$id}", serialize($user), ttl: 3600);
        }

        return $user;
    }
}
```

- Vantagem: Só cacheia dados que são realmente acessados
- Desvantagem: Primeiro acesso sempre é lento (cache miss)

**2. Read-Through:**

O cache é responsável por buscar o dado quando há miss.

```php
// O cache "sabe" como buscar o dado
class ReadThroughCache
{
    public function __construct(
        private readonly CacheInterface $cache,
        private readonly callable $loader,
    ) {}

    public function get(string $key): mixed
    {
        $value = $this->cache->get($key);

        if ($value === null) {
            $value = ($this->loader)($key);
            $this->cache->set($key, $value, ttl: 3600);
        }

        return $value;
    }
}

// Uso
$userCache = new ReadThroughCache(
    cache: $redis,
    loader: fn(string $key) => $this->repository->find(
        (int) str_replace('user:', '', $key)
    ),
);
```

- Vantagem: Lógica de cache centralizada, aplicação simplificada
- Desvantagem: Acoplamento entre cache e data source

**3. Write-Through:**

Toda escrita passa pelo cache antes de ir ao banco.

```php
class WriteThroughUserRepository
{
    public function save(User $user): void
    {
        // 1. Escreve no cache
        $this->cache->set("user:{$user->id}", serialize($user), ttl: 3600);

        // 2. Escreve no banco
        $this->dbRepository->save($user);
    }
}
```

- Vantagem: Cache sempre atualizado
- Desvantagem: Latência de escrita aumenta (duas operações)

**4. Write-Behind (Write-Back):**

Escreve no cache imediatamente, e o banco é atualizado de forma assíncrona.

```php
class WriteBehindUserRepository
{
    public function save(User $user): void
    {
        // 1. Escreve no cache (rápido)
        $this->cache->set("user:{$user->id}", serialize($user));

        // 2. Enfileira a escrita no banco (assíncrono)
        $this->queue->push(new PersistUserJob($user));
    }
}
```

- Vantagem: Escrita ultra-rápida
- Desvantagem: Risco de perda de dados se o cache falhar antes da persistência

### Cache Stampede (Thundering Herd)

**O problema:** Quando uma chave popular expira, centenas de requests simultâneas tentam recalcular o valor ao mesmo tempo, sobrecarregando o banco.

```
TTL expira para "homepage_feed"
  → 500 requests simultâneas
  → 500 queries idênticas ao banco
  → Banco sobrecarregado
  → Timeout em cascata
```

**Solução 1 — Locking (Mutex):**

```php
class StampedeProtectedCache
{
    public function get(string $key, callable $loader, int $ttl = 3600): mixed
    {
        $value = $this->cache->get($key);

        if ($value !== null) {
            return $value;
        }

        // Tenta adquirir lock
        $lockKey = "lock:{$key}";
        $acquired = $this->cache->set($lockKey, '1', ttl: 30, nx: true);

        if ($acquired) {
            try {
                // Apenas este processo recalcula
                $value = $loader();
                $this->cache->set($key, $value, ttl: $ttl);
                return $value;
            } finally {
                $this->cache->delete($lockKey);
            }
        }

        // Outros processos esperam e tentam novamente
        usleep(50_000); // 50ms
        return $this->get($key, $loader, $ttl);
    }
}
```

**Solução 2 — Probabilistic Early Expiration (PER):**

Cada request tem uma probabilidade crescente de recalcular o cache antes do TTL expirar.

```php
class ProbabilisticCache
{
    public function get(string $key, callable $loader, int $ttl = 3600): mixed
    {
        $data = $this->cache->get($key);

        if ($data !== null) {
            $remaining = $this->cache->ttl($key);
            $beta = 1.0; // Fator de agressividade

            // Probabilidade de recalcular aumenta conforme TTL diminui
            $shouldRecompute = $remaining - $beta * log(random_int(1, 100) / 100) <= 0;

            if (!$shouldRecompute) {
                return $data;
            }
        }

        $value = $loader();
        $this->cache->set($key, $value, ttl: $ttl);
        return $value;
    }
}
```

### Atomic Invalidation

Quando múltiplas chaves de cache dependem do mesmo dado, invalidar uma por uma cria janelas de inconsistência.

**Solução — Cache Tags:**

```php
// Redis com tags (usando sets)
class TaggedCache
{
    public function set(string $key, mixed $value, array $tags, int $ttl): void
    {
        $this->cache->set($key, $value, ttl: $ttl);

        foreach ($tags as $tag) {
            $this->cache->sAdd("tag:{$tag}", $key);
        }
    }

    public function invalidateTag(string $tag): void
    {
        $keys = $this->cache->sMembers("tag:{$tag}");

        if (!empty($keys)) {
            $this->cache->del(...$keys);
            $this->cache->del("tag:{$tag}");
        }
    }
}

// Uso
$cache->set('user:42:profile', $profile, tags: ['user:42'], ttl: 3600);
$cache->set('user:42:orders', $orders, tags: ['user:42'], ttl: 3600);
$cache->set('user:42:preferences', $prefs, tags: ['user:42'], ttl: 3600);

// Invalida TUDO do user 42 atomicamente
$cache->invalidateTag('user:42');
```

### Referências

- Vattani, Andrea; Chakrabarti, Deepayan; Gurevich, Maxim. "Optimal Probabilistic Cache Stampede Prevention." VLDB, 2015.
- Redis Documentation. "Caching Patterns." https://redis.io/docs/manual/patterns/ (2025).
- Xu, Alex. *System Design Interview*. 2ª ed. Cap. 6 (Design a Key-Value Store).

---

## 4.2 Padrões de Resiliência

### Circuit Breaker

Inspirado em disjuntores elétricos: quando um serviço externo falha repetidamente, o circuit breaker "abre" e para de enviar requisições, evitando cascata de falhas.

**Estados:**

```
     ┌──────────┐
     │  CLOSED  │ ← Estado normal, requisições passam
     │          │
     └────┬─────┘
          │ Falhas > threshold
     ┌────▼─────┐
     │   OPEN   │ ← Requisições rejeitadas imediatamente
     │          │   (fail fast, sem esperar timeout)
     └────┬─────┘
          │ Após timeout
     ┌────▼─────┐
     │HALF-OPEN │ ← Permite UMA requisição de teste
     │          │
     └────┬─────┘
          │
    ┌─────┴─────┐
    │           │
  Sucesso    Falha
    │           │
    ▼           ▼
  CLOSED      OPEN
```

**Implementação:**

```php
class CircuitBreaker
{
    private CircuitState $state = CircuitState::CLOSED;
    private int $failureCount = 0;
    private ?float $openedAt = null;

    public function __construct(
        private readonly int $failureThreshold = 5,
        private readonly float $recoveryTimeout = 30.0, // segundos
    ) {}

    public function call(callable $operation, callable $fallback = null): mixed
    {
        if ($this->state === CircuitState::OPEN) {
            if ($this->shouldAttemptRecovery()) {
                $this->state = CircuitState::HALF_OPEN;
            } else {
                return $fallback ? $fallback() : throw new CircuitOpenException();
            }
        }

        try {
            $result = $operation();
            $this->onSuccess();
            return $result;
        } catch (\Throwable $e) {
            $this->onFailure();
            if ($fallback) {
                return $fallback();
            }
            throw $e;
        }
    }

    private function onSuccess(): void
    {
        $this->failureCount = 0;
        $this->state = CircuitState::CLOSED;
    }

    private function onFailure(): void
    {
        $this->failureCount++;

        if ($this->failureCount >= $this->failureThreshold) {
            $this->state = CircuitState::OPEN;
            $this->openedAt = microtime(true);
        }
    }

    private function shouldAttemptRecovery(): bool
    {
        return (microtime(true) - $this->openedAt) >= $this->recoveryTimeout;
    }
}

enum CircuitState
{
    case CLOSED;
    case OPEN;
    case HALF_OPEN;
}
```

**Uso:**

```php
$paymentCircuit = new CircuitBreaker(failureThreshold: 3, recoveryTimeout: 60);

$result = $paymentCircuit->call(
    operation: fn() => $this->stripeClient->charge($amount),
    fallback: fn() => $this->mercadoPagoClient->charge($amount), // Fallback!
);
```

### Rate Limiter

Controla a taxa de requisições para proteger o sistema de abuso ou sobrecarga.

**Algoritmos principais:**

**1. Token Bucket:**

```php
class TokenBucketRateLimiter
{
    public function __construct(
        private readonly CacheInterface $cache,
        private readonly int $maxTokens,      // Capacidade do bucket
        private readonly float $refillRate,    // Tokens por segundo
    ) {}

    public function attempt(string $key): bool
    {
        $now = microtime(true);
        $bucket = $this->cache->get("bucket:{$key}");

        if (!$bucket) {
            $bucket = ['tokens' => $this->maxTokens, 'last_refill' => $now];
        }

        // Recalcula tokens baseado no tempo passado
        $elapsed = $now - $bucket['last_refill'];
        $bucket['tokens'] = min(
            $this->maxTokens,
            $bucket['tokens'] + ($elapsed * $this->refillRate)
        );
        $bucket['last_refill'] = $now;

        if ($bucket['tokens'] >= 1) {
            $bucket['tokens'] -= 1;
            $this->cache->set("bucket:{$key}", $bucket, ttl: 3600);
            return true; // Permitido
        }

        $this->cache->set("bucket:{$key}", $bucket, ttl: 3600);
        return false; // Rate limited
    }
}
```

**2. Sliding Window Counter (mais preciso, menos memória):**

```php
class SlidingWindowRateLimiter
{
    public function __construct(
        private readonly CacheInterface $cache,
        private readonly int $maxRequests,
        private readonly int $windowSeconds,
    ) {}

    public function attempt(string $key): bool
    {
        $now = time();
        $currentWindow = $now - ($now % $this->windowSeconds);
        $previousWindow = $currentWindow - $this->windowSeconds;

        $currentCount = (int) $this->cache->get("rate:{$key}:{$currentWindow}") ?: 0;
        $previousCount = (int) $this->cache->get("rate:{$key}:{$previousWindow}") ?: 0;

        // Peso proporcional da janela anterior
        $positionInWindow = ($now - $currentWindow) / $this->windowSeconds;
        $estimatedCount = $previousCount * (1 - $positionInWindow) + $currentCount;

        if ($estimatedCount >= $this->maxRequests) {
            return false;
        }

        $this->cache->incr("rate:{$key}:{$currentWindow}");
        $this->cache->expire("rate:{$key}:{$currentWindow}", $this->windowSeconds * 2);

        return true;
    }
}
```

### Dead Letter Queue (DLQ)

Quando uma mensagem falha repetidamente no processamento, ela é movida para uma DLQ em vez de ser descartada ou bloquear a fila.

```
┌──────────┐     ┌──────────┐     ┌──────────┐
│ Producer │────▶│  Queue   │────▶│ Consumer │
└──────────┘     └──────────┘     └────┬─────┘
                                       │
                                  Falha 3x?
                                       │
                                  ┌────▼─────┐
                                  │   DLQ    │
                                  │          │
                                  │ Análise  │
                                  │ manual   │
                                  │ ou retry │
                                  │ posterior│
                                  └──────────┘
```

```php
class ResilientQueueConsumer
{
    private const MAX_RETRIES = 3;

    public function process(Message $message): void
    {
        $retries = $message->header('x-retry-count', 0);

        try {
            $this->handler->handle($message);
            $message->ack();
        } catch (\Throwable $e) {
            if ($retries >= self::MAX_RETRIES) {
                // Move para DLQ
                $this->dlqPublisher->publish($message->withHeaders([
                    'x-original-queue' => $message->queue(),
                    'x-failure-reason' => $e->getMessage(),
                    'x-failed-at' => (new \DateTimeImmutable())->format('c'),
                ]));
                $message->ack(); // Remove da fila original
                $this->logger->error('Message moved to DLQ', [
                    'message_id' => $message->id(),
                    'error' => $e->getMessage(),
                ]);
            } else {
                // Retry com backoff exponencial
                $delay = (int) (1000 * pow(2, $retries)); // 1s, 2s, 4s
                $message->nack(requeue: true, delay: $delay);
            }
        }
    }
}
```

### Referências

- Nygard, Michael T. *Release It!* 2ª ed. Pragmatic Bookshelf, 2018.
- Microsoft. "Resilience Patterns." Azure Architecture Center, 2024.
- Richardson, Chris. *Microservices Patterns*. Manning, 2018. Cap. 3.

---

## 4.3 Mensageria e Eventos

### Por que Desacoplar com Mensagens

Comunicação síncrona (HTTP direto) cria acoplamento temporal: se o serviço B está fora do ar, o serviço A falha.

```
Síncrono (acoplado):
  A ──HTTP──▶ B ──HTTP──▶ C
  Se C cai, B falha, A falha. Cascata.

Assíncrono (desacoplado):
  A ──msg──▶ Queue ──msg──▶ B ──msg──▶ Queue ──msg──▶ C
  Se C cai, mensagens acumulam na queue. Quando C volta, processa tudo.
```

### Message Queue vs Pub/Sub

| Aspecto | Message Queue | Pub/Sub |
|---------|--------------|---------|
| Modelo | Point-to-point | Broadcast |
| Consumers | Um consumer por mensagem | Múltiplos subscribers |
| Exemplo | Processar pagamento | Notificar múltiplos serviços |
| Ferramentas | RabbitMQ, SQS | Kafka, SNS, Redis Pub/Sub |
| Garantia | At-least-once delivery | Depende da implementação |

### RabbitMQ — Message Queue

```php
// Producer
use PhpAmqpLib\Connection\AMQPStreamConnection;
use PhpAmqpLib\Message\AMQPMessage;

$connection = new AMQPStreamConnection('localhost', 5672, 'guest', 'guest');
$channel = $connection->channel();

$channel->queue_declare('order_processing', durable: true);

$message = new AMQPMessage(
    json_encode([
        'order_id' => 42,
        'action' => 'process_payment',
        'amount' => 15990,
    ]),
    [
        'delivery_mode' => AMQPMessage::DELIVERY_MODE_PERSISTENT,
        'content_type' => 'application/json',
    ]
);

$channel->basic_publish($message, '', 'order_processing');

// Consumer
$channel->basic_qos(prefetch_count: 10); // Processa 10 por vez

$channel->basic_consume(
    'order_processing',
    callback: function (AMQPMessage $msg) {
        $data = json_decode($msg->body, true);

        try {
            processPayment($data['order_id'], $data['amount']);
            $msg->ack();
        } catch (\Throwable $e) {
            $msg->nack(requeue: true);
        }
    }
);

$channel->consume(); // Loop de consumo
```

### Kafka — Event Streaming

Kafka não é apenas uma fila — é um log distribuído. Mensagens são persistidas e podem ser relidas.

```php
// Producer (usando rdkafka)
$producer = new \RdKafka\Producer($conf);
$topic = $producer->newTopic('order-events');

$topic->produce(
    partition: RD_KAFKA_PARTITION_UA,
    payload: json_encode([
        'event_type' => 'order.confirmed',
        'order_id' => 42,
        'timestamp' => time(),
        'data' => [
            'customer_id' => 7,
            'total' => 15990,
        ],
    ]),
    key: 'order-42', // Garante ordenação por pedido
);

$producer->flush(10000);

// Consumer
$consumer = new \RdKafka\KafkaConsumer($conf);
$consumer->subscribe(['order-events']);

while (true) {
    $message = $consumer->consume(1000); // timeout 1s

    if ($message->err === RD_KAFKA_RESP_ERR_NO_ERROR) {
        $event = json_decode($message->payload, true);

        match ($event['event_type']) {
            'order.confirmed' => $this->handleOrderConfirmed($event),
            'order.shipped' => $this->handleOrderShipped($event),
            'order.cancelled' => $this->handleOrderCancelled($event),
        };

        $consumer->commit($message);
    }
}
```

### Padrões de Mensageria

**1. Outbox Pattern — Garantia de publicação:**

```php
// Problema: escrever no banco E publicar evento não é atômico
// Se o banco salva mas o Kafka falha, o evento se perde.

// Solução: Outbox Pattern
DB::transaction(function () use ($order) {
    // 1. Salva o pedido
    $order->save();

    // 2. Salva o evento na tabela outbox (mesma transação!)
    DB::table('outbox')->insert([
        'aggregate_type' => 'Order',
        'aggregate_id' => $order->id,
        'event_type' => 'order.confirmed',
        'payload' => json_encode($order->toArray()),
        'created_at' => now(),
        'published' => false,
    ]);
});

// Um processo separado (CDC ou poller) lê a outbox e publica no Kafka
```

**2. Saga Pattern — Transações distribuídas:**

```
Pedido confirmado
  → Reservar estoque (Serviço de Estoque)
    → Processar pagamento (Serviço de Pagamento)
      → Agendar envio (Serviço de Logística)

Se o pagamento falha:
  → Compensação: liberar estoque reservado
  → Compensação: cancelar pedido
```

### Referências

- Richardson, Chris. *Microservices Patterns*. Manning, 2018. Cap. 4 (Sagas).
- Kleppmann, Martin. *Designing Data-Intensive Applications*. O'Reilly, 2017. Cap. 11.
- RabbitMQ Documentation. https://www.rabbitmq.com/docs (2025).
- Apache Kafka Documentation. https://kafka.apache.org/documentation/ (2025).

---

## 4.4 Segurança Stateless: JWT, OAuth e TLS

### JWT — JSON Web Tokens

JWT é um padrão (RFC 7519) para transmitir claims de forma segura entre partes. É a base da autenticação stateless em APIs.

**Estrutura:**

```
Header.Payload.Signature

eyJhbGciOiJSUzI1NiJ9.eyJzdWIiOiI0MiIsInJvbGUiOiJhZG1pbiJ9.signature

Header (Base64):
{
  "alg": "RS256",    // Algoritmo de assinatura
  "typ": "JWT"
}

Payload (Base64):
{
  "sub": "42",       // Subject (user ID)
  "role": "admin",   // Custom claim
  "iat": 1706000000, // Issued at
  "exp": 1706003600, // Expiration (1h)
  "iss": "api.example.com"  // Issuer
}

Signature:
  RS256(base64(header) + "." + base64(payload), private_key)
```

**Implementação em PHP:**

```php
use Firebase\JWT\JWT;
use Firebase\JWT\Key;

class JwtService
{
    public function __construct(
        private readonly string $privateKey,
        private readonly string $publicKey,
        private readonly string $issuer,
    ) {}

    public function generate(User $user): string
    {
        $now = time();

        return JWT::encode([
            'sub' => (string) $user->id,
            'role' => $user->role->value,
            'iat' => $now,
            'exp' => $now + 3600,      // 1 hora
            'iss' => $this->issuer,
            'jti' => bin2hex(random_bytes(16)), // ID único do token
        ], $this->privateKey, 'RS256');
    }

    public function validate(string $token): object
    {
        try {
            return JWT::decode($token, new Key($this->publicKey, 'RS256'));
        } catch (\Firebase\JWT\ExpiredException $e) {
            throw new AuthenticationException('Token expirado');
        } catch (\Exception $e) {
            throw new AuthenticationException('Token inválido');
        }
    }
}
```

**Boas práticas de JWT:**
- Use RS256 (assimétrico) em vez de HS256 (simétrico) — permite que qualquer serviço valide sem ter a chave de assinatura
- Mantenha o payload pequeno — JWT vai em cada request
- Implemente refresh tokens para renovação sem re-login
- Nunca armazene dados sensíveis no payload (é Base64, não criptografado)
- Use `jti` (JWT ID) para permitir revogação

### OAuth 2.0 — Autorização Delegada

OAuth 2.0 é um framework de autorização que permite que aplicações de terceiros acessem recursos em nome do usuário.

**Fluxo Authorization Code (o mais seguro para web):**

```
┌──────┐                              ┌──────────────┐
│ User │                              │ Auth Server  │
│      │                              │ (Keycloak,   │
└──┬───┘                              │  Auth0, etc) │
   │                                  └──────┬───────┘
   │  1. Clica "Login com Google"            │
   │──────────────────────────────────────▶  │
   │                                         │
   │  2. Redireciona para tela de consent    │
   │◀──────────────────────────────────────  │
   │                                         │
   │  3. Usuário autoriza                    │
   │──────────────────────────────────────▶  │
   │                                         │
   │  4. Redirect com authorization_code     │
   │◀──────────────────────────────────────  │
   │                                         │
   │         ┌──────────┐                    │
   │         │ Your API │                    │
   │         └────┬─────┘                    │
   │              │                          │
   │              │ 5. Troca code por token  │
   │              │  (server-to-server)      │
   │              │─────────────────────────▶│
   │              │                          │
   │              │ 6. Recebe access_token   │
   │              │◀─────────────────────────│
   │              │                          │
   │  7. Responde com sessão autenticada     │
   │◀─────────────│                          │
```

**PKCE (Proof Key for Code Exchange):**

Extensão obrigatória para SPAs e mobile apps que previne interceptação do authorization code:

```php
// 1. Gera code_verifier (random string)
$codeVerifier = bin2hex(random_bytes(32));

// 2. Gera code_challenge (hash do verifier)
$codeChallenge = rtrim(strtr(
    base64_encode(hash('sha256', $codeVerifier, true)),
    '+/', '-_'
), '=');

// 3. Envia code_challenge na requisição de autorização
// 4. Envia code_verifier na troca do code por token
// O auth server verifica que hash(code_verifier) === code_challenge
```

### TLS Termination

TLS (Transport Layer Security) criptografa a comunicação entre cliente e servidor. Em arquiteturas modernas, a terminação do TLS acontece no load balancer ou reverse proxy, não na aplicação.

```
┌────────┐  HTTPS  ┌───────────┐  HTTP  ┌─────────┐
│ Client │────────▶│ Nginx/ALB │───────▶│ PHP App │
│        │  (TLS)  │ (termina  │(plain) │ (não    │
│        │         │  TLS aqui)│        │ precisa │
│        │         │           │        │ de TLS) │
└────────┘         └───────────┘        └─────────┘
```

**Vantagens da terminação no proxy:**
- Certificados gerenciados em um único lugar
- Offload de CPU (TLS handshake é caro)
- Aplicação PHP não precisa lidar com certificados
- Facilita auto-renewal (Let's Encrypt, ACM)

**Configuração Nginx:**

```nginx
server {
    listen 443 ssl http2;
    server_name api.example.com;

    ssl_certificate /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;

    # Configurações de segurança
    ssl_protocols TLSv1.3;
    ssl_prefer_server_ciphers off;
    add_header Strict-Transport-Security "max-age=63072000" always;

    location / {
        proxy_pass http://php-app:8080;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### Referências

- Jones, Michael B. et al. "JSON Web Token (JWT)." RFC 7519, IETF, 2015.
- Hardt, Dick. "The OAuth 2.0 Authorization Framework." RFC 6749, IETF, 2012.
- Sakimura, Nat et al. "Proof Key for Code Exchange (PKCE)." RFC 7636, IETF, 2015.
- Mozilla. "Server Side TLS." https://wiki.mozilla.org/Security/Server_Side_TLS (2025).

---

# Fase 5: Governança, Liderança e Negócio (O Sênior que Decide)

> **Objetivo:** O degrau final para a confiança total é saber comunicar o valor técnico como valor financeiro.

Código excelente que ninguém entende, que não gera valor mensurável, ou que não eleva o time ao redor, é código desperdiçado. O sênior estratégico opera na interseção entre tecnologia, pessoas e negócio.

---

## 5.1 Gestão de Dívida Técnica

### O que é Dívida Técnica (de verdade)

Ward Cunningham cunhou o termo em 1992 como uma metáfora financeira: assim como dívida financeira, dívida técnica tem um principal (o atalho tomado) e juros (o custo contínuo de manter código subótimo).

**Tipos de dívida técnica:**

```
                    Deliberada          Inadvertida
                 ┌───────────────┬───────────────────┐
  Prudente       │ "Sabemos que  │ "Agora que         │
                 │ isso não é    │ entregamos,        │
                 │ ideal, mas    │ percebemos como    │
                 │ precisamos    │ deveria ter sido   │
                 │ entregar"     │ feito"             │
                 ├───────────────┼───────────────────┤
  Imprudente     │ "Não temos    │ "O que é           │
                 │ tempo para    │ arquitetura        │
                 │ design"       │ hexagonal?"        │
                 │               │                    │
                 └───────────────┴───────────────────┘

Fonte: Martin Fowler, "Technical Debt Quadrant" (2009)
```

**Apenas a dívida prudente e deliberada é aceitável.** As outras são negligência.

### Calculando os Juros Técnicos

Para convencer stakeholders, traduza dívida técnica em números:

**Fórmula dos Juros Técnicos:**

```
Juros = (Tempo_extra_por_feature × Features_por_sprint × Custo_hora_dev)

Exemplo:
- Cada feature leva 2 dias extras por causa de código legado
- Time entrega 5 features por sprint (2 semanas)
- Custo médio do dev: R$ 100/hora

Juros por sprint: 2 dias × 5 features × 8 horas × R$ 100 = R$ 8.000/sprint
Juros por ano: R$ 8.000 × 26 sprints = R$ 208.000/ano

"Estamos pagando R$ 208 mil por ano em juros técnicos.
Refatorar o módulo X custa R$ 50 mil (2 sprints de 1 dev).
ROI: 4x no primeiro ano."
```

### Backlog Estratégico de Dívida

Trate dívida técnica como um backlog priorizado:

```
┌─────────────────────────────────────────────────────┐
│              Backlog de Dívida Técnica               │
├──────┬──────────────────┬────────┬─────────┬────────┤
│ Prio │ Item             │ Juros  │ Custo   │ ROI    │
│      │                  │ /mês   │ fix     │        │
├──────┼──────────────────┼────────┼─────────┼────────┤
│ P0   │ Monolito de      │ R$ 20k │ R$ 80k  │ 3 meses│
│      │ pagamentos       │        │         │        │
├──────┼──────────────────┼────────┼─────────┼────────┤
│ P1   │ Testes ausentes  │ R$ 8k  │ R$ 30k  │ 4 meses│
│      │ no checkout      │        │         │        │
├──────┼──────────────────┼────────┼─────────┼────────┤
│ P2   │ PHP 7.4 → 8.3    │ R$ 5k  │ R$ 40k  │ 8 meses│
│      │ migration        │        │         │        │
├──────┼──────────────────┼────────┼─────────┼────────┤
│ P3   │ CSS legado       │ R$ 2k  │ R$ 15k  │ 8 meses│
│      │                  │        │         │        │
└──────┴──────────────────┴────────┴─────────┴────────┘
```

**Regra prática:** Aloque 15-20% da capacidade do time para redução de dívida técnica. Isso não é "tempo perdido" — é investimento com retorno mensurável.

### Comunicando para Stakeholders

Nunca diga: "Precisamos refatorar porque o código está feio."

Diga: "O módulo de pagamentos está nos custando R$ 20 mil por mês em produtividade perdida. Com um investimento de R$ 80 mil (1 sprint de 2 devs), eliminamos esse custo e reduzimos o time-to-market de novas features de pagamento de 3 semanas para 1 semana."

**Framework para a conversa:**
1. **Impacto no negócio:** "Estamos perdendo X por mês"
2. **Risco:** "Se não agirmos, o risco de incidente é Y"
3. **Investimento:** "Custa Z para resolver"
4. **Retorno:** "Recuperamos o investimento em N meses"
5. **Alternativa:** "Se não fizermos, o custo acumulado em 1 ano é W"

### Referências

- Cunningham, Ward. "The WyCash Portfolio Management System." OOPSLA, 1992.
- Fowler, Martin. "Technical Debt Quadrant." https://martinfowler.com/bliki/TechnicalDebtQuadrant.html (2009).
- Tornhill, Adam. *Software Design X-Rays*. Pragmatic Bookshelf, 2018.

---

## 5.2 Code Review como Mentoria

### A Mudança de Mindset

```
Code Review tradicional:          Code Review como mentoria:
"Isso está errado"         →      "O que acontece se X for null aqui?"
"Use injeção de dependência" →    "Como poderíamos testar isso isoladamente?"
"Refatore isso"            →      "Que padrão você conhece que resolve esse tipo de problema?"
```

O objetivo não é encontrar bugs (para isso existem testes e linters). O objetivo é **elevar o nível do time**.

### Perguntas Socráticas para Code Review

Em vez de dar a resposta, faça perguntas que levem o autor a descobrir a solução:

**Sobre Design:**
- "Se precisássemos trocar o banco de dados amanhã, o que mudaria nesse código?"
- "Quantas responsabilidades essa classe tem? Consegue listar?"
- "Se um novo dev entrasse no time, quanto tempo levaria para entender esse método?"

**Sobre Performance:**
- "Qual é a complexidade desse loop? O que acontece com 100 mil registros?"
- "Essa query é executada quantas vezes por request? Podemos cachear?"
- "O que acontece se o serviço externo demorar 30 segundos para responder?"

**Sobre Resiliência:**
- "O que acontece se essa chamada HTTP falhar?"
- "Se o Redis estiver fora do ar, o sistema continua funcionando?"
- "Existe algum cenário onde esse dado pode ficar inconsistente?"

**Sobre Testabilidade:**
- "Como você testaria esse método sem subir o banco de dados?"
- "Que cenários de borda deveríamos cobrir com testes?"
- "Se esse teste falhar, a mensagem de erro ajuda a diagnosticar o problema?"

### Estrutura de um Code Review Eficaz

**1. Comece pelo positivo:**
"Gostei de como você isolou a lógica de cálculo de frete. Ficou bem testável."

**2. Categorize os comentários:**
- 🔴 **Blocker:** Precisa ser corrigido antes do merge (bug, segurança, perda de dados)
- 🟡 **Sugestão:** Melhoria recomendada, mas não bloqueia
- 🟢 **Nit:** Estilo, preferência pessoal, pode ignorar
- 💡 **Aprendizado:** Compartilhamento de conhecimento, não requer mudança

**3. Seja específico:**

```
❌ "Esse código pode ser melhorado"

✅ "Esse loop faz N+1 queries ao banco. Com 100 pedidos, são 101 queries.
    Considere usar eager loading:
    Order::with('items')->where('status', 'pending')->get()
    Isso reduz para 2 queries independente do número de pedidos."
```

**4. Ofereça alternativas, não ordens:**

```
❌ "Mude para usar o padrão Strategy"

✅ "Uma alternativa aqui seria o padrão Strategy — cada tipo de desconto
    seria uma classe separada. Isso facilitaria adicionar novos tipos
    sem modificar esse switch. O que acha? Posso ajudar se quiser explorar."
```

### Métricas de Saúde do Code Review

| Métrica | Alvo saudável | Sinal de problema |
|---------|--------------|-------------------|
| Tempo até primeiro review | < 4 horas | > 24 horas |
| Tempo até merge | < 24 horas | > 3 dias |
| Tamanho do PR | < 400 linhas | > 1000 linhas |
| Comentários por PR | 2-5 | 0 (rubber stamp) ou > 20 (conflito) |
| Taxa de aprovação na 1ª review | 60-70% | > 95% (sem rigor) ou < 30% (muito rígido) |

### Referências

- Sadowski, Caitlin; Söderberg, Emma. *Rethinking Productivity in Software Engineering*. Apress, 2019.
- Google Engineering Practices. "How to do a code review." https://google.github.io/eng-practices/review/ (2024).
- Winters, Titus; Manshreck, Tom; Wright, Hyrum. *Software Engineering at Google*. O'Reilly, 2020. Cap. 9.

---

## 5.3 Soft Skills de Liderança

### Empatia Técnica

Empatia não é concordar com tudo — é entender o contexto antes de julgar.

**Na prática:**

```
Situação: Dev junior fez um PR com código procedural em vez de OOP.

Sem empatia:
  "Isso não segue nossos padrões. Refatore tudo."

Com empatia:
  "Entendo que esse módulo é complexo. Vi que você usou uma abordagem
   procedural — funciona, mas pode ficar difícil de manter quando
   adicionarmos mais regras. Quer que a gente faça pair programming
   para explorar uma alternativa com classes? Posso reservar 1 hora amanhã."
```

**Princípios de empatia técnica:**
1. Assuma boa intenção — ninguém escreve código ruim de propósito
2. Considere o contexto — prazo, experiência, complexidade do problema
3. Ofereça ajuda, não apenas crítica
4. Lembre-se de como era quando você estava aprendendo

### Trabalho em Equipe

**O Sênior como Multiplicador:**

Um sênior que entrega 10x sozinho mas não eleva o time é menos valioso que um sênior que entrega 3x e faz cada membro do time entregar 2x.

```
Sênior "herói":
  Produção pessoal: 10x
  Time (5 devs): 5x (cada um 1x, sem mentoria)
  Total: 15x

Sênior multiplicador:
  Produção pessoal: 3x
  Time (5 devs): 10x (cada um 2x, com mentoria)
  Total: 13x → e crescendo, porque o time continua evoluindo
```

**Práticas de multiplicação:**
- **Pair programming semanal:** 2 horas com cada dev do time, rotativo
- **Tech talks internas:** 30 minutos quinzenais sobre um tema que você domina
- **Documentação de decisões:** ADRs (Architecture Decision Records) para que o time entenda o "porquê"
- **Delegação progressiva:** Comece delegando tarefas simples, aumente a complexidade gradualmente

### Traduzindo Técnico para Negócio

**Vocabulário de tradução:**

| Termo técnico | Tradução para negócio |
|--------------|----------------------|
| Refatoração | Redução de custo operacional |
| Dívida técnica | Juros sobre investimento passado |
| Testes automatizados | Seguro contra defeitos |
| CI/CD | Velocidade de entrega |
| Monitoramento | Detecção precoce de problemas |
| Microserviços | Independência de equipes |
| Cache | Redução de custo de infraestrutura |
| Escalabilidade | Capacidade de crescer sem reescrever |

**Exemplo de comunicação com C-level:**

```
❌ "Precisamos migrar para microserviços porque o monolito não escala
    e o acoplamento está causando regressões nos deploys."

✅ "Hoje, cada nova feature leva 3 semanas para chegar ao cliente
    porque todas as equipes dependem do mesmo deploy. Com a separação
    que proponho, cada equipe pode entregar independentemente,
    reduzindo o time-to-market para 1 semana. Isso significa que
    podemos responder 3x mais rápido às demandas do mercado."
```

### Referências

- Fournier, Camille. *The Manager's Path*. O'Reilly, 2017.
- Larson, Will. *Staff Engineer: Leadership Beyond the Management Track*. Stripe Press, 2021.
- Reilly, Tanya. *The Staff Engineer's Path*. O'Reilly, 2022.

---

## 5.4 Cultura de Automação: CI/CD, Segurança e Telemetria

### CI/CD — O Pipeline como Produto

Um pipeline de CI/CD bem construído é tão importante quanto o código que ele entrega.

**Pipeline moderno para PHP (GitHub Actions):**

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.5'
          extensions: mbstring, pdo_pgsql, redis
          coverage: xdebug

      - name: Install dependencies
        run: composer install --no-interaction --prefer-dist

      - name: Code Style (PHP CS Fixer)
        run: vendor/bin/php-cs-fixer fix --dry-run --diff

      - name: Static Analysis (PHPStan level 9)
        run: vendor/bin/phpstan analyse --level=9

      - name: Architecture Tests (Deptrac)
        run: vendor/bin/deptrac analyse

      - name: Unit Tests
        run: vendor/bin/phpunit --testsuite=unit --coverage-clover=coverage.xml

      - name: Integration Tests
        run: vendor/bin/phpunit --testsuite=integration

      - name: Mutation Testing (Infection)
        run: vendor/bin/infection --min-msi=80 --min-covered-msi=90

  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Dependency Audit
        run: composer audit

      - name: SAST (Semgrep)
        uses: returntocorp/semgrep-action@v1
        with:
          config: >-
            p/php
            p/owasp-top-ten
            p/security-audit

      - name: Secret Scanning
        uses: trufflesecurity/trufflehog@main
        with:
          extra_args: --only-verified

      - name: Container Scanning (Trivy)
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: 'app:latest'
          severity: 'CRITICAL,HIGH'

  deploy:
    needs: [quality, security]
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to Production
        run: |
          # Blue-green deployment
          ./scripts/deploy.sh production
```

### Auditorias de Segurança Automatizadas

**Camadas de segurança no pipeline:**

```
┌─────────────────────────────────────────────┐
│              Pipeline de Segurança           │
├─────────────────────────────────────────────┤
│                                             │
│  1. SAST (Static Application Security Test) │
│     → Semgrep, PHPStan Security Rules       │
│     → Detecta SQL injection, XSS, etc.      │
│                                             │
│  2. SCA (Software Composition Analysis)     │
│     → composer audit, Snyk                  │
│     → Detecta vulnerabilidades em deps      │
│                                             │
│  3. Secret Scanning                         │
│     → TruffleHog, GitLeaks                  │
│     → Detecta chaves e senhas no código     │
│                                             │
│  4. Container Scanning                      │
│     → Trivy, Grype                          │
│     → Detecta CVEs na imagem Docker         │
│                                             │
│  5. DAST (Dynamic Application Security Test)│
│     → OWASP ZAP (em staging)               │
│     → Testa a aplicação rodando             │
│                                             │
└─────────────────────────────────────────────┘
```

### Telemetria — Observabilidade como Cultura

Os três pilares da observabilidade:

**1. Logs (O que aconteceu):**

```php
// Structured logging — JSON, não texto livre
$this->logger->info('order.confirmed', [
    'order_id' => $order->id,
    'customer_id' => $order->customerId,
    'total' => $order->total()->amount(),
    'items_count' => count($order->items()),
    'duration_ms' => $stopwatch->elapsed(),
    'trace_id' => $request->header('X-Trace-Id'),
]);
```

**2. Métricas (Como está o sistema):**

```php
// Prometheus metrics via PHP
use Prometheus\CollectorRegistry;

$registry = CollectorRegistry::getDefault();

// Counter — eventos que só crescem
$ordersCounter = $registry->getOrRegisterCounter(
    'app', 'orders_total', 'Total de pedidos', ['status']
);
$ordersCounter->incBy(1, ['confirmed']);

// Histogram — distribuição de valores
$latencyHistogram = $registry->getOrRegisterHistogram(
    'app', 'request_duration_seconds', 'Latência das requests',
    ['endpoint'], [0.01, 0.05, 0.1, 0.25, 0.5, 1.0, 2.5, 5.0]
);
$latencyHistogram->observe($duration, ['/api/orders']);

// Gauge — valor que sobe e desce
$activeConnections = $registry->getOrRegisterGauge(
    'app', 'db_connections_active', 'Conexões ativas com o banco'
);
$activeConnections->set($pool->activeCount());
```

**3. Traces (Como fluiu a requisição):**

```php
// OpenTelemetry — distributed tracing
use OpenTelemetry\API\Trace\TracerInterface;

class OrderService
{
    public function __construct(
        private readonly TracerInterface $tracer,
    ) {}

    public function placeOrder(PlaceOrderCommand $command): Order
    {
        $span = $this->tracer->spanBuilder('order.place')
            ->setAttribute('order.customer_id', $command->customerId)
            ->startSpan();

        try {
            $order = $this->createOrder($command);

            $paymentSpan = $this->tracer->spanBuilder('payment.charge')
                ->startSpan();
            $this->paymentGateway->charge($order->total());
            $paymentSpan->end();

            $span->setAttribute('order.id', $order->id());
            $span->setStatus(StatusCode::STATUS_OK);

            return $order;
        } catch (\Throwable $e) {
            $span->recordException($e);
            $span->setStatus(StatusCode::STATUS_ERROR, $e->getMessage());
            throw $e;
        } finally {
            $span->end();
        }
    }
}
```

### Dashboards e Alertas

**Métricas essenciais (RED Method):**

| Métrica | O que mede | Alerta quando |
|---------|-----------|---------------|
| Rate | Requests por segundo | Queda > 50% em 5 min |
| Errors | Taxa de erros (5xx) | > 1% por 5 min |
| Duration | Latência (p50, p95, p99) | p99 > 2s por 5 min |

**SLIs, SLOs e SLAs:**

```
SLI (Service Level Indicator):
  "99.2% das requests retornaram em < 500ms no último mês"

SLO (Service Level Objective):
  "99.5% das requests devem retornar em < 500ms"

SLA (Service Level Agreement):
  "Se o SLO for violado, o cliente recebe crédito de 10%"

Error Budget:
  SLO = 99.5% → Error Budget = 0.5%
  Em 30 dias = 0.5% × 43.200 min = 216 minutos de downtime permitido
```

### Referências

- Beyer, Betsy et al. *Site Reliability Engineering*. O'Reilly, 2016.
- Majors, Charity; Fong-Jones, Liz; Miranda, George. *Observability Engineering*. O'Reilly, 2022.
- OpenTelemetry Documentation. https://opentelemetry.io/docs/ (2025).
- GitHub Actions Documentation. https://docs.github.com/en/actions (2025).

---

# Referências Gerais

## Livros Fundamentais

| Livro | Autor | Foco |
|-------|-------|------|
| *Designing Data-Intensive Applications* | Martin Kleppmann | Sistemas distribuídos, dados |
| *System Design Interview* (Vol. 1 e 2) | Alex Xu | System design prático |
| *Building Microservices* (2ª ed.) | Sam Newman | Arquitetura de microserviços |
| *Release It!* (2ª ed.) | Michael Nygard | Resiliência em produção |
| *Implementing Domain-Driven Design* | Vaughn Vernon | DDD na prática |
| *Software Engineering at Google* | Winters, Manshreck, Wright | Engenharia em escala |
| *The Staff Engineer's Path* | Tanya Reilly | Liderança técnica |
| *The Manager's Path* | Camille Fournier | Carreira em engenharia |
| *Introduction to Algorithms* (CLRS) | Cormen et al. | Algoritmos e complexidade |
| *Observability Engineering* | Majors, Fong-Jones, Miranda | Telemetria e observabilidade |

## Recursos Online

| Recurso | URL | Tipo |
|---------|-----|------|
| PHP RFC Wiki | https://wiki.php.net/rfc | RFCs do PHP |
| FrankenPHP Docs | https://frankenphp.dev/docs/ | Runtime PHP |
| MCP Specification | https://modelcontextprotocol.io/ | Protocolo IA |
| Jepsen.io | https://jepsen.io | Análise de consistência |
| Martin Fowler's Blog | https://martinfowler.com | Arquitetura |
| Google SRE Book | https://sre.google/sre-book/ | SRE |
| OpenTelemetry | https://opentelemetry.io/docs/ | Observabilidade |
| Big-O Cheat Sheet | https://www.bigocheatsheet.com/ | Complexidade |

## Comunidades e Conferências

- **PHP**: SymfonyCon, Laracon, PHP[tek], PHPConf Brasil
- **System Design**: InfoQ, QCon, GOTO Conference
- **SRE/DevOps**: SREcon, KubeCon, DevOpsDays

---

> **Nota final:** Este plano não é para ser consumido em uma semana. É um mapa de 6 a 12 meses. Cada fase constrói sobre a anterior. Comece pela Fase 1, pratique com exercícios reais, e avance quando sentir confiança. O objetivo não é memorizar — é internalizar o raciocínio por trás de cada decisão.

> *"O sênior não é quem sabe todas as respostas. É quem sabe fazer as perguntas certas."*

---

*Documento compilado em fevereiro de 2026. Referências verificadas até esta data.*
