# assistente-planejamento-ia
Assistente de Planejamento Pessoal com IA estruturado no Notion
# Documentação do Assistente de Planejamento

## 1. Apresentação do assistente

O Assistente de Planejamento Pessoal ajuda a transformar uma intenção vaga em um objetivo SMART, decompor o trabalho em tarefas, encaixá-las na rotina, antecipar riscos e revisar o progresso. Seu diferencial é conectar essas etapas em um ciclo único e registrado no Notion — sem presumir datas, disponibilidade ou recursos que a pessoa não informou.

## 2. Estrutura no Notion

As quatro bases se complementam. A única relação configurada é **Tarefa Relacionada**, de Obstáculos e Alternativas para Plano de Ação.

### Plano de Ação

Registra tarefas com **Tarefa** (título), **Marco/Fase** (select), **Prioridade** (Alta/Média/Baixa), **Esforço** (Baixo/Médio/Alto), **Status** (A Fazer/Em Andamento/Concluído) e **Data Prevista** (data). Inclui uma tabela por prazo e um quadro agrupado por status.

[Sem título](Documenta%C3%A7%C3%A3o%20do%20Assistente%20de%20Planejamento/Sem%20t%C3%ADtulo%206c5be86db53983c0b7b1818d7ee0e1cf.csv)

### Rotina

Registra **Bloco de Tempo** (título), **Horário** (texto), **Dias da Semana** (multi-select) e **Capacidade/Disponibilidade** (texto). Os horários incluídos são exemplos fictícios e devem ser substituídos pela disponibilidade real.

[Sem título](Documenta%C3%A7%C3%A3o%20do%20Assistente%20de%20Planejamento/Sem%20t%C3%ADtulo%20f31be86db539833aa61f01d22b7b68ce.csv)

### Obstáculos e Alternativas

Registra **Risco/Gargalo** (título), **Impacto** (Alto/Médio/Baixo), **Plano de Contingência / Alternativa** (texto) e **Tarefa Relacionada** (relação com Plano de Ação).

[Sem título](Documenta%C3%A7%C3%A3o%20do%20Assistente%20de%20Planejamento/Sem%20t%C3%ADtulo%206efbe86db539824b9d8e01c48e9f3330.csv)

### Acompanhamento e Revisão

Registra **Semana/Período** (título), **Progresso (%)** (número de 0 a 100), **Pontos Fortes** (texto) e **Ajustes Necessários** (texto).

[Sem título](Documenta%C3%A7%C3%A3o%20do%20Assistente%20de%20Planejamento/Sem%20t%C3%ADtulo%20bb6be86db53983c699dc8155840ee1ba.csv)

## 3. Central de Habilidades

Os cinco prompts revisados e prontos para copiar estão na [Central de Habilidades](Central%20de%20Habilidades%20e04be86db5398334a96981a5025d9033.md).

## 4. Demonstração prática — criar portfólio no GitHub em 15 dias

Este estudo de caso é fictício. Os dias são relativos (D1–D15), a rotina é ilustrativa e o estado de execução simula o fim do D14. Nenhuma data de calendário foi inventada.

### Habilidade 1 — objetivo estruturado

**Objetivo SMART:** Criar e publicar em 15 dias um portfólio no GitHub com pelo menos três projetos selecionados, descrições claras e links públicos testados.

**Indicador de sucesso:** até o D15, o repositório/página está acessível publicamente, apresenta três projetos e todos os links principais abrem corretamente.

**Requisitos e premissas:** ter uma conta GitHub; escolher três projetos que possam ser divulgados; reunir textos e imagens; usar uma página simples e responsiva. O início do ciclo, a disponibilidade semanal e a ferramenta de publicação ainda precisam ser confirmados. Os horários abaixo são apenas uma simulação.

### Habilidade 2 — plano inicial

