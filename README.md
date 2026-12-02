Análise de Voos — Aeroporto Internacional Rei Khalid (RUH)
Trabalho Avaliativo (AV3) da disciplina Análises de Negócios com Uso de Big Data.

Integrante: Fernanda de Almeida Pita

Objetivo: Analisar como o volume de voos no Aeroporto Internacional Rei Khalid (RUH / OERK) se distribui entre terminais, companhias aéreas e horários do dia, além de diagnosticar e tratar os problemas de qualidade presentes na base de dados.

Fonte dos Dados

Dataset: King Khalid International Airport Flights Dataset
Link direto: https://www.kaggle.com/datasets/mohammedalsubaie/king-khalid-international-airport-flights-dataset
Identificação no Kaggle: mohammedalsubaie/king-khalid-international-airport-flights-dataset
Data de acesso: 26/11/2026
Arquivo utilizado: flights_RUH.parquet (153.308 linhas e 23 colunas originais; 148.431 linhas válidas processadas após limpeza).

Estrutura do Repositório


    ├── README.md
    ├── requirements.txt
    ├── analise_voos_RUH.ipynb
    └── resultados/
        ├── tabela_01_terminais.csv
        ├── tabela_02_top10_companhias.csv
        ├── tabela_03_top_rotas.csv
        ├── tabela_04_estatisticas_diarias.csv
        ├── fig_01_terminais_escopo.png
        ├── fig_02_top10_companhias.png
        ├── fig_03_top10_rotas.png
        ├── fig_04_perfil_horario.png
        └── fig_05_heatmap_terminal_turno.png


Ambiente e Dependências

Linguagem: Python 3.10+
Bibliotecas: kagglehub, pandas, numpy, matplotlib, seaborn
Para instalar as dependências localmente:
pip install -r requirements.txt


Ordem de Execução

Abra o arquivo analise_voos_RUH_simplificado.ipynb no Google Colab ou Jupyter Notebook.

Execute todas as células na sequência (Seções 1 a 7):

Seção 2: Baixa a base automaticamente via kagglehub e carrega o .parquet.

Seção 3: Verifica valores nulos, duplicadas e consistência das categorias.

Seção 4: Remove colunas com excesso de nulos (>70%), filtra registros incompletos e cria colunas de data, hora e turno.

Seção 5: Avalia a necessidade de normalização e calcula proporções percentuais.

Seção 6: Gera as tabelas estatísticas e os gráficos na pasta resultados/.
