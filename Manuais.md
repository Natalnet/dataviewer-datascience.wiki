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





