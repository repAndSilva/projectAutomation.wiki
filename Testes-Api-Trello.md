Casos de testes


[Prova_QA.docx](https://github.com/repAndSilva/projectAutomation/files/13908222/Prova_QA.docx)

1-

- Validar mascara do campo "Cliente Destino" para variações de chaves PIX
- Validar mascara do campo "Cliente Destino" para conta corrente
- Validar mascara do campo "Cliente Destino" para conta poupança
- Preencher campo "Cliente Destino" com dados incompletos
- Preencher campo "Cliente Destino" com conta corrente invalida
- Preencher campo "Cliente Destino" com conta poupança invalida
- Preencher campo "Cliente Destino" com dados invalidos para todas variações de chaves PIX
- Validar a obrigatoriedade de preenchimento do campo "Cliente Destino"
- Validar mascara do campo "Valor"
- Preencher o campo "Valor" com letras e caracteres especiais
- Validar limite de preenchimento de caracteres do campo "Valor"
- Preencher campo "Valor" com valor abaixo do minimo liberado para transferencias
- Preencher campo "Valor" com valor minimo liberado para transferencias
- Preencher campo "Valor" com valor igual ao saldo disponivel
- Preencher campo "Valor" com valor maior que o saldo disponivel
- Validar a obrigatoriedade de preenchimento do campo "Valor"
- Validar mascara do campo "Data efetivação"
- Preencher o campo "Data efetivação" com letras e caracteres especiais
- Informar data anterior a atual
- Informar data limite para agendamento de transferencia
- Informar data com periodo acima do permitido para agendamento de transferencia
- Informar data com dia invalido
- Informar data com mes invalido
- Informar data com ano invalido
- Informar data com dia invalido para o mês (exemplo: 31/02/2024)

- Realizar transferencia para o dia atual com variações de chaves PIX para o cliente destino
- Realizar transferencia para o dia atual de conta corrente para o cliente destino
- Realizar transferencia para o dia atual de conta poupança para o cliente destino
- Realizar transferencia agendada com variações de chaves PIX para o cliente destino
- Realizar transferencia agendada de conta corrente para o cliente destino
- Realizar transferencia agendada de conta poupança para o cliente destino
- Cancelar transferencia ao preencher todos os campos

2- 
•	Escreva a consulta SQL para listar o nome de todos os alunos
select a.nome from a.aluno, b.professor, c.disciplina
where a.coda = c.codd
and c.codd = b.codp
and b.nome = 'João'
and c.nome = 'Cálculo'

•	Escreva a consulta SQL para exibir a quantidade de alunos por disciplinas.
select nome, COUNT(1) from disciplina group by nome

•	Escreva a consulta SQL para listar as disciplinas que todos os professores lecionam.

select a.nome, b.nome from a.professor, b.disciplina
where c.codd = b.codp

•	Escreva a consulta SQL que exibe o total de professores

select count(distinct nome) from professor

•	Escreva a consulta SQL para listar todos os alunos que cursaram alguma disciplina do ano 2000 até 2020.

select a.nome from a.aluno, b.disciplina
where a.coda = c.codd
and a.ano >=2000
and a.ano <=2020