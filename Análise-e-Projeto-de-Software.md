# Projeto Arquitetura do Sistema

Nosso projeto foi estruturado com base na arquitetura MVC (Model-View-Controller) atraves da linguam de programação JAVA, uma escolha estratégica que organiza o sistema em três camadas principais, cada uma com responsabilidades bem definidas:

**Model:** É o coração das nossas regras de negócio. Aqui, concentramos toda a lógica essencial do estacionamento — como cálculo de tarifas, gestão de vagas e validações. Essa separação garante que as operações críticas sejam consistentes, testáveis e independentes da interface.

**View:** Representa a interface com o usuário — tudo o que é exibido na tela. É por meio dela que o cliente interage com o sistema, registrando entradas, saídas e consultando informações. Nosso foco aqui foi criar uma experiência intuitiva e eficiente.

**Controller:** Atua como intermediário entre a View e o Model. Ele recebe os comandos do usuário (como um clique em um botão), solicita ao Model o processamento necessário — aplicando regras de negócio — e atualiza a View com os resultados.

Essa arquitetura foi escolhida para atender com clareza às necessidades do cliente e agilizar o desenvolvimento. Como cada camada atua de modo independente, foi possível trabalhar em paralelo — evoluindo a interface, ajustando regras ou refinando a lógica de controle sem interromper outras frentes.
Além disso, a arquitetura MVC facilita muito a organização e a manutenção do código. Novas funcionalidades podem ser integradas de forma modular, e testes podem ser realizados camada por camada, assegurando qualidade e confiabilidade em cada etapa.

# Projeto de Componentes 

## 📦 Camada Model (Modelo de Dados)

### Pacote Modelo

**Classe Cliente (abstrata)** - Representa o cliente base

**Classes Especializadas:**

**Horista** - Cliente que paga por hora

**Diarista** - Cliente com plano diário

**Semanista** - Cliente com plano semanal

**Mensalista** - Cliente com plano mensal

Cada tipo de cliente herda da classe base Cliente, representando as diferentes modalidades de uso do estacionamento.

### Pacote Modelo.Estacionamento

**ClientesAssociados - Controla a quantidade de clientes cadastrados**

**Pagamento** - Gerencia os pagamentos (horistas pagam após uso, outros planos são antecipados)

**RelatorioDiario** - Gera relatórios financeiros diários

**RelatorioMensal** - Produz relatórios financeiros mensais

**Relatorio** - Coordena a lógica de geração e armazenamento de relatórios

**Ticket** - Gera código de barras para identificação de clientes horistas

**Vagas** - Gerencia o controle de vagas (disponíveis/ocupadas) e atribuição

### Pacote Modelo.Service

**BusinessException** - Tratamento personalizado de erros e exceções

**EstacionamentoService** - Classe principal que orquestra toda a automatização do processo

### Pacote Modelo.Veiculo

**Veiculo** - Gerencia todas as informações dos veículos estacionados

Mantém relação direta com os clientes proprietários

## 🎮 Camada Controller (Controladores)

### Pacote Controladores

**CadastroClienteController** - Intermedia o cadastro de clientes

**PagamentoController** - Gerencia os processos de pagamento

**RelatorioController** - Controla a geração de relatórios

**VeiculoController** - Intermedia as operações com veículos

Estes controladores atuam como intermediários entre a interface do usuário e a lógica de negócio.

## 👁️ Camada View (Interface do Usuário)

### Pacote View

**Menu** - Interface principal de navegação

**Cabeçalho** - Cabeçalho padrão das telas

**StatusTupla** - Exibição de status e informações

**Tabelas** - Componentes para exibição tabular de dados

### Pacotes de Suporte à Interface

**Designs** - Elementos visuais e estilização

**Janelas** - Diversas telas e formulários do sistema

**Imagens** - Arquivos de imagem utilizados na interface

**Tabelas** - Geração dinâmica de tabelas de dados