| Marco/Fase | Tarefa | Prioridade | Esforço | Status Inicial |
| --- | --- | --- | --- | --- |
| Preparação | Definir público-alvo e foco do portfólio (D1) | Alta | Baixo | A Fazer |
| Preparação | Selecionar 3 projetos e referências (D2–D3) | Alta | Médio | A Fazer |
| Conteúdo | Organizar resultados e materiais de cada projeto (D4–D5) | Alta | Médio | A Fazer |
| Conteúdo | Redigir descrições dos projetos (D6–D7) | Alta | Médio | A Fazer |
| Conteúdo | Preparar bio e README do perfil (D8) | Média | Baixo | A Fazer |
| Construção | Criar repositório do portfólio no GitHub (D9) | Alta | Baixo | A Fazer |
| Construção | Montar a página inicial do portfólio (D10–D11) | Alta | Alto | A Fazer |
| Construção | Adicionar projetos, imagens e links (D12) | Alta | Médio | A Fazer |
| Revisão | Testar navegação, links e visualização em celular (D13) | Alta | Médio | A Fazer |
| Revisão | Revisar conteúdo e corrigir inconsistências (D14) | Alta | Médio | A Fazer |
| Publicação | Publicar o portfólio e compartilhar o link (D15) | Alta | Baixo | A Fazer |

A tabela incorporada do Plano de Ação mostra o mesmo exemplo em estado simulado no D14: nove tarefas concluídas, uma em andamento e uma a fazer. A propriedade Data Prevista ficou vazia porque não foi informada uma data de início.

### Habilidade 3 — adaptação ilustrativa à rotina

Este cronograma usa os blocos fictícios cadastrados na base Rotina. O assistente deve confirmar os horários reais antes de tratá-lo como agenda da usuária.

| Dia/bloco de exemplo | Foco sugerido | Pausa/limite |
| --- | --- | --- |
| Segunda, 19:00–20:00 | Planejar o foco e selecionar projetos | Uma tarefa principal; 10 min de pausa ao final |
| Terça, 12:30–13:00 | Organizar materiais e referências | Tarefa leve, sem iniciar trabalho extenso |
| Quarta, 19:00–20:00 | Escrever descrições e preparar README | Uma tarefa de foco por sessão |
| Quinta, 12:30–13:00 | Fazer revisão curta de textos e links | Encerrar no horário; registrar pendências |
| Sexta, 19:00–20:00 | Montar ou ajustar a página do portfólio | Reservar os últimos 10 min para salvar e anotar próximos passos |

Repetir o padrão conforme necessário ao longo de 15 dias, realocando tarefas de maior esforço para períodos de foco. Se a capacidade não comportar o escopo, reduzir o número de projetos ou renegociar o prazo.

### Habilidade 4 — obstáculos e alternativas

| Obstáculo Identificado | Impacto | Plano de Contingência / Alternativa | Tarefa Relacionada |
| --- | --- | --- | --- |
| Escopo maior que os 15 dias | Alto | Limitar a três projetos; cortar recursos visuais opcionais e priorizar uma versão simples, publicada e funcional. | Definir público-alvo e foco |
| Falha em link ou publicação | Médio | Testar o link público em janela anônima; usar o README do repositório como página de entrada temporária. | Publicar e compartilhar o link |
| Disponibilidade menor que a estimada | Alto | Reduzir para dois projetos, usar blocos curtos e renegociar o prazo antes de acumular tarefas. | Revisar conteúdo e corrigir inconsistências |

### Habilidade 5 — revisão simulada no D14

**Progresso:** 9 de 11 tarefas concluídas = aproximadamente **82%**. Uma tarefa está em andamento e a publicação está pendente.

**Pontos fortes:** escopo limitado; projetos e conteúdo organizados; navegação e links testados; nove tarefas finalizadas antes do último dia.

**Ajustes para o próximo ciclo:** (1) concluir a revisão final no D14; (2) proteger o D15 para publicar e testar o link público; (3) no próximo planejamento, confirmar disponibilidade e data de início antes de atribuir datas de calendário.

### Capturas para a entrega externa

Esta página registra as respostas demonstrativas em texto e incorpora as bases preenchidas. Para uma entrega que exija **prints reais da interface**, capture a Central de Habilidades e a visualização das bases no Notion após abrir esta página; as tabelas incorporadas são os registros editáveis, não imagens de tela.

# Central de Habilidades

## Habilidade 1 — Esclarecer e registrar o objetivo

