# ANÁLISE DE DADOS DE RH | POWER BI

## SOBRE O PROJETO
Este projeto consiste em um análise de dados de Recursos Humanos (RH), desenvolvida no Power BI, com o objetivo de explorar informações sobre os funcionários de uma organização.

A proposta é transformar uma base de dados em informações visuais que facilitem a compreensão do perfil dos colaboradores, da distribuição por gênero, da experiência profissional, da remuneração, das funções desempenhadas e de aspectos relacionados ao envolvimento e à disponibilidade dos funcionários. 

Além da construção do dashboard, o projeto envolveu etapas de preparação e transformação dos dados, criação de coluna, desenvolvimento em medidas utilizando DAX e organização dessas medidas em uma tabela específica.

O trabalho contempla, portanto, diferentes etapas do processo de análise de dados, desde a preparação das informações até a construção de indicadores e sua apresentação em um relatório interativo.

## OBJETIVO DA ANÁLISE
Explorar os dados de Recursos Humanos para responder a algumas perguntas:
- Qual é o perfil dos funcionários da organização?
- Como está distribuída a equipe entre homens e mulheres? 
- Qual é o tempo médio de experiência profissional?
- Qual é o indicador de remuneração dos colaboradores?   
- Quais funções possuem maior representatividade na organização?
- Como está distribuído o nível de envolvimento dos funcionários com o trabalho? 
- Quantos funcionários estão disponíveis para realizar horas extras?
- Como essas informações se comportam quando analisamos diferentes faixas etárias?
 
 ## TECNOLOGIAS E RECURSOS UTILIZADOS
 **Power BI:** Desenvolvimento do dashboard e visualizações interativas.
 **Power Query:** Preparação e transformação dos dados.
 **DAX:** Criação de medidas e cálculos personalizados.
**Modelagem de dados:** Organização dos dados e das medidas na análise.
**Coluna calculada:** Criação de um novo campo para complementar as informações da base.
**Tabela de medidas:** Organização centralizada das medidas DAX.

# DESENVOLVIMENTO TÉCNICO
## 1.PPREPARAÇÃO E TRANSFORMAÇÃO DOS DADOS - POWER QUERY
O Power Query foi utilizado na etapa de preparação dos dados, permitindo trabalhar a estrutura das informações antes de utilizá-las nas análises.

Essa etapa é fundamental em um projeto de BI, pois os dados precisam estar organizados para que os cálculos e indicadores apresentem resultados coerentes.

O processo de preparação dos dados faz parte do fluxo de trabalho conhecido como ETL (Extract, Transform, Load), que envolve extração, transformação e carregamento das informações.

## 2.CRIAÇÃO DE CÁLCULOS E INDICADORES - DAX
Um dos recursos importantes utilizados no projeto foi o DAX (Data Analysis Expressions), linguagem de fórmulas do Power BI utilizada para desenvolver cálculos e indicadores personalizados. 

Foram criadas medidas para alimentar os carttões e visualizações do dashboard.

Entre as medidas utilizadas estão:
- TotalFunc: cálculo do total de funcionários.
- TotalFem: cálculo do total de funcionários do sexo feminino.
- TotalMasc: cálculo do total de funcionários do sexo masculino.
- % Masculino: cálculo do percentual de participação masculina na equipe.
- % Feminino: cálculo do percentual de participação feminina na equipe.
- SalarioMedio: cálculo para média salarial.
- TotalFuncPromo: cálculo do total de funcionários elegível para promoção de cargo.
- TotalFunc_NaoPromo: cálculo do total de funcionários não elegível para promoção de cargo.
- % Promocao: cálculo percentual de funcionários elegível para promoção de cargo.
- % NaoPromocao: cálculo percentual de funcionários não elegível para promoção de cargo.

Além dessas, foram utilizados cálculos para apresentar indicadores de experiência profissional e distribuição dos funcionários nas visualizações.
As medidas permitem que os resultados sejam atualizados conforme os filtros e as segmentações aplicados ao relatório. 

## 3.CRIAÇÃO DE UMA TABELA EXCLUSIVA PARA MEDIDAS
Para melhorar a organização do modelo, foi criada uma tabela chamada Medidas.
Essa tabela funciona como um espaço específico para armazenar as medidas DAX desenvolvidas no projeto. 

Essa organização facilita a localização dos cálculos, melhora a estrutura do modelo e torna a manutenção mais simples, principalmente quando a quantidade de indicadores aumenta.

