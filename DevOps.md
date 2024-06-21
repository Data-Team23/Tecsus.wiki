# Orientação

Essa página será dedicada à escrita da documentação da parte de DevOps.

### Integração Contínua
[YouTrack](https://alan.youtrack.cloud/issue/XP-36)
#### Sprint 3

<details>
<summary>Saiba mais</summary>

* **Estudos**: Para implementação estudamos os principais aspectos da integração contínua, abordando a automatização de processos da aplicação, que garantem a qualidade e escalabilidade da aplicação. Referências utilizadas: [Github actions](https://docs.github.com/pt/actions), [Continuous Integration from Martin Fowler](https://martinfowler.com/articles/continuousIntegration.html).

* **Desenvolvimento**: Descrevemos as etapas de integração contínua da nossa aplicação utilizando o Github e GitHub Actions, que cobre tanto o back-end em Django quanto o front-end em Vue.js. Utilizamos o GitHub Actions para automatizar o build, testes e o deployment das nossas aplicações, devido a sua integração nativa com o GitHub, facilitando a configuração e uso, garantindo que o processo de integração seja contínuo e confiável.

    **Configuração de workflow:** Para configurar um workflow de integração contínua, criamos o diretório “.github/workflows” na raiz do repositório, este diretório será direcionada para a criação dos workflows de integração contínua. Para o desenvolvimento do workflow, criamos um arquivo com extensão .yml dentro deste diretório, com os scripts necessários para a execução dos jobs.
    Criamos arquivos separadamente para os workflows, contendo um arquivo para cada repositório(backend e frontend).

    **Exemplo de workflow para o backend(Django)**

    **Nome:** Build e Testes Unitários

    Este job é projetado para automatizar a construção e testes unitários do projeto. Ele é acionado em push para branches de features e em pull requests para as branches dev. O job realiza várias etapas para garantir que todas as alterações no código sejam testadas e compiladas de forma contínua e automática.

    **Arquivo:** .github/workflows/build-unit-test.yml.
    ```yaml
    name: Build and Unit Test Pipeline

    on:
    push:
        branches:
        - "*"

    pull_request:
        branches:
        - "dev"

    jobs:
    build-unit-tests:
        name: Build and Unit Test
        runs-on: ubuntu-latest

        steps:
        - name: Checkout repository
            uses: actions/checkout@v4

        - name: Set up Python
            uses: actions/setup-python@v4
            with:
            python-version: 3.10.5
        - name: Activate enviroment
            run: |
            python -m venv venv
            source venv/bin/activate
            working-directory: tecsus
        
        - name: Build project and Verify dependencies
            run: |
            docker-compose build
            working-directory: tecsus

        - name: Run Migrations
            run: |
            docker-compose run web python manage.py makemigrations
            docker-compose run web python manage.py migrate
            working-directory: tecsus
            
        - name: Run Unit Tests
            run: |
            docker-compose run web pytest
            working-directory: tecsus
    ```
    **Steps**
    * *Checkout do repository*: Faz o checkout do repositório para a máquina virtual do GitHub Actions.
    * *Setup Python*: Configura o ambiente Python com a versão especificada.
    * *Activate environment*: Cria e ativa um ambiente virtual Python.
    * *Build project and Verify dependencies*: Constrói a aplicação e verifica as dependências utilizando Docker compose.
    * *Run migrations*: Executa as migrações do banco de dados para garantir que o esquema esteja atualizado.
    * *Run Unit Tests*: Executa os testes unitários utilizando ‘pytest’ dentro de um container Docker.


    **Exemplo de workflow para o frontend(Vue)**

    Este Job é projetado para a construção e testes unitários do projeto. Ele é acionado em push para qualquer branch e em pull requests para as branches dev. O job realiza várias etapas para garantir que todas as alterações no código sejam testadas e compiladas de forma contínua e automática.

    **Arquivo:** .github/workflows/build-unit-test.yml.
    ```yaml
    name: Build and Unit Test Pipeline

    on:
    push:
        branches:
        - "*"

    pull_request:
        branches:
        - "dev"

    jobs:
    build-unit-test: 
        name: Build and Unit Test
        runs-on: ubuntu-latest

        steps:
        - name: Checkout repository
            uses: actions/checkout@v4

        - name: Setup Node.js
            uses: actions/setup-node@v4
            with:
            node-version: 18

        - name: Install dependencies
            run: npm install
        
        - name: Run Build Project
            run: npm run build
        
        - name: Run Unit Tests
            run: npm run test
    ```
    **Steps**
    * *Checkout do repository*: Faz o checkout do repositório para a máquina virtual do GitHub Actions.
    * *Setup Node.js*: Configura o ambiente NodeJS com a versão especificada.
    * *Install dependencies*: Instala as dependências do projeto utilizando npm, para posteriormente utilizarmos para rodar os testes.
    * *Run Build Project*: Constrói a aplicação utilizando o comando ‘npm run build’.
    * *Run migrations*: Executa as migrações do banco de dados para garantir que o esquema esteja atualizado.
    * *Run Unit Tests*: Executa os testes unitários utilizando ‘npm run test’.

* **Minhas maiores dificuldades**: A maior dificuldade na implementação da integração contínua foi garantir que os workflows funcionassem de maneira consistente e integrada para ambos os ambientes de desenvolvimento. A complexidade de configurar corretamente os ambientes de execução, gerenciar dependências específicas para cada stack tecnológica e assegurar que todos os testes rodassem sem problemas exigiu um esforço considerável.

* **Quantas pessoas foram necessárias para finaliza**: Apenas uma.
</details>


----------------

### Controle de Versionamento

<details>

* **Estudos**:Para compreender e aplicar o tópico sobre Controle de Versionamento, é importante estudar os seguintes conceitos e práticas:
Git: Entender o funcionamento básico do sistema de controle de versão Git, incluindo comandos essenciais para criar, gerenciar e colaborar em repositórios de código.
Git Flow: Conhecer o modelo de branching Git Flow, que define uma estrutura de branches para gerenciar o fluxo de trabalho em um projeto Git, incluindo as branches principais (main e development) e branches de feature.
Branches: Compreender o propósito de cada tipo de branch (main, development e feature) e como utilizar corretamente cada uma delas para desenvolver e integrar novas funcionalidades.
Workflow de Desenvolvimento: Seguir um workflow de desenvolvimento padrão, que inclui passos como atualização do branch local, criação de novos branches de feature, implementação de mudanças, commits, verificação de mudanças, envio de commits para o repositório remoto e integração de branches.
Padronização de Commits: Utilizar padrões de mensagens de commit, como o padrão Conventional Commits, para garantir consistência e clareza nas mensagens de commit. Além disso, configurar ferramentas como Commitizen e Husky para facilitar o processo de criação de commits padronizados.
Revisão de Código e Testes: Estabelecer práticas de revisão de código e realização de testes de integração antes da mesclagem de branches, garantindo a qualidade e integridade do código.
Integração Contínua: Entender como a integração contínua (CI) pode ser integrada ao processo de controle de versionamento para automatizar tarefas como testes automatizados e validação de código.

* **Desenvolvimento**: A seguir está o passo a passo de como foi desenvolvido
**Controle de Versionamento e Fluxo de Trabalho para Desenvolvimento**
Este documento estabelece as diretrizes e procedimentos a serem seguidos pelo time de desenvolvimento durante o controle de versionamento e fluxo de trabalho. Seguir essas práticas contribuirá para uma colaboração eficiente, garantindo a integridade do código e facilitando a manutenção do projeto.

**Estrutura do Git Flow:**

* **main**: Branch principal contendo o código estável e pronto para produção.

* **development**: Branch para integração de código e onde são realizados os testes de integração.

   * **Origem**: Nasce da branch main.

* **features**: Branches criadas para desenvolver novas funcionalidades ou correções.

   * **Origem**: Nasce da branch development.

Cada feature deve ser integrada ao branch development antes de ser mesclada ao branch main.

**Passo a Passo**

* Atualização do Branch Local: Antes de iniciar qualquer trabalho, é essencial garantir que o branch local esteja sincronizado com o branch remoto de development.
Comando:
`git pull origin development`

* Criação de Novo Branch de Feature: Para cada nova funcionalidade ou tarefa, criar um novo branch seguindo o padrão xp-(numero_card)-(um_titulo).
Exemplo:
`git checkout -b xp-123-nova_feature`

* Implementação das Mudanças: Realizar as modificações necessárias no código, seguindo as diretrizes estabelecidas.

* Adição de Arquivos Modificados: Adicionar os arquivos modificados ao stage para preparação do commit.
Comando:
`git add <nome_do_arquivo>`

* Criação de Commit: Criar um commit com uma mensagem clara e descritiva, utilizando a normalização do Commitizen.
Comando:
`npm run commit`

![image](https://github.com/Data-Team23/Tecsus/assets/143366830/9f264ba0-43e9-47c3-9d67-a2ce3fe189f8)


* Verificação das Mudanças: Antes de enviar as alterações, verificar o status e diferenças com os comandos git status e git diff para garantir que tudo está correto.
Comandos:
`git status`
`git diff`

* Envio do Commit para o Repositório Remoto: Após a verificação, enviar o commit para o repositório remoto.
Comando:
`git push origin <nome_do_branch>`

* Integração do Branch de Feature ao Development: Criar um pull request para mesclar o branch de feature ao branch development. Realizar a revisão de código e testes de integração. Após aprovação, mesclar o branch de feature ao branch development.

* Integração do Branch Development ao Main: Quando todas as features planejadas estiverem integradas e testadas no branch development, criar um pull request para mesclar o branch development ao branch main. Após a aprovação final e testes de regressão, mesclar o branch development ao branch main.

**Padronização de Commits**

* Instalação e Configuração dos Módulos: Instalar e configurar os módulos Commitizen e Husky em ambos os ambientes de desenvolvimento.
Comandos:
`npm install commitizen -D`
`npm install husky -D`
`npx husky install`

* Configuração do Commitizen: Inicializar o Commitizen no projeto.
Comando:
`npx commitizen init cz-conventional-changelog --save-dev --save-exact`

* Configuração do Husky: Configurar Husky para executar a verificação de commit durante o pré-commit.
Comando:
`npx husky add .husky/pre-commit "npm run commit"`

* Integração do Husky com Commitizen: Se a verificação de estilo for aprovada, o Husky permitirá prosseguir para a etapa de commit definida pelo Commitizen.

* Requisito do Cliente:
Essa coluna servirá para a identificação com o requisito que foi definido junto ao cliente.

![image](https://github.com/Data-Team23/Tecsus/assets/143366830/bb3f51d4-9be4-436c-95dd-430e8e5ea3a5)


* **Minhas dificuldades** : A principal dificuldade foi o alinhamento entre os processos posteriores e fazer com que todos sigam o padrão pré-definido


* **Quantas pessoas foram necessárias para finaliza**: Apenas uma.
</details>
----------------

### Cenários de Testes Unitários

<details>

* **Estudos:** No back-end Django, o Pytest é a ferramenta de teste unitário escolhida. Para utilizá-lo, é necessário entender como instalar e configurar o Pytest no ambiente de desenvolvimento do projeto Django. Além disso, é fundamental aprender a escrever testes unitários eficazes para os diferentes componentes do aplicativo, como models, views e serializers. Isso envolve entender como simular comportamentos específicos usando mocks, como testar requisições HTTP e como verificar se o comportamento esperado está ocorrendo.

No front-end Vue.js, a combinação de Vue Test Utils e Jest é utilizada para testes unitários. É importante aprender como instalar e configurar o Jest em um projeto Vue.js, além de entender como utilizar o Vue Test Utils para montar e testar componentes Vue.js. Isso inclui testar interações do usuário, manipulação do DOM e requisições assíncronas. Também é necessário compreender como estruturar os arquivos de teste, incluindo a organização em pastas e a criação de arquivos com extensão .spec.js.

O Test-Driven Development (TDD) é uma abordagem fundamental para desenvolvimento de software que é aplicável tanto no back-end quanto no front-end. Com TDD, os testes unitários são escritos antes da implementação do código, o que ajuda a garantir que o código produzido atenda aos requisitos especificados. Isso requer uma compreensão dos princípios do TDD, incluindo o ciclo de desenvolvimento de teste, falha, passagem e refatoração.

Além disso, a configuração de rotas para desenvolvimento de testes no front-end Vue.js é uma consideração importante. Isso envolve organizar os testes unitários em uma estrutura de pastas adequada, criar arquivos de teste com extensão .spec.js e configurar scripts de teste no arquivo package.json. Com essa configuração adequada, os testes unitários podem ser executados de forma eficiente durante o desenvolvimento.

* **Desenvolvimento:** A seguir está o passo a passo para o desenvolvimento dos testes

Este documento descreve os cenários de testes unitários para o desenvolvimento de um sistema que envolve uma aplicação back-end em Django e uma aplicação front-end em Vue.js. Serão utilizadas as ferramentas Pytest para testes no back-end e Vue Test Utils em conjunto com Jest para testes no front-end.

---

**Back-End (Django)**

**1. Upload CSV**

**Teste de sucesso do upload de arquivo CSV:**
- Verificar se o endpoint de upload de arquivo está acessível.
- Simular o envio de um arquivo CSV válido.
- Verificar se o status de resposta é 200 (OK).
- Verificar se o arquivo é salvo corretamente no servidor.

**Teste de tratamento de dados CSV:**
- Simular o envio de um arquivo CSV com dados conhecidos.
- Verificar se os dados são tratados corretamente antes de serem salvos no banco de dados.
- Verificar se os dados tratados são compatíveis com o formato esperado.

**Teste de salvamento na tabela correta:**
- Verificar se os dados tratados são salvos na tabela correta do banco de dados.
- Consultar o banco de dados para garantir que os dados foram salvos corretamente.

**2. Lógica da média trimestral e mensal**

**Teste de cálculo da média mensal e trimestral:**
- Simular a entrada de dados para um cliente específico.
- Verificar se os cálculos de média mensal e trimestral estão corretos.

**Teste de comparação de médias:**
- Simular diferentes cenários onde a média mensal ultrapassa ou não a média trimestral.
- Verificar se a comparação entre médias é feita corretamente.

**3. Registro dos alertas**

**Teste de registro de alerta de água:**
- Simular uma situação em que a média mensal de água ultrapassa a média trimestral.
- Verificar se um alerta é registrado na tabela correta (alertaAgua).

**Teste de registro de alerta de energia:**
- Simular uma situação em que a média mensal de energia ultrapassa a média trimestral.
- Verificar se um alerta é registrado na tabela correta (alertaEnergia).

**4. Envio de e-mail**

**Teste de envio de e-mail de alerta:**
- Simular o registro de um alerta que exige o envio de e-mail.
- Verificar se o e-mail é enviado corretamente.

---

**Front-End (Vue.js)**

**1. Tela de Upload CSV**

**Teste de upload de arquivo CSV:**
- Simular a seleção de um arquivo CSV na interface.
- Verificar se o arquivo é enviado corretamente para o back-end.

**2. Tela de Exibição de Alertas**

**Teste de exibição de alertas de água:**
- Simular a exibição da tela de alertas de água.
- Verificar se os alertas de água registrados são exibidos corretamente na tela.

**Teste de exibição de alertas de energia:**
- Simular a exibição da tela de alertas de energia.
- Verificar se os alertas de energia registrados são exibidos corretamente na tela.

---

**Ferramentas Utilizadas**

- **Back-End:**
  - Pytest: Ferramenta de teste unitário para Python.

- **Front-End:**
  - Vue Test Utils: Biblioteca oficial para testes de unidades Vue.js.
  - Jest: Framework de teste para JavaScript, comumente usado em conjunto com Vue.js. Oferece suporte a testes de unidades, integração e snapshots.

---

**Configuração de Rotas para Desenvolvimento**

**Front-End (Vue.js):**

Para configurar uma rota para desenvolvimento de testes no front-end Vue.js, siga os passos abaixo:

**Estrutura de Pastas:**
- Organize seus testes unitários em uma pasta dedicada: `Tecsus-frontend\app-web\tests\unit`.
- Todos os testes unitários devem ser colocados dentro da pasta `unit`.
- Crie arquivos com a extensão `.spec.js` para os testes unitários.

**Configuração de Arquivos de Teste:**
- Dentro da pasta `unit`, crie um arquivo `.spec.js` para cada componente, módulo ou funcionalidade que você deseja testar.
- Nomeie os arquivos de teste de forma descritiva, por exemplo, `meuComponente.spec.js`.

**Execução de Testes:**
- Para executar os testes unitários, utilize o comando `npm run test`.
- Você também pode usar `npm run test nomeDoArquivo.spec.js` para executar testes específicos.

**Back-End (Django):**

Para configurar uma rota para desenvolvimento no back-end Django, siga os passos abaixo:

**Estrutura de Pastas:**
- Dentro de cada aplicativo Django (por exemplo, energia, agua, alerta), crie uma pasta chamada `tests`.
- Todos os testes unitários devem ser colocados dentro da pasta `tests`.
- Nomeie os arquivos de teste seguindo o padrão `funcionalidade_test.py`.

**Configuração de Arquivos de Teste:**
- Dentro da pasta `tests` de cada aplicativo, crie arquivos de teste Python seguindo o padrão `funcionalidade_test.py`.
- Organize os testes dentro desses arquivos de acordo com as funcionalidades que estão sendo testadas.

**Execução de Testes:**
- Para executar os testes unitários do Django, utilize a ferramenta Pytest.
- Execute o comando `pytest` no terminal na raiz do projeto Django para rodar todos os testes unitários ou execute o arquivo `pytest.bat`.
- Você também pode usar `pytest nomeDoArquivo_test.py` para executar testes específicos.

---

**Exemplos de Implementação de Testes**

**Front-End**

**Upload.spec.js:**

`import { mount } from '@vue/test-utils';`
`import Upload from '@/views/Upload.vue';`

`// Teste simples criado para o component Upload.vue`
`// Teste para exemplo`
`describe('Upload', () => {`
  
  `// Verifica se o componente é montado corretamente;`
  `it('renderiza corretamente', () => {`
    `const wrapper = mount(Upload);`
    `expect(wrapper.exists()).toBe(true);`
  `});`

  `// Verifica se a função 'clearData' funciona corretamente. `
  `// clearData: função criada para apagar valores selecionados de tipo de conta, tipo de documento e caminho do documento inputado;`
  `it('clears data when clearData method is called', async () => {`
    `const wrapper = mount(Upload);`
    
    `// Simulando valores para as três variaveis; fileInputValue: caminho arquivo csv; countTypeValue: tipo de conta; `
    `// documentTypevalue: tipo de documento;`
    `wrapper.vm.fileInputValue = 'fake file';`
    `wrapper.vm.countTypeValue = 'agua';`
    `wrapper.vm.documentTypeValue = 'contrato';`

    `// Chamando a função a partir do componente montado 'wrapper';`
    `await wrapper.vm.clearData();`

    `// Verificação se a função apagou os dados;`
    `// explicação da sintaxe: espero que a variavel fileInputValue do componente montado seja igual a null;`
    `expect(wrapper.vm.fileInputValue).toBe(null);`
    `expect(wrapper.vm.countTypeValue).toBe(null);`
    `expect(wrapper.vm.documentTypeValue).toBe(null);`
  `});`

`});`

![image](https://github.com/Data-Team23/Tecsus/assets/102003274/18cff8e8-e508-446b-b4ae-8456899081db)

**Back-End**

**agua/tests/test_models.py:**

**Teste de exemplo para o models do app agua;**
`import pytest`
`from decimal import Decimal`
`from datetime import date`
`from agua.models import FornecedorAgua, Endereco, ClienteContrato, FatoContratoAgua`

`## pytest.mark.django_db = marcação indicando que o teste precisa de acesso ao banco de dados;`
`## Simulando valores para adicionar na tabela Fornecedor;`
`@pytest.mark.django_db`
`def test_fornecedor_agua_creation():`
    `fornecedor = FornecedorAgua.objects.create(`
        `fornecedor="Companhia de Água",`
        `cod_companhia="123456",`
        `planta="Planta A",`
        `codigo_de_ligacao_rgi="RGI12345"`
    `)`
    `assert fornecedor.id_fornecedor_agua is not None`
    `assert fornecedor.fornecedor == "Companhia de Água"`

`## Simulação dados para adicionar na tabela endereco;`
`@pytest.mark.django_db`
`def test_endereco_creation():`
    `endereco = Endereco.objects.create(`
        `endereco_instalacao="Rua A, 123",`
        `cidade="Cidade X"`
    `)`
    `assert endereco.id_endereco is not None`
    `assert endereco.endereco_instalacao == "Rua A, 123"`

`## Simulando dados para adicionar na tabela cliente;`
`@pytest.mark.django_db`
`def test_cliente_contrato_creation():`
    `cliente = ClienteContrato.objects.create(`
        `nome_contrato="Contrato A",`
        `email="cliente@example.com",`
        `ativo="Sim",`
        `numero_contrato=1234567890,`
        `numero_cliente=9876543210,`
        `codigo_de_ligacao_rgi="RGI12345"`
    `)`
    `assert cliente.numero_contrato == 1234567890`
    `assert cliente.email == "cliente@example.com"`

`## Simulando dados para adicionar na tabela fato contrato agua;`
`@pytest.mark.django_db`
`def test_fato_contrato_agua_creation():`
    `endereco = Endereco.objects.create(`
        `endereco_instalacao="Rua A, 123",`
        `cidade="Cidade X"`
    `)`
    `cliente = ClienteContrato.objects.create(`
        `nome_contrato="Contrato A",`
        `email="cliente@example.com",`
        `ativo="Sim",`
        `numero_contrato=1234567890,`
        `numero_cliente=9876543210,`
        `codigo_de_ligacao_rgi="RGI12345"`
    `)`
    `fato_contrato = FatoContratoAgua.objects.create(`
        `codigo_de_ligacao_rgi=cliente,`
        `id_endereco=endereco,`
        `consumo_agua_m3=Decimal('100.50'),`
        `consumo_esgoto_m3=Decimal('75.25'),`
        `vlr_agua=Decimal('150.`



![image](https://github.com/Data-Team23/Tecsus/assets/102003274/7704f193-3556-4ffd-b933-7555155f903d)


**Evitando Erros de Merge na Branch de Desenvolvimento**
Para evitar que merges para a branch de desenvolvimento (dev) quebrem a aplicação, siga estas práticas:

**Implementação de Test-Driven Development (TDD):**

Escreva testes de unidade antes de desenvolver novas funcionalidades.
Ao final de uma implementação de feature, atualize a branch de feature com os dados da branch de dev.
git checkout dev
git fetch --all
git pull origin dev
git checkout <branch_feature>
git merge dev
git push

Garanta que todos os testes estejam passando antes de fazer um commit.
Proteção da Branch de Desenvolvimento:
Garanta que todos os testes passem antes de permitir o merge de um PR (Pré-commit).
Revisão de Código e Testes:
Estabeleça um processo de revisão de código rigoroso onde pelo menos um outro desenvolvedor revise e aprove o código antes do merge.

* **Minhas dificuldades** : A principal dificuldade foi o alinhamento entre os processos posteriores e fazer com que todos sigam o padrão pré-definido


* **Quantas pessoas foram necessárias para finaliza**: Apenas uma.
</details>

----------------

### Garantia da Qualidade de Software

[YouTrack](https://alan.youtrack.cloud/issue/XP-47/Validacao-e-Implementacao-do-Teste-de-Qualidade-de-Software)

#### Sprint 4

<details>
<summary>Saiba mais</summary>


* **Estudos**: Para a aplicação estudamos os conceitos de Garantia de Qualidade de Software, e buscando o plano como aplicar em nosso projeto, em paralelo utilizamos como base o artigo sobre Continuous Integration do Martin Fowler.<br>
Referência Bibiliografica. [Continuous Integration from Martin Fowler](https://martinfowler.com/articles/continuousIntegration.html).


* **Desenvolvimento**: Os processos de garantia de qualidade incluem tanto atividades técnicas, como testes automatizados e verificação de código, quanto atividades gerenciais, como planejamento e monitoramento, com o objetivo de garantir que o software seja desenvolvido de acordo com os requisitos especificados e atenda às necessidades dos usuários. Se inicia desde o início do software até o produto final. Com isso, foi estipulado um plano que tem como objetivo garantir a qualidade do nosso produto, tendo um impacto significativo no produto final para nosso cliente. Nesse plano temos um fluxo processual a ser seguido pelo time como um todo, envolvendo desde o Product Owner(PO) até o Desenvolvedor.


-----------

<h2>Métricas de Qualidade:</h2> Foram definidas algumas métricas de Garantia de Qualidade de Software. São elas:

__Cobertura de Código:__ No [Cenário de Teste unitário](https://github.com/Data-Team23/Tecsus/wiki/DevOps#cen%C3%A1rios-de-testes-unit%C3%A1rios) temos a possibilidade de cobrir o código através deste recurso de teste unitário, mais conhecido como o coverage. Trazendo as metricas em % do quanto o código está coberto no terminal, e possibilitando que o Desenvolvedor (Responsável) veja e ajuste possiveis partes do código. Além disso utilizamos a ferramenta do Sonar Cloud no momento em que é feito uma solicitação de pull request, e ele verifica a cobertura do código fonte, tanto do Backend quanto do Frontend. E no final nos trás um relatório com estas métricas e onde e como é possivel ajustar o erro.(Em caso de erro)

__Linhas duplicadas__ Reduzir a duplicação no código não apenas melhora sua organização e compreensão, mas também promove a consistência e a manutenibilidade do software. Quando o código é duplicado, cada instância precisa ser atualizada separadamente sempre que uma alteração é necessária. Isso não só aumenta a probabilidade de erros, mas também torna o processo de desenvolvimento mais lento e propenso a inconsistências. Ao refatorar o código e eliminar duplicações, garantimos que as mudanças sejam aplicadas de forma consistente em todas as partes relevantes do código, reduzindo assim a chance de bugs e melhorando a eficiência do desenvolvimento.


__Segurança__ A métrica Hotspots de segurança revisados complementa o processo de revisão de código, destacando áreas críticas que podem conter vulnerabilidades de segurança. Por exemplo, se há código que manipula senhas de banco de dados ou lida com autenticação de usuários de forma inadequada, essa métrica pode chamar a atenção para esses pontos durante a revisão do pull request, permitindo que sejam corrigidos antes de serem incorporados ao código principal. Isso ajuda a garantir que o código seja desenvolvido de forma mais segura e protegida contra possíveis ataques.

<h2> Plano de Garantia de Qualidade do Software </h2>


Segue abaixo a descrição detalhada da implementação da Garantia da Qualidade de Software.

 **Garantia da execução dos Requisitos do Backlog:** Nessa etapa o Product Owner, responsável por definir os requisitos do produto de acordo com as necessidades do cliente, acompanha o cumprimento de todas as tasks. Para isso, foi implementado um controle de versionamento que assegura que as tasks relacionadas aos requisitos do Product Backlog estão sendo executadas adequadamente, utilizando rastreamento de branches. Esse procedimento envolve a criação de branches específicas para cada task ou conjunto de tasks, permitindo um rastreamento detalhado das alterações e facilitando a integração contínua. Dessa forma, garante-se que o produto final atenda a todos os requisitos especificados no Product Backlog, mantendo a integridade e a consistência do desenvolvimento.

 Para saber mais detalhadamente, acesse: [Controle de Versionamento](https://github.com/Data-Team23/Tecsus/wiki/DevOps#controle-de-versionamento)

 _Responsável_ : Product Owner e Desenvolvedores


 ----------------------


 **Garantia da Integração Contínua e Testes:**  Nessa etapa o processo de testes é conduzido pelo Analista de Teste e pelos Desenvolvedores. São realizados testes de funcionalidades por meio de Testes de Integração e o Build do Projeto. Os Testes de Integração garantem que os diferentes módulos do sistema interagem conforme o esperado, e por fim a Integração Contínua que automatiza o processo de build, garantindo que o código mais recente pode ser compilado e construído sem erros. Esses procedimentos asseguram que as funcionalidades estão se comportando conforme o esperado, identificando e corrigindo potenciais falhas precocemente no ciclo de desenvolvimento.



 Para saber mais detalhadamente sobre CI, acesse: [Integração Contínua](https://github.com/Data-Team23/Tecsus/wiki/DevOps#integra%C3%A7%C3%A3o-cont%C3%ADnua)
 
 Para saber mais detalhadamente sobre Teste de Integração, acesse: [Teste de Integração] *(link ainda não disponivel)*
 


 _Responsável Testes de Integração e Integração Contínua_ : Analista de Teste

 ----------------------

 **Garantia de Boas Práticas de Programação:** Nessa etapa, a verificação do código é conduzida pelos Desenvolvedores. São realizados testes no pré-commit, e são executados testes que verificam o funcionamento correto de componentes individuais, que incluem a identificação de erros de formatação e a detecção de vulnerabilidades no código. Esses testes são executados no momento do commit e, em caso de falha, bloqueiam o pull request. Esse procedimento assegura que nosso código fonte permaneça limpo e seguro, minimizando a introdução de bugs e vulnerabilidades no repositório principal. Temos os Testes Unitários para sanar esse ocorrido

 Para saber mais detalhadamente sobre Teste Unitário, acesse: [Cenário de Teste unitário](https://github.com/Data-Team23/Tecsus/wiki/DevOps#cen%C3%A1rios-de-testes-unit%C3%A1rios)

 _Responsável Testes Unitários_ : Desenvolvedores<br>


----------------------

 **Garantia da Estratégias de Comunicação e Conformidade:** Nessa etapa, envolve-se todo o time, com ênfase na comunicação ativa entre todos os membros. Isso garante que as expectativas estejam alinhadas e que o plano de garantia de qualidade seja cumprido por todas as partes. Além disso, é fundamental manter a documentação acessível para todos, especialmente para novos integrantes do time, assegurando que o processo seja claro e que possíveis dúvidas possam ser resolvidas rapidamente.


  _Responsável_ :Todos<br>

-------

__Minhas dificuldades :__ A principal dificuldade foi o alinhamento entre os processos posteriores e fazer com que todos sigam o padrão pré-definido

__Quantas pessoas foram necessárias para finalizar:__ Apenas uma.

</details>

----------------

### Teste de Integração
[YouTrack](https://alan.youtrack.cloud/issues?preview=XP-51)
#### Sprint 4

<details>
<summary>Saiba mais</summary>

* **Estudos**: Para implementação dos testes de integração, foi necessário estudar como funciona os testes automatizados utilizando a ferramenta Cypress e como deveria ser criado o fluxo dos testes com base na demanda do projeto e a organização da equipe. Referências utilizadas: [Site de apoio - Teste de Integração](https://www.objective.com.br/insights/teste-de-integracao/).

* **Desenvolvimento**: Foi elaborado uma documentação que visa demonstrar e implementar casos de teste de integração para o projeto desenvolvido. Será apresentado como deve ser feito a configuração da ferramenta escolhida, para que o Analista de Testes possa de maneira fácil e rápida, configurar e implementar seus testes de integração. O principal objetivo do teste é identificar possíveis problemas que podem acontecer quando partes separadas do projeto se juntam. Isso ajuda o sistema a permanecer consistente e sem falhas, além de prevenir problemas que podem ocorrer no ambiente de produção.​

  **Configuração do ambiente para realização dos testes de integração:** Para a ferramenta de testes de integração, o Analista de Testes deve acessar o repositório do front-end, em uma IDE de desenvolvimento, e inserir o comando “npm install cypress --save-dev”. Após executar o comando, a ferramenta começará a ser instalada.

<p align = "center"><img src="https://github.com/Data-Team23/Tecsus/assets/102261954/384c09ac-682a-4779-aaac-6704614c38c0" width="450" height="300"></p>

**Criar organização de pasta:** A organização de pasta já se encontra configurada, pois a ferramenta de teste já faz este serviço. O arquivo que contém os testes de integração deve estar no caminho “cypress/e2e/1-getting-started”. O arquivo de testes de integração criado pela ferramenta se chama “todo.cy.js”, mas caso seja necessário pode-se criar o arquivo de testes com um outro nome, o recomendado seria “integrations_tests.cy.js”.

**Execução dos Testes:** Para executar os testes localmente, é preciso abrir o terminal da IDE de preferência do Analista de Testes e inserir o comando “npx cypress run” para executar todos os arquivos de teste ou o comando “npx cypress run –spec cypress/e2e/1-getting-started/nome_do_arquivo.cy.js” para executar um arquivo de teste específico.

<p align = "center"><img src = "https://github.com/Data-Team23/Tecsus/assets/102261954/4517b4f5-a31a-4bf1-9812-60056f1ee182" width="450" height="300")</p>

Os testes de integração são executados automaticamente no projeto quando o desenvolvedor abre um pull request para a ramificação “dev”.

**Caso de erro nos testes:** Caso a pipeline de testes apresentar erros na execução dos testes de integração, é função do Analista de Testes observar e reportar o problema. Em seguida, ele deve comunicar os envolvidos que realizaram a última atualização do sistema que possui a funcionalidade defeituosa. O(s) desenvolvedor(es) devem identificar a causa raiz do problema e atuarem para corrigir o problema. Após a correção da funcionalidade, o(s) desenvolvedor(es) devem subir a alteração no sistema. Os testes de integração são executados novamente. Caso o teste volte a falhar, é necessário executar todo o processo de depuração e correção do código novamente.

<p align = "center"><img src = "https://github.com/Data-Team23/Tecsus/assets/102261954/dee24569-bb65-4bf6-bb00-c2200bd4a086" width="450" height="300"></p>

**Ferramentas Utilizadas:** Cypress: É um framework de teste da linguagem JavaScript. Tem como função construir e executar testes fim a fim, se baseando na navegação do usuário no sistema.

**Cenário de teste de integração - Transformar dados de base externa:** Este cenário testa o funcionamento da transformação de dados, oriundos de uma base de dados externa, em uma aplicação de gerenciamento de faturas e contratos de água e energia de concessionários.

Condições Iniciais:
1.	O usuário está com a aplicação desenvolvida aberta em um navegador;
2.	O usuário está na página de Importar Dados;

Ações do Usuário:
1.	O usuário seleciona o combobox em relação ao tipo de conta (água e energia);
2.	O usuário seleciona o combobox em relação ao tipo de documento (contrato e fatura);
3.	O usuário seleciona o botão “Escolher arquivo”;
4.	O usuário seleciona um arquivo (formato csv);
5.	O usuário seleciona o botão de salvamento.

Resultados Esperados:
1.	A aplicação apresenta uma tabela com os dados tratados do arquivo que foi passado;
2.	A aplicação apresenta uma mensagem de confirmação dos dados passados;
3.	O banco de dados da aplicação recebe os dados que foram tratados.

Cenários Alternativos:

•	Se os campos tipo de conta e tipo de documento estiverem preenchidos, não haver um arquivo selecionado e o usuário selecionar o botão “Salvar”, a aplicação deve retornar uma mensagem esclarecendo que é preciso selecionar um arquivo.

•	Se o campo tipo de conta e o arquivo estiverem preenchidos, mas o campo tipo de documento não, a aplicação deve retornar uma mensagem esclarecendo que é preciso preencher o campo tipo de documento.

•	Se o campo tipo de documento e o arquivo da base de dados estiverem preenchidos, mas o campo tipo de conta não, a aplicação deve retornar uma mensagem esclarecendo que é preciso preencher o campo tipo de conta. 

Critério de Aceitação:

•	Ao preencher todas as informações na tela de Importar Dados e ter pressionado o botão Salvar, a aplicação deve salvar os dados tratados dentro do banco de dados;

•	Ao selecionar um arquivo, a aplicação deve mostrar uma tabela ao usuário, com os dados tratados.
 

* **Minha maior dificuldade**: A maior dificuldade foi montar um fluxo de teste que melhor se adaptasse a equipe de desenvolvimento. 
* **Quantas pessoas foram necessárias para finalizar**: Apenas uma.
</details>

---

### Banco de Dados
[YouTrack](https://alan.youtrack.cloud/issue/XP-49/Deploy-do-Banco)
#### Sprint 4

<details>

* **Estudos**: Para realizar a implementação de Banco de dados foi necessário estudar controle de versionamento com banco de dados, migrations do django e versionamento de cargas. Referências Utilizadas: [Django Migrations](https://docs.djangoproject.com/en/5.0/topics/migrations/)

* **Desenvolvimento**: A seguir será documentado o processo de versionamento do banco de dados, e o passo a passo de como executar as ferramentas necessárias para sua utilização.

    **Versionamento do Banco**

    * O banco de dados deverá seguir as seguintes regras:
      
      * O banco deve seguir a versão do sistema: todo o release da aplicação terá também uma versão salva da última versão do banco, e nisso será criado uma nova pasta com todas as mudanças feitas
     
      * Alteração, criação e delação de tabelas, colunas: toda a alteração só pode ser feita através de uma requisição do cliente, ou caso a equipe de banco estude um caso em que seja necessário a mudança na estrutura, estas alterações gerarão um log, que servirá de controle de versão das tabelas.

**O que é necessário para rodar as cargas no Banco?**

Para carregar as cargas, é necessário saber a versão atual do banco de dados, que é descrito através de pastas de versionamento (Ex: v1, v2, v30), e executar o seguinte comando no docker:
```
[Diretorio de script '/data/' montado dentro da imagem, com as devidas cargas executadas;
Comando para entrar no bash do docker:]
docker exec -it tecsus-db-1 bash // Imagem do postgres
docker exec -it tecsus-web-1 bash // Imagem web Django 

[Comando para carregar cargas dentro da imagem tecsus-db-1:]
psql -U tecsus -d tecsus -f /docker-entrypoint-initdb.d/v1/initial_load.sql

```
Ao incluir as cargas no sistema, podemos verificar se elas realmente foram inclusas com o comando:

```

Processo para escrever cargas:
Pegar modelo models do django
docker exec -it tecsus-db-1 bash // Imagem do postgres
psql -U tecsus -d tecsus

select * from tabela;

```
Dessa forma, você consegue consultar o que foi inserido no sistema.

As cargas serão definidas para serem testadas no momento do deploy para a main.

* **Responsáveis pelo desenvolvimento**: Desenvolvedores de Banco de Dados, DBA.

* **Minha maior dificuldade**: Foi muito difícil achar documentações e entender como funcionava o controle de versionamento do Banco de Dados.
* **Quantas Pessoas foram necessárias para finalizar**: Apenas uma.

</details>

---


### Deploy
[YouTrack](https://alan.youtrack.cloud/issue/XP-48/Implementacao-do-Processo-de-Deploy-Automatizado)
#### Sprint 4

<details>
<summary>Saiba mais</summary>

* **Estudos**: Para realizar o deploy e sua implementação foi necessario estudar o funcionamento do docker, do git actions e da AWS. Foi necessario entender e demonstrar a melhor maneira de manter o sistema estavél. Referências utilizadas: [Site de apoio - Git actions](https://github.com/actions/checkout), [Site de Apoio - Deploy](https://martinfowler.com/articles/continuousIntegration.html#AutomateDeployment)


* **Desenvolvimento**: Foi elaborado uma documentação que visa demonstrar e implementar o deploy para o projeto desenvolvido. Será apresentado como deve ser feito a configuração da ferramenta escolhida, para que o desenvolvedor possa de maneira fácil e rápido configurar e implementar o deploy. O principal objetivo do deploy é manter o sistema online e disponível a todos e mantem a facilidade de atualização.

  **Configuração do ambiente para implementação do deploy:** Para começar se deve criar um arquivo .ymal, dentro da pasta .github. Assim começa as definições de versões, após isso a criação e postagem da imagem dentro do docker hub e seria o deploy que insere a imagem dentro de uma vm online.

```
name: Deploy Tecsus

on:
  pull_request:
    branches:
      - xp-48-Deploy
    types:
      - closed

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v2
        with:
          python-version: 3.9

      - name: Log in to Docker Hub
        uses: docker/login-action@v2
        with:
            username: ${{ secrets.DOCKER_USERNAME }}
            password: ${{ secrets.DOCKER_PASSWORD }}
      
      - name: Build Docker Image
        run: docker build -t datateam23/tecsus-backend .
        working-directory: tecsus

      - name: Push Docker Image
        run: docker push datateam23/tecsus-backend
        working-directory: tecsus
       
       
  deploy:
          needs: build
          runs-on: self-hosted
          steps:
              - name: Pull image from docker hub
                run: sudo docker pull datateam23/tecsus-backend:latest
              - name: Run docker container
                run: sudo docker run -d -p 8080:8080 -e DATABASE_USERNAME=${{secrets.DATABASE_USER}} -e DATABASE_PASSWORD='${{secrets.DATABASE_PASSWORD}}' -e DATABASE_URL=${{secrets.DATABASE_URL}} --name tecsus-backend  datateam23/tecsus-backend
```

**Execução do pull:** O deploy é executado de forma automatica para dar inicio a esse deploy é necessario realizar o pull request da branch dev para a main, assim o git action de forma automatica realiza o build e após o deploy.

<p align = "center"><img src = "https://alan.youtrack.cloud/api/files/464-5?sign=MTcxODU4MjQwMDAwMHwxLTN8NDY0LTV8c2sxMG95ZUV2VVYtVG1tVW03d0hMZVByWTNCNEh4bTlYcjNEaG5GWXRuQQ0K&updated=1718329921233")</p>

* **Minha maior dificuldade**: A maior dificuldade foi compreender o funcionamento do docker e dos comandos do git action.
* **Quantas pessoas foram necessárias para finalizar**: Apenas uma.
</details>

