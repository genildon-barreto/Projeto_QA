# 📚 DIO - Trilha QA: Desafio de Projeto - O Dia a Dia de um QA
---
Este projeto é a entrega do desafio proposto no curso **"O Dia a Dia de um QA"** da **Digital Innovation One (DIO)**, ministrado por **Carolina Santana Louzada**. O objetivo foi consolidar os conhecimentos sobre o fluxo de trabalho de um analista de qualidade, desde a compreensão de requisitos até a criação de casos de teste e o rastreamento do ciclo de vida de um bug.
---
## 💻 Tecnologias e Ferramentas Utilizadas
* **Miro ou similar:** Para a criação do mapa mental e do fluxo de trabalho.
* **Ferramenta de texto/PDF:** Para documentação das User Stories e casos de teste.
* **Conceitos de Qualidade de Software:** Aplicação prática de User Stories, BDD (Behavior-Driven Development), casos de teste e ciclo de vida de bugs.
---
## ✨ Funcionalidades do Projeto
O projeto consiste em uma série de documentos que simulam o processo de trabalho de um QA em um ambiente ágil, abordando as seguintes entregas:
* Um **fluxo de trabalho de desenvolvimento e ciclo de vida do bug**, detalhando as etapas desde a identificação até a resolução ou arquivamento do problema.
* **User Stories (Histórias de Usuário)** para funcionalidades de um e-commerce, incluindo narrativas, requisitos e critérios de aceitação.
* **Documentos de teste** baseados nas User Stories, utilizando diferentes técnicas.

---
## 📊 Documentação e Fluxos
Os documentos anexados neste projeto detalham o processo de QA para um e-commerce fictício.

### Fluxo de Trabalho do Ciclo de Vida de Bug
[cite_start]Este diagrama ilustra o ciclo de vida de um bug, mostrando as diferentes fases e transições, como "TO DO" [cite: 32][cite_start], "IN PROGRESS" [cite: 39][cite_start], "REOPENED" [cite: 28] [cite_start]e "CLOSED"[cite: 29]. [cite_start]Ele detalha como um bug é rastreado desde sua identificação [cite: 36] [cite_start]até sua resolução final ou arquivamento[cite: 30].

---
### User Stories
[cite_start]Foram criadas quatro User Stories para o projeto[cite: 116, 141, 163, 184]. Elas são:
* [cite_start]**Rastreamento de Pedido em Tempo Real:** Foca na necessidade do cliente de acompanhar a entrega do seu pedido para ter transparência e se programar para o recebimento[cite: 118].
* [cite_start]**Compra com 1 Clique:** Visa agilizar o processo de checkout para clientes recorrentes, utilizando dados de endereço e pagamento salvos[cite: 143, 144].
* [cite_start]**Sugestões de Produtos Baseadas no Histórico:** Tem como objetivo oferecer recomendações personalizadas para o cliente, baseadas em seu histórico de navegação e compras[cite: 165].
* [cite_start]**Finalização de Compra com Múltiplos Métodos de Pagamento:** Busca dar flexibilidade ao cliente, permitindo que ele escolha entre diferentes opções de pagamento, como cartão, PIX e boleto[cite: 188].

---
### Casos de Teste
Os casos de teste foram elaborados utilizando diferentes abordagens, garantindo a cobertura das funcionalidades.

#### Casos de Teste - BDD (Behavior-Driven Development)
[cite_start]Estes casos de teste usam a sintaxe **"Dado-Quando-Então"** para descrever o comportamento esperado das funcionalidades[cite: 6, 8, 9, 14, 16, 17, 21, 23, 24, 25]. [cite_start]Eles validam a exibição do botão **"Comprar com 1 Clique"** [cite: 3, 9][cite_start], a confirmação de uma compra bem-sucedida [cite: 11, 17] [cite_start]e a necessidade de autenticação para a compra rápida[cite: 18, 25].

#### Casos de Teste - Step-by-Step
Estes casos de teste apresentam um passo a passo detalhado para a execução manual. Eles verificam:
* [cite_start]A exibição de, no mínimo, quatro produtos sugeridos na página inicial para um cliente logado com histórico de compras[cite: 57, 62].
* [cite_start]O rastreamento de um pedido em andamento, garantindo que o status atualizado, a localização em um mapa interativo e a previsão de entrega sejam exibidos[cite: 65, 71, 72].

---
### Mind Map
[cite_start]O mapa mental foi criado para a User Story de **"Finalização de Compra com Múltiplos Métodos de Pagamento"** e detalha[cite: 94]:
* [cite_start]**Testes adotados:** Testes funcionais, de integração, UI/UX, segurança e automatizados[cite: 73, 75, 77, 79, 81].
* [cite_start]**Cenários de teste:** Seleção de método de pagamento, validação de dados e resumo do pedido antes da confirmação[cite: 98, 99, 100].
* [cite_start]**Critérios de aceitação:** Seleção dos métodos de pagamento, validação dos dados e confirmação da compra[cite: 108, 109].
* [cite_start]**Riscos envolvidos:** Problemas funcionais (validação falhando, erro de comunicação) [cite: 83, 84][cite_start], de integração (timeout na transação) [cite: 85] [cite_start]e de experiência do usuário (mensagens de erro confusas)[cite: 87].

---
## 🧠 Aprendizados do Projeto
Este desafio prático foi fundamental para a compreensão do papel do QA em todas as fases do desenvolvimento. Os principais aprendizados incluem:
* [cite_start]Elaboração de **User Stories** completas, com valor, requisitos e critérios de aceitação bem definidos[cite: 119, 123, 126, 131, 145, 148, 151, 155, 166, 169, 171, 176, 186, 190, 194, 199].
* Criação de **casos de teste eficazes** utilizando diferentes técnicas, como BDD e o modelo passo a passo.
* [cite_start]Compreensão do **ciclo de vida de um bug**, sabendo como ele se move entre os estados de desenvolvimento[cite: 27, 28, 29, 30, 32, 33, 34, 35, 36, 37, 38, 39, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54].
* [cite_start]Visualização e planejamento de testes por meio de **mapas mentais**, identificando riscos e pontos de validação[cite: 93, 97].
* [cite_start]Aprofundamento na importância de um QA para a entrega de um produto de qualidade, com foco na experiência e segurança do usuário[cite: 79].

---
## 🎓 Digital Innovation One (DIO)
[DIO](https://www.dio.me)
---
## 🤝 Contribuições
Este repositório serve como um registro do desafio completo. Sugestões de melhoria na estrutura ou documentação são sempre bem-vindas!