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