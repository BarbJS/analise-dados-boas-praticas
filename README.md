# 🛒 Do primeiro clique à exploração do catálogo

Análise descritiva de sessões em uma loja virtual de vestuário para gestantes
---

Projeto acadêmico: MVP de Análise de Dados e Boas Práticas — Pós-graduação em Ciência de Dados & Analytics.

Notebook: [Abrir no Google Colab](https://colab.research.google.com/drive/1Bgw45TfsTQxVOFVHa_aTMsifWtWL26zc?usp=sharing)

---
## Contexto do projeto

Este MVP investiga o **tráfego e a navegação em e-commerce** a partir dos cliques registrados no catálogo de uma loja virtual de vestuário para gestantes. A análise usa o conjunto *Clickstream Data for Online Shopping*, do UCI Machine Learning Repository, que reúne 165.474 cliques distribuídos em 24.026 sessões, com registros de 1º de abril a 13 de agosto de 2008.

Neste projeto, tráfego significa o volume de sessões e cliques registrados, não a origem das visitas nem o número de pessoas que acessaram a loja. Cada linha da base representa um clique; cada sessão reúne os cliques de uma visita identificada no arquivo. A categoria de entrada é a do primeiro clique registrado na sessão e não necessariamente a página pela qual a pessoa chegou ao site.

O problema central é distinguir **onde a navegação registrada começa** de **como ela se desenvolve**. Uma categoria pode concentrar muitas entradas sem ter as sessões mais longas. Da mesma forma, uma sessão com muitos cliques pode incluir várias interações com o mesmo produto. Por isso, o estudo separa o volume de entradas, a profundidade da navegação, a circulação entre categorias e a variedade de produtos consultados. O foco é a exploração do catálogo, não o funil de compra.

## ❓ Hipóteses de pesquisa

1. **H1 — Profundidade da navegação:** como a distribuição do número de cliques e a proporção de sessões de um único clique variam conforme a categoria de entrada? A categoria que concentra mais sessões também apresenta maior profundidade?
2. **H2 — Circulação entre categorias:** em quais categorias de entrada foi mais frequente consultar pelo menos uma categoria diferente ao longo da sessão? Entre as sessões com segundo clique identificável, qual foi o destino mais frequente para cada categoria inicial?
3. **H3 — Sensibilidade à medida de exploração:** as categorias que se destacam pelo número de cliques também se destacam pelo número de produtos distintos? A troca de medida altera a ordenação, as diferenças ou os empates entre as categorias? Quantos cliques ocorreram além da primeira ocorrência de cada produto dentro da sessão?

## 🎯 Objetivos do MVP

**Objetivo geral:** construir um fluxo reproduzível de preparação e análise descritiva dos registros de navegação, usando a sessão como unidade principal para comparar como o catálogo foi explorado a partir de cada categoria de entrada.

**Objetivos específicos:**

- Verificar a cobertura temporal, o preenchimento dos campos, a validade dos identificadores e a integridade da sequência de cliques.
- Reconstruir cada sessão pelo campo `order`, sem usar a posição física das linhas no CSV para decidir a ordem. Identificar a categoria do primeiro clique e, quando aplicável, a do segundo.
- Comparar a profundidade por categoria de entrada, apresentando o tamanho de cada grupo, a distribuição de cliques e a proporção de sessões de um único clique.
- Distinguir a mudança de categoria em qualquer momento da sessão da transição imediata no segundo clique, explicitando o denominador de cada indicador.
- Comparar cliques e produtos distintos nas mesmas sessões, quantificar as interações além da primeira ocorrência de cada produto e verificar como a escolha da medida afeta a ordenação dos grupos.
- Documentar as decisões de preparação, as verificações de integridade e as limitações, sem treinar modelos nem tratar diferenças descritivas como evidência causal.

## 📦 Dataset e recorte

Clickstream Data for Online Shopping, UCI Machine Learning Repository, conjunto nº 553, licença CC BY 4.0. Disponível em: https://archive.ics.uci.edu/dataset/553/clickstream+data+for+online+shopping. 

O arquivo e-shop clothing 2008.csv reúne 165.474 cliques, 14 variáveis de origem e 24.026 sessões, de 1º de abril a 13 de agosto de 2008. A unidade de origem é o clique; a unidade principal de análise é a sessão. A categoria de entrada é a do primeiro clique registrado, não necessariamente a página de chegada.

## 🔎 Análise exploratória

Calças respondeu por 49.742 cliques (30,06%). Esse percentual tem como denominador todos os cliques, não as sessões.

As medianas globais de cliques e produtos distintos foram ambas 4. Os máximos foram 195 cliques e 168 produtos distintos, mostrando a cauda longa das distribuições.

5.042 sessões (20,99%) registraram um único clique; 18.984 (79,01%) registraram pelo menos dois.

Nos critérios testados, não foram encontradas ausências, linhas duplicadas, posições repetidas nem lacunas nas sequências.

## 🛠️ Pré-processamento e análises adicionais

Decisão 1 — Preservação e ordem: os registros foram mantidos e organizados por session ID e order. A carga original foi preservada; a tipagem e a criação da data foram feitas na cópia de trabalho.

Decisão 2 — Chave de produto: a contagem usa o código do modelo. O código A18 apareceu em duas categorias, mas nunca nas duas dentro da mesma sessão. Usar categoria + código não alterou a contagem em nenhuma sessão.

Decisão 3 — Valores altos: as 1.962 sessões sinalizadas (8,17%) foram mantidas. Na análise de sensibilidade, a exclusão reduziria a média de cliques de 6,89 para 4,87, mas a mediana permaneceria em 4 e a ordem das categorias por frequência de entrada não mudaria. Essa verificação não foi uma repetição completa das análises H1–H3.

Decisão 4 — Escala: manteve-se a unidade original. A padronização avaliada não alterou o total de sessões sinalizadas pelo critério interquartil.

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

## 🧭 Conclusão do trabalho

O MVP reconstruiu e verificou 24.026 sessões de navegação sem excluir os registros de contagens altas da análise principal. O resultado central é que **volume de entradas, profundidade e variedade descrevem aspectos diferentes da exploração do catálogo**. Calças liderou em volume de entradas e mediana de cliques, mas *sale*, mesmo com o menor volume, ficou em segundo lugar em profundidade e empatou com calças quando a medida passou a ser a mediana de produtos distintos. A análise de circulação mostrou ainda que permanecer na categoria inicial no segundo clique não significa permanecer nela até o fim da sessão.

Os resultados descrevem o comportamento registrado em uma loja e em um período específicos. Não houve testes de hipótese nem treinamento de modelos, e os dados não permitem atribuir as diferenças à categoria de entrada, ao layout da loja ou à intenção dos visitantes. Também não é possível inferir abandono, tempo entre cliques ou conversão em compra. A principal contribuição do projeto é deixar o caminho entre a base original e as respostas verificável: as regras de ordenação, as decisões de preparação, os denominadores e as tabelas de apoio estão documentados no notebook.

Como continuidade, seria possível identificar em que posição ocorre a primeira mudança de categoria e repetir as comparações de H1 a H3 sem as sessões sinalizadas, para verificar a sensibilidade dos achados por grupo. Em uma extensão de aprendizado de máquina, uma pergunta compatível com os dados seria prever a categoria do próximo clique e comparar o desempenho com uma referência simples, como prever a permanência na categoria atual. Isso seria um novo objetivo, distinto da análise descritiva entregue neste MVP.

## ▶️ Como reproduzir

1. Abra o notebook no Colab e execute as células em ordem, em um ambiente limpo.

2. A seção 3 baixa o pacote oficial, carrega o CSV e registra seu SHA-256. Não é necessário enviar o CSV manualmente.

3. Consulte as verificações e a exportação na seção 5.6, as tabelas T14 a T16 na seção 5.7 e as respostas na seção 6.

4. A rotina de exportação gera sessoes_preparadas.csv e manifesto_dados_preparados.json. O CSV original não precisa ser redistribuído.
