# Projeto Arquitetura do Sistema

Nosso projeto foi estruturado com base na arquitetura MVC (Model-View-Controller), uma escolha estratégica que organiza o sistema em três camadas principais, cada uma com responsabilidades bem definidas:

**Model:** É o coração das nossas regras de negócio. Aqui, concentramos toda a lógica essencial do estacionamento — como cálculo de tarifas, gestão de vagas e validações. Essa separação garante que as operações críticas sejam consistentes, testáveis e independentes da interface.

**View:** Representa a interface com o usuário — tudo o que é exibido na tela. É por meio dela que o cliente interage com o sistema, registrando entradas, saídas e consultando informações. Nosso foco aqui foi criar uma experiência intuitiva e eficiente.

**Controller:** Atua como intermediário entre a View e o Model. Ele recebe os comandos do usuário (como um clique em um botão), solicita ao Model o processamento necessário — aplicando regras de negócio — e atualiza a View com os resultados.

Essa arquitetura foi escolhida para atender com clareza às necessidades do cliente e agilizar o desenvolvimento. Como cada camada atua de modo independente, foi possível trabalhar em paralelo — evoluindo a interface, ajustando regras ou refinando a lógica de controle sem interromper outras frentes.
Além disso, a arquitetura MVC facilita muito a organização e a manutenção do código. Novas funcionalidades podem ser integradas de forma modular, e testes podem ser realizados camada por camada, assegurando qualidade e confiabilidade em cada etapa.

# Projeto de Componentes 



# Propriedades e princípios de Projeto


