# B — Pesquisa da operação, versão 2

**Assistente:** OpenAI/Codex. **Aluno:** Anderson Wesney de Almeida Souza. **Data:** 09/12/2026.

Esta revisão responde à auditoria integral de Gemini preservada em [B_relatorio_auditoria_v1.md](B_relatorio_auditoria_v1.md). A v1 permanece disponível; mudanças são explicitadas, não feitas retroativamente. Trata-se de pesquisa documental, sem ligação de teste, acesso a sistemas internos ou entrevistas com trabalhadores.

## 1. Recorte, método e fontes

O objeto é o atendimento informacional ao Seguro-Desemprego do trabalhador formal pelo CAIXA Cidadão/URA. A jornada começa na busca do canal e termina em orientação compreendida, encaminhamento, abandono ou demanda ainda aberta. Concessão e pagamento são processos relacionados, não resultados garantidos por uma ligação encerrada. A CAIXA é agente pagador; revisão administrativa do benefício compete ao âmbito do MTE, conforme S1 e S5.

Mantêm-se quatro níveis: **D**, oferta ou competência documentada publicamente; **C**, descrição situada do caso acadêmico; **I**, inferência funcional que exige confirmação operacional; **?**, informação desconhecida. A reconstrução não é uma reprodução certificada da árvore atual da URA. A aula 03 (S3, pp. 30–34 e 41–42) orienta cinco camadas e três linhas. O caso (S4, pp. 11–14) oferece situações e uma trajetória de exemplo, não observação realizada pelo aluno.

O corpus e os limites de consulta são os da v1. As páginas CAIXA S1–S2 foram consultadas no trabalho anterior em 05/12/2026; a reabertura direta falhou em 09/12/2026. Fontes abertas nessa rodada, como o serviço de recurso do MTE e a notícia do TCU, não validam menus internos da CAIXA. Não se elevou uma inferência à categoria de fato para preencher a matriz.

## 2. Tratamento de todos os achados A1

| Achado | Decisão e mudança verificável | Limite preservado |
|---|---|---|
| A1-01 — junção de backstage e suporte | **Corrigido:** seção 3 desmembra as cinco camadas; seção 4 explicita a interação interna. | Não se adotam SISDE ou API MTE/Dataprev como arquitetura comprovada apenas porque aparecem como exemplos na auditoria. A classificação é pela atividade e visibilidade, não apenas humano versus máquina. |
| A1-02 — espera diluída na procura de ajuda | **Corrigido:** E5 registra solicitação e espera; E6 separa a orientação humana. O ramo é condicional e descrito no caso. | Não se afirma transbordo em toda ligação, nem música, silêncio, duração ou posição na fila atualmente observados. Gestão técnica de fila é inferência funcional. |
| A1-03 — acessibilidade pouco ligada à visibilidade | **Corrigido:** seção 5 liga evidência sonora em E2–E4, compreensão e esforço do trabalhador; distingue barreira auditiva de orientação institucional confusa. | A existência de Libras em S8 não prova integração ao fluxo de Seguro-Desemprego. Não se apresenta uma melhoria desejada como prática AS-IS. |
| A1-04 — códigos e registros internos omitidos | **Parcialmente acolhido, com defesa:** seção 6 registra códigos citados pelo caso. Não os coloca entre evidências percebidas pelo cidadão sem prova de exposição. | S4 não fornece captura de tela ou log verificável desta pesquisa. Não é possível afirmar visualização em uma tela específica, conteúdo de logs ou interface do atendente. A analogia médica da aula não comprova artefatos da CAIXA. |

Prioridade 1 é atendida pela separação das camadas, sem atribuir à URA a desintegração observada pelo TCU em outro canal. Prioridade 2 é atendida pela etapa de espera, sem usar média de duração de consulta como tempo de fila. A lacuna da interface interna permanece expressa: para o cidadão, consultar uma tela não compartilhada é backstage, ainda que o profissional esteja simultaneamente no frontstage durante a conversa. Não se cria uma camada adicional chamada “frontstage interno”.

## 3. Matriz de reconstrução com cinco camadas

As linhas da tabela são etapas; as cinco colunas após o identificador representam as camadas. Setas e divisórias serão consolidadas no blueprint após a entrevista da parte C. Esta matriz é uma proposta documental para discussão, ainda não uma decisão do aluno.

