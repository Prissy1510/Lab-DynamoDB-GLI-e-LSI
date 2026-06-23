# 📊 Modelagem NoSQL: Dominando DynamoDB (GSI & LSI)

Este laboratório focou na estruturação de tabelas NoSQL no **Amazon DynamoDB**, com ênfase na otimização de consultas através de índices secundários.

---

## 🏗️ Arquitetura da Solução

O desenho da infraestrutura abaixo ilustra a relação entre a tabela base e os índices secundários criados:

![Arquitetura DynamoDB GSI e LSI](img/Captura%20de%20Tela%20(1934).png)

---

## 🎯 Objetivo e Configuração
O objetivo principal foi criar índices que permitam consultas flexíveis sem a necessidade de *Full Table Scans*.

* **GSI (`GSI-Status-ValorTotal`):** Criado para consultas globais baseadas em status e valor.
* **LSI (`LSI-PedidoPriscillaCorreaStatus`):** Criado para otimizar buscas dentro de uma mesma partição.

---

## 🧪 Resolução e Testes (Evidência)

Abaixo, apresento o print da consulta realizada no console, comprovando que os dados foram inseridos e os índices estão operando corretamente:

![Resultado da Consulta no DynamoDB](img/Captura%20de%20Tela%20(1937).png)

*(Neste teste, validamos a recuperação eficiente dos itens utilizando os filtros baseados nos índices secundários configurados.)*

---

## 🧠 Aprendizados
* **Modelagem orientada a acesso:** Aprendi que no DynamoDB devemos modelar os índices de acordo com as perguntas que faremos ao banco de dados.
* **Performance:** A utilização de LSI e GSI é o diferencial para manter a latência baixa em aplicações de escala.

---
Construído com 💙 por **Priscilla Corrêa**.