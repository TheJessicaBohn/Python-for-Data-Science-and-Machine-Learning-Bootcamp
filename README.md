# Python-for-Data-Science-and-Machine-Learning-Bootcamp

## Ferramentas:
As ferrementas utilizadas serão utilizadas dentro o VSCode, por meio de extenções:
- Python(Microsoft);
- Jupyter(Microsoft), já vem com o Kernel a ser utilizado;

### Anaconda:
- É uma distribuição completa do Python focada em ciência de dados. 
- Além de instalar o Python, ela já traz pré-instaladas as principais bibliotecas (como NumPy, Pandas, Matplotlib, Scikit-Learn);
- Inclui o Conda, um gerenciador de pacotes e ambientes virtuais (parecido com o que o NuGet + SDKs fazem no ecossistema .NET).
- Pode-se fazer o Dowload [aqui](https://www.anaconda.com/download);

### Jupyter (Notebook ou JupyterLab):
- É o ambiente interativo onde você escreve e executa o código. Diferente de uma IDE tradicional (como o VS Code ou Visual Studio) em que você roda um programa inteiro de uma vez, o Jupyter divide o código em células. 
- Você executa um bloco por vez, vê o resultado (tabelas, gráficos, saídas) logo abaixo da célula e pode misturar código com anotações em Markdown — ideal para explorar dados passo a passo.

## Comandos:
- Para utilizar alguns comandos Python deve-se utilizar ```Ctrl + Shift + P```:
    - **Criar novo arquivo Python:** ```New Jupyter Notebook```;
    - **Criar nova celula:** ```Alt + Enter```;
    - **Confirmar que o ipykernel está no .venv-1:** ```uv pip list | Select-String ipykernel```;
    - **Registrar o .venv-1 como kernel do Jupyter:** ```python -m ipykernel install --user --name venv-1 --display-name "Python (.venv-1)"```;
    - **Instalar biblioteca NumPy:** ```uv pip install numpy```;
    - **Apagar última celula:** ```x```;

## Organizando ambiente de desenvolvimento no VSCode sem baixar nada externamente:
- A primeira vez que você rodar vai aparecer essa mensagem:
- ![alt text](image.png)
- Então você pode clicar em instalar, mas se não der certo vai aparecer essa mensagem de erro:
- ![alt text](image-1.png)
- Clique em **Create a Python Environment**
- ![alt text](image-2.png)
- E clique na opção recomendada!
- ![alt text](image-3.png)
- Pronto agora tudo funciona corretamente!

## Ambientes Virtuais:
- É possível ter multiplas versões de Python em uma maquina;
- Como por exemplo Py 2.7 e outra 3.5;
- Existe uma biblioteca **Virtualenv** para distribuições normais em Python;
- Pode ser criado com [Anaconda](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html)