## 4.MEDIDAS DAX X COLUNAS CALCULADAS
Durante o desenvolvimento, foram utilizados dois recursos importantes do Power BI: medidas e colunas calculadas.

Embora ambos permitam realizar cálculos, possuem comportamentos diferentes.

**Colunas Calculadas:**
- São calculadas linha por linha.
- Seus resultados ficam armazenados no modelo de dados.
- Podem ser utilizados em filtros, segmentações e categorias de gráficos.

**Medidas:**
- São calculadas conforme o contexto da análise.
- Seus resultados respondem aos filtros applicados.
- São utilizadas principalmente para criar indicadores e agregações.

Compreender essa diferença é importante para escolher o recurso adequado para cada necessidade de análise. 

# EXPLORANDO OS DADOS
O dashboard foi organizado em quatro perspectativas, permitindo explorar diferentes características dos funconários. 

## 1.VISÃO GERAL DOS FUNCIONÁRIOS
Nesta primeira perspectiva, o objetivo é conhecer a composição da equipe por meio de indicadores gerais. 

São apresentados:
- Total de funcionários.
- Quantidade de funcionários do gênero masculino.
- Quantidade de funcionários do gênero feminino.
- Percentual de participação masculina e feminina.
- Experiência média em anos.

A distribuição permite visualizar a participação de cada gênero na composição da organização.
Outro indicador importante é a experiência média.
Essa informação oferece uma referência sobre o histórico profissional dos colaboradores e ajuda a compreender o perfil da equipe.

## 2.VISÃO DE REMUNERAÇÃO
Esta perspectiva apresenta o indicador de remuneração dos funcionários, permitindo observar os valores registrados na base de dados.
Esse indicador pode servir como ponto de partida para outras análises, como comparações salariais por função, gênero ou experiência profissional. 

## 3.VISÃO DA DISTRIBUIÇÃO POR FUNÇÃO
Nesta etapa, a análise explora a quantidade de funcionários distribuídos entre as diferentes funções profissionais existentes na organização.

O gráfico de barras permite comparar os cargos e identificar quais possuem maior ou menor representatividade na base de dados.

## 4.VISÃO DE ENVOLVIMENTO E DISPONIBILIDADE
Nesta última perspectiva, a análise explora dois aspectos relacionados aos funcionários: o nível de envolvimento com o trabalho e a disponibilidade para realizar horas extras.

A distribuição do envolvimento no trabalho permite visualizar como os colaboradores estão clasificados em relação ao indicador de envolvimento apresentado na base. 

A informação de horas extras permite compreender a disponibilidade declarada pelos colaboradores para atividades que demandem uma jornada adicional. 

# INTERATTIVIDADE DO RELATÓRIO
O dashboard possui um filtro de idade que permite selecionar uma faixa etária entre 18 e 60 anos.

Com esse recurso, é possível explrar os indicadores considerando diferentes grupos de idade e observar como os resultados se modificam conforme os filtros aplicados.
A utilização de segmentações permite que o próprio usuário investigue os dados, compare diferentes grupos e explore outras perspectivas da mesma base. 

# PRINCIPAIS APRENDIZADOS
O desenvolvimento deste projeto permitiu trabalhar diferentes recursos do Power BI, tanto na preparação e organização dos dados quanto na construção das visualizações.

Entre os principais conhecimentos aplicados estão:
- Preparação e transformação de dados com Power Query.
- Criação de coluna calculada.
- Desenvolvimento de medidas utiliando DAX.
- Criação e organização de uma tabela exclusiva para medidas.
- Compreensão da diferença entre medidas e colunas calculadas.
- Construção de indicadores de cálculos percentuais.
- Utilização de agregações para resumir informações.
- Construção de gráficos para comparação e distribuição de dados.
- Criação de filtros e segmentações interativas.
- Organização visual de um dashboard.

Além da aplicação técnica, o projeto permitiu compreender como diferentes indicadores podem ser combinados para construir uma visão mais ampla sobre uma organização. 

# CONSIDERAÇÕES FINAIS
A experiência reforçou a importância de compreender os dados antes de construir as visualizações, escolher os cálculos adequados para cada necessidade e apresentar os resultados de maneira clara.

Afinal, uma boa análise de dados não consiste apenas em apresentar números e gráficos, mas em transformar informações em conhecimento que facilite a compreensão de diferentes cenários.
















