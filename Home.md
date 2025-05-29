# Aplicativo de Gestão de Despesas Pessoais

## Faculdade de Computação e Informática  
**Curso:** Ciência da Computação  
**Disciplina:** Engenharia de Software  

### Equipe
- Gustavo Fugulin Soares da Silva - 10418552  
- Otto Martins Mota - 10418170  
- Yuri Milliet da Silva - 10417884   

**São Paulo, 01/2025**

---

## Sumário

1. [Contexto de Negócio e Processos](#contexto-de-negocio-e-processos)
   - [Modelo de Negócio](#modelo-de-negocio)
   - [Diagrama de Classes de Domínio](#diagrama-de-classes-de-dominio)
2. [Casos de Uso e Requisitos](#casos-de-uso-e-requisitos)
   - [Diagrama de Casos de Uso](#diagrama-de-casos-de-uso)
   - [Diagrama de Estados](#diagrama-de-estados)
   - [Protótipo](#prototipo)
   - [Requisitos Funcionais](#requisitos-funcionais)
   - [Requisitos Não Funcionais](#requisitos-nao-funcionais)
3. [Modelos de Projeto](#modelos-de-projeto)
4. [Modelos de Componentes](#modelos-de-componentes)
5. [Modelo de Implantação](#modelo-de-implantacao)


## 1. Objetivo

Desenvolver um **aplicativo mobile para controle de despesas pessoais**, que permita aos usuários **registrar, categorizar e acompanhar seus gastos** de forma simples, organizada e inteligente, substituindo o uso de planilhas, papéis e notas fiscais, com foco em **facilidade de uso, visualização clara e auxílio na tomada de decisões financeiras.**

### 1.1 Necessidade de Negócio

Muitas pessoas têm dificuldade em organizar e controlar suas finanças pessoais, recorrendo a métodos manuais como anotações em papel, planilhas genéricas ou acúmulo de notas fiscais, o que gera falta de visão clara sobre os gastos, risco de endividamento e perda de controle financeiro.

Existe a necessidade de uma ferramenta acessível, intuitiva e prática, que centralize o controle das despesas diárias, possibilite registro rápido, categorização de gastos, geração de relatórios e análise simples, auxiliando o usuário na tomada de decisões conscientes sobre o uso do dinheiro.

### 1.2 Visão Atual do Negócio

![BPMN AS IS drawio](https://github.com/user-attachments/assets/4dd08954-98d9-4093-839b-03ddca9705a6)

Imagem 1: Diagrama BPMN “As is”

## 2. Contexto de Negócio e Processos
O sistema de gestão financeira pessoal tem como objetivo fornecer uma plataforma digital centralizada para que pessoas físicas possam controlar, planejar e projetar sua vida financeira com base em suas receitas, despesas, contas, dívidas, metas e investimentos.
O sistema permite que cada cliente atue com múltiplos papéis (pagador, recebedor, devedor, investidor, planejador), lidando com transações reais entre contas e entidades externas (pessoas, empresas, instituições financeiras).
Nesta primeira versão, o sistema de gestão financeira permitirá que os clientes registrem suas transações de forma manual. Isso facilita a entrada de dados, reduz a complexidade técnica e permite validar os principais fluxos de uso.

### 2.1 Modelo de Negócio Proposto

![BPMN To BE drawio (1)](https://github.com/user-attachments/assets/6a3a9ba1-6211-4f01-bdab-78bb016b36dd)

Imagem 2: Diagrama BPMN “To be”

### 2.2 Diagrama de Classes de Domínio

![diagrama de classes de domínio](https://github.com/user-attachments/assets/9ee60c47-a2c4-408e-8bff-743f75736576)


# 3 Casos de Uso e Requisitos

### 3.1	Diagrama de Casos de Uso

![Casos de Uso](https://github.com/user-attachments/assets/aeae99de-c0bf-4650-b905-7e8dd04a4d3d)


Imagem 4: Diagrama de Casos de Uso

### 3.2	Especificação do Cenário de Caso de Uso
#### **UC01 - Afiliar-se ao Sistema**

| Item              | Descrição                                                                                                                                                                                                                                                      |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Atores            | Cliente                                                                                                                                                                                                                                                        |
| Pré-condições     | O cliente ainda não possui conta no sistema.                                                                                                                                                                                                                   |
| Fluxo Principal   | 1. O cliente acessa a opção de afiliação. <br> 2. Preenche os dados obrigatórios (nome, e-mail, senha). <br> 3. O sistema valida os dados e registra o novo cliente. <br> 4. O sistema envia um e-mail de confirmação. <br> 5. O sistema confirma a afiliação. |
| Fluxo Alternativo | 1a. E-mail já cadastrado → sistema exibe erro. <br> 1b. Senha inválida → sistema exibe erro.                                                                                                                                                                   |
| Pós-condições     | O cliente está afiliado e pode iniciar sessão no sistema.                                                                                                                                                                                                      |

---

#### **UC02 - Lançar Despesa**

| Item              | Descrição                                                                                                                                                                                                                                                               |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Atores            | Pagador                                                                                                                                                                                                                                                                 |
| Pré-condições     | Cliente autenticado; conta cadastrada.                                                                                                                                                                                                                                  |
| Fluxo Principal   | 1. Cliente acessa opção de lançar despesa. <br> 2. Informa valor, data, categoria e descrição. <br> 3. Opcionalmente, associa comprovante via OCR. <br> 4. Sistema processa e detecta categoria automaticamente. <br> 5. Cliente confirma e sistema registra a despesa. |
| Fluxo Alternativo | 3a. OCR falha → sistema solicita entrada manual. <br> 4a. Categoria não detectada → cliente escolhe manualmente.                                                                                                                                                        |
| Pós-condições     | Despesa lançada e registrada.                                                                                                                                                                                                                                           |

---

#### **UC03 - Lançar Receita**

| Item              | Descrição                                                                                                                                            |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| Atores            | Recebedor                                                                                                                                            |
| Pré-condições     | Cliente autenticado.                                                                                                                                 |
| Fluxo Principal   | 1. Cliente acessa opção de lançar receita. <br> 2. Informa valor, data, origem, e tipo (recorrente ou eventual). <br> 3. Sistema registra a receita. |
| Fluxo Alternativo | 2a. Valor inválido → sistema solicita correção.                                                                                                      |
| Pós-condições     | Receita registrada na conta especificada.                                                                                                            |

---

#### **UC04 - Planejar Projeção de Gastos**

| Item              | Descrição                                                                                                                                                                                             |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Atores            | Planejador                                                                                                                                                                                            |
| Pré-condições     | Cliente com histórico de transações.                                                                                                                                                                  |
| Fluxo Principal   | 1. Cliente acessa a tela de projeção. <br> 2. Seleciona período e categorias. <br> 3. Sistema calcula estimativas com base em dados passados. <br> 4. Cliente ajusta parâmetros conforme necessidade. |
| Fluxo Alternativo | 3a. Dados insuficientes → sistema notifica.                                                                                                                                                           |
| Pós-condições     | Projeção de gastos gerada e salva.                                                                                                                                                                    |

---

#### **UC05 - Definir Meta de Gasto**

| Item              | Descrição                                                                                                                                    |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Atores            | Planejador                                                                                                                                   |
| Pré-condições     | Cliente autenticado.                                                                                                                         |
| Fluxo Principal   | 1. Cliente acessa a tela de metas. <br> 2. Informa categoria, valor limite e período. <br> 3. Sistema registra a meta e ativa monitoramento. |
| Fluxo Alternativo | 2a. Valor inválido → sistema notifica.                                                                                                       |
| Pós-condições     | Meta salva para acompanhamento.                                                                                                              |

---

#### **UC06 - Controlar Cumprimento de Metas** (<<extend>> UC04)

| Item              | Descrição                                                                                         |
| ----------------- | ------------------------------------------------------------------------------------------------- |
| Atores            | Planejador                                                                                        |
| Pré-condições     | Meta definida; transações registradas.                                                            |
| Fluxo Principal   | 1. Sistema compara transações com metas. <br> 2. Ao ultrapassar limite, sistema alerta o cliente. |
| Fluxo Alternativo | 1a. Nenhuma meta ativa → processo não executado.                                                  |
| Pós-condições     | Cliente notificado sobre status da meta.                                                          |

---

#### **UC07 - Sincronizar Transações com Instituições Financeiras**

| Item              | Descrição                                                                                                                                                         |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Atores            | Cliente                                                                                                                                                           |
| Pré-condições     | Cliente com contas externas vinculadas.                                                                                                                           |
| Fluxo Principal   | 1. Cliente solicita sincronização. <br> 2. Sistema conecta com API bancária. <br> 3. Transações são recuperadas e mostradas. <br> 4. Cliente confirma importação. |
| Fluxo Alternativo | 2a. Falha de conexão ou autenticação → sistema exibe erro.                                                                                                        |
| Pós-condições     | Transações integradas ao sistema.                                                                                                                                 |

---

#### **UC08 - Obter Dicas Financeiras Personalizadas**

| Item              | Descrição                                                                                                                          |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Atores            | Cliente                                                                                                                            |
| Pré-condições     | Histórico de transações existente.                                                                                                 |
| Fluxo Principal   | 1. Sistema analisa comportamento financeiro. <br> 2. Identifica oportunidades de economia. <br> 3. Exibe sugestões personalizadas. |
| Fluxo Alternativo | 1a. Dados insuficientes → sistema notifica.                                                                                        |
| Pós-condições     | Cliente recebe sugestões com base no perfil.                                                                                       |

---

#### **UC09 - Quitar Parcela de Dívida**

| Item              | Descrição                                                                                                                        |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Atores            | Devedor                                                                                                                          |
| Pré-condições     | Dívida registrada no sistema.                                                                                                    |
| Fluxo Principal   | 1. Cliente acessa lista de dívidas. <br> 2. Seleciona parcela para quitação. <br> 3. Sistema registra quitação e atualiza saldo. |
| Fluxo Alternativo | 2a. Parcela já quitada → sistema notifica.                                                                                       |
| Pós-condições     | Parcela registrada como paga.                                                                                                    |

---

#### **UC10 - Investir Recursos em Conta**

| Item              | Descrição                                                                                                                                                           |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Atores            | Investidor                                                                                                                                                          |
| Pré-condições     | Cliente com saldo disponível.                                                                                                                                       |
| Fluxo Principal   | 1. Cliente acessa opção de investimento. <br> 2. Escolhe tipo de conta (ex: fundo, poupança). <br> 3. Informa valor e confirma. <br> 4. Sistema registra aplicação. |
| Fluxo Alternativo | 3a. Saldo insuficiente → sistema notifica.                                                                                                                          |
| Pós-condições     | Aplicação registrada e conta atualizada.                                                                                                                            |

---

### 3.3	Diagrama de Estados

![Diagrama de Estados](https://github.com/user-attachments/assets/5ea11532-8c28-4cc4-a34d-21484d263295)

### 3.4	Protótipo

https://youtube.com/shorts/MPrKvls9HjM?si=pZe8ICYcjO_8TXg6

### 3.5	Requisitos Funcionais

ID | Requisito Funcional
-- | --
RF01 | O sistema deve permitir o cadastro de novos usuários com nome, e-mail e senha.
RF02 | O sistema deve permitir o login do usuário com e-mail e senha.
RF03 | O sistema deve permitir que o usuário cadastre transações de receita e despesa.
RF04 | O sistema deve permitir que o usuário selecione a conta (carteira, banco, cartão) associada à transação.
RF05 | O sistema deve permitir que o usuário categorize cada transação (ex: alimentação, transporte).
RF06 | O sistema deve atualizar automaticamente os saldos das contas após cada transação.
RF07 | O sistema deve permitir o upload ou captura de imagem de comprovantes.
RF08 | O sistema deve extrair dados automaticamente dos comprovantes utilizando OCR.
RF09 | O sistema deve detectar automaticamente o tipo de transação (receita ou despesa) com base no comprovante.
RF10 | O sistema deve sugerir automaticamente uma categoria para a transação baseada no conteúdo do comprovante.
RF11 | O sistema deve gerar relatórios e gráficos de despesas e receitas por período e categoria.
RF12 | O sistema deve permitir que o usuário defina metas de gastos por categoria.
RF13 | O sistema deve comparar as transações com as metas definidas e gerar alertas.
RF14 | O sistema deve notificar o usuário por meio de alertas sobre gastos excessivos ou atingimento de metas.
RF15 | O sistema deve permitir a edição e exclusão de transações existentes.
RF16 | O sistema deve gerar um resumo financeiro mensal (total de receitas, despesas e saldo).
RF17 | O sistema deve disponibilizar os dados financeiros históricos por mês.
RF18 | O sistema deve garantir que cada usuário visualize apenas seus próprios dados.
RF19 | O sistema deve permitir integração com instituições financeiras.
RF20 | O sistema deve analisar padrões de gastos e sugerir melhorias.
RF21 | O sistema deve permitir registrar quitação de dívidas. 
RF22 | O sistema deve permitir aplicar valores em contas de investimento. 

### 3.6	Requisitos Não Funcionais



| ID      | Requisito Não Funcional                                                                                   | Classificação                    |
|---------|------------------------------------------------------------------------------------------------------------|----------------------------------|
| RNF01   | O sistema deve estar disponível 24 horas por dia, 7 dias por semana.                                       | Confiabilidade/Disponibilidade   |
| RNF02   | O sistema deve armazenar dados em um banco de dados seguro e com backup periódico.                         | Segurança                        |
| RNF03   | O sistema deve responder a qualquer solicitação do usuário em até 2 segundos.                              | Desempenho                       |
| RNF04   | O sistema deve suportar pelo menos 10.000 usuários simultâneos.                                            | Desempenho                       |
| RNF05   | O sistema deve criptografar senhas dos usuários utilizando algoritmo seguro (ex: bcrypt).                  | Segurança                        |
| RNF06   | O sistema deve utilizar autenticação segura (ex: JWT ou OAuth 2.0).                                        | Segurança                        |
| RNF07   | O sistema deve ser responsivo e funcionar em dispositivos Android e iOS.                                   | Portabilidade/Compatibilidade    |
| RNF08   | O sistema deve possuir design acessível, com contraste adequado e suporte a leitores de tela.              | Usabilidade                      |
| RNF09   | O sistema deve ser compatível com navegadores modernos e dispositivos móveis.                              | Portabilidade/Compatibilidade    |
| RNF10   | O sistema deve registrar logs de erro e falhas para monitoramento e auditoria.                             | Manutenibilidade/Auditoria       |
| RNF11   | O OCR deve ter precisão mínima de 90% na leitura dos comprovantes.                                         | Funcionalidade técnica específica|
| RNF12   | O sistema deve ter suporte multilíngue, inicialmente em português e inglês.                                | Usabilidade                      


### 3.7	Requisitos específicos para cada caso de uso

#### UC01 – Afiliar-se ao Sistema

**Requisitos Funcionais:**

| ID   | Descrição                                             |
| ---- | ----------------------------------------------------- |
| RF01 | O sistema deve permitir o cadastro de novos usuários. |

**Requisitos Não Funcionais:**

| ID    | Descrição                                                        |
| ----- | ---------------------------------------------------------------- |
| RNF05 | O sistema deve criptografar senhas dos usuários (ex: bcrypt).    |
| RNF06 | O sistema deve utilizar autenticação segura (ex: JWT/OAuth 2.0). |

---

#### UC02 – Lançar Despesa

**Requisitos Funcionais:**

| ID   | Descrição                                                          |
| ---- | ------------------------------------------------------------------ |
| RF03 | O sistema deve permitir cadastrar transações de despesa.           |
| RF04 | O sistema deve permitir selecionar a conta associada à transação.  |
| RF05 | O sistema deve permitir categorizar a transação.                   |
| RF06 | O sistema deve atualizar automaticamente os saldos das contas.     |
| RF07 | O sistema deve permitir captura/upload de imagem de comprovante.   |
| RF08 | O sistema deve extrair dados de comprovantes via OCR.              |
| RF09 | O sistema deve detectar tipo da transação com base no comprovante. |
| RF10 | O sistema deve sugerir categoria baseada no comprovante.           |

**Requisitos Não Funcionais:**

| ID    | Descrição                                                        |
| ----- | ---------------------------------------------------------------- |
| RNF03 | O sistema deve responder em até 2 segundos.                      |
| RNF11 | OCR deve ter precisão mínima de 90% na leitura dos comprovantes. |

---

#### UC03 – Lançar Receita

**Requisitos Funcionais:**

| ID   | Descrição                                                         |
| ---- | ----------------------------------------------------------------- |
| RF03 | O sistema deve permitir cadastrar transações de receita.          |
| RF04 | O sistema deve permitir selecionar a conta associada à transação. |
| RF06 | O sistema deve atualizar automaticamente os saldos das contas.    |

**Requisitos Não Funcionais:**

| ID    | Descrição                                   |
| ----- | ------------------------------------------- |
| RNF03 | O sistema deve responder em até 2 segundos. |

---

#### UC04 – Planejar Projeção de Gastos

**Requisitos Funcionais:**

| ID   | Descrição                                                   |
| ---- | ----------------------------------------------------------- |
| RF16 | O sistema deve gerar resumo financeiro mensal.              |
| RF17 | O sistema deve disponibilizar dados financeiros históricos. |

**Requisitos Não Funcionais:**

| ID    | Descrição                                   |
| ----- | ------------------------------------------- |
| RNF03 | O sistema deve responder em até 2 segundos. |

---

#### UC05 – Definir Meta de Gasto

**Requisitos Funcionais:**

| ID   | Descrição                                                     |
| ---- | ------------------------------------------------------------- |
| RF12 | O sistema deve permitir definir metas de gasto por categoria. |

**Requisitos Não Funcionais:**

| ID    | Descrição                                   |
| ----- | ------------------------------------------- |
| RNF03 | O sistema deve responder em até 2 segundos. |

---

#### UC06 – Controlar Cumprimento de Metas

**Requisitos Funcionais:**

| ID   | Descrição                                                     |
| ---- | ------------------------------------------------------------- |
| RF13 | O sistema deve comparar transações com metas e gerar alertas. |
| RF14 | O sistema deve notificar o usuário sobre alertas de metas.    |

**Requisitos Não Funcionais:**

| ID    | Descrição                                   |
| ----- | ------------------------------------------- |
| RNF03 | O sistema deve responder em até 2 segundos. |

---

#### UC07 – Sincronizar Transações com Instituições

**Requisitos Funcionais:**

| ID     | Descrição                                                        |
| ------ | ---------------------------------------------------------------- |
| RF19\* | O sistema deve permitir integração com instituições financeiras. |

**Requisitos Não Funcionais:**

| ID    | Descrição                                            |
| ----- | ---------------------------------------------------- |
| RNF04 | O sistema deve suportar 10.000 usuários simultâneos. |
| RNF03 | O sistema deve responder em até 2 segundos.          |

---

#### UC08 – Obter Dicas Financeiras Personalizadas

**Requisitos Funcionais:**

| ID     | Descrição                                                      |
| ------ | -------------------------------------------------------------- |
| RF20\* | O sistema deve analisar padrões de gastos e sugerir melhorias. |

**Requisitos Não Funcionais:**

| ID    | Descrição                                   |
| ----- | ------------------------------------------- |
| RNF03 | O sistema deve responder em até 2 segundos. |

---

#### UC09 – Quitar Parcela de Dívida

**Requisitos Funcionais:**

| ID     | Descrição                                              |
| ------ | ------------------------------------------------------ |
| RF21\* | O sistema deve permitir registrar quitação de dívidas. |

**Requisitos Não Funcionais:**

| ID    | Descrição                                   |
| ----- | ------------------------------------------- |
| RNF03 | O sistema deve responder em até 2 segundos. |

---

#### UC10 – Investir Recursos em Conta

**Requisitos Funcionais:**

| ID     | Descrição                                                          |
| ------ | ------------------------------------------------------------------ |
| RF22\* | O sistema deve permitir aplicar valores em contas de investimento. |

**Requisitos Não Funcionais:**

| ID    | Descrição                                   |
| ----- | ------------------------------------------- |
| RNF03 | O sistema deve responder em até 2 segundos. |

# 4. Modelos de Interação para realização dos casos de uso (Diagramas de Sequência)

## Caso Afiliar-se ao sistema:

![image](https://github.com/user-attachments/assets/b84ff1fa-1b98-4fe8-8664-d8b02b8226bc)

## Caso Fazer Login

![image](https://github.com/user-attachments/assets/a037711e-f91f-47c2-92c9-e6664360401b)

## Caso Cadastrar Receita:

![image](https://github.com/user-attachments/assets/319e5cbe-79e5-4d19-bc5e-b7a150d1246a)

## Caso Cadastrar Despesa:

![image](https://github.com/user-attachments/assets/5a4e8a04-d29b-4f59-8929-8b8d3f7e076f)

## Caso Planejar Projeção de Gastos

![image](https://github.com/user-attachments/assets/d3383027-ef32-45a8-9367-0142d8a54b96)

## Caso Obter Dicas Financeiras

![image](https://github.com/user-attachments/assets/7aec6ff0-a407-4704-9a56-63f5251e319a)


# 5. Diagrama de Classes de Projeto

![image](https://github.com/user-attachments/assets/ddcea460-ec33-4fe1-8317-80b3a365e781)


# 6. Diagrama de Componentes com as interfaces explícitas

![Diagrama de Componentes](https://github.com/user-attachments/assets/02b4ad33-fe03-4bad-beeb-6876e517601f)

# 7. Especificação de Táticas e Padrões de Projeto e Arquitetura

## Padrão de Arquitetura: MVC (Model-View-Controller)

O projeto adota a arquitetura **MVC (Model-View-Controller)** com o objetivo de separar as responsabilidades entre as camadas do sistema, melhorando a manutenção e a escalabilidade da aplicação.

- **Modelo (Model):** Representa as entidades principais do sistema como `Despesa`, `Receita`, `Categoria` e `Usuário`, sendo responsáveis por encapsular os dados e a lógica de negócio.
- **Visão (View):** Responsável pela interface com o usuário, fornecendo telas para cadastro, listagem e consulta de dados.
- **Controle (Controller):** Gerencia a interação entre o usuário e o sistema, atuando como intermediário entre a `View` e o `Model`.

---

## Padrões de Projeto

### Repository

Para o acesso e persistência de dados, foi adotado o padrão **Repository**, que encapsula a lógica de acesso a dados e fornece uma interface de alto nível para as classes da camada de serviço.

> Essa tática favorece o desacoplamento entre a lógica de negócio e a persistência, facilitando testes unitários.

### Singleton

A classe de gerenciamento da instância do banco de dados utiliza o padrão **Singleton**, garantindo que apenas uma instância do banco esteja ativa durante a execução da aplicação.

> Isso evita conflitos de acesso simultâneos e economiza recursos do sistema.

---

## Táticas Arquiteturais Adotadas

### Separação de Responsabilidades

Cada classe e componente possui uma única responsabilidade clara e bem definida, seguindo o princípio de **coesão alta**.  
Controladores cuidam da lógica de orquestração, enquanto os serviços se responsabilizam pela lógica de negócio.

### Reutilização de Código

Funcionalidades genéricas, como:
- formatação de datas,
- validação de entrada,
- operações matemáticas,

são isoladas em classes utilitárias para facilitar a reutilização em diferentes partes do sistema.

### Facilidade de Testes

O uso de interfaces nos repositórios e a separação das camadas possibilitam a aplicação de testes unitários, melhorando a confiabilidade da aplicação.

# **POSSÍVEL VERSÃO 2.O DA ESPECIFICAÇÃO DE TÁTICAS E PADRÕES ARQUITETURAIS E DE PROJETO
# 7. Especificação de Táticas e Padrões Arquiteturais e de Projeto

---

## Arquiteturas Aplicadas

| Arquitetura                          | Objetivo                                                       | Aplicação no Projeto                                                                 |
|-------------------------------------|----------------------------------------------------------------|----------------------------------------------------------------------------------------|
| **Arquitetura em Camadas**          | Separação de responsabilidades por níveis                      | Apresentação → Aplicação (Controllers) → Serviços → Persistência → Infraestrutura     |
| **SOA (Service-Oriented Architecture)** | Modularização e reuso através de serviços especializados        | `UsuarioService`, `DespesaService`, `ReceitaService`, `PlanejamentoService`, etc.     |
| **API Gateway Pattern**             | Orquestração de chamadas entre UI e serviços internos          | `APIGateway` atua como fachada única e desacoplada entre o `MobileApp` e os serviços  |
| **Ports and Adapters (Hexagonal)**  | Isolamento de regras de negócio de interfaces externas          | Serviços não conhecem frameworks nem UI; comunicação ocorre via interfaces             |
| **Microkernel (Plug-in)**           | Extensão futura via serviços desacoplados                      | Permite adicionar novas funcionalidades como `OCRService` ou `ExportadorPDFService`   |

---

## Padrões de Projeto Utilizados

| Padrão                        | Descrição                                                                                  | Aplicação Concreta                                                                  |
|-------------------------------|---------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| **Facade**                    | Interface simplificada para subsistemas complexos                                          | `APIGateway` concentra e direciona requisições para os controllers internos         |
| **Repository**                | Abstrai persistência e banco de dados                                                      | `RepositorioUsuario`, `RepositorioFinanceiro`                                       |
| **Service Layer**             | Encapsula regras de negócio em uma interface coesa                                         | Todos os serviços como `DespesaService`, `LoginService`, etc.                       |
| **Singleton**                 | Garante instância única                                                                    | `GerenciadorSessao`, `AuditoriaService`, `ValidadorService`                         |
| **Observer**                  | Notificação entre componentes                                                              | `NotificacaoService` envia alertas após eventos como cadastro e login               |
| **Adapter**                   | Integra APIs externas                                                                      | Ex: integração futura com OpenFinance, OCR e serviços de terceiros                  |
| **Strategy**                  | Múltiplas formas de executar uma ação com intercambiabilidade                             | `ClassificadorService` pode alternar lógica de categorização de despesas            |
| **Factory Method**            | Criação flexível e encapsulada de objetos complexos                                       | Criação de `TransacaoFinanceira` a partir de DTOs recebidos                         |
| **Dependency Injection (DI)** | Promove inversão de controle e facilita testes                                             | Services recebem repositórios e utilitários via interfaces                          |

---

## Táticas Arquiteturais Adotadas

| Atributo de Qualidade | Tática                                                         | Aplicação Específica                                                                 |
|-----------------------|----------------------------------------------------------------|--------------------------------------------------------------------------------------|
| **Manutenibilidade**  | Separação em camadas, SRP, modularização por domínio           | Cada serviço representa uma funcionalidade de negócio isolada                        |
| **Escalabilidade**    | Serviços desacoplados e independentes                          | Serviços como `ReceitaService`, `DespesaService` são autônomos e escaláveis          |
| **Desempenho**        | API Gateway + lógica otimizada                                 | Evita chamadas diretas da apresentação para vários domínios                          |
| **Testabilidade**     | Interfaces, DI e mocking                                       | Todos os repositórios e serviços podem ser substituídos por mocks                    |
| **Segurança**         | Autenticação centralizada, tokens, sessão única                | `LoginService`, `GerenciadorSessao` controlam segurança e sessão                     |
| **Reusabilidade**     | Serviços utilitários genéricos                                 | `ValidadorService`, `AuditoriaService`, `NotificacaoService`                         |
| **Extensibilidade**   | Plugins e serviços plugáveis                                   | Adição futura de novos serviços como `ExportadorExcelService` sem impacto direto     |
| **Coesão Alta**       | Cada módulo trata uma única responsabilidade                   | `PlanejamentoService` trata exclusivamente projeção de gastos                        |

---

## Estrutura em Camadas

```text
1. Apresentação
   └── MobileApp
   └── APIGateway (Facade)
   
2. Aplicação
   └── Controladores: UsuarioController, ReceitaController, etc.
   
3. Serviço (Domínio)
   └── Services: UsuarioService, ReceitaService, PlanejamentoService
   
4. Persistência
   └── Repositorios: RepositorioUsuario, RepositorioFinanceiro
   
5. Infraestrutura
   └── Serviços de suporte: GerenciadorSessao, ValidadorService, AuditoriaService
```

# 8. Diagrama de Pacotes

![Diagrama de Pacotes](https://github.com/user-attachments/assets/81fc05a4-3ce1-4e64-8e09-4c62b632d366)

# 9. Plano de testes
De acordo com **Sommerville (2016)** e **Pressman (2021)**, a estratégia de teste baseada em casos de uso é classificada como um **teste funcional (caixa-preta)**.

#### Técnica aplicada:

* **Geração de Casos de Teste a partir dos Fluxos de Caso de Uso.**

  * Verifica as funcionalidades esperadas do sistema do ponto de vista do usuário.
  * Derivado dos fluxos principais e alternativos do caso de uso.

## Cobertura Arquitetural - ReceitaService

### 1. Visão Geral
O `ReceitaService` é responsável por processar o lançamento de receitas, aplicar validações, persistir os dados e atualizar os saldos da conta correspondente.

### 2. Componentes Envolvidos
- ReceitaService
- ReceitaController
- RepositorioFinanceiro
- ValidadorService
- AuditoriaService
- NotificacaoService
- GerenciadorArquivoService

### 3. Principais Responsabilidades
- Validar os dados da receita informada.
- Persistir os dados no repositório financeiro.
- Atualizar o saldo da conta vinculada.
- Disparar notificações caso regras sejam atingidas (ex: receita esperada).
- Armazenar comprovante de receita quando enviado.

### 4. Fluxo Funcional
1. Usuário envia dados da receita via `ReceitaController`.
2. ReceitaService:
   - Invoca `ValidadorService` para validar valor, data, categoria, etc.
   - Chama `GerenciadorArquivoService` para armazenar comprovante (se houver).
   - Salva receita via `RepositorioFinanceiro`.
   - Atualiza o saldo da conta.
   - Chama `AuditoriaService` para registrar o lançamento.
   - Chama `NotificacaoService` caso alguma regra seja satisfeita (ex: metas, limites).

### 5. Casos de Teste (Cobertura)
| ID   | Descrição                            | Entrada                                                             | Resultado Esperado                                        | Fluxo        |
| ---- | ------------------------------------ | ------------------------------------------------------------------- | --------------------------------------------------------- | ------------ |
| CT01 | Lançamento completo manual           | valor, descrição, categoria, data, conta                           | Receita registrada com sucesso                            | Principal    |
| CT02 | Lançamento com comprovante           | Dados + imagem                                                      | Comprovante salvo, receita registrada                     | Principal    |
| CT03 | Valor ausente                        | Sem valor                                                           | Mensagem de erro “Valor é obrigatório”                    | Exceção      |
| CT04 | Data inválida                        | Data futura                                                         | Mensagem de erro “Data inválida”                          | Exceção      |
| CT05 | Categoria ausente                    | Sem categoria                                                       | Mensagem “Categoria é obrigatória”                        | Exceção      |
| CT06 | Confirmação com edição de dados      | Usuário altera valores antes de confirmar                          | Receita salva com dados alterados                         | Principal    |
| CT07 | Armazena comprovante inválido        | Imagem corrompida                                                   | Sistema solicita nova imagem                              | Alternativo  |
| CT08 | Receita ativa alerta                 | Receita ativa notificação/meta                                     | Notificação emitida                                       | Extensão     |
| CT09 | Verifica saldo após lançamento       | Receita salva                                                       | Saldo da conta atualizado corretamente                    | Pós-condição |

### 6. Observações Arquiteturais
- Uso intensivo de táticas de separação de responsabilidade (Service Layer).
- Integração com múltiplos serviços de infraestrutura, promovendo coesão.
- Aplicação de padrões como Repository, DI e uso de Service Oriented Architecture (SOA).

### 7. Cobertura Garante:
- Validação, persistência, geração de efeitos colaterais (saldo/alerta).
- Cobertura completa de fluxos principais, alternativos e de exceção.

---

## Plano de Testes - UC01

### UC01 – Afiliar-se ao Sistema

#### Objetivo do Teste
Garantir que o processo de afiliação funcione conforme esperado, incluindo validação de dados e registro no sistema.

#### Pré-condições
- Usuário não deve estar previamente cadastrado.

#### Casos de Teste

| ID       | Descrição                          | Entrada                          | Resultado Esperado                               | Tipo        |
|----------|------------------------------------|----------------------------------|--------------------------------------------------|-------------|
| CT01-01  | Afiliação bem-sucedida             | Nome, e-mail válido, senha forte | Cliente registrado e e-mail de confirmação enviado | Fluxo base  |
| CT01-02  | E-mail já existente                | E-mail já cadastrado             | Mensagem de erro "E-mail já em uso"             | Exceção     |
| CT01-03  | Senha inválida                     | Senha fraca                      | Mensagem de erro "Senha inválida"               | Exceção     |
| CT01-04  | Confirmação de afiliação           | E-mail válido                    | Cliente ativado após confirmação                 | Pós-condição |

---

### UC02 – Lançar Despesa

#### Objetivo do Teste
Verificar o lançamento de uma despesa e os efeitos no sistema, incluindo OCR, validação e persistência.

#### Pré-condições
- Usuário autenticado.
- Conta cadastrada.

#### Casos de Teste

| ID       | Descrição                          | Entrada                                | Resultado Esperado                               | Tipo        |
|----------|------------------------------------|----------------------------------------|--------------------------------------------------|-------------|
| CT02-01  | Lançamento manual completo         | valor, categoria, data, descrição      | Despesa registrada com sucesso                  | Fluxo base  |
| CT02-02  | Lançamento com OCR                 | Imagem legível                         | Categoria detectada, dados preenchidos          | Fluxo base  |
| CT02-03  | OCR falha                          | Imagem ilegível                        | Solicitação de entrada manual                   | Alternativo |
| CT02-04  | Categoria não detectada            | Dados sem categoria automática         | Usuário seleciona manualmente                   | Alternativo |
| CT02-05  | Valor ausente                      | Sem valor informado                    | Mensagem de erro "Valor é obrigatório"         | Exceção     |
| CT02-06  | Categoria ausente                  | Sem categoria                          | Mensagem de erro "Categoria é obrigatória"     | Exceção     |
| CT02-07  | Data inválida                      | Data no futuro                         | Mensagem de erro "Data inválida"              | Exceção     |
| CT02-08  | Edição antes de confirmação        | Dados alterados                        | Despesa salva com dados atualizados             | Alternativo |
| CT02-09  | Atualização de saldo               | Despesa salva                          | Saldo da conta atualizado                       | Pós-condição |
| CT02-10  | Verifica emissão de alerta         | Despesa ultrapassa meta                | Alerta de meta excedida emitido                 | Extensão    |

---
### UC03 – Lançar Receita

#### Objetivo do Teste
Garantir que o cliente possa registrar corretamente uma receita manualmente ou com comprovante.

#### Casos de Teste

| ID      | Descrição                         | Entrada                                      | Resultado Esperado                          | Tipo         |
|---------|-----------------------------------|----------------------------------------------|---------------------------------------------|--------------|
| CT03-01 | Receita completa manual           | valor, data, origem, tipo                    | Receita registrada                          | Fluxo base   |
| CT03-02 | Comprovante de receita            | Dados + imagem                               | Comprovante salvo e receita registrada      | Fluxo base   |
| CT03-03 | Valor ausente                     | Sem valor                                    | Alerta "Valor obrigatório"                 | Exceção      |
| CT03-04 | Data futura inválida              | Data no futuro                               | Alerta “Data inválida”                      | Exceção      |
| CT03-05 | Categoria não informada           | Sem origem ou tipo                           | Alerta “Campo obrigatório”                  | Exceção      |
| CT03-06 | Atualiza saldo                    | Receita salva                                | Saldo da conta atualizado                   | Pós-condição |

---

### UC04 – Planejar Projeção de Gastos

#### Objetivo do Teste
Avaliar se o cliente pode gerar uma estimativa de gastos futura com base em dados anteriores.

#### Casos de Teste

| ID      | Descrição                        | Entrada                                 | Resultado Esperado                         | Tipo         |
|---------|----------------------------------|------------------------------------------|---------------------------------------------|--------------|
| CT04-01 | Geração de projeção válida       | Período e categorias com histórico       | Projeção calculada                          | Fluxo base   |
| CT04-02 | Dados insuficientes              | Categorias sem histórico                 | Alerta “Dados insuficientes”                | Alternativo  |
| CT04-03 | Ajustes pelo cliente             | Cliente modifica estimativas             | Sistema salva com ajustes manuais           | Extensão     |
| CT04-04 | Persistência da projeção         | Após cálculo e ajustes                   | Projeção salva para acesso futuro           | Pós-condição |

---

### UC05 – Definir Meta de Gasto

#### Objetivo do Teste
Verificar se o sistema permite ao usuário definir uma meta de gasto corretamente.

#### Casos de Teste

| ID      | Descrição                     | Entrada                                 | Resultado Esperado                          | Tipo         |
|---------|-------------------------------|------------------------------------------|----------------------------------------------|--------------|
| CT05-01 | Meta válida                   | Categoria, valor limite, período         | Meta salva com sucesso                       | Fluxo base   |
| CT05-02 | Valor inválido                | Valor negativo ou zero                   | Mensagem “Valor inválido”                    | Exceção      |
| CT05-03 | Categoria não informada       | Campo em branco                          | Alerta de campo obrigatório                  | Exceção      |
| CT05-04 | Ativação de monitoramento     | Meta salva                               | Sistema inicia acompanhamento                | Pós-condição |

---

### UC06 – Controlar Cumprimento de Metas

#### Objetivo do Teste
Testar se o sistema consegue monitorar metas e alertar o usuário quando há violação.

#### Casos de Teste

| ID      | Descrição                       | Entrada                                      | Resultado Esperado                         | Tipo         |
|---------|----------------------------------|----------------------------------------------|---------------------------------------------|--------------|
| CT06-01 | Verificação periódica           | Sistema com metas e transações               | Alertas gerados conforme necessário         | Fluxo base   |
| CT06-02 | Nenhuma meta ativa              | Sistema sem metas definidas                  | Processo abortado sem erro                  | Alternativo  |
| CT06-03 | Alerta ao ultrapassar limite    | Transações excedem limite                    | Alerta gerado                               | Extensão     |

---

### UC07 – Sincronizar Transações com Instituições Financeiras

#### Objetivo do Teste
Confirmar que o sistema recupera transações externas corretamente.

#### Casos de Teste

| ID      | Descrição                          | Entrada                                  | Resultado Esperado                          | Tipo         |
|---------|-------------------------------------|-------------------------------------------|----------------------------------------------|--------------|
| CT07-01 | Sincronização bem-sucedida         | Conta vinculada, acesso liberado          | Transações importadas com sucesso           | Fluxo base   |
| CT07-02 | Falha de autenticação              | Token expirado ou inválido                | Mensagem de erro                            | Exceção      |
| CT07-03 | Conexão instável                   | Timeout com banco                         | Notificação de falha                        | Exceção      |
| CT07-04 | Cliente cancela sincronização      | Durante processo                          | Nenhuma transação importada                 | Alternativo  |

---

### UC08 – Obter Dicas Financeiras

#### Objetivo do Teste
Validar que o sistema analisa os dados corretamente e fornece dicas personalizadas.

#### Casos de Teste

| ID      | Descrição                         | Entrada                                | Resultado Esperado                          | Tipo         |
|---------|------------------------------------|-----------------------------------------|----------------------------------------------|--------------|
| CT08-01 | Análise com dados suficientes     | Histórico de transações                 | Sugestões exibidas                           | Fluxo base   |
| CT08-02 | Dados insuficientes               | Conta recém-criada                      | Sistema exibe alerta “Dados insuficientes”   | Alternativo  |
| CT08-03 | Sugestões coerentes               | Gastos em excesso                       | Recomendações adequadas ao perfil            | Extensão     |

---

### UC09 – Quitar Parcela de Dívida

#### Objetivo do Teste
Garantir que o usuário consiga quitar parcelas corretamente e que o sistema atualize o saldo.

#### Casos de Teste

| ID      | Descrição                         | Entrada                               | Resultado Esperado                          | Tipo         |
|---------|------------------------------------|----------------------------------------|----------------------------------------------|--------------|
| CT09-01 | Quitação bem-sucedida             | Seleção de parcela ativa               | Parcela marcada como quitada                | Fluxo base   |
| CT09-02 | Parcela já quitada                | Parcela previamente paga               | Sistema emite alerta “Parcela já quitada”   | Exceção      |
| CT09-03 | Atualiza saldo devedor            | Quitação confirmada                    | Saldo ajustado corretamente                  | Pós-condição |

---

### UC10 – Investir Recursos em Conta

#### Objetivo do Teste
Verificar se o sistema permite aplicação financeira e atualiza os valores corretamente.

#### Casos de Teste

| ID       | Descrição                             | Entrada                                              | Resultado Esperado                                      | Tipo         |
|----------|----------------------------------------|------------------------------------------------------|---------------------------------------------------------|--------------|
| CT10-01  | Investimento bem-sucedido              | Conta, tipo de investimento, valor                   | Aplicação registrada, saldo debitado                    | Fluxo base   |
| CT10-02  | Saldo insuficiente                     | Conta com saldo menor que valor informado            | Sistema exibe "Saldo insuficiente"                     | Exceção      |
| CT10-03  | Tipo de investimento inválido          | Tipo inexistente                                     | Mensagem de erro "Tipo de conta inválido"             | Exceção      |
| CT10-04  | Valor de investimento não informado    | Valor nulo                                           | Sistema solicita preenchimento                          | Exceção      |
| CT10-05  | Confirmação de aplicação               | Cliente confirma operação                            | Registro da aplicação e geração de comprovante          | Fluxo base   |
| CT10-06  | Cancelamento da operação               | Cliente desiste antes de confirmar                   | Nenhuma transação registrada                            | Alternativo  |
| CT10-07  | Auditoria de aplicação                 | Aplicação bem-sucedida                               | Evento registrado no serviço de auditoria               | Pós-condição |
| CT10-08  | Notificação de aplicação               | Aplicação realizada                                  | Cliente recebe confirmação da operação                  | Extensão     |

## Plano de Testes Arquiteturais com foco nos serviços e componentes.

## **Plano de Testes Arquiteturais – DespesaService**

### **Objetivo**

Validar o comportamento arquitetural do `DespesaService`, garantindo integridade entre as camadas, independência de componentes, uso correto de injeções, tolerância a falhas e coerência com os padrões definidos (Repository, DI, Service Layer).

---

### **1. Cobertura Arquitetural**

| Aspecto Arquitetural       | Elemento Alvo                       | Componente(s) Envolvido(s)                                      |
| -------------------------- | ----------------------------------- | --------------------------------------------------------------- |
| Injeção de dependências    | Via construtor ou container DI      | `RepositorioFinanceiro`, `ValidadorService`, `AuditoriaService` |
| Interação entre serviços   | Cooperação entre camadas            | `DespesaController` → `DespesaService`                          |
| Persistência desacoplada   | Uso de interface do repositório     | `IRepositorioFinanceiro`                                        |
| Tolerância a falhas        | Resiliência em falha do repositório | Mock do repositório retorna erro                                |
| Serviço reutilizável       | Chamado a partir de outras camadas  | Serviço exposto via API Gateway                                 |
| Comportamento transacional | Ação atômica                        | Registro de despesa é indivisível                               |
| Logging e auditoria        | Envio para `AuditoriaService`       | Verificação de chamada em cenários críticos                     |

---

### **2. Cenários de Teste Arquitetural**

| ID   | Cenário                                                         | Técnica                      | Verificação                                                             |
| ---- | --------------------------------------------------------------- | ---------------------------- | ----------------------------------------------------------------------- |
| AT01 | Verificar injeção correta das dependências                      | Mock + Teste de Instanciação | Todas dependências injetadas corretamente                               |
| AT02 | Validar integração com camada de persistência                   | Mock do repositório          | `RepositorioFinanceiro.save()` chamado com os dados esperados           |
| AT03 | Verificar fallback em falha no repositório                      | Simulação de exceção         | Serviço responde com erro controlado                                    |
| AT04 | Garantir isolamento de responsabilidades                        | Análise estrutural estática  | `DespesaService` não realiza tarefas de camada de apresentação ou banco |
| AT05 | Checar invocação do `AuditoriaService` após sucesso             | Spy ou Mock                  | `AuditoriaService.log()` é chamado após registro                        |
| AT06 | Garantir que não haja acoplamento direto com camadas inferiores | Revisão estrutural           | Sem importações diretas de repositório concreto ou camada UI            |
| AT07 | Testar uso do `ValidadorService`                                | Teste funcional unitário     | Dados inválidos impedem fluxo normal                                    |
| AT08 | Verificar logging em falha de operação                          | Monitoramento de logs        | Mensagem registrada no logger                                           |
| AT09 | Simular múltiplas chamadas concorrentes                         | Teste de concorrência        | Verificar consistência e comportamento seguro                           |
| AT10 | Validar comunicação via API Gateway                             | Integração simulada          | Chamadas externas acessam corretamente o serviço via `APIGateway`       |

---

### **3. Ambiente e Estratégias**

* **Mocks utilizados:** `RepositorioFinanceiro`, `AuditoriaService`, `ValidadorService`
* **Ferramentas:** JUnit/TestNG, Mockito, Arquillian ou Spring Test
* **Camadas isoladas:** testes por serviço sem acessar UI ou banco real
* **Logs monitorados:** por console, mock ou interceptador

## **Plano de Testes Arquiteturais – ReceitaService**

### **Objetivo**

Garantir que o `ReceitaService` siga corretamente os princípios arquiteturais do projeto: injeção de dependências, separação de camadas, reutilização, tolerância a falhas, e integração controlada com a infraestrutura (repositório, validação, auditoria).

---

### **1. Cobertura Arquitetural**

| Aspecto Arquitetural        | Elemento Alvo                       | Componente(s) Envolvido(s)                                                                                         |
| --------------------------- | ----------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Injeção de dependências     | Construtor ou framework DI          | `RepositorioFinanceiro`, `ValidadorService`, `AuditoriaService`, `NotificacaoService`, `GerenciadorArquivoService` |
| Comunicação vertical        | Controller → Serviço → Persistência | `ReceitaController` → `ReceitaService` → `RepositorioFinanceiro`                                                   |
| Persistência desacoplada    | Interface de repositório            | `IRepositorioFinanceiro`                                                                                           |
| Validação modular           | Separação da lógica de validação    | `ValidadorService`                                                                                                 |
| Observabilidade e auditoria | Rastreabilidade de eventos          | `AuditoriaService`                                                                                                 |
| Notificações externas       | Evento de nova receita              | `NotificacaoService`                                                                                               |
| Comportamento atômico       | Registro completo de receita        | Todos passos devem completar ou reverter                                                                           |

---

### **2. Cenários de Teste Arquitetural**

| ID   | Cenário                                                      | Técnica                             | Verificação                                                         |
| ---- | ------------------------------------------------------------ | ----------------------------------- | ------------------------------------------------------------------- |
| AT01 | Verificar injeção de todas as dependências                   | Mock e inicialização                | Todas as dependências corretamente atribuídas                       |
| AT02 | Verificar chamada ao `RepositorioFinanceiro` após validação  | Mock + Assert de chamada            | `save()` chamado com entidade válida                                |
| AT03 | Validação acionada antes da persistência                     | Spy + Ordem de execução             | `ValidadorService.validar()` precede `RepositorioFinanceiro.save()` |
| AT04 | Chamada a `AuditoriaService` após sucesso                    | Spy/Mock                            | Auditoria registrada após operação concluída                        |
| AT05 | Disparo de notificação após registro                         | Mock                                | `NotificacaoService.enviar()` é acionado                            |
| AT06 | Falha no repositório gera fallback controlado                | Simulação de exceção                | Serviço responde com erro amigável, sem crash                       |
| AT07 | Arquivo de comprovante é armazenado corretamente             | Mock de `GerenciadorArquivoService` | Comprovante armazenado se presente                                  |
| AT08 | Garantir isolamento da lógica de negócio e de infraestrutura | Revisão de dependências             | Nenhum acoplamento indevido entre camadas                           |
| AT09 | Comunicação externa desacoplada por interfaces               | Análise estrutural                  | Interfaces utilizadas para repositórios e serviços externos         |
| AT10 | Comportamento sob concorrência                               | Teste de carga concorrente          | Consistência dos dados mantida em requisições simultâneas           |

---

### **3. Ambiente e Estratégias**

* **Mocks simulados:** Todos os serviços de infraestrutura e repositório
* **Ambiente:** Testes com contexto desacoplado, banco em memória ou stub
* **Execução ordenada:** Garantir sequência: validação → persistência → notificação → auditoria
* **Ferramentas:** JUnit/TestNG, Mockito, Spring Test, Arquillian


## **Plano de Testes Arquiteturais – PlanejamentoService**

### **Objetivo**

Verificar se o `PlanejamentoService` opera em conformidade com a arquitetura proposta: isolamento de lógica de negócio, uso correto de serviços externos (como repositório e auditoria), comunicação desacoplada e observabilidade sistêmica.

---

### **1. Cobertura Arquitetural**

| Aspecto Arquitetural     | Elemento Alvo                     | Componente(s) Envolvido(s)                                                 |
| ------------------------ | --------------------------------- | -------------------------------------------------------------------------- |
| Injeção de dependências  | Construtor ou framework DI        | `RepositorioFinanceiro`, `AuditoriaService`                                |
| Comunicação vertical     | Controller → Service → Infra      | `PlanejamentoController` → `PlanejamentoService` → `RepositorioFinanceiro` |
| Persistência desacoplada | Interface de repositório          | `IRepositorioFinanceiro`                                                   |
| Observabilidade          | Registro de ações do cliente      | `AuditoriaService`                                                         |
| Cálculo isolado          | Estimativas independentes         | Lógica de estimativa separada em métodos específicos                       |
| Resiliência              | Fallback em erros de persistência | Retorno controlado e mensagem amigável                                     |

---

### **2. Casos de Teste Arquitetural**

| ID   | Cenário                                                     | Técnica                  | Verificação                                                             |
| ---- | ----------------------------------------------------------- | ------------------------ | ----------------------------------------------------------------------- |
| AT11 | Dependências são corretamente injetadas                     | Mock e inicialização     | Instâncias de repositório e auditoria são corretamente passadas         |
| AT12 | Persistência acionada após cálculo de planejamento          | Mock + Assert de chamada | `RepositorioFinanceiro.save()` chamado com objeto validado e processado |
| AT13 | Auditoria registrada após cada operação relevante           | Spy/Mock                 | `AuditoriaService.registrar()` é acionado ao final do processo          |
| AT14 | Cálculos de estimativa independem da camada de persistência | Teste unitário isolado   | Cálculo executa sem necessidade de banco ou infraestrutura externa      |
| AT15 | Falha no repositório é tratada com resposta controlada      | Simulação de exceção     | Sistema retorna erro sem propagação não tratada                         |
| AT16 | Interfaces desacoplam persistência e auditoria              | Análise estrutural       | Apenas contratos (interfaces) utilizados na comunicação                 |
| AT17 | Teste de concorrência sobre projeções simultâneas           | Thread-safe test         | Sem conflitos ou inconsistência nos dados calculados                    |

---

### **3. Estratégia de Teste**

* **Ambiente isolado:** Injeção de dependências mockadas
* **Ferramentas:** JUnit ou TestNG, Mockito, Spring Test
* **Persistência fake:** Banco em memória ou stub do `RepositorioFinanceiro`
* **Execução simulada:** Vários cálculos em paralelo, assertivas de estado final


## **Plano de Testes Arquiteturais – MetaService**

### **Objetivo**

Assegurar que o `MetaService` implemente corretamente os princípios arquiteturais: separação de responsabilidades, notificações desacopladas, uso de repositório por interface, e integração com observadores de metas.

---

### **1. Cobertura Arquitetural**

| Aspecto Arquitetural     | Elemento Alvo                       | Componente(s) Envolvido(s)                                   |
| ------------------------ | ----------------------------------- | ------------------------------------------------------------ |
| Injeção de dependências  | Construtor/DI                       | `RepositorioFinanceiro`, `AlertaService`, `AuditoriaService` |
| Notificações de eventos  | Acoplamento via Observer            | `AlertaService`                                              |
| Persistência desacoplada | Uso de repositório via interface    | `IRepositorioFinanceiro`                                     |
| Registro de ações        | Log de criação/atualização de meta  | `AuditoriaService`                                           |
| Regras centralizadas     | Verificação de limites e categorias | `MetaService`                                                |
| Testes de extensão       | Comportamento sob novas categorias  | Estratégia para expansão lógica                              |

---

### **2. Casos de Teste Arquitetural**

| ID   | Cenário                                                    | Técnica                  | Verificação                                                        |
| ---- | ---------------------------------------------------------- | ------------------------ | ------------------------------------------------------------------ |
| AT21 | Criação de meta injeta repositório e serviços corretamente | DI + Mock                | Instâncias corretas atribuídas na construção                       |
| AT22 | Alerta gerado ao detectar meta ultrapassada                | Simulação + Spy          | `AlertaService.enviarAlerta()` é chamado em metas excedidas        |
| AT23 | Auditoria é registrada ao criar ou editar meta             | Mock + verificação       | `AuditoriaService.registrar()` é chamado em operações relevantes   |
| AT24 | Cálculo de cumprimento de meta é isolado do repositório    | Teste unitário isolado   | Sem dependência de banco para lógica de verificação                |
| AT25 | Falha ao salvar meta é tratada sem quebra da aplicação     | Simulação de exceção     | Sistema responde com erro controlado sem stacktrace exposto        |
| AT26 | Interfaces são usadas para dependências                    | Inspeção de estrutura    | Nenhuma classe concreta usada diretamente (injeção via interface)  |
| AT27 | A lógica suporta expansão para novas categorias            | Teste de estratégia nova | Adição de nova categoria é possível sem afetar o núcleo do serviço |

---

### **3. Estratégia de Teste**

* **Mocks de infraestrutura:** `RepositorioFinanceiro`, `AlertaService`, `AuditoriaService`
* **Execução por cenário:** Criação, monitoramento e quebra de metas
* **Frameworks:** JUnit, Mockito, Spring Boot Test
* **Verificações de desacoplamento:** análise de chamadas indiretas e interfaces utilizadas

## **Plano de Testes Arquiteturais – OCRService**

### **Objetivo**

Verificar se o `OCRService` mantém desacoplamento adequado, permite extensibilidade (ex. diferentes engines de OCR) e integra corretamente com a lógica de categorização.

---

### **1. Cobertura Arquitetural**

| Aspecto Arquitetural   | Elemento Alvo                      | Componente(s) Envolvido(s)                              |
| ---------------------- | ---------------------------------- | ------------------------------------------------------- |
| Plugin/extensibilidade | Engine OCR configurável            | `IOCREngine`, `TesseractAdapter`, `GoogleVisionAdapter` |
| Baixo acoplamento      | Integração via interface           | `IOCREngine`                                            |
| Estratégia de fallback | Múltiplos mecanismos de leitura    | `OCRService` com fallback handler                       |
| Isolamento da lógica   | Categorias e interpretação externa | `CategoriaDetector`, `OCRAdapter`                       |
| Tratamento de falhas   | Leitura com erro                   | `OCRService.handleErroLeitura()`                        |

---

### **2. Casos de Teste Arquitetural**

| ID   | Cenário                                                 | Técnica                    | Verificação                                                                 |
| ---- | ------------------------------------------------------- | -------------------------- | --------------------------------------------------------------------------- |
| AT31 | Serviço injeta engine OCR corretamente via interface    | Mock + DI                  | `IOCREngine` é injetado via construtor ou framework                         |
| AT32 | Engine OCR pode ser substituída (extensível)            | Teste de binding dinâmico  | `OCRService` funciona com `TesseractAdapter` e `GoogleVisionAdapter`        |
| AT33 | Falha no OCR dispara fallback ou tratamento apropriado  | Simulação de exceção       | `handleErroLeitura()` é invocado e não propaga falha                        |
| AT34 | Categorias extraídas não acoplam lógica ao serviço OCR  | Análise de dependência     | `OCRService` não implementa regras de categorização                         |
| AT35 | Serviço responde corretamente com texto extraído válido | Simulação de imagem + mock | Texto extraído é retornado sem formatação ou mutações internas              |
| AT36 | Serviço está isolado da infraestrutura externa          | Teste com stub             | Sem dependência direta de API externa; uso de Adapter + mock                |
| AT37 | Estrutura suporta múltiplos formatos de comprovantes    | Teste com dados variados   | Entrada com imagem clara, escura, torta, etc. não afeta robustez estrutural |

---

### **3. Estratégia de Teste**

* **Mocks/stubs:** para `IOCREngine`, adaptadores externos
* **Frameworks:** JUnit, Mockito, Spring Boot Test
* **Foco em extensibilidade:** engines OCR testadas independentemente
* **Falhas isoladas:** teste com exceções e tempo de resposta simulado

## **Plano de Testes Arquiteturais – RelatorioService**

### **Objetivo**

Garantir que o `RelatorioService` mantenha responsabilidade única, integre dados de diversos serviços e repositórios de forma desacoplada e reutilizável.

---

### **1. Cobertura Arquitetural**

| Aspecto Arquitetural         | Elemento Alvo                         | Componente(s) Envolvido(s)                                                   |
| ---------------------------- | ------------------------------------- | ---------------------------------------------------------------------------- |
| Composição de serviços       | Consolidação de dados                 | `RelatorioService`, `TransacaoService`, `MetaService`, `PlanejamentoService` |
| Baixo acoplamento            | Consulta via interfaces               | Interfaces de leitura (`IConsultaMeta`, `IConsultaTransacao`)                |
| Reuso e generalização        | Templates reutilizáveis               | `GeradorRelatorio`, `RelatorioFactory`                                       |
| Isolamento de infraestrutura | Sem renderização ou exportação direta | `ExportadorRelatorio` plugável                                               |
| Responsabilidade única       | Apenas gera visão consolidada         | Sem lógica de persistência ou alertas                                        |

---

### **2. Casos de Teste Arquitetural**

| ID   | Cenário                                                 | Técnica                  | Verificação                                                                   |
| ---- | ------------------------------------------------------- | ------------------------ | ----------------------------------------------------------------------------- |
| AT41 | Serviço obtém dados via interfaces de leitura           | Mock de dependência      | Dados simulados são consumidos via interface sem dependência direta           |
| AT42 | Serviço não realiza persistência direta                 | Análise estrutural       | Sem chamada a `Repositorio*` diretamente                                      |
| AT43 | Suporte à múltiplos formatos de relatório               | Simulação com Factory    | `RelatorioFactory` gera corretamente diferentes tipos de relatório            |
| AT44 | Exportador pode ser plugável (PDF, CSV, JSON)           | Teste de substituição    | `ExportadorRelatorio` pode ser substituído via DI                             |
| AT45 | Relatório se adapta à ausência de dados                 | Teste com mocks vazios   | `RelatorioService` gera relatório vazio com mensagem amigável                 |
| AT46 | Templates de visualização são reaproveitados            | Verificação de reuso     | Templates e lógica de agrupamento desacoplados da lógica de composição        |
| AT47 | Orquestração de múltiplos serviços é síncrona e estável | Teste de integração fake | Falhas pontuais em um serviço não interrompem a geração do relatório completo |

---

### **3. Estratégia de Teste**

* **Mocks:** para serviços `MetaService`, `TransacaoService`, `PlanejamentoService`
* **Verificações estruturais:** limites da responsabilidade, ausência de persistência
* **Testes de substituição:** `ExportadorRelatorioPDF`, `ExportadorRelatorioCSV`
* **Frameworks:** JUnit + Mockito + AssertJ

## **Plano de Testes Arquiteturais – LoginService**

### **Objetivo**

Validar a estrutura arquitetural do `LoginService`, garantindo que ele autentique usuários de forma segura, mantenha baixo acoplamento com a persistência, e utilize componentes de sessão, auditoria e criptografia de forma modular.

---

### **1. Cobertura Arquitetural**

| Aspecto Arquitetural                 | Elemento Alvo                                | Componente(s) Envolvido(s)                                 |
| ------------------------------------ | -------------------------------------------- | ---------------------------------------------------------- |
| Isolamento da lógica de autenticação | Criptografia e validação de credenciais      | `LoginService`, `CriptografiaHelper`, `RepositorioUsuario` |
| Controle de sessão                   | Criação e renovação de sessão                | `GerenciadorSessao`                                        |
| Registro de eventos                  | Log de tentativas de login                   | `AuditoriaService`                                         |
| Falhas tratadas                      | Falha de autenticação ou usuário inexistente | `LoginService.handleFalhaLogin()`                          |
| Desacoplamento via interfaces        | Repositório de usuários                      | `IRepositorioUsuario`                                      |
| Suporte à expansão de autenticação   | Autenticação social ou multifator futura     | Interface `AuthProvider`, estratégia                       |

---

### **2. Casos de Teste Arquitetural**

| ID   | Cenário                                          | Técnica                  | Verificação                                                               |
| ---- | ------------------------------------------------ | ------------------------ | ------------------------------------------------------------------------- |
| AT51 | Senha validada via componente de criptografia    | Teste com hash válido    | `CriptografiaHelper` usado em vez de comparação direta                    |
| AT52 | Sessão criada por componente separado            | Mock `GerenciadorSessao` | Sessão iniciada por componente externo, não diretamente pelo serviço      |
| AT53 | Tentativas de login são auditadas                | Mock `AuditoriaService`  | Cada tentativa (sucesso ou falha) gera entrada de log                     |
| AT54 | Serviço não acessa banco diretamente             | Interface mockada        | Acesso via `IRepositorioUsuario` apenas                                   |
| AT55 | Tratamento robusto de falhas de autenticação     | Simulação de erro        | Usuário inválido, senha incorreta, campos nulos são tratados corretamente |
| AT56 | Suporte à injeção de estratégias de autenticação | Substituição de provider | Interface `AuthProvider` permite troca sem impacto estrutural             |
| AT57 | Sessões possuem validade configurável            | Teste de timeout         | Sessões expiram conforme configuração                                     |

---

### **3. Estratégia de Teste**

* **Mocks:** para repositório, gerenciador de sessão, auditoria, criptografia
* **Injeção de dependências:** garantir substituição dos componentes sensíveis
* **Falhas controladas:** simulação de credenciais inválidas, ataque de força bruta
* **Frameworks sugeridos:** Spring Security Test, JUnit, Mockito


## **Plano de Testes Arquiteturais – UsuarioService**

### **Objetivo**

Validar os aspectos arquiteturais do `UsuarioService`, garantindo que ele se mantenha coeso, desacoplado da infraestrutura de dados, e corretamente integrado a serviços de apoio como auditoria e notificações.

---

### **1. Cobertura Arquitetural**

| Aspecto Arquitetural               | Elemento Alvo                               | Componente(s) Envolvido(s)              |
| ---------------------------------- | ------------------------------------------- | --------------------------------------- |
| Baixo acoplamento com persistência | Operações CRUD desacopladas                 | `UsuarioService`, `IRepositorioUsuario` |
| Integração com auditoria           | Registro de criação/atualização             | `AuditoriaService`                      |
| Integração com notificações        | Envio de mensagens de boas-vindas ou alerta | `NotificacaoService`                    |
| Validação modular                  | Verificação de dados antes da persistência  | `ValidadorService`                      |
| Interface de entrada isolada       | `UsuarioController` depende de serviço      | Controlador apenas orquestra serviço    |
| Testabilidade elevada              | Mock de dependências                        | Injeção por construtor ou contêiner     |

---

### **2. Casos de Teste Arquitetural**

| ID   | Cenário                                          | Técnica                    | Verificação                                                               |
| ---- | ------------------------------------------------ | -------------------------- | ------------------------------------------------------------------------- |
| AT61 | Persistência é feita apenas via repositório      | Mock `IRepositorioUsuario` | Nenhum acesso direto ao banco                                             |
| AT62 | Auditoria é registrada na criação/edição         | Mock `AuditoriaService`    | Confirmação de log em eventos críticos                                    |
| AT63 | Envio de notificação em registro de novo usuário | Mock `NotificacaoService`  | Envio de mensagem assíncrona verificado                                   |
| AT64 | Validação de dados isolada em componente externo | Mock `ValidadorService`    | `UsuarioService` delega validações, mantendo lógica limpa                 |
| AT65 | Serviço não acessa controlador nem views         | Isolamento estrutural      | `UsuarioService` atua como lógica de negócio pura                         |
| AT66 | Componentes injetados via interface              | Teste de substituição      | Interfaces possibilitam mocks sem alterar `UsuarioService`                |
| AT67 | Erros de negócio lançam exceções específicas     | Simulação de falhas        | Lançamento de `UsuarioInvalidoException`, `EmailDuplicadoException`, etc. |

---

### **3. Estratégia de Teste**

* **Ambiente controlado:** injeção de dependências via DI
* **Testes com mocks/stubs:** repositório, notificações, auditoria, validações
* **Técnica de simulação:** dados inválidos, repositório inativo, notificações falhando
* **Frameworks sugeridos:** JUnit, Mockito, Arquillian (Java EE)


## **Plano de Testes Arquiteturais – RelatorioService**

### **Objetivo**

Assegurar que `RelatorioService` siga princípios arquiteturais como baixo acoplamento, encapsulamento de regras de agregação de dados, e integração correta com repositórios e serviços auxiliares.

---

### **1. Cobertura Arquitetural**

| Aspecto Arquitetural                | Elemento Alvo                       | Componente(s) Envolvido(s)                                         |
| ----------------------------------- | ----------------------------------- | ------------------------------------------------------------------ |
| Baixo acoplamento com dados         | Extração de dados via repositórios  | `RelatorioService`, `RepositorioFinanceiro`                        |
| Agregação de dados modular          | Resumo por categoria/período/conta  | `RelatorioService`                                                 |
| Separação de lógica de apresentação | Nenhuma geração de PDF, CSV, etc.   | Apresentação é responsabilidade de outro componente                |
| Facilidade de simulação             | Interface de repositórios mockáveis | Testes com dados simulados                                         |
| Reusabilidade por outros serviços   | Geração parametrizada               | Parâmetros permitem uso por `MetaService`, `ProjecaoService`, etc. |

---

### **2. Casos de Teste Arquitetural**

| ID   | Cenário                                               | Técnica                         | Verificação                                                 |
| ---- | ----------------------------------------------------- | ------------------------------- | ----------------------------------------------------------- |
| AT71 | Dados obtidos exclusivamente via repositórios         | Mock `RepositorioFinanceiro`    | Nenhum acesso direto ao banco ou entidade persistente       |
| AT72 | Serviço retorna dados agregados de forma correta      | Mock com dados de entrada       | Validação de totalizações, agrupamentos e filtros aplicados |
| AT73 | Lógica de visualização (PDF, Excel) não está presente | Isolamento de responsabilidades | Nenhuma dependência de lib de exportação no serviço         |
| AT74 | Geração de relatório suporta múltiplos filtros        | Parâmetros variados             | Suporte a período, conta, categoria, etc.                   |
| AT75 | Falha em repositório é tratada com exceção controlada | Simulação de erro               | Lançamento de exceções específicas ou fallback              |
| AT76 | Pode ser testado com dados simulados                  | Injeção por interface           | Repositórios são abstrações e suportam mock facilmente      |
| AT77 | RelatorioService não possui dependências de UI        | Análise de dependências         | Nenhuma dependência de biblioteca de frontend               |

---

### **3. Estratégia de Teste**

* **Testes focados em processamento de dados e performance**
* **Cobertura de cenários com grandes volumes**
* **Testes parametrizados para validar múltiplas composições**
* **Mocks de `RepositorioFinanceiro` com dados de diferentes situações**
* **Frameworks sugeridos:** JUnit + Mockito ou PyTest + unittest.mock


## **Plano de Testes Arquiteturais – AlertaService**

### **Objetivo**

Assegurar que o `AlertaService` atue como componente observador reativo, com foco em modularidade, extensibilidade e sem dependências diretas de regras de negócio de domínio.

---

### **1. Cobertura Arquitetural**

| Aspecto Arquitetural            | Elemento Alvo                    | Componente(s) Envolvido(s)                 |
| ------------------------------- | -------------------------------- | ------------------------------------------ |
| Baixo acoplamento com o domínio | Recebe dados por evento ou DTO   | `AlertaService`                            |
| Reatividade por observação      | Responde a mudanças de estado    | `AlertaService` como listener              |
| Extensibilidade de alerta       | Múltiplos canais (e-mail, push)  | `AlertaService`, `CanalAlerta` (Interface) |
| Inversão de dependência         | Depende de abstrações            | `CanalAlerta`, `TemplateMensagem`          |
| Isolamento de responsabilidade  | Não executa verificação de metas | `AlertaService` apenas notifica            |

---

### **2. Casos de Teste Arquitetural**

| ID   | Cenário                                                   | Técnica              | Verificação                                                                  |
| ---- | --------------------------------------------------------- | -------------------- | ---------------------------------------------------------------------------- |
| AT81 | Alerta é disparado via interface e não via lógica direta  | Interface mockada    | `AlertaService` não conhece origem das metas, apenas recebe eventos          |
| AT82 | Suporte a múltiplos canais de entrega                     | Injeção de canais    | Todos os canais implementam `CanalAlerta`, `send()` é invocado dinamicamente |
| AT83 | Falha de envio em um canal não interrompe os demais       | Simulação de exceção | Envio continua nos demais canais mesmo com falha isolada                     |
| AT84 | Serviço pode ser testado isoladamente                     | Mocks completos      | Teste de alertas emitidos sem dependência de serviços externos               |
| AT85 | Templates e mensagens não estão acopladas no código-fonte | Template externo     | Layout de mensagem parametrizado (e.g. Markdown, JSON, etc.)                 |

---

### **3. Estratégia de Teste**

* Simular disparos com diferentes tipos de metas violadas
* Substituir canais reais por `MockCanalEmail`, `MockCanalPush`
* Medir a ordem e resiliência no disparo de múltiplos canais
* Usar **Strategy Pattern** para variação de formatos/templates
* Frameworks: JUnit + Mockito, PyTest + MagicMock


## **Plano de Testes Arquiteturais – OpenFinanceIntegration**

### **Objetivo**

Validar que o componente `OpenFinanceIntegration` siga os princípios de arquitetura para integração externa: baixo acoplamento, adaptabilidade, isolamento de falhas e suporte a múltiplos provedores Open Finance.

---

### **1. Cobertura Arquitetural**

| Aspecto Arquitetural             | Elemento Alvo                          | Componente(s) Envolvido(s)            |
| -------------------------------- | -------------------------------------- | ------------------------------------- |
| Isolamento da lógica de negócio  | Interage apenas com camada de serviço  | `OpenFinanceIntegration`              |
| Adaptador para APIs externas     | Implementa padrão Adapter              | `OpenFinanceAdapter`, `BancoXClient`  |
| Estratégia para múltiplos bancos | Define contratos via interface         | `IBancoOpenFinance`                   |
| Gerenciamento de falhas          | Timeout, fallback, logging de falha    | `FallbackAdapter`, logs centralizados |
| Plugabilidade                    | Microkernel ou plugin loading dinâmico | Módulos externos por banco integrado  |

---

### **2. Casos de Teste Arquitetural**

| ID   | Cenário                                                         | Técnica                     | Verificação                                                       |
| ---- | --------------------------------------------------------------- | --------------------------- | ----------------------------------------------------------------- |
| AT91 | Integração desacoplada por interface                            | Mock de `IBancoOpenFinance` | `OpenFinanceIntegration` não conhece implementações concretas     |
| AT92 | Suporte a múltiplos bancos                                      | Injeção dinâmica            | Novos bancos podem ser plugados sem alterar o núcleo              |
| AT93 | Timeout de requisição a banco externo                           | Simulação de latência       | Integração aborta ou retorna fallback                             |
| AT94 | Fallback funcional em caso de falha                             | Mock de falha HTTP/500      | Retorno controlado e log persistido                               |
| AT95 | Tradução de dados bancários para modelo interno                 | Teste com payload externo   | Dados de diferentes instituições são normalizados em DTO padrão   |
| AT96 | Não acoplamento com `TransacaoService`                          | Análise de dependência      | `OpenFinanceIntegration` não acessa diretamente serviços internos |
| AT97 | Possibilidade de testes com stubs externos (sandboxs bancários) | WireMock, MockServer        | API simulada responde com payloads reais de bancos parceiros      |

---

### **3. Estratégia de Teste**

* Mocks das interfaces dos bancos (por exemplo, `BancoXClient`, `BancoYClient`)
* Simulação de APIs REST externas com **WireMock** ou **Postman Mock Server**
* Casos extremos: timeout, autenticação falha, payload inválido
* Testes de fallback (componente deve retornar status neutro, não lançar exceção)
* Logs de falha devem estar ativos para cada tipo de exceção tratada
* Frameworks: JUnit + RestAssured + WireMock, ou PyTest + httpx + respx


## **Plano de Testes Arquiteturais – APIGateway**

### **Objetivo**

Validar que o `APIGateway` atue como fachada única de entrada da aplicação, centralizando segurança, roteamento e comunicação desacoplada com os microserviços da aplicação.

---

### **1. Cobertura Arquitetural**

| Aspecto Arquitetural       | Elemento Alvo                            | Componente(s) Envolvido(s)            |
| -------------------------- | ---------------------------------------- | ------------------------------------- |
| Facade central             | Entrada única para todos os fluxos       | `APIGateway`                          |
| Roteamento                 | Direcionamento baseado em endpoint       | Rota `/usuarios` → `UsuarioService`   |
| Segurança e autenticação   | Verificação de token JWT ou sessão       | Middleware de autenticação            |
| Observabilidade            | Logging e rastreabilidade de requisições | Log de request ID, origem, tempo      |
| Validação inicial          | Filtro de dados incompletos              | Middleware de validação               |
| Rate Limiting / Throttling | Controle de carga                        | Middleware de controle de requisições |
| Gateway resiliente         | Fallbacks para falhas                    | Retorno 503 padrão e log detalhado    |

---

### **2. Casos de Teste Arquitetural**

| ID    | Cenário                                                | Técnica                    | Verificação                                         |
| ----- | ------------------------------------------------------ | -------------------------- | --------------------------------------------------- |
| AT101 | Direcionamento correto para serviço de usuário         | Mock `UsuarioService`      | Request para `/usuarios` é roteado corretamente     |
| AT102 | Rota inválida                                          | Requisição errada          | Retorno 404 com corpo padrão                        |
| AT103 | Token JWT ausente                                      | Simulação sem autenticação | Retorno 401 com mensagem de acesso negado           |
| AT104 | Autenticação com token expirado                        | Token expirado             | Retorno 403 com erro de token inválido              |
| AT105 | Verificação de header obrigatório                      | Filtro de requisição       | Requisição sem header → retorno com erro descritivo |
| AT106 | Validação de corpo de requisição                       | Payload incompleto         | Rejeição com status 400 (bad request)               |
| AT107 | Circuit breaker em caso de falha do serviço downstream | Simulação falha serviço    | API Gateway retorna fallback 503                    |
| AT108 | Log completo da requisição                             | Monitoramento              | Logs contêm IP, endpoint, response time e status    |
| AT109 | Limite de requisições por minuto                       | Rate limiter ativado       | Acima do limite, requisições são rejeitadas com 429 |
| AT110 | Performance sob carga                                  | Teste de stress com carga  | Gateway mantém respostas abaixo de X ms até Y RPS   |

---

### **3. Estratégia de Teste**

* **Testes isolados com mocks** para todos serviços backend (`UsuarioService`, `LoginService`, `TransacaoService`, etc.)
* Testes automatizados com ferramentas como **Postman, RestAssured, Apache JMeter**
* Rastreabilidade via **request ID** deve ser obrigatória para debug em logs
* Autenticação testada com tokens válidos, inválidos e expirados
* Testes de falha simulando serviços fora do ar para validar **resiliência**

## **Plano de Testes Arquiteturais – GerenciadorSessao**

### **Objetivo**

Garantir que o componente `GerenciadorSessao` controle corretamente o ciclo de vida das sessões do usuário, mantendo a integridade, segurança e expiração esperada das credenciais durante o uso do sistema.

---

### **1. Cobertura Arquitetural**

| Aspecto Arquitetural           | Elemento Alvo                 | Componente(s) Envolvido(s)          |
| ------------------------------ | ----------------------------- | ----------------------------------- |
| Sessão autenticada             | Criação de sessão             | `LoginService`, `GerenciadorSessao` |
| Sessão persistente             | Armazenamento (em memória/db) | `GerenciadorSessao`                 |
| Sessão temporária              | Timeout inativo               | Configuração de expiração           |
| Encerramento explícito         | Logout                        | `GerenciadorSessao`                 |
| Autenticação baseada em sessão | Consulta de sessão válida     | `APIGateway` → `GerenciadorSessao`  |
| Escalabilidade                 | Sessões simultâneas           | Store com isolamento                |

---

### **2. Casos de Teste Arquitetural**

| ID    | Cenário                                   | Técnica             | Verificação                                                 |
| ----- | ----------------------------------------- | ------------------- | ----------------------------------------------------------- |
| AT201 | Criação de nova sessão após login         | Mock `LoginService` | Sessão criada com ID único, com TTL configurado             |
| AT202 | Persistência de sessão                    | Acesso contínuo     | Sessão permanece válida por tempo configurado (ex.: 30 min) |
| AT203 | Expiração automática após inatividade     | Simular timeout     | Após inatividade, sessão é invalidada                       |
| AT204 | Encerramento explícito via logout         | Logout API call     | Sessão encerrada manualmente                                |
| AT205 | Requisição com sessão inválida            | ID inexistente      | Retorno 401 não autorizado                                  |
| AT206 | Acesso concorrente                        | Sessões paralelas   | Sessões distintas mantêm isolamento seguro                  |
| AT207 | Revalidação automática opcional (refresh) | Sessão expirada     | Sistema pode sugerir novo login/token renovado              |
| AT208 | Log de sessão                             | Verificação de logs | Início, término e motivo da finalização estão registrados   |

---

### **3. Estratégia de Teste**

* **Mock de serviços de login** para simular criação de sessão
* Testes de **expiração com tempo reduzido** para validar inatividade
* Verificações de **isolamento de sessões simultâneas**
* Testes de carga com múltiplas sessões e usuários concorrentes
* Verificações de **logs estruturados** com tempo de vida da sessão e encerramento


## **Plano de Testes Arquiteturais – NotificacaoService**

### **Objetivo**

Garantir que o `NotificacaoService` funcione corretamente como componente de infraestrutura responsável por enviar, armazenar e categorizar notificações do sistema em diferentes contextos.

---

### **1. Cobertura Arquitetural**

| Aspecto Arquitetural    | Elemento Alvo                        | Componente(s) Envolvido(s)                    |
| ----------------------- | ------------------------------------ | --------------------------------------------- |
| Comunicação assíncrona  | Disparo de notificações              | `NotificacaoService`                          |
| Integração de domínio   | Trigger de alertas de metas, OCR etc | `MetaService`, `DespesaService`, `OCRService` |
| Persistência de eventos | Registro histórico de notificações   | `NotificacaoService` → Repositório            |
| Tratamento de falhas    | Retry em falha de envio              | Mecanismo interno (fila/middleware)           |
| Encapsulamento          | API unificada para notificações      | Endpoint interno ou interface DI              |

---

### **2. Casos de Teste Arquitetural**

| ID    | Cenário                                       | Técnica                    | Verificação                                                            |
| ----- | --------------------------------------------- | -------------------------- | ---------------------------------------------------------------------- |
| AT301 | Envio de notificação de meta ultrapassada     | Mock `MetaService`         | Notificação registrada e entregue ao cliente                           |
| AT302 | Envio de confirmação de lançamento de despesa | Mock `DespesaService`      | Cliente recebe notificação de sucesso                                  |
| AT303 | Falha de entrega temporária                   | Simular exceção            | Retry configurado é acionado corretamente                              |
| AT304 | Persistência de notificações                  | Consulta no repositório    | Registro salvo com status, data e tipo                                 |
| AT305 | Notificações simultâneas                      | Execução concorrente       | Sistema processa múltiplos envios sem colisão                          |
| AT306 | Categorias diferentes de notificações         | Trigger múltiplos serviços | Sistema reconhece e diferencia tipo de notificação (aviso, erro, info) |
| AT307 | Falha permanente de destino                   | Simular canal indisponível | Notificação marcada como falha após tentativas configuradas            |
| AT308 | Auditoria de envio                            | Verificação de logs        | Log inclui timestamp, origem da chamada e status de entrega            |

---

### **3. Estratégia de Teste**

* Simular serviços de origem disparando notificações via mocks.
* Testar comportamento assíncrono com uso de delays/falhas.
* Validar tratamento de falhas com reentregas e marcação de falha.
* Verificar logs e persistência para fins de rastreabilidade e auditoria.


## **Plano de Testes Arquiteturais – AuditoriaService**

### **Objetivo**

Assegurar que o `AuditoriaService` capture, armazene e forneça logs auditáveis para operações críticas do sistema, de forma consistente e segura.

---

### **1. Cobertura Arquitetural**

| Aspecto Arquitetural | Elemento Alvo                      | Componente(s) Envolvido(s)                                                |
| -------------------- | ---------------------------------- | ------------------------------------------------------------------------- |
| Captura de eventos   | Ações como login, criação e edição | `LoginService`, `UsuarioService`, `DespesaService`, `PlanejamentoService` |
| Persistência         | Armazenamento de logs              | `AuditoriaService` → Repositório                                          |
| Integridade de dados | Registros imutáveis                | Banco de auditoria ou sistema externo                                     |
| Acesso restrito      | Logs visíveis apenas a admins      | Interface segura / controle de acesso                                     |
| Alta coesão          | Única responsabilidade             | Registro e exposição de eventos relevantes                                |

---

### **2. Casos de Teste Arquitetural**

| ID    | Cenário                                  | Técnica                    | Verificação                                                  |
| ----- | ---------------------------------------- | -------------------------- | ------------------------------------------------------------ |
| AT401 | Login realizado                          | Mock `LoginService`        | Registro contém usuário, horário, IP                         |
| AT402 | Alteração de usuário                     | Mock `UsuarioService`      | Mudança registrada com antigo e novo valor                   |
| AT403 | Registro de nova despesa                 | Mock `DespesaService`      | Descrição e valor lançados corretamente logados              |
| AT404 | Alteração de planejamento de meta        | Mock `PlanejamentoService` | Registro exibe detalhes da meta alterada                     |
| AT405 | Persistência e imutabilidade             | Verificação direta no DB   | Registro não pode ser alterado após inserido                 |
| AT406 | Exceção no serviço auditável             | Simulação de erro          | Auditoria também loga exceções com stack trace simplificado  |
| AT407 | Volume alto de registros simultâneos     | Teste de carga             | Sistema mantém consistência e desempenho sob stress          |
| AT408 | Acesso aos logs restrito por perfil      | Simular perfil comum       | Usuário sem permissão é bloqueado ao tentar listar auditoria |
| AT409 | Registro com todos metadados necessários | Verificar payload          | Evento contém: serviço, ação, timestamp, origem, resultado   |

---

### **3. Estratégia de Teste**

* Gerar ações nos serviços que invocam auditoria indiretamente.
* Validar conteúdo dos logs e formato padronizado.
* Garantir política de acesso com roles definidos.
* Realizar teste de concorrência para stress.


## **Plano de Testes Arquiteturais – ValidadorService**

### **Objetivo**

Verificar se o `ValidadorService` aplica corretamente as regras de integridade e negócio nos dados de entrada, atuando como camada de proteção entre controller/service e repositório.

---

### **1. Cobertura Arquitetural**

| Aspecto Arquitetural | Elemento Alvo                    | Componente(s) Envolvido(s)                        |
| -------------------- | -------------------------------- | ------------------------------------------------- |
| Validação de entrada | Dados de transação, metas etc.   | `DespesaService`, `ReceitaService`, `MetaService` |
| Regras de negócio    | Limites, formatos, datas         | `ValidadorService`                                |
| Independência        | Reutilizável por vários serviços | Módulo utilitário desacoplado                     |
| Extensibilidade      | Suporte a múltiplas regras       | Design baseado em composição e estratégias        |
| Fail-fast            | Bloqueia execução precoce        | Validação antes de persistência                   |

---

### **2. Casos de Teste Arquitetural**

| ID    | Cenário                                               | Técnica               | Verificação                                                      |
| ----- | ----------------------------------------------------- | --------------------- | ---------------------------------------------------------------- |
| AT501 | Valor de despesa negativo                             | Mock `DespesaService` | Erro lançado pelo `ValidadorService`                             |
| AT502 | Receita com data futura                               | Mock `ReceitaService` | Alerta de “Data inválida” retornado antes de execução do serviço |
| AT503 | Meta com valor zero                                   | Mock `MetaService`    | Rejeição da operação com mensagem clara                          |
| AT504 | Validação encadeada (ex: despesa com dados inválidos) | Fluxo composto        | Todas regras executadas e primeira falha interrompe a execução   |
| AT505 | Campos obrigatórios ausentes                          | Simulação direta      | Campos identificados individualmente nos erros                   |
| AT506 | Execução de múltiplas regras customizadas             | Validações dinâmicas  | Serviço suporta injeção de validadores externos/modulares        |
| AT507 | Formatos inválidos (data, moeda)                      | Dados malformados     | Tipagem e formato corretamente identificados como inválidos      |
| AT508 | Performance com volume de requisições                 | Teste de carga        | Tempo de resposta aceitável com regras paralelizáveis            |

---

### **3. Estratégia de Teste**

* Utilizar mocks dos serviços consumidores e simular dados válidos/errôneos.
* Verificar logs de erro e retorno estruturado dos problemas.
* Avaliar escalabilidade de execução das regras sob carga.


## **Plano de Testes Arquiteturais – GerenciadorArquivoService**

### **Objetivo**

Validar o correto funcionamento do serviço de armazenamento, leitura, e exclusão de arquivos, garantindo integridade, segurança e rastreabilidade dos dados manipulados.

---

### **1. Cobertura Arquitetural**

| Aspecto Arquitetural   | Elemento Alvo                  | Componente(s) Envolvido(s)                |
| ---------------------- | ------------------------------ | ----------------------------------------- |
| Armazenamento externo  | Upload de comprovantes         | `DespesaService`, `ReceitaService`        |
| Integração com OCR     | Leitura de imagens armazenadas | `OCRService`, `GerenciadorArquivoService` |
| Isolamento e segurança | Diretórios e permissões        | Controle por usuário/entidade             |
| Rastreabilidade        | Nome, hash, tamanho, origem    | Metadados salvos com vínculo à transação  |

---

### **2. Casos de Teste Arquitetural**

| ID    | Cenário                              | Técnica                | Verificação                                                  |
| ----- | ------------------------------------ | ---------------------- | ------------------------------------------------------------ |
| AT601 | Upload de arquivo válido             | Mock `DespesaService`  | Arquivo armazenado com ID retornado e metadados consistentes |
| AT602 | Upload de arquivo inválido (formato) | Simulação direta       | Erro de tipo de mídia retornado                              |
| AT603 | Leitura de arquivo existente         | OCRService             | Conteúdo binário lido corretamente                           |
| AT604 | Leitura de arquivo inexistente       | Acesso por ID inválido | Exceção de “arquivo não encontrado”                          |
| AT605 | Exclusão segura de arquivo           | Simulação de deleção   | Arquivo removido do repositório e vínculo apagado            |
| AT606 | Controle de concorrência             | Acesso simultâneo      | Locks/isolamento garantem integridade                        |
| AT607 | Verificação de hash/assinatura       | Metadados              | Confirma integridade do conteúdo armazenado                  |
| AT608 | Validação de tamanho máximo          | Arquivo > limite       | Upload rejeitado com erro claro                              |
| AT609 | Tempo de resposta sob carga          | Teste de estresse      | Serviço mantém tempo aceitável de upload/leitura             |

---

### **3. Estratégia de Teste**

* Utilizar serviços reais ou simulados de armazenamento (S3, sistema local).
* Testar operações CRUD em arquivos com variações de tipo, tamanho, concorrência.
* Validar integração com OCRService e rastreamento via logs/metadados.


## **Plano de Testes Arquiteturais – RepositorioUsuario**

### **Objetivo**

Validar a camada de persistência responsável pelas operações CRUD relacionadas aos dados de usuários, com foco em coesão, isolamento e integridade transacional.

---

### **1. Cobertura Arquitetural**

| Aspecto Arquitetural     | Elemento Alvo          | Componente(s) Integrados           |
| ------------------------ | ---------------------- | ---------------------------------- |
| Persistência             | Inserção e atualização | `UsuarioService`, `LoginService`   |
| Consulta parametrizada   | Buscar por e-mail/ID   | `LoginService`, `AuditoriaService` |
| Segurança e criptografia | Senhas                 | Hash via serviço externo ou lib    |
| Integridade referencial  | Usuário com contas     | Regras de domínio relacional       |

---

### **2. Casos de Teste Arquitetural**

| ID    | Cenário                               | Técnica                  | Verificação                                                   |
| ----- | ------------------------------------- | ------------------------ | ------------------------------------------------------------- |
| AT701 | Inserção de novo usuário              | Mock no `UsuarioService` | Registro persistido corretamente                              |
| AT702 | Inserção duplicada (e-mail existente) | Violação de unique key   | Exceção levantada e rollback                                  |
| AT703 | Atualização de dados                  | Simulação direta         | Campos alterados refletidos na consulta                       |
| AT704 | Busca por e-mail (login)              | Teste funcional direto   | Objeto do usuário corretamente retornado                      |
| AT705 | Criptografia de senha                 | Análise de persistência  | Senha persistida via hash seguro (ex.: bcrypt)                |
| AT706 | Deleção de usuário com vínculos       | Simulação controlada     | Integridade mantida via cascade delete ou bloqueio            |
| AT707 | Consulta paginada                     | Mock com múltiplos dados | Retorno limitado por página corretamente                      |
| AT708 | Validação de transação                | Teste de rollback        | Operações parcialmente falhas não causam persistência parcial |
| AT709 | Índices de performance                | EXPLAIN SQL              | Consultas com uso de índices otimizados                       |

---

### **3. Estratégia de Teste**

* Testes com base de dados isolada para simulação de exceções e conflitos.
* Uso de mocks ou fixtures para simular uso intensivo.
* Verificação de políticas de segurança para senhas e dados sensíveis.
* Medições de tempo de resposta e carga com datasets reais.


## **Plano de Testes Arquiteturais – RepositorioFinanceiro**

### **Objetivo**

Validar o comportamento arquitetural do repositório responsável pelas operações de persistência de transações financeiras (receitas, despesas, metas e projeções), assegurando isolamento, atomicidade e consistência dos dados financeiros.

---

### **1. Cobertura Arquitetural**

| Aspecto Arquitetural    | Elemento Alvo                     | Componente(s) Integrados                  |
| ----------------------- | --------------------------------- | ----------------------------------------- |
| Persistência            | CRUD de transações                | `DespesaService`, `ReceitaService`        |
| Consulta analítica      | Agrupamento e filtros por período | `RelatorioService`, `PlanejamentoService` |
| Integração com metas    | Verificação de limites            | `MetaService`                             |
| Sincronização externa   | Dados oriundos de bancos          | `OpenFinanceIntegration`                  |
| Operações transacionais | Rollback de lançamentos em lote   | `OCRService`, `PlanejamentoService`       |

---

### **2. Casos de Teste Arquitetural**

| ID    | Cenário                           | Técnica                    | Verificação                                                  |
| ----- | --------------------------------- | -------------------------- | ------------------------------------------------------------ |
| AT801 | Inserção de receita               | Chamada do service         | Persistência correta com saldo atualizado                    |
| AT802 | Lançamento de despesa             | Simulação direta           | Registro da transação e débito na conta                      |
| AT803 | Consulta por período              | Mock de dataset            | Retorno fiel ao intervalo e categoria filtrados              |
| AT804 | Operação de projeção mensal       | Teste com dados históricos | Resultados de média e tendências corretas                    |
| AT805 | Inserção com falha de conexão     | Simulação de exceção       | Rollback completo da transação                               |
| AT806 | Metas ultrapassadas               | Consulta reativa           | Registro associado à meta e alerta emitido                   |
| AT807 | Importação via integração externa | Simulação com fixture      | Dados sincronizados com marcação de origem                   |
| AT808 | Consistência de relacionamentos   | Foreign key constraints    | Receitas e despesas vinculadas a contas e categorias válidas |
| AT809 | Operações em lote                 | Execução de batch          | Todas transações commitadas ou nenhuma                       |
| AT810 | Desempenho em consultas complexas | EXPLAIN ou trace           | Verificação de índices e plano de execução                   |

---

### **3. Estratégia de Teste**

* Uso de fixtures com volume representativo de transações (pelo menos 1.000 entradas).
* Testes automatizados com rollback garantido.
* Validação de integridade referencial e normalização.
* Acompanhamento de tempo de resposta para consultas compostas.

A seguir está o **Plano de Testes Arquiteturais de Integração entre Repositórios e Serviços**, com foco em validar os contratos e interações entre camadas de serviço e persistência do sistema.

---

## **Plano de Testes Arquiteturais – Integração entre Serviços e Repositórios**

### **1. Objetivo**

Verificar se os serviços consomem corretamente os repositórios responsáveis pela persistência de dados, mantendo coesão, isolamento de responsabilidades e integridade transacional.

---

### **2. Mapeamento das Integrações**

| Serviço               | Repositórios Utilizados | Responsabilidade Principal                     |
| --------------------- | ----------------------- | ---------------------------------------------- |
| `DespesaService`      | `RepositorioFinanceiro` | Persistência de despesas, consulta e validação |
| `ReceitaService`      | `RepositorioFinanceiro` | Registro de receitas, cálculos de saldo        |
| `PlanejamentoService` | `RepositorioFinanceiro` | Projeções e comparações históricas             |
| `MetaService`         | `RepositorioFinanceiro` | Verificação de metas, limites e extrapolações  |
| `RelatorioService`    | `RepositorioFinanceiro` | Geração de relatórios agregados                |
| `LoginService`        | `RepositorioUsuario`    | Autenticação e verificação de credenciais      |
| `UsuarioService`      | `RepositorioUsuario`    | Registro, edição e consulta de perfis          |

---

### **3. Casos de Teste de Integração**

| ID    | Serviço               | Ação                                 | Verificação                                               |
| ----- | --------------------- | ------------------------------------ | --------------------------------------------------------- |
| TI001 | `DespesaService`      | Inserção de nova despesa             | Dados armazenados corretamente no `RepositorioFinanceiro` |
| TI002 | `ReceitaService`      | Registro de receita                  | Saldo atualizado no repositório                           |
| TI003 | `MetaService`         | Lançamento que ultrapassa meta       | Repositório detecta e retorna status de extrapolação      |
| TI004 | `PlanejamentoService` | Consulta de transações para previsão | Dados agregados retornados corretamente                   |
| TI005 | `RelatorioService`    | Geração de relatório anual           | Dados agrupados por mês e categoria corretamente          |
| TI006 | `LoginService`        | Autenticação com e-mail/senha        | Verifica existência no `RepositorioUsuario`               |
| TI007 | `UsuarioService`      | Edição de perfil                     | Dados persistem corretamente após update                  |
| TI008 | `DespesaService`      | Falha em gravação                    | Transação abortada, nenhum dado persistido                |
| TI009 | `ReceitaService`      | Operação em lote                     | Todas receitas persistidas em batch ou nenhuma            |
| TI010 | `RelatorioService`    | Repositório retorna vazio            | Relatório exibe mensagem de ausência de dados             |

---

### **4. Estratégia de Execução**

* Testes automatizados de integração com ferramentas como `SpringBootTest`, `Pytest + testcontainers`, `NestJS e2e`.
* Repositórios com banco em memória (H2, SQLite ou mocks).
* Transações com rollback automático entre testes.
* Verificações de:

  * Contratos de resposta dos repositórios.
  * Confiança em mocks via `spy` ou `verify`.

---

### **5. Atributos Arquiteturais Avaliados**

| Qualidade     | Validação                                             |
| ------------- | ----------------------------------------------------- |
| Coesão        | Serviços acessam apenas seus repositórios necessários |
| Acoplamento   | Interfaces definidas e injetadas via DI               |
| Consistência  | Operações com rollback em falhas                      |
| Performance   | Resposta em tempo razoável para queries e lotes       |
| Testabilidade | Mockáveis e isoladas entre camadas                    |


## **Plano de Testes de Integração – Infraestrutura Externa**

### **1. Objetivo**

Verificar se os componentes internos interagem corretamente com serviços de terceiros e módulos externos desacoplados via adaptadores e portas bem definidas.

---

### **2. Componentes e Serviços Envolvidos**

| Componente/Serviço       | Tipo                   | Integra com                                      |
| ------------------------ | ---------------------- | ------------------------------------------------ |
| `OCRService`             | Serviço externo        | Leitor de comprovantes                           |
| `OpenFinanceIntegration` | Integração externa     | APIs bancárias (RESTful ou Open Banking APIs)    |
| `API Gateway`            | Infraestrutura interna | Frontend mobile, expõe e roteia para controllers |

---

### **3. Casos de Teste de Integração Externa**

| ID    | Serviço/Componente       | Ação                                       | Verificação                                             |
| ----- | ------------------------ | ------------------------------------------ | ------------------------------------------------------- |
| TE001 | `OCRService`             | Envio de imagem de comprovante             | Retorno com texto legível, dados extraídos corretamente |
| TE002 | `OCRService`             | Imagem corrompida ou ilegível              | Retorno com erro ou dados vazios                        |
| TE003 | `OCRService`             | Falha de conexão                           | Timeout ou exceção de rede tratada corretamente         |
| TE004 | `OpenFinanceIntegration` | Solicitação de transações de conta externa | Dados bancários retornados e armazenados no sistema     |
| TE005 | `OpenFinanceIntegration` | Token expirado                             | Sistema solicita nova autenticação                      |
| TE006 | `OpenFinanceIntegration` | Dados bancários inconsistentes             | Rejeição parcial e log de erro preservado               |
| TE007 | `API Gateway`            | Roteamento para serviço de despesas        | Requisição chega corretamente ao `DespesaController`    |
| TE008 | `API Gateway`            | Serviço inativo                            | Sistema retorna erro 503 ou fallback apropriado         |
| TE009 | `API Gateway`            | Chamada inválida do cliente                | Retorna 400 com mensagem de erro clara                  |
| TE010 | `API Gateway`            | Validação de autenticação                  | Rejeita chamadas sem token ou com token inválido        |

---

### **4. Estratégia de Testes**

* Utilização de `MockServer`, `WireMock` ou `Postman Mock` para simular dependências externas.
* Ambientes de testes com fallback e mecanismos de retry configurados.
* Testes com falhas induzidas (timeout, 503, dados inválidos).
* Ferramentas como:

  * `Cypress` ou `Insomnia` para API Gateway.
  * `PyTest`, `JUnit` ou `SuperTest` para serviços.
  * `TestContainers` para orquestração.

---

### **5. Qualidades Arquiteturais Avaliadas**

| Qualidade       | Validação                                                        |
| --------------- | ---------------------------------------------------------------- |
| Robustez        | Tolerância a falhas externas, tratamento de exceções             |
| Segurança       | Tokens, autenticação e autorização por middleware do API Gateway |
| Desempenho      | Tempo de resposta em comunicação externa                         |
| Escalabilidade  | Gateway e serviços desacoplados e testáveis isoladamente         |
| Extensibilidade | Integração baseada em contratos via Adapter                      |

Vamos modelar os dois planos separadamente conforme práticas de engenharia de software arquitetural:

---

## **Plano de Testes Arquiteturais – Performance**

### **Objetivo**

Avaliar o desempenho dos serviços sob diferentes condições de carga, latência e throughput, assegurando que a arquitetura suporta o volume esperado de usuários e dados.

### **1. Métricas Avaliadas**

| Métrica                      | Descrição                                 |
| ---------------------------- | ----------------------------------------- |
| Tempo de resposta (latência) | Tempo médio para processar uma requisição |
| Throughput                   | Número de requisições/segundo             |
| Escalabilidade               | Comportamento sob carga crescente         |
| Uso de recursos              | CPU, memória, banco sob estresse          |

### **2. Casos de Teste**

| ID    | Serviço/Componente     | Cenário                              | Resultado Esperado                |
| ----- | ---------------------- | ------------------------------------ | --------------------------------- |
| TP001 | API Gateway            | 1000 requisições simultâneas         | 95% abaixo de 500ms de resposta   |
| TP002 | DespesaService         | Inserção massiva de despesas         | Não ultrapassar 70% de uso de CPU |
| TP003 | ReceitaService         | Consulta de receitas com filtros     | Retorno abaixo de 1s              |
| TP004 | OpenFinanceIntegration | Sincronização com 10 contas externas | Completa dentro de 10 segundos    |
| TP005 | PlanejamentoService    | Cálculo de projeções para 1 ano      | Concluído abaixo de 2s            |

### **3. Ferramentas**

* `Apache JMeter`, `Locust`, `k6` (simulação de carga)
* `Grafana` + `Prometheus` (monitoramento)
* `New Relic` / `Datadog` (observabilidade APM)

---

## **Plano de Testes Arquiteturais – Segurança**

### **Objetivo**

Verificar os mecanismos de proteção da arquitetura contra acessos indevidos, injeções, vazamentos de dados e autenticação.

### **1. Ameaças e Táticas Defensivas**

| Tipo de Ameaça        | Tática Aplicada                       | Validação                                         |
| --------------------- | ------------------------------------- | ------------------------------------------------- |
| Acesso não autorizado | Autenticação via JWT + Roles          | Tentativas bloqueadas sem token válido            |
| Injeção (SQL/Command) | ORM, validação de input               | Tentativas injetadas devem ser rejeitadas         |
| Vazamento de dados    | Criptografia em repouso e em trânsito | Dados sensíveis não expostos em logs ou respostas |
| CSRF                  | Token anti-CSRF no gateway            | Requisições sem token devem ser recusadas         |
| Rate Limiting/DoS     | Limitação por IP no API Gateway       | Excesso de chamadas devem receber erro 429        |

### **2. Casos de Teste**

| ID    | Área           | Cenário                             | Resultado Esperado                      |
| ----- | -------------- | ----------------------------------- | --------------------------------------- |
| TS001 | API Gateway    | Requisição sem token                | Resposta 401 Unauthorized               |
| TS002 | API Gateway    | Token expirado                      | Resposta 401 Unauthorized               |
| TS003 | DespesaService | Injeção SQL via parâmetro           | Requisição rejeitada, log com alerta    |
| TS004 | ReceitaService | Acesso a receita de outro usuário   | Resposta 403 Forbidden                  |
| TS005 | Banco de dados | Dump de tabela de usuários          | Dados criptografados, campos protegidos |
| TS006 | API Gateway    | Ataque de negação com 10000 req/min | Bloqueio via rate-limiter               |

### **3. Ferramentas**

* `OWASP ZAP`, `Burp Suite`, `Nmap`
* `JWT Inspector`, `Postman`, `Talisman`
* Testes automatizados via `Security Monkey` ou `Gauntlt`
