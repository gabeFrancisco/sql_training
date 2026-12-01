# Caderno de exercícios SQL — Loja de informática

## 1. O cenário

Você recebeu acesso ao banco de uma loja fictícia de informática. O sistema registra clientes, endereços, produtos, categorias, fornecedores, estoque em diferentes depósitos, pedidos, pagamentos, entregas, avaliações, compras de fornecedores e devoluções.

O script foi escrito para **PostgreSQL 14 ou superior**. Ele cria o schema `loja_treinamento` e carrega dados fictícios. O arquivo recria esse schema do zero: execute-o em um banco de estudos, pois ele apaga uma versão anterior de `loja_treinamento`.

## 2. Como executar

1. Crie um banco vazio no PostgreSQL, por exemplo `estudo_sql`.
2. Abra `loja_treinamento_postgresql.sql` no pgAdmin, DBeaver ou outro cliente SQL.
3. Execute o script completo.
4. Rode `SET search_path TO loja_treinamento;` caso seu cliente abra uma nova sessão.
5. Confira a carga com:

```sql
SELECT 'clientes' AS tabela, COUNT(*) AS registros FROM loja_treinamento.customers
UNION ALL SELECT 'produtos', COUNT(*) FROM loja_treinamento.products
UNION ALL SELECT 'pedidos', COUNT(*) FROM loja_treinamento.sales_orders
UNION ALL SELECT 'itens de pedido', COUNT(*) FROM loja_treinamento.sales_order_items
UNION ALL SELECT 'movimentações de estoque', COUNT(*) FROM loja_treinamento.stock_movements;
```

## 3. Mapa das tabelas

| Tabela | Para que serve | Relacionamentos principais |
|---|---|---|
| `customers` | Clientes | 1:N com `addresses`, `sales_orders` e `reviews` |
| `addresses` | Endereços dos clientes | N:1 com `customers`; pedidos apontam para o endereço de entrega |
| `categories` | Categorias e subcategorias | Auto-relacionamento por `parent_category_id`; 1:N com `products` |
| `products` | Catálogo de produtos | N:1 com `categories`; N:N com `suppliers`; relacionada a vendas, estoque e avaliações |
| `suppliers` | Fornecedores | N:N com `products` por `supplier_products`; 1:N com `purchase_orders` |
| `supplier_products` | Catálogo oferecido por cada fornecedor | Tabela associativa N:N |
| `warehouses` | Depósitos e filiais | Relacionada a `inventory`, `stock_movements` e `purchase_orders` |
| `inventory` | Quantidade de cada produto em cada depósito | Chave primária composta (`warehouse_id`, `product_id`) |
| `employees` | Funcionários | Auto-relacionamento por `manager_id`; participa de pedidos, compras e movimentações |
| `coupons` | Cupons promocionais | 1:N opcional com `sales_orders` |
| `sales_orders` | Cabeçalho dos pedidos | N:1 com cliente, endereço, vendedor e cupom; 1:N com itens e pagamentos |
| `sales_order_items` | Produtos e quantidades de cada pedido | N:1 com pedidos e produtos; também referenciada por devoluções |
| `payments` | Pagamentos e tentativas de pagamento | N:1 com `sales_orders` |
| `carriers` | Transportadoras | 1:N com `shipments` |
| `shipments` | Entregas e rastreamento | 1:1 com `sales_orders` nesta versão do exercício |
| `reviews` | Avaliações dos produtos | N:1 com clientes e produtos; cliente só pode avaliar um produto uma vez |
| `stock_movements` | Histórico de entradas, saídas e ajustes | N:1 com produtos, depósitos e funcionário; referências opcionais a fornecedor e pedido |
| `purchase_orders` | Pedidos de reposição feitos aos fornecedores | N:1 com fornecedor, depósito e funcionário; 1:N com itens |
| `purchase_order_items` | Produtos de cada compra | Tabela associativa entre compra e produto, com quantidade e custo |
| `returns` | Solicitações de devolução | N:1 com pedido, cliente e funcionário responsável |
| `return_items` | Itens incluídos em uma devolução | Referencia a devolução e a linha original do pedido |

**Dica de modelagem:** `sales_orders` guarda o cabeçalho da venda, enquanto `sales_order_items` guarda cada produto vendido. Não tente obter os produtos de um pedido olhando apenas a tabela `sales_orders`.

