## Contexto
[Tecsus](https://tecsus.com.br/)
A TecSUS realiza a coleta e processamento de contas de energia, água e gás para diversas empresas dos setores do atacado e varejo. Cada conta coletada precisa ter todos os seus campos digitados e salvos em banco de dados para eventuais consultas e análises técnicas/financeiras que podem trazer ao cliente oportunidades de redução de custos e alteração de contratos. 
Cada unidade do cliente pode possuir vários contratos (água, energia ou gás), cada contrato pode possuir uma ou mais contas (faturas de água, energia ou gás) por mês. Todos esses contratos estão ligados a uma concessionária de abastecimento. A Tecsus possuem uma base de dados de unidades, contratos, contas e concessionárias desestruturada em arquivo texto, a empresa tem interesse em aplicar técnicas de ETL e utilizar ferramentas de visualização de dados do mercado.

## Solução
A solução proposta é uma plataforma que receberá os dados, inicialmente via arquivo, onde os mesmos passaram por um tratamento e serão registrados em nosso data warehouse. Após esse tratamento teremos um envio de dados para um software de visualização de dados, onde será realizado a modelagem de relatórios que são de interesse do cliente. O software que será utilizado será o Power BI.  A esteira de nosso produto será a seguinte:Extração de Dados: A partir dos inputs de texto, os dados serão extraídos e convertidos em formato estruturado, como CSV ou JSON, para serem facilmente manipulados e transformados posteriormente.

## Requisitos Funcionais
Essa seção da documentação tem como principal objetivo mapear todos os requisitos que foram combinados com o cliente durante o discovery do produto.
> _Extrair, Transformar e Carregar os dados de Unidades, Concessionárias, Contratos e Contas_

> _Relatório de consumo total de água mensal, anual e média_

> _Relatório de consumo total de energia mensal, anual e média_

> _Geração de alertas de consumo acima da média (acima da média dos últimos 3 meses)_


## Backlog

> _ **Consumo de arquivo de dados**: Como Gestor Desejo um relatório com consumo total de energia mensal, anual e média Para que seja possível analisar as tendências e ter acesso a métricas importantes para o negócio._

> _ **Relatórios de Consumo Energia**: Como Gestor Desejo um relatório com consumo total de energia mensal, anual e média Para que seja possível analisar as tendências e ter acesso a métricas importantes para o negócio._

> _ **Relatórios de Consumo água**: Como Gestor Desejo um relatório com consumo total de água mensal, anual e média Para que seja possível analisar as tendências e ter acesso a métricas importantes para o negócio._

> _ **Alerta de Consumo**: Como um analista técnico/financeiro da TecSUS, Gostaria de receber alertas automatizados Para identificar consumos de água, energia ou gás que excedam a média dos últimos 3 meses De modo a poder tomar medidas proativas para investigar possíveis anomalias._

> _ **Cadastro de Concessionárias**: Como um funcionário da TecSUS responsável pelo gerenciamento de dados, Gostaria de cadastrar as concessionárias de abastecimento de energia, água e gás Para garantir que as informações estejam atualizadas e disponíveis para associação com os contratos e unidades dos clientes._

> _ **Cadastro de Contratos**: Como um colaborador da TecSUS encarregado do gerenciamento de contratos, Gostaria de registrar os contratos de fornecimento de energia, água e gás para cada cliente Para manter um registro organizado e preciso das obrigações contratuais e dos serviços prestados._

> _ **Cadastro de Unidades**: Como um membro da equipe da TecSUS encarregado da gestão de unidades dos clientes, Gostaria de cadastrar as unidades dos clientes, identificando-as por localização e características específicas Para organizar os dados e facilitar a associação com os contratos e as contas de consumo de energia, água e gás._

> _ **Controle de Usuários**: Como membro da equipe da TecSUS encarregado da gestão de unidades dos clientes, gostaria de cadastrar usuários no sistema para que seja possível liberar acessos a novos usuários da empresa._

## Product Backlog
<div>
  <table>
    <tr>
      <td><b>Ranking</b></td>
      <td><b>Backlog</b></td>
      <td><b>Pioridade</b></td>
      <td><b>User Story</b></td>
      <td><b>Requisito</b></td>
    </tr>
    <tr>
      <td>1</td>
      <td>Consumo de arquivo de dados</td>
      <td>Alta</td>
      <td>Como Gestor Desejo um relatório com consumo total de energia mensal, anual e média Para que seja possível analisar as tendências e ter acesso a métricas importantes para o negócio</td>
      <td>Extrair, Transformar e Carregar os dados de Unidades, Concessionárias, Contratos e Contas</td>
    </tr>
    <tr>
      <td>2</td>
      <td>Relatórios de Consumo Energia</td>
      <td>Alta</td>
      <td>Como Gestor Desejo um relatório com consumo total de energia mensal, anual e média Para que seja possível analisar as tendências e ter acesso a métricas importantes para o negócio.</td>
      <td>Relatório de consumo total de energia mensal, anual e média</td>
    </tr>
    <tr>
      <td>3</td>
      <td>Relatórios de Consumo água</td>
      <td>Alta</td>
      <td>Como Gestor Desejo um relatório com consumo total de água mensal, anual e média Para que seja possível analisar as tendências e ter acesso a métricas importantes para o negócio.</td>
      <td>Relatório de consumo total de água mensal, anual e média</td>
    </tr>
    <tr>
      <td>4</td>
      <td>Alerta de Consumo</td>
      <td>Alta</td>
      <td>Como um analista técnico/financeiro da TecSUS, Gostaria de receber alertas automatizados Para identificar consumos de água, energia ou gás que excedam a média dos últimos 3 meses De modo a poder tomar medidas proativas para investigar possíveis anomalias.</td>
      <td>Geração de alertas de consumo acima da média (acima da média dos últimos 3 meses)</td>
    </tr>
    <tr>
      <td>5</td>
      <td>Cadastro de Concessionárias</td>
      <td>Média</td>
      <td>Como um funcionário da TecSUS responsável pelo gerenciamento de dados, Gostaria de cadastrar as concessionárias de abastecimento de energia, água e gás Para garantir que as informações estejam atualizadas e disponíveis para associação com os contratos e unidades dos clientes.</td>
      <td>Extrair, Transformar e Carregar os dados de Unidades, Concessionárias, Contratos e Contas</td>
    </tr>
    <tr>
      <td>6</td>
      <td>Cadastro de Contratos</td>
      <td>Média</td>
      <td>Como um colaborador da TecSUS encarregado do gerenciamento de contratos, Gostaria de registrar os contratos de fornecimento de energia, água e gás para cada cliente Para manter um registro organizado e preciso das obrigações contratuais e dos serviços prestados.</td>
      <td>Extrair, Transformar e Carregar os dados de Unidades, Concessionárias, Contratos e Contas</td>
    </tr>
    <tr>
      <td>7</td>
      <td>Controle de Usuários</td>
      <td>Baixa</td>
      <td>Como um membro da equipe da TecSUS encarregado da gestão de unidades dos clientes, Gostaria de cadastrar as usuários no sistema para que seja possível liberar acessos a novos usuários da empresa.</td>
      <td>Extrair, Transformar e Carregar os dados de Unidades, Concessionárias, Contratos e Contas</td>
    </tr>
  </table>
</div>
