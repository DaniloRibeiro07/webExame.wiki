Para entender como funciona a aplicação, é importante inicialmente vê o scropo do projeto. 

O cliente tem interesse em uma aplicação Web que exiba exames cadastros no sistema, busque exames baseado em um token, importar arquivos CSV contendo dados de pacientes, médicos, exame e resultados de exame e vê detalhes deste exame.

O arquivo CSV contem sequencialmente em uma linha os seguintes dados: 
``
CPF, nome do paciente, email do paciente, data nascimento do paciente, endereço/rua paciente, cidade do paciente, estado paciente, crm médico, crm médico, estado, nome médico, email médico, token resultado exame, data exame, tipo exame, limites tipo exame, resultado tipo exame
``
Todos esses dados em cada linha do arquivo CSV. 

Dado isso, podemos extrair os seguintes dados:

- Dados do paciente:  CPF, nome do paciente, email do paciente, data nascimento do paciente, endereço/rua paciente, cidade do paciente, estado paciente

- Dados do médico: crm médico, crm médico, estado, nome médico, email médico

- Dados que identificam o exame: token resultado exame, data exame

- Dados com o resultado do exame: tipo exame, limites tipo exame, resultado tipo exame

Com a extração dessa informação feita, temos os nomes das tabelas(models) da aplicação e podemos extrair diversas relações entre elas.

Um exame contem dados do paciente, dados do médico e diversos resultados de exame. 
Um paciente e um médico podem estar em diversos exames.

Um esquema visual dessas relações é exibida abaixo:

![image](https://github.com/user-attachments/assets/ce448eb6-2cc0-48e1-a65b-3ded530a0b73)