## 💾 Camada de Persistência de Dados

### Pacote DAO (Data Access Object)

**BaseDAO** - Classe base para operações de banco

**ClienteDAO** - Operações com dados de clientes

**PagamentoDAO** - Gestão de dados de pagamentos

**RelatorioDAO** - Armazenamento de relatórios

**VagaDAO** - Controle de dados de vagas

**VeiculoDAO** - Operações com dados de veículos

### Pacote Util

Estabelece a comunicação entre o sistema e o banco de dados

Fornece utilitários para operações de persistência

## 🚀 Inicialização do Sistema

### Classe Main

Responsável pela inicialização de todo o sistema

Ponto de entrada para interação do usuário

Coordena o carregamento de todos os componentes

## UML

+-----------------------------------------------------------------------+
|                             Estacionamento MVC                        |
+-----------------------------------------------------------------------+
|                                                                       |
|  +---------------------+      +-------------------+      +----------+ |
|  |        View         |      |    Controller     |      |   Model  | |
|  +---------------------+      +-------------------+      +----------+ |
|  | - Menu              |      | - CadastroCliente |      | - Cliente| |
|  | - Cabeçalho         |<---->|   Controller      |<---->|   (abs)  | |
|  | - StatusTupla       |      | - Pagamento       |      | - Horista| |
|  | - Tabelas           |      |   Controller      |      | - Diaris.| |
|  +---------------------+      | - Relatorio       |      | - Semanis| |
|                               |   Controller      |      | - Mensal.| |
|  +---------------------+      | - Veiculo         |      +----------+ |
|  |     View Helper     |      |   Controller      |                   |
|  +---------------------+      +-------------------+      +----------+ |
|  | - Designs          |                             |    | Estaciona.| |
|  | - Janelas          |                             |    +----------+ |
|  | - Imagens          |                             |    | - Clientes| |
|  | - Tabelas          |                             |    |   Associ. | |
|  +---------------------+                            |    | - Pagament| |
|                                                     |    | - Relat.D.| |
|  +---------------------+      +-------------------+ |    | - Relat.M.| |
|  |       DAO           |      |      Service      | |    | - Relatório|
|  +---------------------+      +-------------------+ |    | - Ticket  | |
|  | - BaseDAO          |<---->| - Estacionamento  | |    | - Vagas   | |
|  | - ClienteDAO       |      |   Service         | |    +----------+ |
|  | - PagamentoDAO     |      | - Business        | |                 |
|  | - RelatorioDAO     |      |   Exception       | |    +----------+ |
|  | - VagaDAO          |      +-------------------+ |    | Veiculo  | |
|  | - VeiculoDAO       |                            |    +----------+ |
|  +---------------------+                            |                 |
|                                                     |    +----------+ |
|  +---------------------+                            |    |   Util   | |
|  |        Util         |                            |    +----------+ |
|  +---------------------+                            |                 |
|  | - Database Connector|<---------------------------|                 |
|  +---------------------+                                              |
|                                                                       |
+-----------------------------------------------------------------------+


# Propriedades e princípios de Projeto

## Princípios

O projeto tem como um dos seu principais princípios a **Programação Orientada a Objeto**, que tem como bases conceituais o encapsulamento, herança, polimorfismo e abstração. Focamos em abstrair o máximo de características e comportamentos, para que o código fosse eficiente, focando sempre nos detalhes essenciais e ignorando detalhes irrelevantes.

** O Encapsulamento** visa agrupar os dados e métodos que manipula esses dados em uma única unidade, fazendo com que os dados principais estejam escondidos e o acessos a eles sejam feitos por meio de interfaces publicas(gets e sets). Abaixo temos uma demonstração de encapsulamento da classe veiculo do projeto.

public class Veiculo {
    private String placa;
    private String modelo;
    private String cor;
    private LocalDateTime horaEntrada;
    private LocalDateTime horaSaida;
    private Integer numeroVaga;

