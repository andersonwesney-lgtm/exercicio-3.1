# D — Diagrama AS-IS da jornada e de suas dependências

**Aluno:** Anderson Wesney de Almeida Souza. **Serviço:** Seguro-Desemprego pelo CAIXA Cidadão/URA.

Consolidado em 10/12/2026 a partir da [matriz C](C_blueprint_asis.md) e das decisões pessoais D1–D7 de [C_grill_transcript.md](C_grill_transcript.md). Os quatro participantes/interfaces foram nomeados pelo aluno na resposta complementar D7: Trabalhador requerente, informação pública do canal CAIXA, URA CAIXA Cidadão e Atendente CAIXA Cidadão, relacionados abaixo. Os demais nós representam etapas, funções de bastidor, recursos ou falhas. Setas entre etapas representam percurso conceitual; setas pontilhadas representam interações/dependências classificadas. Não significam API, compartilhamento de histórico ou transferência automática comprovada.

```mermaid
flowchart TB
  subgraph J["Ações do Trabalhador requerente — busca do canal e uma interação"]
    E1["E1 Localizar canal"] --> E2["E2 Ligar e navegar"]
    E2 -->|"identificação solicitada [C]"| E3["E3 Fornecer dados"]
    E2 -->|"quando E3 não se aplica; rota exata ?"| E4["E4 Ouvir informação inicial"]
    E3 --> E4
    E4 -->|"ramo humano, se disponível [C]"| E5["E5 Solicitar e aguardar humano"]
    E5 -->|"atendimento ocorre [C]"| E6["E6 Explicar dúvida e ouvir orientação"]
    E4 -->|"encerra após informação"| E7["E7 Encerrar interação"]
    E6 --> E7
    E2 -.->|"abandono possível"| E7
    E5 -.->|"abandono possível"| E7
  end

  subgraph F["Frontstage — além da linha de interação"]
    SITE["Informação pública do canal CAIXA"]
    URA["URA CAIXA Cidadão"]
    HUM["Atendente CAIXA Cidadão"]
  end
  E1 -.->|"consulta canal [D]"| SITE
  E2 -.->|"seleção / opções [C]"| URA
  E3 -.->|"dados solicitados [C]"| URA
  URA -.->|"informação apresentada [D/C]"| E4
  URA -.->|"caminho de transferência do caso [C]"| E5
  E6 -.->|"explica dúvida [C]"| HUM
  HUM -.->|"orientação ouvida [D/C]"| E6

  subgraph B["Backstage — abaixo da linha de visibilidade"]
    PUB["Manter publicação [I]"]
    ROT["Tratar seleção e encaminhar contato [I]"]
    CONS["Localizar / consultar informação [C/I]"]
  end
  SITE -.->|"depende de"| PUB
  URA -.->|"depende de"| ROT
  URA -.->|"resposta depende de [I]"| CONS
  HUM -.->|"consulta interna [C]; tela ?"| CONS

  subgraph S["Processos de suporte — abaixo da linha de interação interna"]
    CONT["Meios de publicação e conteúdo [I]"]
    TEL["Telefonia / URA / capacidade de atendimento [I]"]
    DADOS["Mecanismos de consulta e informação do benefício [I]; base específica ?"]
    GUIA["Sistemas e informações de apoio [C/I]; base específica ?"]
  end
  PUB -.->|"requer [I]"| CONT
  ROT -.->|"requer [I]"| TEL
  CONS -.->|"requer [I]"| DADOS
  CONS -.->|"requer [C/I]"| GUIA
  CONT -.->|"base compartilhada / coerência: ?"| GUIA

  FP1["FP1 Opção ou mensagem não compreendida; barreira auditiva"]
  FP2["FP2 Informação indisponível ou não localizada"]
  FP3["FP3 PRINCIPAL — próximo passo ou canal responsável não compreendido"]
  FP4["FP4 Espera / abandono no ramo humano"]
  E2 -.-> FP1
  E4 -.-> FP1
  E3 -.-> FP2
  E6 -.-> FP2
  E4 -.-> FP3
  E6 -.-> FP3
  E7 -.-> FP3
  E5 -.-> FP4
  E7 -.->|"consequência possível, fora da chamada"| EXT["Recontato ou procura de outro canal"]
  style FP3 fill:#fff3cd,stroke:#8a4b00,stroke-width:3px,color:#1f2937
```

**Evidências perceptíveis:** E1 tem número e informação publicada; E2 tem opções sonoras descritas no caso; E3 tem pedido de dados; E4 tem mensagem; E5 tem indicação de espera/transferência descrita, sem mensagem exata confirmada; E6 tem voz/orientação; E7 tem orientação retida ou dúvida aberta. Essa camada está detalhada na matriz C para não confundir meios internos com o que a pessoa percebe.

**D/C/I/?** conservam o significado da pesquisa e do blueprint. As etapas foram apresentadas na pergunta 3; os pontos de falha, na pergunta 6. Todos os participantes/interfaces foram nomeados pelo aluno na resposta complementar 7, com suas funções. As decisões pessoais D1–D7 fundamentam o critério de compreensão, a fronteira da jornada, o ramo humano condicional, a separação pela visibilidade, a base não confirmada, o destaque de FP3 e os participantes do diagrama. Os recursos e atividades de apoio são a descrição funcional que D5 permite, sem nomear sistemas ou organizações não confirmados. A seta E2→E4 representa o caráter condicional de E3; sua rota operacional exata não foi documentada. O ramo E4→E5→E6 é do caso acadêmico e foi escolhido como condicional em D3, sem assegurar transbordo atual universal.

**FP3 é a prioridade escolhida na rodada 6.** Seu destaque visual e as relações com E4, E6 e E7 representam a necessidade de compreender o próximo passo e o canal responsável. Isso não significa que sua frequência tenha sido medida ou que seja maior que a dos outros pontos de falha.

A chamada termina em E7, inclusive quando abandonada. EXT é uma consequência externa, não oitava etapa da mesma interação. O diagrama não desenvolve uma segunda jornada em outra instituição, pois isso ultrapassaria o limite escolhido em D2. O contexto institucional mais amplo permanece no mapa de atores do exercício 2.1.

## Relações dos participantes e interfaces

| Origem → destino | Relação e referência no desenho |
|---|---|
| Trabalhador requerente (E1) → informação pública do canal CAIXA (SITE) | Busca o canal; a informação pública orienta o acesso, conforme D7. SITE depende da manutenção PUB e dos meios CONT. |
| Trabalhador (E2/E3) → URA | Escolhe opções e fornece dados quando solicitados; a interface depende do tratamento ROT e da consulta CONS. |
| URA → trabalhador (E4) | Apresenta a informação inicial; E4 pode terminar em E7 ou seguir pelo ramo humano condicional. |
| Trabalhador (E6) ↔ Atendente CAIXA Cidadão (HUM) | Explica a dúvida e recebe orientação; as duas setas explicitam as direções da conversa. |
| Atendente (HUM) → consulta interna (CONS) | Consulta informação abaixo da linha de visibilidade; CONS depende dos recursos funcionais DADOS/GUIA, cuja base específica é desconhecida. |

Todos os participantes/interfaces do recorte têm relações explícitas; funções de suporte estão ligadas às atividades que sustentam. O destaque de FP3 se conecta às etapas em que a orientação pode não resultar em compreensão.

Nenhuma duração, frequência, base de dados nominal ou mecanismo de autenticação foi inventado. O diagrama registra o AS-IS reconstruído documentalmente e suas incertezas, sem inserir como práticas correntes as melhorias propostas no exercício anterior.
