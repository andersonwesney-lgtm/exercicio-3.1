# Exercício 3.1 — Service Blueprint AS-IS

**Aluno:** Anderson Wesney de Almeida Souza.
**Serviço:** atendimento ao Seguro-Desemprego pelo CAIXA Cidadão/URA.
**Pesquisa inicial:** 09/12/2026. **Consolidação após a entrevista:** 10/12/2026.

Continuidade do [exercício 2.1](https://github.com/andersonwesney-lgtm/exercicio-2.1), com foco na jornada, contato, bastidores e suporte. A pesquisa e as revisões foram elaboradas por OpenAI/Codex; as duas auditorias foram executadas de fato no Gemini, família Google distinta. O modelo que produziu as respostas foi `gemini-3-flash-preview`, após falha do modelo inicialmente tentado pelo CLI. As respostas de auditoria estão preservadas integralmente.

## Entregáveis

- [A_meta_prompt.md](A_meta_prompt.md) — meta-prompt e prompt resultante pronto para iniciar a pesquisa do blueprint.
- [B_relatorio_assistente_v1.md](B_relatorio_assistente_v1.md) — pesquisa inicial.
- [B_relatorio_auditoria_v1.md](B_relatorio_auditoria_v1.md) — primeira auditoria Gemini.
- [B_relatorio_assistente_v2.md](B_relatorio_assistente_v2.md) — correções e defesas de cada achado A1.
- [B_relatorio_auditoria_v2.md](B_relatorio_auditoria_v2.md) — segunda auditoria Gemini.
- [B_relatorio_assistente_v3.md](B_relatorio_assistente_v3.md) — versão final com deltas vinculados aos achados A2.
- [C_grill_transcript.md](C_grill_transcript.md) — seis rodadas pessoais e uma complementar sobre os participantes, respostas literais e histórico separado de preparação.
- [C_blueprint_asis.md](C_blueprint_asis.md) — cinco camadas, três linhas, sete etapas e quatro pontos de falha.
- [D_diagrama_asis.md](D_diagrama_asis.md) — relações entre jornada, interfaces, bastidores e suporte.

## Procedência e limite da entrega

O [guia com respostas sugeridas](GUIA_RESPOSTAS_3.1.md) e as propostas P1–P6 preservam a preparação inicial feita pelo assistente. Depois dessa fase, o aluno participou de seis rodadas reais e uma complementar, uma pergunta por vez. O transcript distingue as sugestões anteriores das respostas pessoais D1–D7; somente estas últimas constituem a entrevista concluída.

A pesquisa é documental; não foram simuladas ligações, entrevistas de campo, observação de telas ou acesso a bases internas. As auditorias Gemini receberam o corpus acadêmico e não navegaram independentemente, conforme declaração em cada relatório. Afirmações são classificadas como documentadas, descritas pelo caso, inferidas ou desconhecidas. Exemplos e hipóteses do auditor foram examinados, não automaticamente adotados como fatos.

**A entrevista pessoal foi concluída: seis respostas substantivas e uma complementar registradas em 10/12/2026.** O aluno definiu a compreensão de como prosseguir como critério, escolheu o recorte da busca do canal ao fim da ligação, adotou o atendimento humano condicional, separou conversa e consulta interna pela visibilidade, manteve a base específica como não confirmada e priorizou FP3. Na resposta complementar, nomeou Trabalhador requerente, informação pública do canal CAIXA, URA CAIXA Cidadão e Atendente CAIXA Cidadão e atribuiu suas funções. O blueprint e o diagrama foram consolidados com D1–D7. FP3 aparece em destaque; a escolha não é apresentada como medição de frequência da falha.

## Validação

O marcador [`.autograde-exercise`](.autograde-exercise) contém `3.1`. Na raiz do repositório:

```powershell
autograde validar 3.1
```

O avaliador lê os artefatos e a entrevista. A nota registrada e eventuais indisponibilidades do servidor devem ser consultadas no boletim oficial; este README não presume aprovação.
