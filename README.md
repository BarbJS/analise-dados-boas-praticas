# 🛒 Do primeiro clique à exploração do catálogo

Análise descritiva de sessões em uma loja virtual de vestuário para gestantes
---

Projeto acadêmico: MVP de Análise de Dados e Boas Práticas — Pós-graduação em Ciência de Dados & Analytics (12/2026).

Aluna: Bárbara Jaeger Specian

Notebook: [Abrir no Google Colab](https://colab.research.google.com/drive/1Bgw45TfsTQxVOFVHa_aTMsifWtWL26zc?usp=sharing)

---
## Contexto do projeto

Este MVP investiga o **tráfego e a navegação em e-commerce** a partir dos cliques registrados no catálogo de uma loja virtual de vestuário para gestantes. A análise usa o conjunto *Clickstream Data for Online Shopping*, do UCI Machine Learning Repository, que reúne 165.474 cliques distribuídos em 24.026 sessões, com registros de 1º de abril a 13 de agosto de 2008.

Neste projeto, tráfego significa o volume de sessões e cliques registrado. Cada linha da base representa um clique; cada sessão reúne os cliques de uma visita identificada no arquivo. A categoria de entrada é a do primeiro clique registrado na sessão e não necessariamente a página pela qual a pessoa chegou ao site.

O problema central é distinguir **onde a navegação registrada começa** de **como ela se desenvolve**. Uma categoria pode concentrar muitas entradas sem ter as sessões mais longas. Da mesma forma, uma sessão com muitos cliques pode incluir várias interações com o mesmo produto. Por isso, o estudo separa o volume de entradas, a profundidade da navegação, a circulação entre categorias e a variedade de produtos consultados. O foco é a exploração do catálogo, não o funil de compra.

---

## ❓ Hipóteses de pesquisa

1. **H1 — Profundidade da navegação:** como a distribuição do número de cliques e a proporção de sessões de um único clique variam conforme a categoria de entrada? A categoria que concentra mais sessões também apresenta maior profundidade?
2. **H2 — Circulação entre categorias:** em quais categorias de entrada foi mais frequente consultar pelo menos uma categoria diferente ao longo da sessão? Entre as sessões com segundo clique identificável, qual foi o destino mais frequente para cada categoria inicial?
3. **H3 — Sensibilidade à medida de exploração:** as categorias que se destacam pelo número de cliques também se destacam pelo número de produtos distintos? A troca de medida altera a ordenação, as diferenças ou os empates entre as categorias? Quantos cliques ocorreram além da primeira ocorrência de cada produto dentro da sessão?

---

## 🎯 Objetivos do MVP

**Objetivo geral:** construir um fluxo reproduzível de preparação e análise descritiva dos registros de navegação, usando a sessão como unidade principal para comparar como o catálogo foi explorado a partir de cada categoria de entrada.

**Objetivos específicos:**

- Verificar a cobertura temporal, o preenchimento dos campos, a validade dos identificadores e a integridade da sequência de cliques.
- Reconstruir cada sessão pelo campo `order`, sem usar a posição física das linhas no CSV para decidir a ordem. Identificar a categoria do primeiro clique e, quando aplicável, a do segundo.
- Comparar a profundidade por categoria de entrada, apresentando o tamanho de cada grupo, a distribuição de cliques e a proporção de sessões de um único clique.
- Distinguir a mudança de categoria em qualquer momento da sessão da transição imediata no segundo clique, explicitando o denominador de cada indicador.
- Comparar cliques e produtos distintos nas mesmas sessões, quantificar as interações além da primeira ocorrência de cada produto e verificar como a escolha da medida afeta a ordenação dos grupos.
- Documentar as decisões de preparação, as verificações de integridade e as limitações, sem treinar modelos nem tratar diferenças descritivas como evidência causal.

---

## 📦 Dataset e recorte

Clickstream Data for Online Shopping, UCI Machine Learning Repository, conjunto nº 553, licença CC BY 4.0. Disponível em: https://archive.ics.uci.edu/dataset/553/clickstream+data+for+online+shopping. 

O arquivo e-shop clothing 2008.csv reúne 165.474 cliques, 14 variáveis de origem e 24.026 sessões, de 1º de abril a 13 de agosto de 2008. A unidade de origem é o clique; a unidade principal de análise é a sessão. A categoria de entrada é a do primeiro clique registrado, não necessariamente a página de chegada.

---

## 🔎 Análise exploratória dos dados

A exploração foi feita em dois níveis: **clique**, para entender quais registros aparecem no catálogo, e **sessão**, para entender como as interações se distribuem ao longo de uma visita registrada. Essa distinção evita tratar uma categoria com muitos cliques como se ela necessariamente tivesse recebido mais entradas.

### 🧪 Qualidade dos registros e sequência de navegação

A base reúne 165.474 cliques em 24.026 sessões, com registros de 1º de abril a 13 de agosto de 2008. Nos critérios testados, não foram identificados campos ausentes, falhas de conversão, linhas duplicadas, posições repetidas nem lacunas na sequência de uma sessão. Isso permitiu reconstruir a ordem pelo campo `order`, sem renumerar cliques nem usar a posição física das linhas no CSV para desempatar. As verificações confirmam a consistência dos registros disponíveis, não que todas as interações realizadas no site tenham sido capturadas.

*No notebook: T1, T2 e T4.*

### 👖 Frequência das categorias no catálogo

Calças foi a categoria mais frequente no conjunto de cliques: 49.742 registros, ou 30,06% do total. Saias, blusas e *sale* tiveram participações próximas entre si, de 23,21% a 23,42%. Esse resultado conta todos os cliques, inclusive os de uma mesma sessão. Ele mostra onde as interações se concentraram no catálogo, mas não onde as sessões começaram: para responder a essa segunda pergunta, é preciso considerar apenas o primeiro clique de cada sessão.

*No notebook: T3 e Figura 1.*

### 🖱️ Sessões curtas e disponibilidade de um segundo clique

Das 24.026 sessões, 5.042 (20,99%) registraram um único clique, e 18.984 (79,01%) registraram dois ou mais. Esse diagnóstico mostrou por que nem todas as sessões podiam entrar na matriz de transição: uma sessão de um clique contribui para a descrição da profundidade, mas não tem um segundo clique para comparar com o primeiro. A ausência de um segundo clique registrado não comprova abandono.

*No notebook: T5.3 e Figura 2.*

### 📊 Distribuição de cliques e produtos distintos

| Medida por sessão | Média | Mediana | 1º–3º quartil | Percentil 99 | Máximo |
|---|---:|---:|---:|---:|---:|
| Cliques registrados | 6,89 | 4 | 2–8 | 42 | 195 |
| Produtos distintos | 6,17 | 4 | 2–8 | 35 | 168 |

As duas medidas tiveram a mesma mediana e os mesmos quartis, mas se afastaram na parte superior da distribuição. Os máximos ficaram bem acima do percentil 99, evidenciando uma cauda longa. Isso ajuda a entender por que o projeto usa medianas e quartis para descrever o centro das distribuições, sem deixar de apresentar as médias e os valores mais altos.

*No notebook: T5 e Figuras 3 e 5.*

### 🔁 Mais cliques não significam necessariamente mais variedade

A comparação das duas contagens dentro de cada sessão mostrou que uma visita com mais cliques pode registrar menos produtos distintos do que outra. Por exemplo, uma sessão teve 192 cliques em 134 códigos de produto, enquanto outra teve 185 cliques em 157 códigos. Essa diferença motivou a análise de H3: cliques medem o volume de interações; produtos distintos medem a variedade consultada. Cliques repetidos no mesmo código não são, por si só, duplicidades de registro.

*No notebook: Figura 4 e T6.2.*

### 📌 Identificação de valores altos

O diagnóstico usou o limite superior de 1,5 vez a amplitude interquartil acima do terceiro quartil. O limite foi de 17 nas duas medidas: 1.962 sessões (8,17%) tiveram mais de 17 cliques e 1.582 (6,58%) tiveram mais de 17 produtos distintos. As 1.582 também ultrapassaram o limite de cliques; portanto, foram 1.962 sessões sinalizadas em pelo menos uma medida, sem dupla contagem. A regra identifica valores altos, não erros. Nenhuma sessão foi removida no diagnóstico nem na análise principal.

*No notebook: T6, T6.1, Figura 5 e decisão D3.*

Nos critérios testados, não foram encontradas ausências, linhas duplicadas, posições repetidas nem lacunas nas sequências.

---

## 🛠️ Pré-processamento e análises adicionais

**D1 — Manter todos os cliques e ordenar pela posição registrada.** Para reconstruir a navegação, agruparam-se os cliques pelo identificador da sessão (`session ID`) e os ordenou pelo campo `order`. Foi usada a posição registrada dentro de cada sessão, e não a posição física das linhas no CSV. Assim, identificou-se a categoria do primeiro clique e, nas sessões com pelo menos dois cliques, a categoria do segundo. Antes de decidir se era necessário deduplicar registros, renumerar posições ou preencher lacunas, foi verificada a integridade das sequências. Não foram econtradas linhas integralmente duplicadas, posições inválidas ou repetidas, nem lacunas nas posições registradas. Como não havia evidência que justificasse essas correções, mantivemos os 165.474 cliques das 24.026 sessões. A ordenação mudou apenas a disposição das linhas na visão de trabalho, sem excluir, criar ou renumerar cliques. Essa verificação confirma a consistência da sequência no arquivo; por isso, a categoria de entrada corresponde à do primeiro clique registrado, não necessariamente à página pela qual o visitante chegou à loja.

*No notebook: T4 (diagnóstico) e seção 5.2, T8 (verificação antes e depois da ordenação).*

**D2 — Contar produtos distintos pelo código do modelo.** Para medir a variedade de produtos consultados, cada código de modelo foi contado uma única vez por sessão, mesmo quando apareceu em vários cliques. Isso não removeu cliques da base: as interações repetidas continuaram na contagem total de cliques e puderam ser analisadas separadamente em H3. O único código associado a mais de uma categoria foi `A18`, registrado em calças e saias. Como nenhuma sessão apresentou esse código nas duas
categorias, foram comparadas duas alternativas: usar apenas o código do modelo ou usar a combinação de categoria e código. A contagem de produtos distintos foi idêntica em todas as 24.026 sessões. Por isso, foi adotada a chave mais simples. O teste não permite afirmar que `A18` represente o mesmo produto nas duas categorias; mostra que essa ambiguidade não altera a medida de variedade por sessão nesta base.

*No notebook: seção 5.3, T4.1, T4.2 e T9.*

**D3 — Manutenção das sessões com contagens altas.** As 1.962 sessões sinalizadas pelo critério interquartil (8,17% da base) foram mantidas na análise principal. A sinalização indicou contagens altas, não registros inválidos: os diagnósticos não apontaram inconsistências que justificassem removê-las. Excluir essas sessões retiraria justamente as navegações mais longas e mudaria o conjunto de visitas que o estudo se propõe a descrever. A exclusão foi simulada apenas em uma **análise de sensibilidade**, sem alterar a base final. Nesse cenário, a média de cliques por sessão caiu de 6,89 para 4,87, enquanto a mediana permaneceu em 4. Para produtos distintos, a média caiu de 6,17 para 4,52 e a mediana passou de 4 para 3. A ordem das
categorias por frequência de entrada não mudou. Essa comparação mostra quais resumos globais são mais sensíveis à retirada das sessões longas.

*No notebook: seção 5.4, T10, T10.1 e T10.2.*

**D4 — Manter as variáveis nas unidades originais.** Como o MVP é descritivo e não treina modelos, mantivemos os resultados nas unidades em que podem ser interpretados diretamente: cliques, produtos distintos e preços em dólares (USD). Por exemplo, uma mediana de 4 cliques por sessão é mais fácil de interpretar na unidade original do que em uma escala padronizada. Também verificou-se se padronizar a contagem de cliques pela média e pelo desvio-padrão mudaria o diagnóstico de valores altos. A adronização
mudou a escala, mas o critério interquartil continuou sinalizando 1.962 sessões. Assim, padronizar não substituiria a decisão de D3 sobre manter essas sessões na análise principal. Em uma futura etapa de aprendizado de máquina, o escalonamento poderá ser reavaliado conforme o modelo escolhido; se for necessário, seus parâmetros deverão ser calculados apenas com os dados de treino.

*No notebook: seção 5.5, T11.*

---

## 📊 Respostas às perguntas

### H1 — Como a profundidade varia por categoria de entrada?

| Categoria de entrada | Sessões | % das sessões | Mediana de cliques | Sessões com um clique |
|---|---:|---:|---:|---:|
| Calças | 9.247 | 38,49% | 5 | 17,94% |
| Saias | 6.472 | 26,94% | 3 | 22,42% |
| Blusas | 4.445 | 18,50% | 3 | 26,32% |
| Sale | 3.862 | 16,07% | 4 | 19,73% |

Calças concentrou o maior volume de entradas, teve a maior mediana de cliques e registrou a menor proporção de sessões de um único clique. Já *sale*, apesar de ter o menor volume de entradas, apresentou a segunda maior mediana. Saias e blusas empataram na mediana, mas blusas teve maior proporção de sessões de um único clique. Esses resultados mostram por que vale olhar além da mediana: grupos com o mesmo valor central podem diferir na frequência de sessões curtas. Um único clique observado não comprova abandono.

*Evidência: T14 do notebook. O percentual de sessões de um único clique é calculado dentro de cada categoria de entrada.*

### H2 — Com que frequência as sessões mudam de categoria e para onde seguem?

Ao longo da sessão, **12.720 de 24.026 sessões (52,94%)** registraram pelo menos um clique posterior em uma categoria diferente da inicial. A mudança foi mais frequente nas sessões iniciadas em calças (58,45%), seguidas por *sale* (54,89%), blusas (51,36%) e saias (44,99%). Nesse indicador, sessões de um único clique contam como sessões sem mudança observada.

No segundo clique, a categoria de entrada foi o destino mais frequente nas quatro origens. Das 18.984 sessões com segundo clique identificável, **14.838 (78,16%)** permaneceram na categoria inicial nesse ponto. Quando se consideram apenas os destinos diferentes da origem, os mais frequentes em cada linha da matriz foram:

| Categoria inicial | Destino diferente mais frequente no segundo clique | % das sessões elegíveis da origem |
|---|---|---:|
| Calças | Saias | 7,64% |
| Saias | Calças | 7,75% |
| Blusas | Calças | 9,68% |
| Sale | Blusas | 9,26% |

Os percentuais da matriz usam todas as sessões da categoria inicial com segundo clique identificável, inclusive as que permaneceram na mesma categoria. Essa matriz responde **para onde a sessão seguiu imediatamente**; a análise da sessão inteira responde **se outra categoria foi consultada em algum momento**. São recortes diferentes e não devem ser interpretados como duas taxas calculadas sobre a mesma base.

*Evidência: T15, T15.1 e T15.2 do notebook.*

### H3 — A ordenação muda quando se contam produtos distintos em vez de cliques?

Sim, pela mediana: **calças deixa de liderar sozinha e passa a empatar com sale**. A mediana de calças foi de 5 cliques e 4 produtos distintos; em *sale*, foi de 4 nas duas medidas. Saias e blusas permaneceram empatadas em 3. Pela média, a ordem foi a mesma nas duas medidas: calças, *sale*, blusas e saias.

Nas mesmas 24.026 sessões, houve **17.129 cliques além da primeira ocorrência de cada código de produto dentro da sessão**, o equivalente a 10,35% dos cliques registrados. A proporção foi de 11,10% nas sessões iniciadas em calças, 10,49% em *sale* e 9,44% tanto em saias quanto em blusas. A mediana de cliques adicionais por sessão foi zero nas quatro categorias. Assim, as repetições aparecem no total agregado, mas não caracterizam a sessão mediana de nenhum grupo. Elas indicam que um código de produto apareceu mais de uma vez na sessão, não por que isso ocorreu.

*Evidência: T16 do notebook.*

---

## 🧭 Conclusão do trabalho

O MVP reconstruiu e verificou 24.026 sessões de navegação sem excluir os registros de contagens altas da análise principal, já que a exclusão de outliers retiraria justamente as navegações mais longas que o projeto busca descrever. O resultado central é que **volume de entradas, profundidade e variedade descrevem aspectos diferentes da exploração do catálogo**. Calças liderou em volume de entradas e mediana de cliques, mas *sale*, mesmo com o menor volume, ficou em segundo lugar em profundidade e empatou com calças quando a medida passou a ser a mediana de produtos distintos. A análise de circulação mostrou ainda que permanecer na categoria inicial no segundo clique não significa permanecer nela até o fim da sessão.

Os resultados descrevem o comportamento registrado em uma loja e em um período específicos. Não houve testes de hipótese nem treinamento de modelos, e os dados não permitem atribuir as diferenças à categoria de entrada, ao layout da loja ou à intenção dos visitantes. Também não é possível inferir abandono, tempo entre cliques ou conversão em compra. A principal contribuição do projeto é deixar o caminho entre a base original e as respostas verificável: as regras de ordenação, as decisões de preparação, os denominadores e as tabelas de apoio estão documentados no notebook.

 Em uma extensão de aprendizado de máquina, uma pergunta compatível com os dados seria prever a categoria do próximo clique e comparar o desempenho com uma referência simples, como prever a permanência na categoria atual. Isso seria um novo objetivo, distinto da análise descritiva entregue neste MVP.

---

## 🔮 Próximos passos: aprendizado de máquina

Como continuidade, seria possível identificar em que posição ocorre a primeira mudança de categoria e repetir as comparações de H1 a H3 sem as sessões sinalizadas, para verificar a sensibilidade dos achados por grupo. Este MVP também pode servir como etapa preparatória para modelos de navegação. As sessões já foram reconstruídas em ordem, o que permite separar os cliques conhecidos no momento da previsão dos eventos que ocorrem depois.

A extensão mais direta seria **prever a categoria do segundo clique** com base no primeiro, comparando o modelo com uma regra simples: prever que a sessão continua na categoria inicial. Também seria possível prever se haverá outro clique, se a sessão visitará uma categoria diferente ou quantos novos produtos ainda serão consultados.

---

## ▶️ Como reproduzir

1. Abra o notebook no Colab e execute todas as células em ordem, em um ambiente limpo e conectado.

2. A seção 3 baixa o pacote oficial, carrega o CSV e registra seu SHA-256. Não é necessário enviar o CSV manualmente.

3. Consulte as verificações e a exportação na seção 5.6, as tabelas T14 a T16 na seção 5.7 e as respostas finais na seção 6.

4. A rotina de exportação gera sessoes_preparadas.csv e manifesto_dados_preparados.json. O CSV original não precisa ser redistribuído.
