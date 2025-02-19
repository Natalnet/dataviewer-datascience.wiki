Listagem das metas e os progressos.  

# Metas 
* Desenvolver os seguintes módulos de análise de dados
  1. Gestão do tempo para uma turma 
  1. Acompanhamento geral de métricas da turma  
  1. Progresso do aprendizado da turma e dos estudantes 

## Funcionalidades 
### Acompanhamento 
* Visualizar as questões com maiores números de submissões 
* Visualizar as questões com as maiores taxas de erros (quantidade de submissões erradas pelo total) 
* Visualizar as proporções de erros, acertos e questões não resolvidas considerando o grau de dificuldade 
* Visualizar as proporções gerais de erros, acertos e questões não resolvidas das turmas de um professor no decorrer dos semestres (gráfico de barras com porcentagens) 

### Gestão de tempo para uma turma 
* Visualizar as questões que os estudantes demoram mais para resolver (tempo médio por submissão) 
* Visualizar os somatórios dos tempos de sessões em cada dia 
* Visualizar o tempo total de submissões em cada dia  

### Desempenho 
* Visualizar o progresso nas listas por unidade (em porcentagem de conclusão) para cada aluno e para a turma
* Visualizar, por unidade, a contagem de estudantes que fizeram mais 70% das listas, menos de 70% e não fizeram nenhuma exercício 

Ver design [link](https://www.figma.com/proto/Nh0mj4uAWkvT3nKMhU2Qz4/Dataviewer?node-id=979-4217&scaling=min-zoom&page-id=842%3A2&starting-point-node-id=975%3A2). 


# Metas 
* Pontuação de participação 
* Análise de desempenho de turmas 
* Análise de desempenho de estudantes 
* Análise de desempenho por Unidade 
* Predição de desistência do estudante 
* Acompanhamento da turma 
* Acompanhamento do estudante 
* Análise de questões 

## Pontuação de participação 
Atualiza a pontuação relativa à participação do estudante. A participação do estudante em cada Unidade está organizada em duas pontuações, a presença e realização de atividades. 

Exemplo de como organizar os dados: 
```
{ 
 matricula: "20220004111", 
 pres1: "1.0", 
 ativs1: "1.0", 
 pres2: "nan", 
 ativs2: "nan", 
 pres3: "nan", 
 ativs3: "nan"
 codigoTurma: "lop2023_1t02",
}
```

## Análise de desempenho de turmas  
Esta seção apresenta as principais métricas para compreensão do desempenho da turma. Em resumo, as principais métricas estão listadas abaixo: 
* Progresso nas listas de exercícios 
* Progresso por assunto 
* Progresso por dificuldade 

### Progresso nas listas de exercícios 
O progresso é calculado analisando a proporção de questões resolvidas por cada aluno em uma determinada lista. Neste sentido, o progresso da turma em uma lista de exercício vai mostrar quantos alunos fizeram totalmente a lista, quantos fizeram parcialmente e quantos não fizeram nada. 

Planejamento: 
* Criação do script de extração de dados de uma turma 
  * Link para versão madura do código
* Visualização dos dados no Dashboard de validação 
  * Link para página de visualização: 
* Implementação no DataViewer
  * [Link](https://github.com/Natalnet/dataviewer-beta/issues/14) para a _Issue_ do DataViewer: 

## Análise de desempenho por Unidade 
Visualizar, por unidade, a contagem de estudantes que fizeram mais 70% das listas, menos de 70% e não fizeram nenhum exercício 

## Análise de desempenho de estudantes 
As métricas de desempenho estão relacionadas aos exercícios de programação. As principais métricas estão relacionadas ao progresso nos exercícios em relação às listas de exercícios, em relação ao assunto e em relação à dificuldade de cada exercício. 
 
Visualizar o progresso nas listas por unidade (em porcentagem de conclusão) para cada aluno.  

## Acompanhamento da turma 
Esta seção apresenta métricas para acompanhar as tentativas de realização das atividades pela turma no decorrer do tempo. Este acompanhamento pode ser realizado através das submissões diárias nos exercícios das listas.  
* Submissões diárias 
* Tempo total das submissões diárias 
  * Visualizar o tempo total gasto pela turma em todas as submissões em cada dia. Somar o tempo total gasto em cada submissão dos alunos de uma turma   

## Predição de desistência do estudante 
Predição tendência do estudante desistir da disciplina.

A primeira abordagem para predição de desistência da disciplina de LoP foi realizada com métricas relacionadas a cada lista de exercício de Lógica de Programação. Entre as métricas escolhidas estão: quantidade de submissões, quantidade de questões resolvidas, acertos, média de submissões nas questões, submissões totalmente erradas, parcialmente erradas, totalmente certas, tempo gasto nas submissões, média do tempo gasto, percentual de questões certas, soma de caracteres digitados nas submissões, média de caracteres, e tem alguma submissão na lista. Destas métricas, após processo de seleção de características, as melhores métricas encontradas foram: 
* Quantidade de submissões, 
* Quantidade de acertos (submissões), 
* Média se submissões por questões,  
* Submissões totalmente certas, 
* Percentual de questões corretas,
* Tem submissão na lista. 

Processo de extração: 
* Link para Script de extração do banco de dados do LoP

Treinamento dos modelos de Predição 
* [Link para para os testes realizados em novembro de 2024](https://github.com/CauaMedeiros/AlgoritmoPredicao).

Implementação da API 
* Link para o repositório de código da API 
* Link para API de teste 
* Link para API de produção 

Treinamento do modelo de clusterização com os atributos mais relevantes 
* Link para o código 

## Análise das questões 

Esta seção apresenta as métricas em relação às questões das listas de exercício. A principais métricas são: 
* Quantidade de submissão em cada questão

### Quantidade de submissão em cada questão 
* Criar o script de extração. 
* Gerar a visualização. 
* Enviar para o banco de dados do DataViewer. 
* Criar o código visualização no frontend do Sistema DataViewer. 

### Listagem das questões mais difíceis 
* Definir uma métrica para quantificar a dificuldade de uma questão. Sugestão, subtrair do total de submissões as submissões corretas e o resultado dividir pelo total de submissões da questão.  
* Criar o script de extração. 
* Gerar a visualização. 
* Enviar para o banco de dados do DataViewer. 
* Criar o código visualização no frontend do Sistema DataViewer. 

### Visualização de submissões por data e questões 
Analisar a distribuição de submissões diária por questões 
* Criar o script de extração. 
* Gerar a visualização. 
* Enviar para o banco de dados do DataViewer. 
* Criar o código visualização no frontend do Sistema DataViewer. 

### Visualização do tempo gasto
Visualizar as questões que os estudantes demoram mais para resolver (tempo médio por submissão) 

# Próximos passos 
* Estudo de sistemas de recomendação de conteúdo educacional 
* Análise de desempenho do curso. Escolher métricas em relação às disciplinas com foco em informações relevantes para o coordenador. 