    public Veiculo(String placa, String modelo, String cor) {
        this.placa = placa;
        this.modelo = modelo;
        this.cor = cor;
    }

    public void registrarEntrada() {
        this.horaEntrada = LocalDateTime.now();
    }

    public void registrarSaida() {
        this.horaSaida = LocalDateTime.now();
    }

    public long calcularTempoEstadia() {
        if (horaEntrada == null || horaSaida == null) return 0;
        return ChronoUnit.HOURS.between(horaEntrada, horaSaida);
    }

    // Getters e Setters
    public String getPlaca() { return placa; }
    public void setPlaca(String placa) { this.placa = placa; }

    public String getModelo() { return modelo; }
    public void setModelo(String modelo) { this.modelo = modelo; }

    public String getCor() { return cor; }
    public void setCor(String cor) { this.cor = cor; }

    public LocalDateTime getHoraEntrada() { return horaEntrada; }
    public void setHoraEntrada(LocalDateTime horaEntrada) { this.horaEntrada = horaEntrada; }

    public LocalDateTime getHoraSaida() { return horaSaida; }
    public void setHoraSaida(LocalDateTime horaSaida) { this.horaSaida = horaSaida; }

    public Integer getNumeroVaga() { return numeroVaga; }
    public void setNumeroVaga(Integer numeroVaga) { this.numeroVaga = numeroVaga; }
}

**A Herança** permite que subclasses(classe filha) herdem propriedades de uma superclasse classes mãe, E esse principio fica bem explicito em nosso código, pois as classes Horista, Diarista, Semanista e mensalista herdam caractéristicas da classe Cliente, o comando que explicita essa herança nesse caso e o extends.

public abstract class Cliente {
    private String nome;
    private String cpf;
    private String telefone;
    private List<Veiculo> veiculos;
    
    public Cliente() {
        this.veiculos = new ArrayList<>();
    }

    public Cliente(String nome, String cpf, String telefone) {
        this.nome = nome;
        this.cpf = cpf;
        this.telefone = telefone;
        this.veiculos = new ArrayList<>();
    }

    ...
}


public class Diarista extends Cliente {

    private double taxaDiaria;
    private LocalDateTime dataValidade;

    public Diarista(String nome, String cpf, String telefone, double taxaDiaria) {
        super(nome, cpf, telefone);
        this.taxaDiaria = taxaDiaria;
        this.dataValidade = LocalDateTime.now().plusDays(1);
    }

    ...
}

**O Polimorfismo** é a capacidade de um objeto transmitir a mesma mensagem de formas diferentes e no projeto isso se configura através de Sobrescrita(Overriding), onde uma subclasses fornece uma implementação modificada para um métodos já definido na sua superclasse. Isso esta bem definido nas classes cliente(superclasses) e semanista(subclasse).

public abstract class Cliente {

    private String nome;
    private String cpf;
    private String telefone;
    private List<Veiculo> veiculos;
    
    ...

    public abstract double calcularPagamento(Veiculo veiculo);
    
    ...
}

public class Semanista extends Cliente {
    private double taxaSemanal;
    private LocalDateTime dataValidade;

  ...

    @Override
    public double calcularPagamento(Veiculo veiculo) {
        if (veiculo == null || veiculo.getHoraEntrada() == null || veiculo.getHoraSaida() == null) {
            return 0.0;
        }
        
        long horas = ChronoUnit.HOURS.between(
            veiculo.getHoraEntrada(), 
            veiculo.getHoraSaida()
        );
        
        long semanas = (long) Math.ceil(horas / (24.0 * 7));
        return semanas * taxaSemanal;
    }

    ...
}

Utilizamos Como banco de dados o SQL, que tem como princípios ACID(Atomicidade, consistência, isolamento e Durabilidade). Por se tratar de um software destinado a gerenciar todo um sistema de estacionamento, o banco de dados tem que ser confiável, pois a integridade dos dados e também a sua veracidade são de suma importância para a gestão do mesmo.