## 4. Regras e detalhes importantes

- Os valores monetários usam `NUMERIC`, evitando problemas típicos de ponto flutuante.
- `sales_order_items.line_total` é uma coluna calculada (`GENERATED ALWAYS`): o PostgreSQL calcula quantidade × preço unitário − desconto.
- O estoque é separado por depósito. Para saber o estoque total de um produto, some `inventory.quantity_on_hand` agrupando por produto.
- Um pedido pode ter mais de um registro de pagamento, permitindo simular pagamentos divididos ou tentativas.
- Há pedidos cancelados, pendentes, pagos, em processamento, enviados e entregues.
- Há clientes inativos/bloqueados, produtos inativos, cupons, avaliações e devoluções em diferentes estados.
- Nem todo relacionamento é obrigatório: por exemplo, um pedido pode não usar cupom e uma movimentação pode não estar associada a um pedido.
- Os dados são fictícios e destinados apenas a estudo.

---

# 5. Lista de exercícios

Use este arquivo como seu caderno de respostas. Cada questão tem um bloco SQL para você preencher diretamente no Markdown. Escreva também uma justificativa quando a questão pedir análise ou explicação. Os exercícios estão ordenados aproximadamente por dificuldade; alguns podem ter mais de uma solução válida.

## Nível 1 — SELECT, filtros e ordenação

1. Liste todos os clientes, exibindo nome, e-mail e status.

   **Sua resposta:**
   ```sql
   select full_name, email, customer_status from customers;
   ```

2. Liste os produtos ativos, ordenados pelo preço de venda do menor para o maior.

   **Sua resposta:**
   ```sql
   select * from products
   where active = true
   order by (sale_price);
   ```

3. Encontre os produtos cuja marca seja `Logitech`.

   **Sua resposta:**
   ```sql
   select * from products where brand = 'Logitech';
   ```

4. Liste os produtos com preço de venda entre R$ 100 e R$ 500.

   **Sua resposta:**
   ```sql
   select * from products where sale_price between 100 and 500;
   ```

5. Encontre os clientes cujo nome começa com a letra `A`.

   **Sua resposta:**
   ```sql
   select * from customers where full_name like 'A%';
   ```

6. Liste os pedidos realizados a partir de 1º de janeiro de 2026.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

7. Exiba os cinco produtos mais caros.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

8. Liste os produtos que estão inativos ou cuja marca seja `Acer`.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

9. Encontre os clientes que não possuem telefone cadastrado.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

10. Liste os pedidos que ainda não foram entregues nem cancelados.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```


## Nível 2 — DISTINCT, funções e expressões

11. Liste todas as cidades distintas em que existem clientes cadastrados.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

12. Exiba o nome do produto, preço de custo, preço de venda e margem bruta em reais (`sale_price - cost_price`).

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

13. Exiba também a margem percentual de cada produto em relação ao custo. Evite divisão por zero.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

14. Mostre o nome de cada cliente em letras maiúsculas e o tamanho do nome.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

15. Liste os pedidos e classifique o valor total em faixas: `Até 500`, `501 a 1500` e `Acima de 1500`.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

16. Formate a data do pedido no padrão `DD/MM/YYYY`.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

17. Encontre produtos cujo nome contenha `SSD`, sem diferenciar maiúsculas de minúsculas.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```


## Nível 3 — Agregações, GROUP BY e HAVING

18. Conte quantos clientes existem em cada status.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

19. Calcule o preço médio, o menor preço e o maior preço dos produtos por categoria.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

20. Conte quantos produtos existem por marca e mostre apenas marcas com pelo menos dois produtos.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

21. Calcule o faturamento bruto por status do pedido, somando `sales_orders.total`.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

22. Calcule quantos pedidos cada cliente realizou. Inclua o identificador e o nome do cliente.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

23. Mostre somente os clientes que fizeram mais de um pedido.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

24. Calcule a quantidade total de unidades vendidas por produto, considerando os itens de pedido.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

25. Calcule o valor total vendido por produto (`line_total`) e ordene do maior para o menor.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

26. Conte quantos pedidos foram realizados por mês e ano.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

27. Calcule a média salarial por cargo e mostre apenas cargos cuja média seja superior a R$ 4.000.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

