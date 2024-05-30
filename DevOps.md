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

## Controle de Versionamento

<details>

## Controle de Versionamento e Fluxo de Trabalho para Desenvolvimento
Este documento estabelece as diretrizes e procedimentos a serem seguidos pelo time de desenvolvimento durante o controle de versionamento e fluxo de trabalho. Seguir essas práticas contribuirá para uma colaboração eficiente, garantindo a integridade do código e facilitando a manutenção do projeto.

**Estrutura do Git Flow:**

* **main**: Branch principal contendo o código estável e pronto para produção.

* **development**: Branch para integração de código e onde são realizados os testes de integração.

   * **Origem**: Nasce da branch main.

* **features**: Branches criadas para desenvolver novas funcionalidades ou correções.

   * **Origem**: Nasce da branch development.

Cada feature deve ser integrada ao branch development antes de ser mesclada ao branch main.

### Passo a Passo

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

## Padronização de Commits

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
</details>


