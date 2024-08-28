# TCCs e Dissertações 

* [Avaliação Antecipada do Risco de Desistência em Disciplinas de Programação da ECT/UFRN: uma abordagem de aprendizado de máquina supervisionado e não supervisionado](https://repositorio.ufrn.br/handle/123456789/59094) 
* [DATAVIEWER: Ferramenta de Análise de Dados e os seus Impactos na Educação 4.0](https://drive.google.com/file/d/100Iw9kBtFx9xUHAqQ_LoQbSEVNAvu1oQ/view?usp=sharing) 

# Recursos para iniciantes em Python 

Livros:
* Ensine Seus Filhos a Programar: Um Guia Amigável aos Pais Para a Programação Python
  * Interessante para quem está começando do zero a programar e disponível na biblioteca da UFRN. 
* Curso Intensivo de Python: Uma introdução prática e baseada em projetos à programação 
  * Mais apropriado para que já tem um pouco de experiência em programação.  

Cursos: 
* [Curso Python, do Canal do YouTube Curso em Vídeo](https://www.youtube.com/playlist?list=PLHz_AreHm4dksnH2jVTIVNviIMBVYyFnH)
  * [Tipos de variáveis e comandos básicos](https://www.youtube.com/watch?v=S9uPNppGsGo&list=PLHz_AreHm4dlKP6QQCekuIPky1CiwmdI6)
  * [Estruturas de controle](https://www.youtube.com/watch?v=nJkVHusJp6E&list=PLHz_AreHm4dk_nZHmxxf_J0WRAqy5Czye) 
  * [Estruturas compostas](https://www.youtube.com/watch?v=0LB3FSfjvao&list=PLHz_AreHm4dksnH2jVTIVNviIMBVYyFnH)

# Ambientes Virtuais em Python 

Um ambiente virtual em Python é uma ferramenta que permite criar e manter ambientes Python isolados para diferentes projetos. Isso significa que você pode ter diferentes versões de pacotes e dependências instaladas em cada ambiente virtual, evitando, conflitos entre projetos.

A criação e ativação de um ambiente virtual no Python são feitas utilizando a biblioteca `venv`, que já é parte da biblioteca padrão do Python 3.

Para criar um ambiente virtual em Python, você pode seguir os passos abaixo:
```bash
python -m venv myenv
``` 

Após criar o ambiente virtual, será necessária a sua ativação para seu uso. Isso é feito da seguinte maneira:

No Windows: 
```bash
myenv\Scripts\activate
```

No linux: 
```bash
source myenv/bin/activate
```

Para sair do ambiente virtual, basta digitar o comando `deactivate` no prompt de comando ou no terminal, dependendo do sistema operacional.

Isso encerra o ambiente virtual e restaura o ambiente Python global do sistema operacional. Ambientes virtuais são úteis para isolar dependências de projetos individuais, facilitando o gerenciamento de pacotes e evitando conflitos entre diferentes projetos Python.

# Abrir dumps do banco de dados

**1° Passo:** Vamos baixar o MySql workbench
* [Link para download MySql Workbench no windows](https://dev.mysql.com/downloads/installer/)


É imporante ressaltar que na hora de clicar no download, temos que baixar a versão maior, que não seja a web; 

**2° Passo:** Depois de realizar o download do instalador, vamos começar a instalação;


**3° Passo:** Na instalação vamos baixar a versão "Full" pois já vai baixar tudo o que é necessário para realizar as operações do MySql, depois disso apertar em "Next";


**4° Passo:** Pode ser deixado tudo no padrão que aparece e continuar apertando em "next" até chegar na configuração de senha de acesso, nessa parte você vai configurar a senha do usuário administrador do banco. (_É recomendado pelo Workbench que seja inserida uma senha forte, mas não é necessário por ser algo apenas em sua máquina e acessos locais, se fosse outro caso seria importante inserir uma senha de fato forte._)


**5° Passo:** Depois do 4° passo podemos seguir clicando em "next", aguardando as instalações e finalizando; 


**6° Passo:** Depois de instalado o workbench, vamos abrir ele, clicar no usuário que criamos e digitar a senha;


**7° Passo:** Agora vamos fazer o import do banco, pelo seguinte caminho: No canto esquerdo temos a aba "Administration", nessa aba tem a funcionalidade de Data Import/Restore, vamos clicar nele;


**8° Passo:** Depois de ser encaminhado para a página de imports, vamos clicar na funcionalidade "Import from self-Contained File";


**9° Passo:** Depois disso indicamos o local onde está o Dump do Banco de dados e Também criamos o schema em que vai ficar o banco, nesse caso costumo colocar o nome do banco mesmo, como "lop2teste"; (As vezes não precisa criar o schema, mas é meio inconstante e dar erro quando não cria)


**10° Passo:** Feito esses passos clicamos em "Start Import (_Essa operação pode demorar alguns minutos dependendo do tamanho do banco_).


**Observação:** As vezes o WorkBench não atualiza os bancos, então é necessário clicar no botão de atualizar que fica em cima dos schemas na aba de schemas.


# Outros materiais de apoio
## Material em Slides e Código
* [Curso de Data Science ofertado pelo professor Ivanovitch - UFRN](https://github.com/ivanovitchm/datascience2020.6) 
* [Curso de Machine Learning ofertado pelo professor Ivanovitch - UFRN](https://github.com/ivanovitchm/ppgeecmachinelearning2020.2) 

## Material em Vídeo
### Machine learning 
* [Curso de Deep Learning ofertado pelo professor Ivanovitch - UFRN](https://github.com/ivanovitchm/imd1122) 
* [Curso de Machine Learning ofertado pelo professor Dalcimar Casanova - UTFPR](https://www.youtube.com/playlist?list=PL9At2PVRU0Zoa4_aFhnFDWFLyogcM1xpd) 
* [Curso de Deep Learning ofertado pelo professor Dalcimar Casanova - UTFPR](https://www.youtube.com/playlist?list=PL9At2PVRU0ZqVArhU9QMyI3jSe113_m2-) 
* [Curso de Deep Learning ofertado pelo professor Lucas Pereira - UFG](https://www.youtube.com/playlist?list=PL95sSdJCNga2vUe_WUFwCOsrPmJnhCCv9) 
* [Introduction to Deep Learning - MIT](https://www.youtube.com/playlist?list=PLtBw6njQRU-rwp5__7C0oIVt26ZgjG9NI) 

### NLP
* [Curso de NLP ofertado pela professora Nádia - UFG](https://www.youtube.com/playlist?list=PL95sSdJCNga1gFpzogEjtR_aODts_kTde) 



# Referências 

* [VanderPlas, Jake. Python data science handbook: Essential tools for working with data. " O'Reilly Media, Inc.", 2016.](https://jakevdp.github.io/PythonDataScienceHandbook/) 
* Andreas C. Müller, Sarah Guido. Introduction to Machine Learning with Python: A Guide for Data Scientists.  " O'Reilly Media, Inc.", 2016. 



