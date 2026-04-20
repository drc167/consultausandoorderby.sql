# consultausandoorderby.sql
Esta consulta recupera todos os dados da tabela FUNCIONARIOS, filtrando apenas os colaboradores que recebem um salário superior a 1.000. O resultado é apresentado de forma decrescente, priorizando os maiores salários no topo da lista.


SELECT * FROM FUNCIONARIOS
WHERE SALARIO > 1000
ORDER BY SALARIO DESC;

A consulta segue os seguintes passos lógicos:
SELECT *: Seleciona todas as colunas disponíveis na tabela.
FROM FUNCIONARIOS: Define a origem dos dados (tabela de funcionários).
WHERE SALARIO > 1000: Aplica um filtro para excluir registros com remuneração igual ou inferior a 1.000.
ORDER BY SALARIO DESC: Ordena os resultados com base na coluna SALARIO do maior para o menor (Descending).


Aplicações Comuns
Geração de relatórios de folha de pagamento de alto escalão.
Análise de custos fixos com pessoal.
Identificação de colaboradores elegíveis para determinadas faixas de benefícios.

⚠️ Observações
Performance: Em tabelas com milhões de registros, certifique-se de que a coluna SALARIO possui um índice para otimizar a velocidade da consulta.

Boas Práticas: Se você precisar apenas de nomes e salários, recomenda-se substituir o * pelos nomes específicos das colunas para reduzir o consumo de memória e rede.

Mantido por: Daniela Coelho Rodrigues 
Última Atualização: 20 de Abril de 2026
