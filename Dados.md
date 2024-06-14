# Planejamento

### Modelagem de Banco de Dados

### **Sprint 1**

[YouTrack](https://alan.youtrack.cloud/issue/XP-14/Modelagem-do-Banco-de-Dados)

<details>

* **Estudos**: Para a aplicação, utilizamos nossos conhecimentos passados nos semestres anteriores, para podermos entender e desenvolver o DML
de acordo com os padrões que já conhecemos.

* **Desenvolvimento**: Ao receber o documento da Tecsus para análise dos dados, precisamos verificar quais as colunas mais importantes para desenvolvermos as tabelas para o Banco de Dados, foi criado um DML inicial para as Contas de Água e de Luz.

![modelo_logico_tecsus](https://github.com/Data-Team23/Tecsus/assets/93294327/4e51b7ca-efd3-4a69-b18e-8aee41c439e7)

* **Minhas Dificuldades**: Nosso maior desafio foi, pelos arquivos terem muitas colunas e muitas informações, decidir quais eram os itens mais importantes
das tabelas, e defini-las com o cliente.

* **Quantas pessoas foram necessárias para finalizar**: Duas, Murilo e Tobias.

</details>


## Modelo Estrela

### **Sprint 2**

[YouTrack](https://alan.youtrack.cloud/issue/XP-33/Modelagem-Estrela)

<details>

* **Estudos**: A Modelagem Estrela foi passada na disciplina de Projeto de Datawarehouse, então os estudos se basearam no que foi passado em aula.

* **Desenvolvimento**:

Ao criarmos as tabelas iniciais, começamos a analisar um modelo de Data Warehouse para aplicarmos, decidimos usar o modelo Estrela, fizemos as junções no modelo e criamos as tabelas para o modelo, foi decidido um modelo estrela para cada tipo de conta.

![modelo_esrt_tecsus](https://github.com/Data-Team23/Tecsus/assets/93294327/d267c152-6c22-4fe0-81ea-ea073f64a359)

* **Minhas Dificuldades**: Entender a necessidade do cliente para chegar em um modelo mais adequado.

* **Quantas pessoas foram necessárias para finalizar**: Duas, Murilo e Tobias.

</details>


### Desenvolvimento dos Relatórios | Tecsus

### **Sprint 2**

[YouTrack](https://alan.youtrack.cloud/issue/XP-34/Versionamento-dos-Dashboards)

<details>
<summary>Detalhes</summary>


* **Estudos**: Para a aplicação, utilizamos o conhecimento adquirido nas aulas da professora Juliana sobre Projeto de Data Warehouse. Implementamos e aplicamos os conceitos do modelo estrela, que impactam diretamente na modelagem da fonte de dados do Dashboard. Além disso, realizamos uma análise junto ao cliente para entender as necessidades específicas das visões que atenderiam aos seus requisitos.


* **Desenvolvimento**: 

**Documentação | Dashboard Power BI**


Foram desenvolvidos em Tasks separadas, é a task do Youtrack que esta representada é a do Versionamento dos Dashs que é a versão final do Relatório.
Para isso segue a abaixo o detalhamento do desenvolvimento.

* Objetivo
O objetivo do Dashboard é fornecer insights sobre as contas de Água e Energia para o cliente (Tecsus), permitindo que tenham visibilidade de seus contratos e faturas. Isso possibilita tomadas de decisões mais assertivas, baseadas nos dados disponíveis.

* Fonte de Dados
As principais fontes de dados são baseadas nas quatro planilhas fornecidas pelo cliente, que já estão armazenadas em nosso banco de dados.

**Visões** 

**Relatório de Água** | [YouTrack](https://alan.youtrack.cloud/issue/XP-16/Metricas-de-Agua)<br>
**Especificações**
* BigNumbers: Apresenta os principais números do relatório logo no painel superior, incluindo dados como Consumo de Água em m³, Consumo de Esgoto em m³, Faturamento de Água, Faturamento de Esgoto, entre outros.

**Gráficos**
- **Gráfico de barras comparativo:** Compara o consumo em m³ de água versus esgoto mês a mês.
- **Gráfico de linhas:** Mostra a média do consumo em m³ de água versus esgoto mês a mês.
- **Gráfico de barras:** Exibe o faturamento mensal das faturas de água mês a mês.
- **Gráfico de área:** Apresenta a média do faturamento mensal das faturas de água mês a mês.

**Filtros**
Os filtros facilitam caso o usuário queira visualizar uma informação específica. Todos os gráficos contêm ToolTips, possibilitando um drill-down nos dados relacionados.

---

**Relatório de Energia** | [YouTrack](https://alan.youtrack.cloud/issue/XP-17/Metricas-de-Energia)<br>
*Especificações
- **BigNumbers:** Apresenta os principais números do relatório no painel superior, incluindo dados como Demanda em KW e Faturamento em Reais.

**Gráficos**
- **Gráfico de barras comparativo:** Exibe o consumo em KW mês a mês.
- **Gráfico de barras:** Mostra o faturamento mensal das faturas de energia mês a mês.
- **Gráfico de área:** Apresenta a média do consumo em KW mês a mês.
- **Gráfico de área:** Exibe a média do faturamento.

**Filtros**
Os filtros facilitam caso o usuário queira visualizar uma informação específica. Todos os gráficos contêm ToolTips, possibilitando um drill-down nos dados relacionados.


-------

__Minhas dificuldades :__ As minhas maiores dificuldades foram o alinhamento da fonte de dados que recebemos do cliente e como iria ser aplicado essa visão no Dashboard.

__Quantas pessoas foram necessárias para finalizar:__ Duas pessoas.

</details>

