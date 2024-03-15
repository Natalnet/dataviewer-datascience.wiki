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



