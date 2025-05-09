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

![BPMN As Is](https://github.com/user-attachments/assets/5304d60b-be14-48e9-a39f-a6363472e595)
Imagem 1: Diagrama BPMN “As is”

## 2. Contexto de Negócio e Processos
O sistema de gestão financeira pessoal tem como objetivo fornecer uma plataforma digital centralizada para que pessoas físicas possam controlar, planejar e projetar sua vida financeira com base em suas receitas, despesas, contas, dívidas, metas e investimentos.
O sistema permite que cada cliente atue com múltiplos papéis (pagador, recebedor, devedor, investidor, planejador), lidando com transações reais entre contas e entidades externas (pessoas, empresas, instituições financeiras).
Nesta primeira versão, o sistema de gestão financeira permitirá que os clientes registrem suas transações de forma manual. Isso facilita a entrada de dados, reduz a complexidade técnica e permite validar os principais fluxos de uso.

### 2.1 Modelo de Negócio Proposto

![BPMN To Be](https://github.com/user-attachments/assets/f6d5eee2-66a8-400f-b544-a09bbeac7feb)

Imagem 2: Diagrama BPMN “To be”

### 2.2 Diagrama de Classes de Domínio

![image](https://github.com/user-attachments/assets/55868ec3-f68e-47ef-8f86-da55de1130ce)

# 3 Casos de Uso e Requisitos

### 3.1	Diagrama de Casos de Uso

![Caso de Uso](https://github.com/user-attachments/assets/415092f9-6f3c-45c3-87fb-f405916801cb)

VERSÃO 2

![Casos de Uso](https://github.com/user-attachments/assets/aeae99de-c0bf-4650-b905-7e8dd04a4d3d)


Imagem 4: Diagrama de Casos de Uso

### 3.2	Especificação do Cenário de Caso de Uso

#### **UC01 - Cadastrar-se**

Item | Descrição
-- | --
Atores | Cliente
Pré-condições | O usuário ainda não possui uma conta no sistema.
Fluxo Principal | 1. O usuário acessa a tela de cadastro.                      2. O usuário preenche os campos obrigatórios (nome, e-mail, senha).   3. O sistema valida os dados e cria a conta.   4. O sistema envia um e-mail de confirmação.   5. O sistema redireciona o usuário para a tela de login.
Fluxo Alternativo | 1a. Caso o e-mail já esteja cadastrado, o sistema exibe mensagem de erro.  1b. Caso a senha seja inválida, o sistema exibe mensagem de erro.
Pós-condições | O usuário está cadastrado e pronto para fazer login.

--------------------------
#### **UC02 - Fazer login**
| Item               | Descrição                                                    |
|--------------------|--------------------------------------------------------------|
| **Atores**         | Cliente                                                      |
| **Pré-condições**  | O usuário já tem uma conta cadastrada no sistema.            |
| **Fluxo Principal**| 1. O usuário acessa a tela de login.                        <br> 2. O usuário insere seu e-mail e senha.  <br> 3. O sistema valida os dados e autentica o usuário.  <br> 4. O sistema redireciona o usuário para a tela principal. |
| **Fluxo Alternativo**| 1a. Caso o e-mail ou a senha estejam incorretos, o sistema exibe uma mensagem de erro. |
| **Pós-condições**  | O usuário está autenticado no sistema e pode acessar os recursos do aplicativo. |

---

#### **UC03 - Registrar Transação**
| Item               | Descrição                                                    |
|--------------------|--------------------------------------------------------------|
| **Atores**         | Cliente                                                      |
| **Pré-condições**  | O usuário deve estar autenticado no sistema.                 |
| **Fluxo Principal**| 1. O usuário acessa a tela de registrar transação.           <br> 2. O usuário escolhe o tipo de transação (despesa ou receita).  <br> 3. O usuário insere o valor, a descrição e seleciona a categoria. <br> 4. O sistema salva a transação no banco de dados. |
| **Fluxo Alternativo**| 1a. Caso o valor inserido seja inválido (negativo ou zero), o sistema exibe uma mensagem de erro. <br> 1b. Caso a categoria não seja selecionada, o sistema exibe uma mensagem de alerta. |
| **Pós-condições**  | A transação é registrada no sistema e pode ser visualizada pelo usuário. |

---

#### **UC04 - Capturar Comprovante**
| Item               | Descrição                                                    |
|--------------------|--------------------------------------------------------------|
| **Atores**         | Cliente                                                      |
| **Pré-condições**  | O usuário deve estar autenticado no sistema e ter acesso à tela de registrar transação. |
| **Fluxo Principal**| 1. O usuário clica no ícone para capturar um comprovante de compra. <br> 2. O sistema abre a câmera do dispositivo para tirar a foto. <br> 3. O usuário tira a foto do comprovante. <br> 4. O sistema exibe uma pré-visualização da imagem capturada. <br> 5. O usuário confirma a foto ou pode tentar novamente. |
| **Fluxo Alternativo**| 1a. Caso a foto não seja legível ou esteja fora de foco, o sistema solicita ao usuário tentar novamente. |
| **Pós-condições**  | A imagem do comprovante é salva no sistema e está pronta para ser processada (OCR). |

---

#### **UC05 - Extrair Dados via OCR**
| Item               | Descrição                                                    |
|--------------------|--------------------------------------------------------------|
| **Atores**         | Sistema de OCR                                               |
| **Pré-condições**  | O usuário deve ter capturado um comprovante com sucesso.     |
| **Fluxo Principal**| 1. O sistema recebe a imagem do comprovante. <br> 2. O sistema executa a extração de texto utilizando OCR (Reconhecimento Óptico de Caracteres). <br> 3. O sistema extrai dados como valor, data e estabelecimento. <br> 4. O sistema valida os dados extraídos (se necessário). |
| **Fluxo Alternativo**| 1a. Caso o OCR não consiga ler o valor corretamente, o sistema solicita ao usuário que revise ou insira o valor manualmente. <br> 1b. Caso o OCR não consiga identificar a data ou estabelecimento, o sistema solicita ao usuário que preencha esses dados. |
| **Pós-condições**  | Os dados extraídos do comprovante estão prontos para serem processados. |

---

#### **UC06 - Detectar Tipo/Categoria**
| Item               | Descrição                                                    |
|--------------------|--------------------------------------------------------------|
| **Atores**         | Sistema                                                      |
| **Pré-condições**  | O sistema já extraiu dados do comprovante (como valor, data e estabelecimento). |
| **Fluxo Principal**| 1. O sistema analisa os dados extraídos (nome do estabelecimento, valor). <br> 2. O sistema tenta associar automaticamente a categoria (ex: "iFood" → Alimentação, "Uber" → Transporte). <br> 3. O sistema sugere a categoria ao usuário. |
| **Fluxo Alternativo**| 1a. Caso o sistema não consiga identificar a categoria automaticamente, o sistema solicita ao usuário que escolha a categoria manualmente. |
| **Pós-condições**  | A categoria da transação foi identificada ou atribuída e está pronta para ser salva. |

---

#### **UC07 - Visualizar Relatórios**
| Item               | Descrição                                                    |
|--------------------|--------------------------------------------------------------|
| **Atores**         | Cliente                                                      |
| **Pré-condições**  | O usuário deve estar autenticado no sistema e ter registros de transações. |
| **Fluxo Principal**| 1. O usuário acessa a tela de relatórios. <br> 2. O sistema exibe os relatórios de despesas e receitas, filtrados por período e categoria. <br> 3. O sistema exibe gráficos e totais consolidados. |
| **Fluxo Alternativo**| 1a. Caso não haja transações registradas para o período selecionado, o sistema exibe uma mensagem informando que não há dados. |
| **Pós-condições**  | O usuário visualiza os relatórios e gráficos detalhados de suas transações financeiras. |

---

#### **UC08 - Receber Alerta de Meta**
| Item               | Descrição                                                    |
|--------------------|--------------------------------------------------------------|
| **Atores**         | Cliente                                                      |
| **Pré-condições**  | O usuário deve ter uma meta definida e ter transações registradas. |
| **Fluxo Principal**| 1. O sistema verifica as transações registradas. <br> 2. O sistema compara as transações com a meta definida. <br> 3. Se o limite da meta for ultrapassado, o sistema envia um alerta ao usuário. |
| **Fluxo Alternativo**| 1a. Caso não haja transações suficientes para comparar com a meta, o sistema não envia alerta. |
| **Pós-condições**  | O usuário é notificado sobre o alerta de meta ultrapassada. |

---

#### **UC09 - Editar ou Excluir Transações**
| Item               | Descrição                                                    |
|--------------------|--------------------------------------------------------------|
| **Atores**         | Cliente                                                      |
| **Pré-condições**  | O usuário deve estar autenticado no sistema e ter transações registradas. |
| **Fluxo Principal**| 1. O usuário acessa a lista de transações registradas. <br> 2. O usuário escolhe uma transação para editar ou excluir. <br> 3. O sistema permite a edição ou exclusão da transação selecionada. |
| **Fluxo Alternativo**| 1a. Caso o usuário tente editar uma transação já editada ou com valores inválidos, o sistema exibe uma mensagem de erro. |
| **Pós-condições**  | A transação foi editada ou excluída, e a lista de transações é atualizada. |

---
#### **UC10 - Exportar Relatórios**
| Item               | Descrição                                                    |
|--------------------|--------------------------------------------------------------|
| **Atores**         | Cliente                                                      |
| **Pré-condições**  | O usuário deve estar autenticado e ter visualizado os relatórios desejados. |
| **Fluxo Principal**| 1. O usuário acessa a tela de relatórios. <br> 2. O usuário clica em "Exportar". <br> 3. O sistema gera o relatório no formato selecionado (ex: PDF, XLSX). <br> 4. O sistema oferece o arquivo para download ou compartilhamento. |
| **Fluxo Alternativo**| 1a. Caso ocorra erro na geração do arquivo, o sistema exibe uma mensagem de erro. |
| **Pós-condições**  | O usuário possui uma cópia exportada dos relatórios para uso externo. |

---

#### **UC11 - Importar Extrato Bancário**
| Item               | Descrição                                                    |
|--------------------|--------------------------------------------------------------|
| **Atores**         | Cliente                                                      |
| **Pré-condições**  | O usuário deve estar autenticado no sistema.                 |
| **Fluxo Principal**| 1. O usuário acessa a opção "Importar extrato". <br> 2. O usuário seleciona um arquivo (ex: OFX, CSV). <br> 3. O sistema lê o conteúdo e exibe os lançamentos detectados. <br> 4. O usuário confirma os dados a serem importados. <br> 5. O sistema registra as transações no banco de dados. |
| **Fluxo Alternativo**| 1a. Caso o arquivo esteja em formato inválido, o sistema exibe uma mensagem de erro. <br> 1b. Caso os dados não possam ser lidos, o sistema solicita reenvio do arquivo. |
| **Pós-condições**  | As transações do extrato bancário são integradas ao sistema. |

---

#### **UC12 - Receber Recomendação**
| Item               | Descrição                                                    |
|--------------------|--------------------------------------------------------------|
| **Atores**         | Cliente                                                      |
| **Pré-condições**  | O sistema deve ter dados suficientes de gastos do usuário.   |
| **Fluxo Principal**| 1. O sistema analisa o histórico de transações do usuário. <br> 2. O sistema identifica padrões e oportunidades de economia. <br> 3. O sistema gera recomendações financeiras automáticas (ex: "Você gasta mais que 30% com delivery"). <br> 4. O sistema exibe as recomendações ao usuário na interface. |
| **Fluxo Alternativo**| 1a. Caso não haja dados suficientes para análise, o sistema exibe uma mensagem informando a indisponibilidade. |
| **Pós-condições**  | O usuário recebe insights financeiros baseados nos seus hábitos. |

---

------------------------------------------------------------------------------- VERSÃO 2 -----------------------------------------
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
![imagem_2025-05-09_184348931](https://github.com/user-attachments/assets/9b1cc698-fa8b-4fe0-baf3-fcd5556f2cd3)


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




### 4 Modelos de Interação para realização dos casos de uso

Caso de uso Cadastrar Nova Despesa:

![imagem_2025-05-09_151633418](https://github.com/user-attachments/assets/9d40ab4e-0621-4007-8b87-7bfa10b759e3)

Caso de uso Gerar Relatório de Gastos:

![imagem_2025-05-09_151701171](https://github.com/user-attachments/assets/ee92143a-466f-4b83-9f9b-02a349623552)

Caso de uso Editar Categoria:

![imagem_2025-05-09_151712501](https://github.com/user-attachments/assets/be2bf927-77db-4650-b613-c83e6b41559b)

Caso de uso Consultar Saldo:

![image](https://github.com/user-attachments/assets/a7300736-5fa8-49bb-a224-0df516de5379)



# 7 Especificação de Táticas e Padrões de Projeto e Arquitetura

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




