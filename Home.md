## Sumário
1. [Controle de Versionamento e Fluxo de Trabalho para Desenvolvimento](#controle-de-versionamento-e-fluxo-de-trabalho-para-desenvolvimento)

   1.1 [Passo a Passo](#passo-a-passo)
2. [Padronização de Commits](#padronização-de-commits)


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
`git commit`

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

* Instalação e Configuração dos Módulos: Instalar e configurar os módulos Commitizen, ESLint e Husky em ambos os ambientes de desenvolvimento.
Comandos:
`npm install commitizen -D`
`npm install eslint -D`
`npm install husky -D`
`npx husky install`

* Configuração do Commitizen: Inicializar o Commitizen no projeto.
Comando:
`npx commitizen init cz-conventional-changelog --save-dev --save-exact`

* Configuração do ESLint: Configurar o ESLint conforme os padrões do projeto. Criar ou ajustar o arquivo .eslintrc.json conforme necessário.

* Configuração do Husky: Configurar Husky para executar a verificação de estilo (Lint) durante o pré-commit.
Comando:
`npx husky add .husky/pre-commit "npm run lint"`

* Integração do Husky com Commitizen: Se a verificação de estilo for aprovada, o Husky permitirá prosseguir para a etapa de commit definida pelo Commitizen.

* Requisito do Cliente:
Essa coluna servirá para a identificação com o requisito que foi definido junto ao cliente.

![image](https://github.com/Data-Team23/Tecsus/assets/143366830/bb3f51d4-9be4-436c-95dd-430e8e5ea3a5)
