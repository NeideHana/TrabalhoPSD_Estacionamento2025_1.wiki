> Testes do Sofwtare

Os testes de funcionamento e qualidade do Software foram feitos de duas formas:
A primeira na construção de um banco de dados com as tabelas necessárias armazenando os registros feitos na interface gráfica. Dessa forma o software não se tornou dependente de arrayLists ou dados eram perdidos a cada reinício do programa, assim dando um fluxo mais realista ao propósito de armazenar informações de clientes associados, sem a necessidade de fazer o cadastro a cada novo pedido para estacionar.
Para isso usamos a biblioteca Postgresql na Ide.
# 
     -- Tabela cliente
    CREATE TABLE cliente (
    cpf VARCHAR(11) PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    telefone VARCHAR(11),
    tipo_cliente VARCHAR(20) NOT NULL,
    data_validade TIMESTAMP
    );

    -- Tabela vagas
    CREATE TABLE vagas (
    numero SERIAL PRIMARY KEY,
    tipo VARCHAR(20) NOT NULL DEFAULT 'NORMAL',
    disponivel BOOLEAN NOT NULL DEFAULT true
    );

    -- Tabela veiculo
    CREATE TABLE veiculo (
    placa VARCHAR(7) PRIMARY KEY,
    modelo VARCHAR(50) NOT NULL,
    cor VARCHAR(20),
    numero_vaga INTEGER REFERENCES vagas(numero),
    hora_entrada TIMESTAMP,
    hora_saida TIMESTAMP,
    cliente_cpf VARCHAR(11) REFERENCES cliente(cpf)
    );
    
    -- Tabela pagamento
    CREATE TABLE pagamento (
    id SERIAL PRIMARY KEY,
    placa_vei VARCHAR(7) REFERENCES veiculo(placa),
    hora_entrada TIMESTAMP NOT NULL,
    hora_saida TIMESTAMP NOT NULL,
    tempo_estadia INTEGER, -- em horas
    valor_total DECIMAL(10,2) NOT NULL,
    forma_pagamento VARCHAR(20) NOT NULL CHECK (forma_pagamento IN ('PIX', 'DINHEIRO', 'CREDITO', 'DEBITO')),
    valor_pago DECIMAL(10,2), -- para calcular troco
    troco DECIMAL(10,2),
    data_pagamento TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    );

    -- Tabela pag_dia
    CREATE TABLE pag_dia(
    dia TIMESTAMP PRIMARY KEY,
    quantidade INT,
    valor DECIMAL(10,2)
    );
    -- Tabela pag_mes  
    CREATE TABLE pag_mes(
    mes VARCHAR(15),
    ano VARCHAR(4),
    quantidade INT,
    valor_total DECIMAL(10,2),
    PRIMARY KEY (mes, ano)
    );

    -- Tabela associados CORRIGIDA
    CREATE TABLE associados(
    tipo_cl VARCHAR(20) PRIMARY KEY,
    quantidade INT
    );

