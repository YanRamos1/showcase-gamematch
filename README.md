# 🎮 GameMatch — rede social para descobrir jogos e encontrar com quem jogar

<p align="center"><img src="docs/logo.png" alt="Logo do GameMatch" width="260"/></p>

Projeto pessoal: um app web onde o jogador marca os jogos de que gosta, recebe **recomendações
("Match")** de jogos parecidos e encontra **pessoas e grupos** para jogar junto. Roda no meu
servidor caseiro ([sheep-server](https://github.com/YanRamos1/showcase-sheep-server)).
Este repositório é a **vitrine**; o código é privado.

## Para quem

Jogadores que querem sair do "não sei o que jogar agora": descobrir jogos pelo próprio gosto,
guardar listas e achar uma turma interessada no mesmo jogo.

## O que ele faz

- **Catálogo de jogos** com capas, gêneros, plataformas e busca com sugestão, alimentado pela API do IGDB.
- **Match**: recomendações a partir dos jogos curtidos e dos gostos declarados, com "pular",
  "já joguei" e desfazer.
- **Onboarding** que pede alguns jogos e gostos para o Match começar bom.
- **Listas pessoais**: curtidos e lista de desejos, com remoção em lote.
- **Avaliações** de jogos, com curtidas nas avaliações dos outros.
- **Social**: amizades (pedir, aceitar, bloquear), seguir pessoas, chat e notificações.
- **Grupos por jogo** com posts e votos.
- **Notícias** de games em um carrossel na página inicial.
- **Descrições traduzidas para português** por um modelo de linguagem local, em fila, sem travar a navegação.
- **PWA** instalável e navegação pensada para celular (barra inferior e menu lateral).

## Telas

Capturas sem login: só catálogo público de jogos, sem dados de usuários.

| Início | Catálogo |
|---|---|
| <img src="docs/prints/home.png" alt="Página inicial do GameMatch" width="480"/> | <img src="docs/prints/catalogo.png" alt="Catálogo de jogos com filtros" width="480"/> |

| Ficha do jogo |
|---|
| <img src="docs/prints/jogo.png" alt="Ficha de um jogo com avaliação e links" width="480"/> |

## Arquitetura

```mermaid
flowchart LR
  U[Jogador<br/>navegador / PWA] --> W[Laravel<br/>Blade + Livewire]
  W --> DB[(SQLite)]
  W -->|catálogo e capas| IGDB[API IGDB]
  W -->|notícias| NEWS[API de notícias]
  W -->|enfileira| Q[Fila de jobs]
  Q --> LLM[Modelo local<br/>tradução PT-BR]
  LLM --> DB
  CRON[Comandos agendados<br/>capas e traduções] --> Q
  CRON --> IGDB
```

## Stack

PHP · Laravel · Livewire · Blade · SQLite · API IGDB · modelo de linguagem local (Ollama) para
tradução · PWA · PHPUnit · GitHub Actions (CI e deploy para o servidor caseiro).

## Decisões que valem contar

- **Fail-soft com APIs externas**: se o IGDB estiver fora ou sem credencial, a tela mostra um estado
  vazio com atalhos úteis em vez de quebrar.
- **Tradução assíncrona**: descrever um jogo em português não pode atrasar a página; a tradução roda
  em job e a interface consulta o status.
- **Catálogo local enriquecido** por comandos (capas, gêneros, descrições) para depender menos da
  API a cada visita.
- **Limite de tentativas** no login e no cadastro, e health check leve público com relatório completo só para administrador.

## O que aprendi

- Recomendação simples, baseada no que a pessoa já curtiu, resolve boa parte do problema; o
  difícil é o **começo frio**, por isso o onboarding.
- API de terceiros tem cota e cai: cache e estado vazio bem desenhado valem mais que retry infinito.
- Modernizar um projeto antigo de Laravel aos poucos, com teste e CI, é mais seguro que reescrever.

> 🔒 Este repositório não contém código, configurações, credenciais nem dados de usuários.
