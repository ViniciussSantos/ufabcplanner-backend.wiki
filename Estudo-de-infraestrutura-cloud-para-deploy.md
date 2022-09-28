# Introdução
Recentemente, muitos provedores cloud decidiram diminuir ou simplesmente remover os seus free tier, então precisamos escolher um provedor cloud que traga o melhor custo/benefício. Farei uma análise da estrutura atual do UFABCplanner e quanto irá custar para fazer deploy em diversos provedores.

# Estrutura do UFABCplanner
O backend do UFABCplanner é uma API REST que utiliza um banco de dados PostresSQL. Atualmente não temos Redis ou qualquer coisa do tipo para cache, apenas a API e o banco de dados. A construção atual do UFABCplanner permite deploy em uma VM ou como uma função serverless com um banco serverless.

# Expectativas para o UFABCplanner

Para calcularmos os preços nominais do UFABCplanner, precisamos fazer algumas suposições. Atualmente temos aproximadamente 10 mil alunos matriculados na UFABC e o UFABC next possuí 5 mil usuários ativos. Podemos pressupor 3 situações em relação a base de usuários do UFABCplanner, 
* teremos a mesma quantidade de usuários que o UFABC next
* teremos 50% da quantidade de usuários que o UFABC next
* teremos 10% ou menos da quantidade de usuários que o UFABC next

Com essas preposições, podemos fazer um cálculo de custos mais abrangente.

# Estudo de caso: AWS