## Propriedades

Uma das propriedades do projeto foca no cadastro de usuários e veículos que serão associados aos seus proprietários. Diante disso tem que se validar se o cliente já esta cadastrado e utilizando alguma vaga, essa validação é de suma importância para que não ocorra duplicidade e que seja garantido a integridade dos dados. O cliente não tendo cadastro o mesmo é cadastrado e uma vaga e destinada para o mesmo.

public class CadastroClienteController {

    private cadCliente view;
    private EstacionamentoService service;
    private Veiculo veiculo;
    private String tipoCliente;

    public CadastroClienteController(cadCliente view, EstacionamentoService service, Veiculo veiculo, String tipoCliente) {
        this.view = view;
        this.service = service;
        this.veiculo = veiculo;
        this.tipoCliente = tipoCliente;
    }

    public void processarCadastro(String cpf, String nome, String telefone,
            String placa, String modelo, String cor) {
        try {
            validarCampos(cpf, nome, telefone, placa, modelo, cor);

            Veiculo veiculoCadastrado = (veiculo != null) ? veiculo : new Veiculo(placa, modelo, cor);

            Cliente cliente = criarCliente(cpf, nome, telefone);

            int numeroVaga = service.registrarEntrada(veiculoCadastrado, cliente);
            service.salvarCliente(cliente);
            view.mostrarSucesso("Cliente cadastrado e veículo estacionado na vaga: " + numeroVaga);
            view.fecharJanela();

        } catch (BusinessException e) {
            view.mostrarErro("Erro no cadastro: " + e.getMessage());
        } catch (Exception e) {
            view.mostrarErro("Erro inesperado: " + e.getMessage());
        }
    }

    private void validarCampos(String cpf, String nome, String telefone,
            String placa, String modelo, String cor) throws BusinessException {

        String cpfSemMascara = cpf.replaceAll("[^0-9]", "");
        String telefoneSemMascara = telefone.replaceAll("[^0-9]", "");
        
        
        if (cpfSemMascara.isEmpty() || nome.isEmpty() || telefoneSemMascara.isEmpty()
                || placa.isEmpty() || modelo.isEmpty() || cor.isEmpty()) {
            throw new BusinessException("Preencha todos os campos obrigatórios");
        }

        if (cpfSemMascara.length() != 11) {
            throw new BusinessException("CPF deve ter 14 dígitos");
        }

        if (telefoneSemMascara.length() != 11) {
            throw new BusinessException("Telefone deve ter 11 dígitos");
        }

        if (placa.length() != 7) {
            throw new BusinessException("Placa deve ter 7 caracteres");
        }

    }

    private Cliente criarCliente(String cpf, String nome, String telefone) throws BusinessException {
        switch (tipoCliente) {
            case "Mensalista":
                return new Mensalista(nome, cpf, telefone, 300.0); // taxa mensal

            case "Semanista":
                return new Semanista(nome, cpf, telefone, 100.0); // taxa semanal

            case "Diarista":
                return new Diarista(nome, cpf, telefone, 50.0); // taxa diária

            default:
                throw new BusinessException("Tipo de cliente inválido: " + tipoCliente);
        }
    }

    public void preencherDadosVeiculo() {
        if (veiculo != null) {
            view.setPlaca(veiculo.getPlaca());
            view.setModelo(veiculo.getModelo());
            view.setCor(veiculo.getCor());
            view.bloquearCamposVeiculo(); // mantém os que foram inseridos no panel veículos.
        }
    }

    public void cancelarCadastro() {
        view.fecharJanela();
    }

}

Outra propriedade é a de gerar o calculo para o pagamento, para isso é calculado o tempo de permanencia, e feito uma calculo de valor a ser pago.