| Etapa | Evidências físicas/perceptíveis | Ações do cidadão | Frontstage | Backstage | Processos de suporte |
|---|---|---|---|---|---|
| E1 | Número e descrição pública do canal (D, S1–S2). | Localizar canal para esclarecer a dúvida. | Informação pública da CAIXA sobre atendimento (D). | Manter a informação publicada (I; responsabilidade interna específica ?). | Meio de publicação e manutenção de conteúdo (I; plataforma ?). |
| E2 | Opções em áudio descritas no caso (C). | Ligar e navegar pelas opções. | URA apresenta opções e recebe seleção (C). | Tratar seleção e direcionar interação (I). | Telefonia e plataforma de URA (I; fornecedor e arquitetura ?). |
| E3 | Pedido de identificação e retorno percebido no fluxo do caso (C). | Fornecer os dados solicitados, quando esta etapa ocorrer. | Interface solicita dados para consulta (C). | Localizar registro pertinente à solicitação (I). | Informação do benefício e mecanismo de consulta (I; autenticação, base e integração ?). |
| E4 | Mensagem informativa recebida (C). | Ouvir e tentar compreender a informação inicial. | Atendimento eletrônico apresenta resposta (D/C). | Preparar ou obter a informação usada na resposta (I). | Dados disponíveis e conteúdo de orientação (I; origem técnica e atualização ?). |
| E5, ramo condicional | Indicação de transferência/espera somente como descrita no caso; mensagem exata ? (C). | Solicitar atendimento humano e aguardar, quando esse caminho estiver disponível. | Interface mantém contato no caminho de transferência descrito (C). | Encaminhar solicitação e disponibilizar atendimento (I). | Recursos de telefonia, distribuição de chamadas e capacidade de atendimento (I; regra de fila ?). |
| E6, ramo humano | Voz e orientação ouvidas do atendente (D/C). | Explicar a dúvida, ouvir orientação e buscar compreender o próximo passo. | Atendente CAIXA Cidadão conversa e orienta (D/C). | Consultar informação operacional para responder (C); eventual apoio de supervisão não confirmado (?). | Sistemas e orientações acessíveis à equipe (C/I; telas, bases e permissões ?). |
| E7 | Orientação retida pela pessoa e indicação de canal, se houver (C). | Encerrar, procurar o destinatário indicado, abandonar ou recontatar. | Encerramento/encaminhamento; novo atendimento quando ocorrer (C). | Tratamento posterior por instituição competente, se demandado (D/I). | Serviços CAIXA, MTE/SINE ou manifestações, conforme objeto (D); integração de históricos ? (S1–S2, S5). |

Sequência principal de referência: E1 → E2 → E3, quando solicitada → E4. Se a mensagem basta, E4 → E7. Se a pessoa busca atendimento humano e esse caminho está disponível, E4 → E5 → E6 → E7. Abandono pode ocorrer antes de E7; recontato inicia nova interação, sem garantia de continuidade de histórico. As alternativas não significam que toda pessoa percorra sete etapas.

## 4. As três linhas e a atribuição das atividades

A **linha de interação** separa ação do cidadão e contato: selecionar uma opção em E2 tem como contraparte a URA; explicar a dúvida em E6 tem como contraparte o atendente. A **linha de visibilidade** separa o contato percebido da atividade interna: a orientação verbal está acima, a consulta operacional que a fundamenta fica abaixo. O mesmo ator pode executar atividades nos dois lados. A **linha de interação interna** separa essas atividades dos meios de suporte: consultar uma informação é atividade; a disponibilidade de dados, recursos técnicos e conteúdo necessário sustenta a consulta.

Sistemas podem responder diretamente ao cidadão, como a URA no frontstage. Portanto, a regra não é colocar toda tecnologia abaixo da interação interna. Tampouco se inclui o Ministério como se fosse atendente da CAIXA: sua competência integra o contexto e pode originar outro percurso. CODEFAT, Dataprev e governança institucional não são etapas obrigatórias de cada chamada. Onde falta evidência de ligação técnica direta, a relação permanece institucional ou inferida.

## 5. Falhas, acessibilidade e esforço transferido

**FP1 — mensagem/opção não compreendida**, E2–E4: o caso relata dificuldades na navegação e orientação. Uma mensagem sonora é evidência perceptível para quem consegue ouvi-la; pode representar uma barreira antes da obtenção de resposta para quem enfrenta restrição auditiva. Exigir que a pessoa traduza sozinha categorias institucionais pouco claras também transfere esforço de interpretação para cima da linha de visibilidade. Isso é análise da experiência descrita e risco a investigar, não diagnóstico de toda chamada atual.