# 
A segunda forma foi relevante para testar a parte de relatórios informativos que são a garantia do cliente em entender como estão seu caixa, seu movimento e se há uma adesão dos usuários em se associar ao convênio de estacionamento. Um preenchimento manual do banco de dados, usando a linguagem sql, garantiu que a interação 'banco-software' acontecesse e as tabelas mostrassem dados armazenados. 

    INSERT INTO cliente (cpf, nome, telefone, tipo_cliente, data_validade) VALUES
    ('15076723118', 'Maria Silva', '31987654321', 'MENSALISTA', '2025-12-31 23:59:59'),
    ('04836859644', 'João Santos', '11999998888', 'MENSALISTA', '2025-11-15 23:59:59'),
    ('53748716111', 'Ana Oliveira', '21977776666', 'DIARISTA', '2025-09-20 23:59:59'),
    ('85426992925', 'Pedro Costa', '81966665555', 'DIARISTA', '2025-09-18 23:59:59'),
    ('40471922764', 'Carla Rodrigues', '41955554444', 'SEMANISTA', '2025-09-25 23:59:59'),
    ('43868877244', 'Lucas Pereira', '11944443333', 'SEMANISTA', '2025-09-22 23:59:59'),
    ('69968045355', 'Fernanda Lima', '21933332222', 'MENSALISTA', '2025-10-10 23:59:59'),
    ('85933640077', 'Ricardo Alves', '81922221111', 'DIARISTA', '2025-09-19 23:59:59'),
    ('17666500791', 'Juliana Martins', '31911110000', 'SEMANISTA', '2025-09-24 23:59:59'),
    ('80253362299', 'Bruno Souza', '11900009999', 'DIARISTA', '2025-09-17 23:59:59'),
    ...;

    INSERT INTO vagas (numero, tipo, disponivel) VALUES 
    (1, 'HORISTA', true), (2, 'HORISTA', true), (3, 'HORISTA', true), (4, 'HORISTA', true), (5, 'HORISTA', true),
    (6, 'HORISTA', true), (7, 'HORISTA', true), (8, 'HORISTA', true), (9, 'HORISTA', true), (10, 'HORISTA', true),
    (11, 'HORISTA', true), (12, 'HORISTA', true), (13, 'HORISTA', true), (14, 'HORISTA', true), (15, 'HORISTA', true),
    (16, 'HORISTA', true), (17, 'HORISTA', true), (18, 'HORISTA', true), (19, 'HORISTA', true), (20, 'HORISTA', true),
    (21, 'DIARISTA', true), (22, 'DIARISTA', true), (23, 'DIARISTA', true), (24, 'DIARISTA', true), (25, 'DIARISTA', true),
    (26, 'DIARISTA', true), (27, 'DIARISTA', true), (28, 'DIARISTA', true), (29, 'DIARISTA', true), (30, 'DIARISTA', true),
    (31, 'DIARISTA', true), (32, 'DIARISTA', true), (33, 'DIARISTA', true), (34, 'DIARISTA', true), (35, 'DIARISTA', true),
    (36, 'SEMANISTA', true), (37, 'SEMANISTA', true), (38, 'SEMANISTA', true), (39, 'SEMANISTA', true), (40, 'SEMANISTA', true),
    (41, 'SEMANISTA', true), (42, 'SEMANISTA', true), (43, 'SEMANISTA', true), (44, 'SEMANISTA', true), (45, 'SEMANISTA', true),
    (46, 'SEMANISTA', true), (47, 'SEMANISTA', true), (48, 'SEMANISTA', true), (49, 'SEMANISTA', true), (50, 'SEMANISTA', true),
    (51, 'MENSALISTA', true), (52, 'MENSALISTA', true), (53, 'MENSALISTA', true), (54, 'MENSALISTA', true), (55, 'MENSALISTA', true),
    (56, 'MENSALISTA', true), (57, 'MENSALISTA', true), (58, 'MENSALISTA', true), (59, 'MENSALISTA', true), (60, 'MENSALISTA', true),
    (61, 'MENSALISTA', true), (62, 'MENSALISTA', true), (63, 'MENSALISTA', true), (64, 'MENSALISTA', true), (65, 'MENSALISTA', true),
    (66, 'MENSALISTA', true), (67, 'MENSALISTA', true), (68, 'MENSALISTA', true), (69, 'MENSALISTA', true), (70, 'MENSALISTA', true),
    (71, 'HORISTA', true), (72, 'HORISTA', true), (73, 'HORISTA', true), (74, 'HORISTA', true), (75, 'HORISTA', true),
    (76, 'HORISTA', true), (77, 'HORISTA', true), (78, 'HORISTA', true), (79, 'HORISTA', true), (80, 'HORISTA', true),
    (81, 'HORISTA', true), (82, 'HORISTA', true), (83, 'HORISTA', true), (84, 'HORISTA', true), (85, 'HORISTA', true),
    (86, 'HORISTA', true), (87, 'HORISTA', true), (88, 'HORISTA', true), (89, 'HORISTA', true), (90, 'HORISTA', true);


    INSERT INTO veiculo (placa, modelo, cor, numero_vaga, hora_entrada, cliente_cpf) VALUES
    ('ABC0001', 'Fiat Uno', 'Branco', 6, '2025-09-10 23:28:31', NULL),
    ('JKL0023', 'VW Gol', 'Preto', 12, '2025-09-10 18:05:07', NULL),
    ('QWE0090', 'Toyota Corolla', 'Prata', 35, '2025-09-10 04:11:58', '15076723118'),
    ('ZXC0087', 'Honda Civic', 'Azul', 56, '2025-09-10 23:49:07', '04836859644'),
    ('RTY0032', 'Ford Ka', 'Vermelho', 2, '2025-09-10 01:20:29', NULL),
    ('UIO0055', 'Renault Kwid', 'Cinza', 32, '2025-09-10 16:35:27', '53748716111'),
    ('MNB0012', 'Chevrolet Onix', 'Preto', 22, '2025-09-10 20:56:22', '85426992925'),
    ('POI0078', 'Hyundai HB20', 'Branco', 7, '2025-09-10 23:30:50', NULL),
    ('ASD0044', 'Jeep Compass', 'Verde', 65, '2025-09-10 14:22:00', '40471922764'),
    ('FGH0021', 'Nissan Kicks', 'Azul', 45, '2025-09-10 05:14:39', '43868877244'),
    ('VBN0066', 'Peugeot 208', 'Amarelo', 17, '2025-09-10 14:15:27', NULL),
    ('YUI0090', 'Fiat Argo', 'Prata', 50, '2025-09-10 11:31:53', '69968045355'),
    ('HJK0033', 'Chevrolet Prisma', 'Vermelho', 47, '2025-09-10 02:04:58', '85933640077'),
    ('LOP0018', 'Ford Fiesta', 'Branco', 1, '2025-09-10 06:58:15', NULL),
    ('QAZ0071', 'VW Voyage', 'Cinza', 10, '2025-09-10 06:27:24', NULL),
    ('WSX0027', 'Honda Fit', 'Azul', 19, '2025-09-10 10:48:32', NULL),
    ('EDC0059', 'Renault Sandero', 'Preto', 30, '2025-09-10 17:59:49', '17666500791'),
    ('RFV0048', 'Celta', 'Verde', 28, '2025-09-10 13:00:03', '80253362299'),
    ('TGB0020', 'Toyota Yaris', 'Prata', 59, '2025-09-10 19:07:27', '63036479497'),
    ('ZSE0084', 'Saveiro', 'Branco', 60, '2025-09-10 17:41:15', '43167970270'),
    ('XDR0013', 'Fiat Siena', 'Vermelho', 39, '2025-09-10 06:55:00', '81856796774'),
    (...);

    -- 2. INSERIR PAGAMENTOS DIÁRIOS (Setembro 2025 - dados reais)
    INSERT INTO pagamento (placa_vei, hora_entrada, hora_saida, tempo_estadia, valor_total, forma_pagamento, valor_pago, troco, data_pagamento)
    VALUES
    -- Pagamentos para 10/09/2025 (veículos que já estavam estacionados)
    ('ABC0001', '2025-09-10 08:00:00', '2025-09-10 12:30:00', 5, 40.00, 'PIX', 40.00, 0.00, '2025-09-10 12:35:00'),
    ('JKL0023', '2025-09-10 09:15:00', '2025-09-10 15:45:00', 7, 56.00, 'CREDITO', 56.00, 0.00, '2025-09-10 15:50:00'),
    ('QWE0090', '2025-09-10 07:30:00', '2025-09-10 18:20:00', 11, 88.00, 'DEBITO', 88.00, 0.00, '2025-09-10 18:25:00'),
    ('RTY0032', '2025-09-10 10:00:00', '2025-09-10 14:30:00', 5, 40.00, 'DINHEIRO', 50.00, 10.00, '2025-09-10 14:35:00'),
    ('UIO0055', '2025-09-10 08:45:00', '2025-09-10 17:15:00', 9, 72.00, 'PIX', 72.00, 0.00, '2025-09-10 17:20:00'),

    -- Pagamentos para dias anteriores (simulação de Setembro)
    ('MNB0012', '2025-09-09 09:00:00', '2025-09-09 16:30:00', 8, 64.00, 'CREDITO', 64.00, 0.00, '2025-09-09 16:35:00'),
    ('POI0078', '2025-09-09 10:30:00', '2025-09-09 14:45:00', 5, 40.00, 'DEBITO', 40.00, 0.00, '2025-09-09 14:50:00'),
    ('ASD0044', '2025-09-08 08:15:00', '2025-09-08 18:30:00', 11, 88.00, 'DINHEIRO', 100.00, 12.00, '2025-09-08 18:35:00'),
    ('FGH0021', '2025-09-08 11:00:00', '2025-09-08 15:20:00', 5, 40.00, 'PIX', 40.00, 0.00, '2025-09-08 15:25:00'),
    ('VBN0066', '2025-09-07 13:00:00', '2025-09-07 19:45:00', 7, 56.00, 'CREDITO', 56.00, 0.00, '2025-09-07 19:50:00');

    -- 3. INSERIR RELATÓRIOS DIÁRIOS (Setembro 2025)
    INSERT INTO pag_dia (dia, quantidade, valor)
    VALUES
    ('2025-09-10 00:00:00', 5, 296.00),
    ('2025-09-09 00:00:00', 2, 104.00),
    ('2025-09-08 00:00:00', 2, 128.00),
    ('2025-09-07 00:00:00', 1, 56.00);

    -- 4. INSERIR RELATÓRIOS MENSAL (Abril à Setembro 2025 - 6 meses)
    INSERT INTO pag_mes (mes, ano, pagamento, total)
    VALUES
    ('Setembro', '2025', 584.00, 584.00),
    ('Agosto', '2025', 3200.00, 3200.00),
    ('Julho', '2025', 2850.00, 2850.00),
    ('Junho', '2025', 3100.00, 3100.00),
    ('Maio', '2025', 2950.00, 2950.00),
    ('Abril', '2025', 2700.00, 2700.00);

    -- 5. INSERIR ESTATÍSTICAS DE ASSOCIADOS
    INSERT INTO associados (tipo_cl, quantidade)
    VALUES
    ('MENSALISTA', 8),
    ('DIARISTA', 6),
    ('SEMANISTA', 5);

    -- 6. ATUALIZAR HORA_SAIDA DOS VEÍCULOS QUE FORAM PAGOS
    UPDATE veiculo SET hora_saida = '2025-09-10 12:30:00' WHERE placa = 'ABC0001';
    UPDATE veiculo SET hora_saida = '2025-09-10 15:45:00' WHERE placa = 'JKL0023';
    UPDATE veiculo SET hora_saida = '2025-09-10 18:20:00' WHERE placa = 'QWE0090';
    UPDATE veiculo SET hora_saida = '2025-09-10 14:30:00' WHERE placa = 'RTY0032';
    UPDATE veiculo SET hora_saida = '2025-09-10 17:15:00' WHERE placa = 'UIO0055';

