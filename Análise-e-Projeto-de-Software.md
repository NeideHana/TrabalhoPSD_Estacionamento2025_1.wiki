# Projeto Arquitetura do Sistema

Nosso projeto foi estruturado com base na arquitetura MVC (Model-View-Controller) atraves da linguam de programação JAVA, uma escolha estratégica que organiza o sistema em três camadas principais, cada uma com responsabilidades bem definidas:

**Model:** É o coração das nossas regras de negócio. Aqui, concentramos toda a lógica essencial do estacionamento — como cálculo de tarifas, gestão de vagas e validações. Essa separação garante que as operações críticas sejam consistentes, testáveis e independentes da interface.

**View:** Representa a interface com o usuário — tudo o que é exibido na tela. É por meio dela que o cliente interage com o sistema, registrando entradas, saídas e consultando informações. Nosso foco aqui foi criar uma experiência intuitiva e eficiente.

**Controller:** Atua como intermediário entre a View e o Model. Ele recebe os comandos do usuário (como um clique em um botão), solicita ao Model o processamento necessário — aplicando regras de negócio — e atualiza a View com os resultados.

Essa arquitetura foi escolhida para atender com clareza às necessidades do cliente e agilizar o desenvolvimento. Como cada camada atua de modo independente, foi possível trabalhar em paralelo — evoluindo a interface, ajustando regras ou refinando a lógica de controle sem interromper outras frentes.
Além disso, a arquitetura MVC facilita muito a organização e a manutenção do código. Novas funcionalidades podem ser integradas de forma modular, e testes podem ser realizados camada por camada, assegurando qualidade e confiabilidade em cada etapa.

# Projeto de Componentes 



# Propriedades e princípios de Projeto

## Principios

O projeto tem como um dos seu principais principios a **Programação Orientada a Objeto**, que tem como bases conceituais o encapsulamento, herança, polimorfirmo e abstração. Focamos em abstrar o maximo de caracteristicas e comportamentos, para que o codigo fosse eficiente, focando sempre nos detalhes essesciais e ignorando detalhes irrelevantes.

** O Encapsulamento** visa agrupar os dados e metodos que manipula esses dados em uma unica unidade, fazendo com que os dados principais estejam escondidos e o acessos a eles sejam feitos por meio de interfaces publicas(gets e sets). Abaixo temos uma demonstração de encapsulamento da classe veiculodo do projeto.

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

**O Polimorfirmo** é a capacidade de um objeto transmitir a mesma mensagem de formas diferentes e no projeto isso se configura atravs de Sobrescrita(Overriding), onde uma subclasses fornece uma implementação modificada para um metodos ja definido na sua superclasse. Isso esta bem definido nas classes cliente(superclasses) e semanista(subclasse).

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

Utilizamos Como banco de dados o SQL, que tem como principios ACID(Atomicidade, consistencia, isolamento e Durabilidade). Por se tratar de um software destinado a gerenciar todo um sistema de estacionamento, o banco de dados tem que ser confiavel, pois a integridade dos dados e também a sua veracidade são de suma importancia para a gestão do mesmo.