**FP2 — informação não localizada ou indisponível**, E3–E6: sistemas indisponíveis, identificação não localizada e inconsistências são exceções mencionadas no caso. A consequência percebida é ausência de resposta útil; a causa técnica exata não foi observada. A relação com suporte é uma hipótese operacional, sem atribuir uma integração particular.

**FP3 — orientação sem próximo passo compreendido**, E4/E6/E7: o trabalhador pode sair sem distinguir canal responsável, competência e ação necessária. Recontato é indicador complementar, não prova suficiente de falha nem resultado sempre evitável. Não existe taxa atual produzida por esta pesquisa.

**FP4 — espera e abandono no ramo humano**, E5: a solicitação de transferência e a espera descritas em S4 justificam uma etapa própria. Os intervalos do caso e a média de consulta citada na auditoria têm definições e períodos distintos. Não são linha de base atual nem demonstram relação causal com recontato. A dificuldade de acesso humano pode agravar FP1–FP3, mas essa associação demanda observação.

S8 documenta atendimento em Libras como alternativa institucional. Sua elegibilidade, abrangência e conexão com este percurso precisam ser verificadas. A matriz não presume que exista botão de texto, canal de Libras incorporado à ligação ou encaminhamento acessível automático. Eventuais melhorias serão tratadas fora do AS-IS.

## 6. Artefatos internos e lacunas empíricas

S4, p. 14, cita códigos de bloqueio associados a B1–CAIXA, B5–Judiciário e B6–MTE. Esta é evidência de que o **documento acadêmico descreve essas categorias**, não captura de uma tela atual. Elas ajudam a distinguir responsabilidades e a formular perguntas sobre a origem da orientação em E6. A existência e a forma de apresentação de “códigos em tela”, logs de erro, trilhas de auditoria ou protocolo ao cidadão permanecem desconhecidas nesta pesquisa.

Não há demonstração de qual aplicativo o atendente consulta, quais campos visualiza, se possui permissão para alterar dados ou como a supervisão intervém. Também faltam menus vigentes, regras de identificação, horários e condições exatas de transferência, mecanismo de atualização dos dados e continuidade entre canais. Nenhuma dessas lacunas é resolvida por inventar nomes técnicos ou pedir ao aluno que afirme conhecer processos que não observou.

## 7. Fontes e encaminhamento à segunda auditoria

As referências abaixo mantêm os identificadores da v1. A próxima auditoria deverá conferir as quatro decisões da seção 2, as fronteiras de evidência e eventuais contradições novas. Depois da revisão final, a entrevista colherá decisões conceituais reais do aluno sobre recorte, etapas, camadas e falhas.

- S1 — [CAIXA: FAQ Seguro-Desemprego](https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/paginas/default.aspx).
- S2 — [CAIXA: Atendimento](https://www.caixa.gov.br/atendimento/Paginas/default.aspx?pp=1).
- S3 — [Aula 03: Service Blueprint](https://github.com/alexlopespereira/idp_governodigital/blob/main/pdfs/aula03.pdf), pp. 30–34 e 41–43.
- S4 — [Caso acadêmico: Seguro-Desemprego/URA CAIXA](https://github.com/alexlopespereira/idp_governodigital/blob/main/trabalho_final/seguro-desemprego-ura-caixa.pdf), pp. 11–14.
- S5 — [MTE: Cadastrar recurso relativo ao seguro-desemprego](https://www.gov.br/pt-br/servicos/cadastrar-recurso-relativo-ao-seguro-desemprego).
- S6 — [TCU: avaliação do serviço digital](https://portal.tcu.gov.br/imprensa/noticias/tribunal-avalia-servico-digital-de-seguro-desemprego-para-trabalhadores-formais), 02/07/2026; objeto Portal Emprega Brasil/CTPS Digital, sem inferir métricas da URA.
- S7 — [Lei 7.998/1990](https://www2.camara.leg.br/legin/fed/lei/1990/lei-7998-11-janeiro-1990-366029-normaatualizada-pl.html), competências institucionais.
- S8 — [CAIXA: atendimento em Libras](https://www.caixa.gov.br/atendimento/libras/Paginas/default.aspx).
- S9 — [Mapa do exercício 2.1](https://github.com/andersonwesney-lgtm/exercicio-2.1/blob/main/C_mapa_atores.md), contexto do recorte, sem converter propostas em práticas atuais.
