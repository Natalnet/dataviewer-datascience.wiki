Listagem com alguns desafios de extração de dados: 

## Filtrar uma lista de um aluno em uma turma específica
Antes de tudo, é preciso de duas bibliotecas, a sqlAlchemy e o pandas. 
Notando que algumas partes do sqlAlchemy não funcionava apenas utilizando o "Import", foi preciso utilizar o "from" para importar algo específico da biblioteca. 
Sendo assim, as importações necessárias foram as seguintes:
\
```
import sqlalchemy
from sqlalchemy import create_engine
from sqlalchemy import text
from sqlalchemy import bindparam
import pandas as pd
```
\
A biblioteca sqlalchemy precisa de uma engine para se conectar ao banco, essa engine é passada da seguinte forma: 
\
\
`engine = create_engine('mysql+pymysql://usuario_do_banco:senha@localhost:porta/nomeDoBanco')`
\
\
Depois, é recomendado criar uma variável para a conexão, que vai passar como atributo o conect
\
\
`con = engine.connect()`
\
\
A biblioteca sqlalchemy recomenda utilizar o "text" para passar as querys SQL, e é por ela que vamos fazer toda filtragem que precisamos do banco
```
query = text("SELECT * FROM Submission WHERE listQuestions_id = :id_list_question AND class_id = :id_class AND user_id = :id_aluno").bindparams(id_list_question = id_lista,id_class = id_classe,id_aluno = id_estudante)
```
\
Observação: o "bindparams" serve para puxar as variáveis, que vamos definir na função. 
\
Por fim, o código fica da seguinte maneira:

```
def ler_alunos(id_estudante,id_lista,id_classe):
    engine = create_engine('mysql+pymysql://usuario_do_banco:senha@localhost:porta/nomeDoBanco')
    con = engine.connect()
    query = text("SELECT * FROM Submission WHERE listQuestions_id = :id_list_question AND class_id = :id_class AND user_id = :id_aluno").bindparams(id_list_question = id_lista,id_class = id_classe,id_aluno = id_estudante)
    questoes = pd.read_sql(query,con)
    con.close
    return questoes

questoes = ler_alunos(id_aluno,id_list_question,id_class)
```

## Mostrar a quantidade de questões em uma lista de uma turma de LoP
Uma função que utilizei bastante para as análises é a nunique()
\
Ela é utilizada para contar valores específicos. 
\
Por exemplo, se utilizarmos `questoes.nunique()`, sendo questoes o dataframe, vamos ter como retorno o número de valores diferentes dentro de cada coluna. 
\
Então, definindo `df = questoes` e quisermos a quantidade de questoes, basta especificar a coluna, ficando desta maneira:
```
df.question_id.nunique()
```

## Considerando um estudante de uma turma em uma lista de exercício no LoP 
Observação: use a última submissão de cada questão. 

### Mostrar a quantidade total de submissões 
Semelhante a forma que encontramos a quantidade de questões, para as submissões será da mesma maneira. 
\
Como filtramos uma lista de um aluno de uma turma específica, basta pegar a quantidade de 'id' no dataframe, ficando assim: 
```
df.id.nunique()
```

### Mostrar existe pelo menos uma submissão 
Observação: 0 para Não e 1 para Sim 
??

### Mostrar a média de acertos de questões 
??

### Mostrar a quantidade de submissões totalmente erradas 
??

### Mostrar a quantidade de submissões parcialmente corretas 
??

### Mostrar a quantidade de submissões completamente corretas
??

### Mostrar o tempo total gasto nas submissões 
?? 

### Mostrar a média do tempo gasto nas submissões 
??

### Mostrar o desvio padrão do tempo gasto nas submissões 
??

### Mostrar o percentual de questões totalmente certas da lista 
??

 