public class PagamentoController {
    private Pagar view;
    private EstacionamentoService service;
    private PagamentoDAO pagamentoDAO;
    private Veiculo veiculo;
    private String placa;
    public PagamentoController(Pagar view, EstacionamentoService service, String placa) {
        this.view = view;
        this.service = service;
        this.pagamentoDAO = new PagamentoDAO();
        this.placa = placa;
        carregarDadosVeiculo(placa);
    }

    private void carregarDadosVeiculo(String placa) {
        try {
            this.veiculo = service.buscarVeiculoPorPlaca(placa);
            if (veiculo != null) {
                view.exibirDadosVeiculo(veiculo);
                calcularValorTotal();
            }
        } catch (BusinessException e) {
            view.mostrarErro("Erro ao carregar veículo: " + e.getMessage());
        }
    }

    private void calcularValorTotal() {
        if (veiculo != null && veiculo.getHoraEntrada() != null && veiculo.getHoraSaida() != null) {
            long horas = Duration.between(veiculo.getHoraEntrada(), veiculo.getHoraSaida()).toHours();
            double valorTotal = horas * 8.0; // R$ 8,00 por hora
            
            view.setTempoEstadia((int) horas);
            view.setValorTotal(valorTotal);
        }
    }

    public void processarPagamento(String formaPagamento, Double valorPago) {
    try {
        // ⬇️ DELEGA TUDO PARA O SERVICE QUE JÁ EXISTE!
        Pagamento pagamento = service.processarPagamento(placa, formaPagamento, valorPago);
        
        // Mostrar resultado
        String mensagem = "Pagamento processado com sucesso!";
        if (pagamento.getTroco() > 0) {
            mensagem += " Troco: R$ " + String.format("%.2f", pagamento.getTroco());
        }
        
        view.mostrarSucesso(mensagem);
        view.fecharJanela();
        
    } catch (BusinessException e) {
        view.mostrarErro(e.getMessage());
    }
}

O registro de entrada e saida é feito para que se tenha o controle de quantas vasgas estão ocupadas e quais são, e quantas vagas estão disponiveis e quais são.

public VeiculoController(Veiculos view, EstacionamentoService service){
       this.view = view;
       this.service = service;
   }
   
   public void processarEntradaVeiculo(String placa, String modelo, String cor, String tipoCliente) {
        try {
            Veiculo veiculo = new Veiculo(placa, modelo, cor);
            
            if ("Horista".equals(tipoCliente)) {
                processarHorista(veiculo);
            } else {
                processarClienteAssinante(veiculo, tipoCliente);
            }
            
        } catch (BusinessException e) {
            view.mostrarErro("Erro ao processar entrada: " + e.getMessage());
        }
    }

    private void processarHorista(Veiculo veiculo) throws BusinessException {
        Cliente horista = new Horista();
        int vaga = service.registrarEntrada(veiculo, horista);
        view.mostrarSucesso("Veículo estacionado na vaga: " + vaga);
        view.limparCamposEntrada();
    }

    private void processarClienteAssinante(Veiculo veiculo, String tipoCliente) throws BusinessException {
        Cliente cliente = service.buscarClientePorVeiculo(veiculo.getPlaca());
        
        if (cliente != null) {
            int vaga = service.registrarEntrada(veiculo, cliente);
            view.mostrarSucesso("Cliente existente - Vaga: " + vaga);
            view.limparCamposEntrada();
        } else {
            view.abrirCadastroCliente(veiculo, tipoCliente);
        }
    }

    public void pesquisarVeiculoSaida(String placa) {
        try {
            Veiculo veiculo = service.buscarVeiculoPorPlaca(placa);
            
            if (veiculo != null) {
                Cliente cliente = service.buscarClientePorVeiculo(placa);
                view.preencherCamposSaida(veiculo, cliente);
            } else {
                view.mostrarAviso("Veículo não encontrado: " + placa);
            }
            
        } catch (BusinessException e) {
            view.mostrarErro("Erro na pesquisa: " + e.getMessage());
        }
    }

