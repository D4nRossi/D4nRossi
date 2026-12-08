<!-- Profile README — Daniel Rossi de Amorim -->

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&pause=1000&center=true&vCenter=true&width=900&lines=Salve!+Eu+sou+Daniel+Rossi+de+Amorim;Arquiteto+de+Software+na+Teleperformance+Brasil;Tudo+em+arquitetura+%C3%A9+trade-off.;Menos+m%C3%A1gica%2C+mais+arquitetura." alt="headline" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/danielrossi2002/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-danielrossi2002-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="https://instagram.com/danielrossi.png"><img alt="Instagram" src="https://img.shields.io/badge/Instagram-@danielrossi.png-E4405F?style=flat-square&logo=instagram&logoColor=white"></a>
  <a href="https://discord.gg/M2P2pzazpG"><img alt="Discord" src="https://img.shields.io/badge/Discord-Olimpo-5865F2?style=flat-square&logo=discord&logoColor=white"></a>
</p>

---

### Sobre mim

Arquiteto de Software no time de **Digital Innovation** da [Teleperformance Brasil](https://teleperformance.com.br). Vim do fullstack .NET e hoje trabalho entre código, infra e as decisões que ligam os dois: agentes de voz com IA, observabilidade (LGTM), CI/CD, FinOps e compliance (LGPD, PCI-DSS).

Bacharel em Sistemas de Informação · Pós em Arquitetura de Sistemas .NET (FIAP) · MBA em Engenharia de Software (USP/Esalq), em andamento

---

### Arquitetura

> **1ª lei:** tudo em arquitetura de software é trade-off.<br>
> **2ª lei:** o *porquê* importa mais que o *como*.<br>
> <sub>Richards & Ford, *Fundamentos da Arquitetura de Software*</sub>

Meu toolkit vem de *Fundamentos da Arquitetura de Software* (Mark Richards e Neal Ford) e *Arquitetura de Software: As Partes Difíceis* (Neal Ford, Mark Richards, Pramod Sadalage e Zhamak Dehghani). Cada bloco abaixo abre com um clique.

#### Acoplamento, coesão e a sequência principal

<table>
<tr>
<td width="48%"><img src="./assets/main-sequence.svg" alt="Gráfico da sequência principal com zona de dor e zona de inutilidade"></td>
<td>

| Métrica | O que mede |
|---|---|
| **Ca** (aferente) | quem depende de mim |
| **Ce** (eferente) | de quem eu dependo |
| **I** (instabilidade) | Ce / (Ca + Ce) |
| **A** (abstração) | tipos abstratos / total de tipos |
| **D** (distância) | \|A + I − 1\| |
| **LCOM** | falta de coesão entre métodos |
| **CC** | complexidade ciclomática |

**Zona de dor:** concreto e estável. Todo mundo depende, nada é abstrato, qualquer mudança dói.

**Zona de inutilidade:** abstrato e instável. Abstração que ninguém usa.

</td>
</tr>
</table>

<details>
<summary><b>Conascência</b></summary>

<br>

| Estática (em tempo de código) | Dinâmica (em tempo de execução) |
|---|---|
| Nome · Tipo · Significado · Posição · Algoritmo | Execução · Tempo · Valores · Identidade |

Avalio por **força**, **localidade** e **grau**. Regra prática: conascência forte só dentro da mesma fronteira de encapsulamento; entre fronteiras, refatorar pra formas mais fracas (de Significado pra Nome, por exemplo).

</details>

<details>
<summary><b>Métricas de entrega (DORA)</b></summary>

<br>

| Vazão | Instabilidade |
|---|---|
| Lead time de mudanças | Taxa de falha de mudanças |
| Frequência de deploy | Taxa de retrabalho (rework rate) |
| Tempo de recuperação de deploy com falha | |

Métrica serve pra time refletir e melhorar, não pra ranking.

</details>

<details>
<summary><b>Fitness functions e governança</b></summary>

<br>

- Toda característica importante vira algo verificável: **atômica ou holística**, **disparada ou contínua**.
- Estrutura validada no build: dependência entre camadas, ciclos entre componentes, limite de D e de CC.
- No .NET: NDepend, NetArchTest e ArchUnitNET.
- Decisão registrada em **ADR**. **C4** (PlantUML) pra estrutura de software, **ArchiMate** pras visões as-is e to-be.

</details>

<details>
<summary><b>Características e estilos de arquitetura</b></summary>

<br>

- Características **operacionais**, **estruturais** e **transversais**, explícitas e implícitas. Lista curta e priorizada: quem tenta suportar tudo não suporta nada.
- Busco a **arquitetura menos pior**, não a perfeita.
- **Quantum de arquitetura:** artefato com deploy independente, alta coesão funcional, alto acoplamento estático e acoplamento dinâmico síncrono.
- Estilos avaliados por trade-off: camadas, monólito modular, pipeline, microkernel, service-based, event-driven, space-based, SOA orientada a orquestração e microsserviços.
- **Risk storming** pra achar risco antes da produção.

</details>

#### Decompondo monólitos

```mermaid
flowchart LR
    A[Monólito] --> B{Vale quebrar?<br/>drivers de modularidade}
    B -->|sim| C{Código tem<br/>estrutura?}
    C -->|sim| D[Decomposição<br/>baseada em componentes]
    C -->|não, big ball of mud| E[Tactical forking]
    D --> F[Serviços de domínio<br/>service-based]
    E --> F
    F --> G[Decomposição<br/>de dados]
    G --> H[Granularidade fina<br/>onde o trade-off pagar]
```

<details>
<summary><b>Drivers e padrões de decomposição</b></summary>

<br>

**Drivers de modularidade:** manutenibilidade, testabilidade, deployability, escalabilidade, disponibilidade e tolerância a falhas.

**Decomposição baseada em componentes, em 6 padrões:**
1. Identificar e dimensionar componentes
2. Agrupar componentes de domínio comuns
3. Achatar componentes
4. Determinar dependências entre componentes
5. Criar domínios de componentes
6. Criar serviços de domínio

</details>

<details>
<summary><b>Granularidade: desintegradores x integradores</b></summary>

<br>

| Desintegradores (quebrar) | Integradores (juntar) |
|---|---|
| Escopo e função do serviço | Transações de banco |
| Volatilidade do código | Workflow e coreografia |
| Escalabilidade e vazão | Código compartilhado |
| Tolerância a falhas | Relacionamentos de dados |
| Segurança | |
| Extensibilidade | |

</details>

#### Dados

<details>
<summary><b>Quebrando o banco monolítico</b></summary>

<br>

| Desintegradores de dados | Integradores de dados |
|---|---|
| Controle de mudanças | Relacionamentos de dados |
| Gerenciamento de conexões | Transações de banco |
| Escalabilidade | |
| Tolerância a falhas | |
| Quantum de arquitetura | |
| Otimização do tipo de banco | |

**Em 5 passos:**
1. Analisar o banco e criar domínios de dados
2. Atribuir tabelas aos domínios
3. Separar as conexões por domínio
4. Mover schemas pra servidores separados
5. Virar a chave pra servidores independentes

</details>

<details>
<summary><b>Escolha do modelo de dados</b></summary>

<br>

Relacional · Chave-valor · Documento · Família de colunas · Grafo · NewSQL · Cloud native · Séries temporais

Comparo facilidade de aprendizado e de modelagem, escalabilidade e vazão, disponibilidade e tolerância a partição, consistência, maturidade do ecossistema e prioridade de leitura ou escrita. Sem banco favorito: o dado e o acesso decidem.

</details>

<details>
<summary><b>Ownership, acesso distribuído e consistência</b></summary>

<br>

- **Ownership:** único, comum ou conjunto. No conjunto: divisão de tabela, domínio de dados, delegação ou consolidação de serviço.
- **Acesso a dado de outro serviço:** comunicação entre serviços, replicação de colunas, cache replicado ou domínio de dados.
- **Consistência eventual:** sincronização em background, orquestração baseada em request ou baseada em eventos.
- **Dados analíticos:** data warehouse, data lake e data mesh.

</details>

#### Comunicação, contratos e reuso

<details>
<summary><b>Sagas: os 8 padrões</b></summary>

<br>

| Saga | Comunicação | Consistência | Coordenação |
|---|---|---|---|
| Epic | síncrona | atômica | orquestrada |
| Phone Tag | síncrona | atômica | coreografada |
| Fairy Tale | síncrona | eventual | orquestrada |
| Time Travel | síncrona | eventual | coreografada |
| Fantasy Fiction | assíncrona | atômica | orquestrada |
| Horror Story | assíncrona | atômica | coreografada |
| Parallel | assíncrona | eventual | orquestrada |
| Anthology | assíncrona | eventual | coreografada |

Acoplamento estático é o que está ligado; acoplamento dinâmico é como as partes conversam em runtime: comunicação, consistência e coordenação.

</details>

<details>
<summary><b>Contratos e reuso</b></summary>

<br>

- **Contratos:** estritos ou flexíveis, consumer-driven contracts e atenção ao stamp coupling.
- **Workflow:** orquestração ou coreografia, decidido por trade-off e não por moda.
- **Reuso:** replicação de código, biblioteca compartilhada, serviço compartilhado, sidecar e service mesh.

</details>

---

### Engenharia

- **Código:** Clean Architecture, DDD (bounded contexts), SOLID e Object Calisthenics quando cabe.
- **Observabilidade desde o dia 1:** logs, métricas e traces com Loki, Grafana, Tempo e Mimir.
- **Pipeline:** CI/CD com secrets, dependências, SAST e SBOM checados de forma automatizada.
- **Evidência antes de opinião:** não invento nem deduzo; se não tem fonte, vira pergunta.

---

### Stack

| Área | Ferramentas |
|---|---|
| Linguagens | ![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PowerShell](https://img.shields.io/badge/PowerShell-2CA5E0?style=flat-square&logo=powershell&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) |
| Back-end | ![.NET](https://img.shields.io/badge/.NET%2010-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-5C2D91?style=flat-square&logo=dotnet&logoColor=white) |
| Dados | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white) |
| Mensageria | ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white) |
| Infra | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![NGINX](https://img.shields.io/badge/NGINX-009639?style=flat-square&logo=nginx&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) |
| Observabilidade | ![Grafana](https://img.shields.io/badge/Grafana%20LGTM-F46800?style=flat-square&logo=grafana&logoColor=white) |
| Cloud e IA | ![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![Azure AI Foundry](https://img.shields.io/badge/Azure%20AI%20Foundry-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) |
| CI/CD | ![GitLab CI](https://img.shields.io/badge/GitLab%20CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white) |
| Arquitetura | ![PlantUML](https://img.shields.io/badge/C4%20%2B%20PlantUML-555555?style=flat-square) ![ArchiMate](https://img.shields.io/badge/ArchiMate-555555?style=flat-square) ![NDepend](https://img.shields.io/badge/NDepend-555555?style=flat-square) |
| Hobby | ![Unity](https://img.shields.io/badge/Unity-000000?style=flat-square&logo=unity&logoColor=white) |

---

### GitHub

<!-- A instância pública do github-readme-stats vive em rate limit. Se o card quebrar, faça deploy próprio (fork + Vercel + PAT) e troque a URL abaixo. -->
<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=D4nRossi&show_icons=true&theme=tokyonight&include_all_commits=true&hide_border=true&rank_icon=github" alt="GitHub stats" />
</p>

<!--
  Animação do contribution graph: gerada pelo workflow .github/workflows/arcade-contrib.yml
  Jogos gerados: pacman, breakout, galaga. Pra trocar, mude "pacman" no nome dos 3 arquivos abaixo.
-->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/D4nRossi/D4nRossi/output/pacman-contribution-graph-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/D4nRossi/D4nRossi/output/pacman-contribution-graph.svg">
    <img alt="Pac-Man comendo o contribution graph" src="https://raw.githubusercontent.com/D4nRossi/D4nRossi/output/pacman-contribution-graph.svg">
  </picture>
</p>

<!--
  Alternativa 3D (workflow .github/workflows/profile-3d-contrib.yml). Pra usar, troque o bloco acima por este:
<p align="center">
  <img alt="Contribution graph 3D" src="./profile-3d-contrib/profile-south-season-animate.svg">
</p>
-->

<p align="center">
  <sub>Menos mágica, mais arquitetura.</sub>
</p>