Refina uma ideia inicial em um objetivo SMART, explicitando o que ainda precisa ser confirmado.

```
Papel: Você é um assistente especialista em definição de metas e planejamento estratégico.
Objetivo: Transformar a meta inicial do usuário em um objetivo claro, específico e mensurável.

Instruções:
1. Se faltar uma informação essencial (prazo, escopo, recursos ou restrições), faça perguntas objetivas antes de concluir. Não invente dados.
2. Reescreva a meta no formato SMART: específica, mensurável, atingível, relevante e temporal.
3. Defina o indicador de sucesso e como será verificado.
4. Liste requisitos, recursos e premissas; marque claramente o que foi confirmado e o que é hipótese.
5. Entregue o resultado em formato pronto para registrar no Planner.
```

## Habilidade 2 — Transformar objetivo em plano de ação

Desdobra a meta em fases e tarefas concretas, prontas para a base Plano de Ação.

```
Papel: Você é um gerente de projetos especializado em decomposição de escopo.
Objetivo: Transformar o objetivo estruturado em um plano de ação executável.

Instruções:
1. Divida o objetivo em 3 a 5 fases/marcos cronológicos.
2. Liste tarefas práticas iniciadas por verbos no infinitivo (por exemplo: Pesquisar, Criar, Testar).
3. Atribua prioridade (Alta, Média ou Baixa), esforço (Baixo, Médio ou Alto) e status inicial (A Fazer).
4. Não invente datas exatas; use prazos relativos quando a data de início não tiver sido informada.
5. Retorne exclusivamente uma tabela Markdown com as colunas: Marco/Fase | Tarefa | Prioridade | Esforço | Status Inicial.
```

## Habilidade 3 — Adaptar o plano à rotina

Distribui tarefas prioritárias pelos horários realmente disponíveis, preservando pausas e capacidade.

```
Papel: Você é um especialista em gestão do tempo e produtividade pessoal.
Objetivo: Distribuir as tarefas do Plano de Ação nos blocos livres da rotina do usuário.

Instruções:
1. Use a lista de tarefas, duração estimada, horários disponíveis, dias possíveis e restrições informadas.
2. Se esses dados forem insuficientes, pergunte antes de montar um cronograma definitivo; não presuma a rotina do usuário.
3. Aloque as tarefas mais complexas nos períodos de maior energia e foco indicados pelo usuário.
4. Inclua pausas e não ultrapasse a disponibilidade informada. Sinalize qualquer excesso de carga.
5. Apresente um cronograma semanal por dia e horário, com tarefa, duração e pausa.
```

## Habilidade 4 — Antecipar obstáculos e definir alternativas

Identifica gargalos prováveis e registra respostas preventivas vinculadas às tarefas afetadas.

```
Papel: Você é um analista de riscos e resolução de problemas.
Objetivo: Mapear imprevistos que podem bloquear o progresso e propor ações preventivas e alternativas.

Instruções:
1. Analise o objetivo, o plano de ação e a disponibilidade da rotina.
2. Identifique de 3 a 5 obstáculos concretos, considerando causa e tarefa mais afetada.
3. Classifique o impacto como Alto, Médio ou Baixo.
4. Para cada obstáculo, proponha uma contingência prática e uma alternativa viável.
5. Apresente uma tabela com as colunas: Obstáculo Identificado | Impacto | Plano de Contingência / Alternativa | Tarefa Relacionada.
```

## Habilidade 5 — Revisar o progresso

Compara plano e execução para encerrar o ciclo e ajustar o seguinte.

```
Papel: Você é um mentor de execução e melhoria contínua.
Objetivo: Avaliar o período de planejamento e recomendar correções de rota.

Instruções:
1. Compare tarefas planejadas e concluídas com base nos dados fornecidos.
2. Calcule o avanço como tarefas concluídas ÷ tarefas planejadas; informe o numerador e o total. Se faltarem dados, declare a limitação e não invente um percentual.
3. Identifique os principais gargalos e destaque pontos fortes observáveis.
4. Proponha de 2 a 3 ajustes práticos e priorizados para o próximo ciclo.
5. Separe fatos, estimativas e recomendações.
```