    public void processarSaidaVeiculo(String placa) {
    try {
        // 1. Registrar apenas a saída (libera vaga, mas NÃO processa pagamento)
        Pagamento dadosSaida = service.registrarSaida(placa);
        
        // 2. Verificar tipo de cliente
        if (dadosSaida.getCliente() instanceof Horista) {
            // Horista: precisa abrir tela de pagamento
            view.abrirTelaPagamento(placa);
            view.mostrarAviso("Abra a tela de pagamento para finalizar");
            
        } else {
            // Clientes assinantes: pagamento já está contemplado na assinatura
            view.mostrarSucesso("Saída registrada para cliente assinante");
            view.limparCamposSaida();
            
            // ⬇️ OPcional: atualizar a tabela do pátio
            if (view.getPatio() != null) {
                view.getPatio().atualizarTabela();
            }
        }
        
    } catch (BusinessException e) {
        view.mostrarErro("Erro ao registrar saída: " + e.getMessage());
    }
}
}

O relatorio e importante para o admistrador do estabelecimento para que o mesmo tenha controle de custos, de quantidade de usuarios. Esses relatorios são diarios e mensais contribuindo para que as melhores medidas sejam tomadas pelo proprietario.

public class RelatorioController {

    private RelatorioDAO relatorioDAO;
    private EstacionamentoService service;

    public RelatorioController(EstacionamentoService service) {
        this.relatorioDAO = new RelatorioDAO();
        this.service = service;
    }

    public void carregarRelatorioDiario(JTable tabDia) {
        DefaultTableModel model = (DefaultTableModel) tabDia.getModel();
        model.setRowCount(0); // Limpa a tabela

        try {
            relatorioDAO.buscarRelatorioDiario(model); // Preenche com dados
            System.out.println("✅ Diário carregado: " + model.getRowCount() + " linhas");
        } catch (SQLException e) {
            System.out.println("❌ Erro: " + e.getMessage());
        }
    }

    public void carregarRelatorioMensal(JTable tabMes) {
        DefaultTableModel model = (DefaultTableModel) tabMes.getModel();
        model.setRowCount(0);

        try {
            relatorioDAO.buscarRelatorioMensal(model);
            System.out.println("✅ Mensal: " + model.getRowCount() + " linhas");
        } catch (SQLException e) {
            System.out.println("❌ Erro no mensal: " + e.getMessage());
        }
    }

    public void carregarClientesAssociados(JTable tabClientes) {
        DefaultTableModel model = (DefaultTableModel) tabClientes.getModel();
        model.setRowCount(0);

        try {
            relatorioDAO.buscarClientesAssociados(model);
            System.out.println("✅ Clientes: " + model.getRowCount() + " linhas");
        } catch (SQLException e) {
            System.out.println("❌ Erro nos clientes: " + e.getMessage());
        }
    }

    // ⬇️ Mantenha os outros métodos auxiliares...
    public double getTotalMensal() {
        try {
            return relatorioDAO.getTotalMensal();
        } catch (SQLException e) {
            return 0.0;
        }
    }

    public double getTotalDiario() {
        try {
            return relatorioDAO.getTotalDiario();
        } catch (SQLException e) {
            return 0.0;
        }
    }

    public int getTotalClientes() {
        try {
            return relatorioDAO.getTotalClientes();
        } catch (SQLException e) {
            return 0;
        }
    }

    public String formatarValor(double valor) {
        return String.format("R$ %.2f", valor);
    }

    // ⬇️ DEBUG SIMPLIFICADO
    public void debugConexao() {
        System.out.println("=== DEBUG CONEXÃO ===");
        System.out.println("Total diário: " + getTotalDiario());
        System.out.println("Total mensal: " + getTotalMensal());
        System.out.println("Total clientes: " + getTotalClientes());
    }
}


