Criando as variantes de clientes, valores, horários e dias, conseguimos ver, através de dados, quais eram os principais pontos de problema entre a Front e o BackEnd, assim ajustando conforme a necessidade do cliente.


***
> Qualidade
Uma das principais preocupações da equipe foi sobre a facilidade e a experiência do Usuário em utilizar as funções implementadas. O foco em janelas com mensagens claras, padrões de cores que atraem a atenção do usuário no que deve fazer, e também mensagens do sistema gerando confirmação e avisos, além de oferecer uma usabilidade prática para o usuário, foi uma forma da equipe poder ver a qualidade de implementação. 
Buscamos desenvolver um software moderno, fugindo do padrão frio do Windows e pensando nos programas Web que são atrativos para os clientes, com desing moderno, cantos arredondados e tabelas interativas. 
Para isso, bibliotecas do java como a FlatLaf, MigLayout, Swing, AWt, Commons, XML, TimingFramework, além das já presentes no JDK como DefaulTableModel e Border, gerando a soma de resultado seguintes:
<img width="1000" height="654" alt="entradaHorista" src="https://github.com/user-attachments/assets/e1f4019f-aa0e-43e2-8b9e-28f1e8a66605" />
<img width="1000" height="656" alt="confirHorista" src="https://github.com/user-attachments/assets/dd65fc4b-2eba-49d6-8838-e036f0b35a60" />
<img width="1000" height="543" alt="ocupadaHorista" src="https://github.com/user-attachments/assets/14667299-0c4f-49ff-88b6-689f5769a197" />
<img width="447" height="432" alt="saida" src="https://github.com/user-attachments/assets/a5e7691b-8d6a-4289-a1fc-69e68420cefc" />
<img width="505" height="497" alt="pag" src="https://github.com/user-attachments/assets/5d0b0f26-3436-4bf5-84ef-57548a88e162" />
<img width="525" height="510" alt="pag2" src="https://github.com/user-attachments/assets/680a2f22-c19f-4ea2-891a-7890e9191966" />
<img width="523" height="488" alt="pag3" src="https://github.com/user-attachments/assets/fa9f368d-d79a-445d-be4b-efb3f82f35c0" />
<img width="478" height="171" alt="pag4" src="https://github.com/user-attachments/assets/a2818be8-98d0-4b1d-be6f-208df3abc360" />
<img width="900" height="76" alt="sairHorista" src="https://github.com/user-attachments/assets/77b9cbf5-16cf-4f2e-9a29-bd1905c56679" />
<img width="1000" height="510" alt="entrada-Associado" src="https://github.com/user-attachments/assets/782bcfdc-60ab-4c65-8fa6-852b32281171" />
<img width="1000" height="661" alt="conf-Associado" src="https://github.com/user-attachments/assets/609ffe68-bdcb-452c-8788-4b83a5724433" />
<img width="900" height="69" alt="vagaOcupada" src="https://github.com/user-attachments/assets/f31785b2-12ef-4c8b-affe-0f190ff7fdd1" />
<img width="1000" height="653" alt="relatorios" src="https://github.com/user-attachments/assets/285be71e-ca1c-4db1-a3e2-364afd7277c3" />
<img width="1000" height="660" alt="administrativo" src="https://github.com/user-attachments/assets/e5d10bdf-00b5-4325-9c97-241896c9a7a7" />
<img width="1000" height="405" alt="configurações" src="https://github.com/user-attachments/assets/be3713cf-812a-4d91-b47a-4dde8ae27929" />
<img width="1000" height="656" alt="systemOut" src="https://github.com/user-attachments/assets/fee9b4bf-f5ac-45d8-a22d-4cbc5b90bcd9" />

Com as mensagens de confirmação, atualização das tabelas e mudança dos componentes, conseguimos verificar a qualidade e pontos críticos na cobertura dos testes e o que foi possível entregar ao cliente dentro do prazo estipulado.



