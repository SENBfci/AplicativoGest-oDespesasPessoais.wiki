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

![BPMN As Is (1)](https://github.com/user-attachments/assets/535b2961-cf10-4a31-baa7-f1e04ad99f4a)
Imagem 1: Diagrama BPMN “As is”

## 2. Contexto de Negócio e Processos
O controle financeiro pessoal é uma prática essencial para garantir estabilidade econômica, mas ainda é realizado de forma **desestruturada** por grande parte da população. Usuários costumam **anotar despesas em cadernos, planilhas ou simplesmente confiar na memória**, o que dificulta a **organização, análise e planejamento financeiro**.

O aplicativo de controle de despesas surge nesse contexto como uma **solução digital acessível**, voltada a **usuários comuns sem conhecimento técnico em finanças**, que desejam registrar seus gastos diários, organizá-los por categoria, acompanhar saldos, e entender onde e como seu dinheiro está sendo utilizado.

O processo principal gira em torno do **registro contínuo de despesas**, com o suporte de funcionalidades como:
- Cadastro de categorias (alimentação, transporte, lazer, etc.)
- Lançamento de gastos e receitas
- Visualização de gráficos e relatórios mensais
- Definição de metas e alertas de orçamento
- Histórico de transações

Esse fluxo visa promover **educação financeira, organização e autonomia**, servindo tanto para indivíduos quanto para pequenos núcleos familiares.

### 2.1 Modelo de Negócio Proposto

![BPMN To Be 1](https://github.com/user-attachments/assets/de8ba30d-27ea-4268-b40b-315ee4320e83)
Imagem 2: Diagrama BPMN “To be”