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
  * Derivado dos **fluxos principais e alternativos** do caso de uso.

#### Objetivo:

* Garantir que a funcionalidade "Lançar Despesa" executa corretamente:

  * Entrada de dados
  * Validações
  * Interações com OCR e categorização
  * Persistência correta da transação

---

#### 2. Cenário base: Caso de Uso "Lançar Despesa"

###### Descrição resumida do fluxo principal:

1. O usuário seleciona “Lançar Despesa” no app.
2. Informa dados (valor, descrição, conta, data, comprovante).
3. Sistema executa OCR (se houver comprovante).
4. Sistema sugere uma categoria automaticamente.
5. Usuário confirma ou edita dados.
6. Sistema salva a despesa vinculada à conta e categoria.

###### Fluxos alternativos:

* Dados incompletos (ex.: falta de valor ou categoria)
* Erro na leitura OCR
* Categoria não identificada automaticamente

---

#### 3. Especificação dos Casos de Teste

| ID   | Descrição                   | Entrada                                                                    | Resultado Esperado                                   | Fluxo        |
| ---- | --------------------------- | -------------------------------------------------------------------------- | ---------------------------------------------------- | ------------ |
| CT01 | Lançamento completo manual  | Valor, descrição, categoria, data, conta                                   | Despesa registrada com sucesso                       | Principal    |
| CT02 | Lançamento com OCR          | Foto de comprovante                                                        | OCR lê valor, data e sugere categoria, despesa salva | Principal    |
| CT03 | OCR falha                   | Foto ilegível                                                              | Sistema solicita dados manualmente                   | Alternativo  |
| CT04 | Categoria não detectada     | Dados + comprovante genérico                                               | Usuário seleciona manualmente categoria              | Alternativo  |
| CT05 | Valor ausente               | Dados sem valor                                                            | Exibir mensagem “Valor é obrigatório”                | Exceção      |
| CT06 | Conta não selecionada       | Dados sem conta                                                            | Exibir mensagem “Selecione uma conta”                | Exceção      |
| CT07 | Despesa com data inválida   | Data futura (ex.: 2100)                                                    | Exibir alerta “Data inválida”                        | Exceção      |
| CT08 | Confirmação e edição        | Dados preenchidos, usuário altera categoria antes de confirmar             | Sistema salva com dados alterados                    | Principal    |
| CT09 | Verificar saldo             | Após salvar despesa, verificar se saldo da conta foi reduzido corretamente | Saldo atualizado                                     | Pós-condição |
| CT10 | Verificar geração de alerta | Despesa faz meta ser ultrapassada                                          | Sistema gera alerta de “Meta de gasto excedida”      | Extensão     |

---

#### 4. Plano de Execução

| Etapa | Atividade                                   | Ferramenta/Meio                        |
| ----- | ------------------------------------------- | -------------------------------------- |
| 1     | Configurar ambiente de testes               | Ambiente homologação/app               |
| 2     | Criar dados de entrada (contas, categorias) | Base de dados teste                    |
| 3     | Executar cada caso de teste                 | Manual no app ou automatizado          |
| 4     | Registrar resultado (Aprovado/Falhou)       | Planilha ou ferramenta (ex.: TestLink) |
| 5     | Reportar falhas                             | Jira, Azure DevOps, etc.               |

---

#### 5. Cobertura de Testes garantida

* Todos os caminhos dos fluxos principais, alternativos e de exceção foram convertidos em **casos de teste explícitos**, como recomendado em **Craig & Jaskiel (2002)**.
* Validação de entrada, fluxo funcional e persistência.