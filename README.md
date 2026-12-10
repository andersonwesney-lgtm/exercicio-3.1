# Exercício 3.1 — Service Blueprint AS-IS

**Aluno:** Anderson Wesney de Almeida Souza.
**Serviço:** atendimento ao Seguro-Desemprego pelo CAIXA Cidadão/URA.
**Data de elaboração:** 09/12/2026.

Continuidade do [exercício 2.1](https://github.com/andersonwesney-lgtm/exercicio-2.1), com foco na jornada, contato, bastidores e suporte. A pesquisa e as revisões foram elaboradas por OpenAI/Codex; as duas auditorias foram executadas de fato no Gemini, família Google distinta. O modelo que produziu as respostas foi `gemini-3-flash-preview`, após falha do modelo inicialmente tentado pelo CLI. As respostas de auditoria estão preservadas integralmente.

## Entregáveis

- [A_meta_prompt.md](A_meta_prompt.md) — meta-prompt de pesquisa para o blueprint.
- [B_relatorio_assistente_v1.md](B_relatorio_assistente_v1.md) — pesquisa inicial.
- [B_relatorio_auditoria_v1.md](B_relatorio_auditoria_v1.md) — primeira auditoria Gemini.
- [B_relatorio_assistente_v2.md](B_relatorio_assistente_v2.md) — correções e defesas de cada achado A1.
- [B_relatorio_auditoria_v2.md](B_relatorio_auditoria_v2.md) — segunda auditoria Gemini.
- [B_relatorio_assistente_v3.md](B_relatorio_assistente_v3.md) — versão final com deltas vinculados aos achados A2.
- [C_grill_transcript.md](C_grill_transcript.md) — interação real e registro separado das decisões delegadas.
- [C_blueprint_asis.md](C_blueprint_asis.md) — cinco camadas, três linhas, sete etapas e quatro pontos de falha.
- [D_diagrama_asis.md](D_diagrama_asis.md) — relações entre jornada, interfaces, bastidores e suporte.

## Procedência e limite da entrega

Há também um [guia com seis respostas sugeridas](GUIA_RESPOSTAS_3.1.md), preparado pelo assistente a pedido do aluno. É material de apoio para as escolhas da entrevista, separado do transcript real; não conta como seis respostas já dadas.

A pesquisa é documental; não foram simuladas ligações, entrevistas de campo, observação de telas ou acesso a bases internas. As auditorias Gemini receberam o corpus acadêmico e não navegaram independentemente, conforme declaração em cada relatório. Afirmações são classificadas como documentadas, descritas pelo caso, inferidas ou desconhecidas. Exemplos e hipóteses do auditor foram examinados, não automaticamente adotados como fatos.

**A entrevista pessoal exigida pelo professor permanece incompleta.** Após a primeira pergunta, o aluno respondeu “RESPONDA VOCE”. O assistente preparou as decisões e os artefatos por essa delegação, identificando a autoria. Não foram inventadas seis respostas pessoais nem contado o texto gerado como seis rodadas reais. Os demais arquivos estão preparados, mas esta ressalva impede afirmar cumprimento integral do tutorial.

## Validação

O marcador [`.autograde-exercise`](.autograde-exercise) contém `3.1`. Na raiz do repositório:

```powershell
autograde validar 3.1
```

O avaliador lê os artefatos e a entrevista. A nota registrada e eventuais indisponibilidades do servidor devem ser consultadas no boletim oficial; este README não presume aprovação.
