# Requisitos Funcionais

Essa seção da documentação tem como principal objetivo mapear todos os requisitos que foram combinados com o cliente durante o discovery do produto.
> _Extrair, Transformar e Carregar os dados de Unidades, Concessionárias, Contratos e Contas_

> _Relatório de consumo total de água mensal, anual e média_

> _Relatório de consumo total de energia mensal, anual e média_

> _Geração de alertas de consumo acima da média (acima da média dos últimos 3 meses)_

# Requisitos não funcionais

Desenvolver e aplicar uma esteira de DevOps de acordo com a solução proposta

## Extrair, Transformar e Carregar os dados de Unidades, Concessionárias, Contratos e Contas

Extrair, Transformar e Carregar os dados de Unidades, Concessionárias, Contratos e Contas é um processo de gerenciamento de dados que envolve a coleta de informações de várias fontes (extração), a limpeza e padronização desses dados para garantir consistência e integridade (transformação), e finalmente a inserção dos dados tratados em um sistema de destino como um data warehouse ou banco de dados centralizado (carga). Esse processo permite integrar dados de diferentes áreas, como as unidades operacionais, concessionárias que fornecem produtos ou serviços, contratos estabelecidos e contas financeiras, possibilitando uma visão consolidada e precisa para análises estratégicas e tomada de decisões informadas.

### Tarefas Relacionadas

XP-15 - Upload de arquivos

XP-27 - Cálculo de consumo

XP-14 - Modelagem do banco de dados

XP-28 - Tratamento de dados

## Relatório de consumo total de água e energia mensal, anual e média

O objetivo deste relatório é fornecer uma visão abrangente e detalhada sobre o consumo de água e energia, permitindo a análise de tendências e o acesso a métricas cruciais para a gestão eficiente dos recursos da organização.

### Tarefas Relacionadas

XP-17 - Métricas de energia

XP-16 - Métricas de água

XP-34 Dashboards

## Geração de alertas de consumo acima da média (acima da média dos últimos 3 meses)

O objetivo deste sistema é fornecer alertas automatizados para identificar consumos de água, energia ou gás que excedam a média dos últimos três meses, permitindo que analistas técnicos e financeiros da TecSUS tomem medidas proativas para investigar e corrigir possíveis anomalias.

### Tarefas Relacionadas

XP-25 - Registro de alerta no sistema

XP-26 - Envio de alerta no sistema

XP-29 - Conexão do sistema com o e-mail

## DEVOPS

### Tarefas relacionadas

XP-37 - Controle de Versionamento

XP-41 - Documentação

XP-48 - Implementação do processo de deploy automatizado

XP-51 - Teste de Integração

XP-38 - Teste de Unidade

XP-49 - Deploy do banco

XP-53 - CI

XP-47 - Validação e implementação do teste de qualidade de software


