# Orientação

Essa página será dedicada à escrita da documentação da parte de desenvolvimento Back-end e Front-end.

# Frontend

<details>
    <summary><b>Estrutura das pastas</b></summary>
<br>
    <ul>
        <li><b>assets:</b> Armazenar recursos estáticos, como imagens e arquivos de CSS.</li>
        <li><b>components:</b> Guardar componentes Vue.js reutilizáveis.</li>
        <li><b>router:</b> Configurar as rotas da aplicação.</li>
        <li><b>views:</b> Armazenar as telas (páginas) da aplicação.</li>
        <li><b>cypress:</b> Contém os testes de integração.</li>
        <li><b>tests:</b> Destinado aos testes unitários.</li>
        <li><b>.github:</b> Armazenar workflows de CI/CD (Integração Contínua e Entrega Contínua).</li>
    </ul>
</details>

<details>
    <summary><b>Descrição das telas</b></summary>
<br>
    <ul>
        <details>
            <summary><b>Tela de Upload (Upload.vue):</b></summary> 
            A tela de upload é projetada para permitir que os usuários importem e visualizem arquivos CSV de maneira eficiente. Ela oferece campos de seleção para o tipo de conta (como água, energia ou gás) e tipo de documento (contrato ou fatura). Após a seleção, o usuário pode escolher um arquivo CSV a partir de seu sistema. O conteúdo do arquivo é processado e exibido em uma tabela, se validado corretamente. Há também botões para limpar os dados carregados ou salvar o arquivo no servidor. Notificações são exibidas para informar sobre o sucesso ou falha no envio do arquivo. Esta interface garante que o processo de importação de dados seja simples e intuitivo, com feedback em tempo real.<br>
            <img src="https://github.com/Data-Team23/Tecsus/blob/main/images/frontend/ListSupplierPower.png">
        </details>
        <details>
            <summary><b>Tela de Dashboard (Dashboard.vue):</b></summary>
            A tela de dashboard é projetada para incorporar e exibir gráficos interativos da plataforma Power BI diretamente na aplicação. Utilizando um componente iframe, a tela integra um painel Power BI especificado pela URL fornecida, que ocupa toda a largura da tela e tem uma altura fixa de 840 pixels. Isso permite aos usuários visualizar visualizações de dados complexas, como gráficos e relatórios, sem sair da aplicação. A funcionalidade allowFullScreen garante que os usuários possam expandir o conteúdo para uma visualização mais detalhada, facilitando a análise de dados de maneira intuitiva e integrada.<br>
            <img src="https://github.com/Data-Team23/Tecsus/blob/main/images/frontend/dashboard.png">
        </details>
        <details>
            <summary><b>Tela de Alertas de Energia (PowerAlerts.vue):</b></summary>
            A tela de alertas de consumo de energia é projetada para notificar os usuários sobre níveis elevados de consumo elétrico. Ela exibe uma tabela interativa, preenchida com dados de alertas obtidos via API, detalhando informações como o ID do alerta, ID do usuário, email do usuário, consumo médio e atual, além da conta associada. O layout inclui a logo da Utilisense e títulos que destacam a seção de alertas. A tabela é renderizada utilizando o componente TableComponent, permitindo a visualização clara e organizada dos dados. Com um design simples e funcional, esta tela facilita a monitorização eficiente de consumos excessivos de energia, ajudando a identificar rapidamente casos que necessitam de atenção.<br>
            <img src="https://github.com/Data-Team23/Tecsus/blob/main/images/frontend/powerAlerts.png">
        </details>
        <details>
            <summary><b>Tela de Alertas de Água (WaterAlerts.vue):</b></summary>
            A tela de alertas de consumo de água é projetada para monitorar e exibir notificações sobre o consumo elevado de água. Ela apresenta uma tabela interativa, que é preenchida com dados obtidos através de uma API, fornecendo informações detalhadas como ID do alerta, ID do usuário, email do usuário, consumo médio, consumo atual e a conta associada. No topo da tela, é exibida a logo da Utilisense, seguida por um título que destaca a natureza da seção de "Alertas de Consumo de Água". O componente TableComponent é utilizado para renderizar os dados de forma clara e organizada, permitindo uma visualização rápida e eficaz. Esta interface é essencial para identificar e gerenciar casos de uso excessivo de água, contribuindo para a sustentabilidade e a eficiência no uso dos recursos hídricos.<br>
            <img src="https://github.com/Data-Team23/Tecsus/blob/main/images/frontend/waterAlerts.png">
        </details>
        <details>
            <summary><b>Tela de listagem de Fornecedores de Energia (supplier/ListSupplierPower.vue):</b></summary>
            A tela de listagem de fornecedores de energia exibe todos os fornecedores de energia cadastrados na plataforma. O layout é composto pelo logo da Utilisense no topo, que permite a navegação entre fornecedores de água e energia através de botões específicos. O título da página destaca "Fornecedores de Energia" e "Tabela de fornecedores cadastrados", indicando claramente o conteúdo da tabela. Um botão de adição na parte superior direita permite que novos fornecedores sejam cadastrados diretamente da lista. A tabela apresenta informações como ID do fornecedor, nome e número do contrato, permitindo fácil identificação e gerenciamento dos fornecedores de energia. Os dados são carregados dinamicamente através de uma requisição GET à API, garantindo atualização em tempo real da listagem conforme novos fornecedores são adicionados ou editados na plataforma Utilisense.<br>
            <img src="https://github.com/Data-Team23/Tecsus/blob/main/images/frontend/listSupplierPower.png">
        </details>
        <details>
            <summary><b>Tela de cadastro de Fornecedores de Energia (supplier/AddSupplierPower.vue):</b></summary>
            A tela de cadastro de fornecedores de energia na plataforma permite aos usuários inserir novos fornecedores facilmente. O layout é organizado com o logo da Utilisense no topo, incluindo um botão de retorno que direciona o usuário de volta à lista de fornecedores de energia. O título da página destaca "Cadastrar Fornecedores de Energia" e "Formulário de cadastro de fornecedores", indicando o propósito do formulário abaixo. O formulário inclui campos para inserir o nome do fornecedor e o número do contrato. Um botão "Salvar" aciona a função criarFornecedor, que realiza uma requisição POST à API para salvar os dados inseridos. Feedbacks visuais são fornecidos através de mensagens de toast, que indicam o sucesso ou falha na operação de cadastro. A função clearForm permite limpar os campos após a submissão bem-sucedida, garantindo uma experiência de usuário intuitiva e eficiente.<br>
            <img src="https://github.com/Data-Team23/Tecsus/blob/main/images/frontend/addSupplierPower.png">
        </details>
        <details>
            <summary><b>Tela de edição de Fornecedores de Energia (supplier/EditSupplierPower.vue):</b></summary>
            A tela de edição de fornecedores de energia na plataforma proporciona uma interface intuitiva para atualização dos dados existentes. O layout inclui o logo da Utilisense no topo, junto com um botão de retorno que direciona o usuário de volta à lista de fornecedores de energia. O título da página destaca "Editar Fornecedor" e "Formulário de edição de fornecedor", indicando claramente a funcionalidade do formulário abaixo. Os campos estão preenchidos automaticamente com os dados atuais do fornecedor selecionado para edição, obtidos através de uma requisição GET à API utilizando o ID do fornecedor. O usuário pode modificar o nome do fornecedor e o número do contrato conforme necessário. Ao clicar no botão "Salvar", a função updateFornecedor é acionada, enviando uma requisição PUT à API para atualizar os dados. Feedbacks visuais são fornecidos através de mensagens de toast, indicando o sucesso ou falha na operação de atualização. A função goBack permite retornar à lista de fornecedores de energia após a conclusão da edição, mantendo a navegabilidade eficiente da aplicação.<br>
            <img src="https://github.com/Data-Team23/Tecsus/blob/main/images/frontend/editSupplierPower.png">
        </details>
        <details>
            <summary><b>Tela de listagem de Fornecedores de Água (supplier/ListSupplierWater.vue):</b></summary>
            A tela de listagem de fornecedores de água é dedicada à visualização e gestão dos fornecedores de água cadastrados na aplicação. No topo, a logo da Utilisense é acompanhada de botões de navegação para alternar entre fornecedores de água e energia. Abaixo, a seção de título destaca "Fornecedores de Água" e oferece um link para adicionar novos fornecedores. A interface principal consiste em uma tabela interativa, renderizada pelo TableComponent, que exibe colunas como "Fornecedor", "Cód. Companhia", "Endereço" e "Planta". Cada linha da tabela pode ser editada diretamente, facilitando a manutenção dos dados. Os fornecedores são carregados dinamicamente de uma API, garantindo que a lista esteja sempre atualizada. Este layout proporciona uma maneira clara e eficiente de gerenciar os fornecedores de água, essencial para a administração dos recursos hídricos.<br>
            <<img src="https://github.com/Data-Team23/Tecsus/blob/main/images/frontend/listSupplierWater.png">
        </details>
        <details>
            <summary><b>Tela de cadastro de Fornecedores de Água (supplier/AddSupplierWater.vue):</b></summary>
            A tela de cadastro de fornecedores de água permite adicionar novos fornecedores à base de dados da aplicação. O layout inclui o logo da Utilisense no topo, com um botão de retorno à lista de fornecedores. O título da página destaca "Cadastrar Fornecedores de Água" e descreve a finalidade do formulário, que oferece campos para inserir informações como nome do fornecedor, código da companhia, planta e código RGI. Ao preencher os campos necessários e clicar no botão "Salvar", os dados são enviados para a API através de uma requisição POST. Mensagens de sucesso ou erro são exibidas utilizando o componente de toast para notificações. Esta interface é essencial para a manutenção e expansão da lista de fornecedores de água, proporcionando uma maneira intuitiva e eficiente de gerenciar informações cruciais para a aplicação.<br>
            <img src="https://github.com/Data-Team23/Tecsus/blob/main/images/frontend/addSupplierWater.png">
        </details>
        <details>
            <summary><b>Tela de edição de Fornecedores de Água (supplier/EditSupplierWater.vue):</b></summary>
            A tela de edição de fornecedor de água permite atualizar informações de um fornecedor já cadastrado na aplicação. O layout inclui o logo da Utilisense no topo, com um botão de retorno à lista de fornecedores. O título da página destaca "Editar Fornecedor" e descreve o formulário para edição, que contém campos para nome do fornecedor, código da companhia, planta e código RGI. Ao carregar a página, os dados do fornecedor selecionado são preenchidos automaticamente nos campos correspondentes. Após realizar as modificações desejadas, o usuário pode clicar no botão "Salvar" para enviar uma requisição PUT à API, atualizando os dados do fornecedor. Mensagens de sucesso ou erro são exibidas utilizando o componente de toast para notificações, proporcionando uma experiência interativa e eficiente na gestão dos fornecedores de água na plataforma Utilisense.<br>
            <img src="https://github.com/Data-Team23/Tecsus/blob/main/images/frontend/editSupplierWater.png">
        </details>
        <details>
            <summary><b>Tela de listagem de Clientes de Energia (client/ListClientPower.vue):</b></summary>         
            A tela de listagem de clientes de energia apresenta uma interface dedicada à gestão e visualização dos clientes cadastrados para serviços de energia. Com o uso do logo Utilisense e uma navegação intuitiva através de botões que diferenciam entre serviços de água e energia, o layout oferece acessibilidade direta aos diferentes tipos de cliente. A tabela exibe informações detalhadas como nome do contrato, email, status de atividade, número de contrato e número do cliente, proporcionando uma visão abrangente dos dados essenciais. A funcionalidade inclui a capacidade de adicionar novos clientes através de um botão de adição, garantindo a manutenção eficiente do banco de dados de clientes de energia.<br>
            <img src="https://github.com/Data-Team23/Tecsus/blob/main/images/frontend/listClientPower.png">
        </details>
        <details>
            <summary><b>Tela de cadastro de Clientes de Energia (client/AddClientPower.vue):</b></summary>         
            A tela de cadastro de clientes de energia proporciona um formulário completo para registrar novos clientes no sistema. Utilizando o logo Utilisense como identidade visual, a interface oferece um caminho claro para retornar à lista principal de clientes. O formulário inclui campos essenciais como nome do contrato, número do contrato, número do cliente, número da instalação, email, grupo, forma de pagamento, planta e status de ativação. Ao clicar em "Salvar", os dados são enviados via requisição POST para a API, permitindo a inclusão eficiente de novos clientes. Em caso de sucesso, uma mensagem de confirmação é exibida utilizando notificações toast, enquanto erros são reportados para garantir uma experiência de usuário consistente e confiável.<br>
            <img src="https://github.com/Data-Team23/Tecsus/blob/main/images/frontend/addClientPower.png">
        </details>
        <details>
            <summary><b>Tela de edição de Clientes de Energia (client/EditClientPower.vue):</b></summary>         
            A tela de edição de clientes de energia oferece um formulário completo para modificar os detalhes de um cliente existente. Integrada ao layout da Utilisense, a tela permite ao usuário retornar facilmente à lista principal de clientes. Os campos editáveis incluem nome do contrato, número do contrato, número do cliente, email, grupo, forma de pagamento, planta e status de ativação. Ao clicar em "Salvar", os dados atualizados são enviados via requisição PUT para a API, garantindo a precisão e integridade das informações. Mensagens de sucesso são exibidas utilizando notificações toast, enquanto erros são tratados para assegurar uma experiência de usuário consistente e confiável.<br>
            <img src="https://github.com/Data-Team23/Tecsus/blob/main/images/frontend/editClientPower.png">
        </details>
        <details>
            <summary><b>Tela de listagem de Clientes de Água (client/ListClientWater.vue):</b></summary>         
            Na tela de listagem de clientes de água, o design é intuitivo com o logo Utilisense destacado e navegação entre tipos de serviços facilitada por botões. A tabela apresenta informações essenciais como contrato, email, status de atividade, número de contrato e número do cliente, todos alimentados dinamicamente pela API através de uma requisição HTTP. Isso garante que os dados exibidos estejam sempre atualizados, proporcionando uma gestão eficiente dos clientes cadastrados. A inclusão simplificada de novos clientes é suportada por um botão dedicado, mantendo a interface amigável e funcional para operações diárias.<br>
            <img src="https://github.com/Data-Team23/Tecsus/blob/main/images/frontend/listClientWater.png">
        </details>
        <details>
            <summary><b>Tela de cadastro de Clientes de Água (client/AddClientWater.vue):</b></summary>         
            O layout é organizado e funcional, começando pelo logo Utilisense que oferece familiaridade ao usuário. O formulário permite inserir informações cruciais como nome do contrato, número do contrato, número do cliente, email, status de atividade (ativo ou não) e código RGI. Cada campo é vinculado dinamicamente ao estado do componente Vue.js, garantindo que os dados sejam capturados de forma eficiente e segura. Ao submeter o formulário, uma requisição POST é enviada para a API, permitindo a criação ágil de novos registros de clientes. O botão de retorno facilita a navegação de volta à lista de clientes de água, mantendo a experiência do usuário fluida e intuitiva.<br>
            <img src="https://github.com/Data-Team23/Tecsus/blob/main/images/frontend/addClientWater.png">
        </details>
        <details>
            <summary><b>Tela de edição de Clientes de Água (client/EditClientWater.vue):</b></summary>         
            O layout mantém a consistência visual com o logo Utilisense e um botão de retorno para facilitar a navegação. O formulário está estruturado para editar informações como nome do contrato, número do contrato, número do cliente, email, status de atividade (ativo ou não) e código RGI. Cada campo é vinculado dinamicamente ao estado do componente Vue.js para garantir a captura precisa dos dados existentes. Ao submeter o formulário, uma requisição PUT é enviada para a API, permitindo a atualização eficiente dos registros de clientes. A experiência do usuário é priorizada com feedbacks visuais através de notificações toast que informam sobre o sucesso ou falha da operação de atualização.<br>
            <img src="https://github.com/Data-Team23/Tecsus/blob/main/images/frontend/editClientWater.png">
        </details>
    </ul>
</details>