28. Descubra quantas avaliações cada nota (1 a 5) recebeu.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```


## Nível 4 — JOINs

29. Liste cada pedido com nome do cliente, data, status e valor total.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

30. Liste os itens de cada pedido com nome do produto, quantidade, preço unitário e total da linha.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

31. Exiba cada produto junto ao nome de sua categoria.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

32. Liste os produtos e seus fornecedores, incluindo o custo informado por cada fornecedor.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

33. Mostre o nome de cada funcionário e, quando existir, o nome de seu gerente. Use um auto-JOIN.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

34. Liste todos os pedidos e seus pagamentos. Não exclua pedidos que ainda não possuem pagamento.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

35. Liste os pedidos enviados com nome da transportadora e código de rastreamento.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

36. Exiba os clientes que já avaliaram produtos, mostrando cliente, produto, nota e data da avaliação.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

37. Liste todas as categorias e seus produtos, incluindo categorias que ainda não possuem produtos.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

38. Mostre as devoluções com nome do cliente, número do pedido, status e motivo.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```


## Nível 5 — Subqueries e operadores de conjunto

39. Encontre os produtos com preço acima da média geral dos produtos.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

40. Encontre os clientes que nunca fizeram um pedido. Resolva usando `NOT EXISTS`.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

41. Encontre os produtos que nunca apareceram em `sales_order_items`.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

42. Liste os pedidos cujo total seja maior que a média dos pedidos.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

43. Encontre o produto mais caro de cada categoria. Tente resolver com uma subquery correlacionada.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

44. Liste clientes que fizeram pelo menos um pedido com status `DELIVERED`, usando `EXISTS`.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

45. Encontre fornecedores que oferecem pelo menos cinco produtos.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

46. Liste produtos que são oferecidos por mais de um fornecedor.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

47. Mostre os clientes que fizeram pedidos em 2025 e também em 2026. Resolva usando `INTERSECT` ou uma alternativa com agregação.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

48. Liste os produtos que aparecem no estoque, mas nunca tiveram movimentação registrada.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```


## Nível 6 — CTEs e funções de janela

49. Use uma CTE para calcular o total vendido por cliente e, em seguida, mostre os dez clientes com maior valor acumulado.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

50. Numere os pedidos de cada cliente do mais recente para o mais antigo com `ROW_NUMBER()`.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

51. Para cada produto, mostre o preço e a posição dele no ranking de preço dentro da própria categoria usando `RANK()`.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

52. Calcule o total acumulado de vendas ao longo do tempo usando `SUM() OVER (ORDER BY ordered_at)`.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

53. Mostre, para cada pedido, o valor do pedido anterior do mesmo cliente usando `LAG()`.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

54. Compare o total de vendas de cada mês com o total do mês anterior.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

55. Encontre a avaliação mais recente de cada produto usando `ROW_NUMBER()` em uma CTE.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

56. Calcule a participação percentual de cada produto no valor total vendido usando `SUM() OVER()`.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```


## Nível 7 — Estoque, compras e problemas de negócio

57. Mostre o estoque total de cada produto, somando todos os depósitos.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

58. Liste produtos cujo estoque total esteja abaixo do nível de reposição somado dos depósitos.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

59. Mostre os produtos com estoque zerado em pelo menos um depósito.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

60. Calcule o valor estimado do estoque por depósito (`quantity_on_hand * cost_price`).

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

61. Liste as compras de fornecedores com o valor total de cada pedido de compra.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

62. Encontre fornecedores cujo custo médio de fornecimento seja inferior a R$ 300.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

63. Compare a quantidade comprada de cada produto com a quantidade vendida.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

64. Identifique produtos com muitas vendas e pouco estoque disponível. Defina seus próprios limites e explique o critério.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```


   **Explicação / análise:**


65. Calcule o tempo médio entre a data de criação de uma compra e a data esperada de recebimento, apenas para compras que possuem `expected_at`.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

66. Liste movimentações de estoque dos últimos 90 dias, agrupadas por tipo de movimentação.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```


## Nível 8 — INSERT, UPDATE, DELETE e transações

> Faça estes exercícios somente depois de criar uma cópia do banco ou de executar o script novamente. Use `BEGIN` e `ROLLBACK` para testar alterações sem mantê-las.

67. Cadastre um novo cliente com endereço principal.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

68. Cadastre um novo produto em uma categoria existente.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

69. Associe o novo produto a dois fornecedores em `supplier_products`.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

70. Atualize o preço de venda de todos os produtos de uma marca, aplicando aumento de 7%.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

71. Marque como inativos os produtos que nunca foram vendidos.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

72. Aumente em 10 unidades o estoque de um produto em um depósito e registre a operação em `stock_movements`.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

73. Crie um pedido com dois itens e um pagamento aprovado. Garanta que os totais do cabeçalho estejam coerentes com os itens.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

74. Tente excluir uma categoria que ainda possui produtos. Observe a restrição de chave estrangeira. Depois proponha uma forma segura de lidar com isso.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```


   **Explicação / análise:**


75. Dentro de uma transação, atualize um produto e seu estoque; em seguida, desfaça as alterações com `ROLLBACK`.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

76. Simule a confirmação de uma compra de fornecedor: atualize seu status e registre as entradas correspondentes no estoque e em `stock_movements`.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```


## Nível 9 — DDL, views e otimização

77. Crie uma view chamada `vw_sales_summary` com número do pedido, nome do cliente, data, status e total.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

78. Crie uma view com estoque total por produto e outra com valor de estoque por depósito.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

79. Crie uma tabela `product_suppliers_notes` com chave primária, fornecedor, produto, observação e data de cadastro. Defina as chaves estrangeiras.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

80. Adicione uma coluna `website` à tabela `suppliers`.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

81. Crie uma restrição para impedir que uma avaliação tenha texto com menos de 10 caracteres, permitindo texto nulo.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

82. Analise com `EXPLAIN` uma consulta que filtra pedidos por cliente e intervalo de datas. Compare o plano antes e depois de criar um índice adequado.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

83. Verifique se os índices existentes ajudam uma busca de avaliações por produto e nota. Use `EXPLAIN ANALYZE`.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```

84. Identifique consultas que podem duplicar valores de pedidos por causa de JOINs entre itens e pagamentos. Explique como evitar a multiplicação de linhas.

   **Sua resposta:**
   ```sql
   -- Escreva sua consulta SQL aqui.
   ```


   **Explicação / análise:**



---

## 6. Desafio final — relatório gerencial

Monte uma consulta (ou conjunto de CTEs) que gere um relatório com:

- mês e ano;
- quantidade de pedidos não cancelados;
- quantidade de clientes distintos que compraram;
- valor total dos pedidos;
- valor médio por pedido;
- quantidade de unidades vendidas;
- quantidade de devoluções solicitadas;
- variação percentual do total vendido em relação ao mês anterior.

Tente entregar o relatório ordenado cronologicamente e sem duplicar valores por causa dos relacionamentos 1:N.

**Sua consulta:**

```sql
-- Escreva sua solução do desafio final aqui.
```

**Observações sobre sua solução:**



## 7. Como estudar

Não tente resolver tudo de uma vez. Uma boa sequência é: exercícios 1–17, depois 18–28, depois JOINs e subqueries. Só avance para CTEs e funções de janela quando estiver confortável com `GROUP BY` e relacionamentos.

Quando uma consulta produzir resultados inesperados, confira primeiro a cardinalidade do JOIN: quantas linhas existem de cada lado e se a relação é 1:1, 1:N ou N:N. Esse é um dos pontos mais importantes para escrever SQL correto.

---

## 8. Revisão pessoal

Marque os tópicos que você já consegue resolver sem consultar material externo.

- [ ] SELECT, WHERE e ORDER BY
- [ ] LIKE, IN, BETWEEN, IS NULL e CASE
- [ ] Funções de texto, numéricas e datas
- [ ] GROUP BY e HAVING
- [ ] INNER JOIN e LEFT JOIN
- [ ] JOINs com três ou mais tabelas
- [ ] Subqueries correlacionadas
- [ ] EXISTS e NOT EXISTS
- [ ] UNION e INTERSECT
- [ ] CTEs
- [ ] Funções de janela
- [ ] INSERT, UPDATE e DELETE
- [ ] BEGIN, COMMIT e ROLLBACK
- [ ] CREATE VIEW e ALTER TABLE
- [ ] Índices e EXPLAIN ANALYZE

**Dúvidas para revisar depois:**
