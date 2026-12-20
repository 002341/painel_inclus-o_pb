# Painel de Inclusão Escolar da Paraíba

## 1. Sobre o projeto

O Painel de Inclusão Escolar da Paraíba é um projeto desenvolvido no âmbito da disciplina Projeto Integrador, do curso de Ciência de Dados.

O objetivo é analisar as condições estruturais das escolas e a formação dos professores nos municípios paraibanos, considerando aspectos relacionados à inclusão de estudantes com Transtorno do Espectro Autista (TEA).

A análise utiliza dados do Censo Escolar da Educação Básica de 2025, disponibilizados pelo Instituto Nacional de Estudos e Pesquisas Educacionais Anísio Teixeira (INEP).

## 2. Objetivos

- Analisar indicadores de acessibilidade nas escolas dos municípios paraibanos.
- Observar indicadores relacionados à formação dos docentes em Educação Especial.
- Identificar a presença registrada de profissionais de apoio.
- Permitir a comparação entre municípios.
- Apresentar os indicadores por meio de gráficos e mapas interativos.

## 3. Tecnologias utilizadas

- Python
- Google Colab
- Pandas
- NumPy
- GeoPandas
- Plotly
- Folium
- Streamlit
- Scikit-learn
- Joblib

## 4. Estrutura do repositório

- `app.py`: código-fonte do painel interativo.
- `base_municipal.csv`: base de dados consolidada por município.
- `mapa_municipal_pb.geojson`: dados geográficos dos municípios paraibanos.
- `modelo_classificacao_2025.pkl`: arquivo do modelo de classificação treinado.
- `requirements.txt`: dependências necessárias para execução do projeto.
- `README.md`: documentação do projeto.

## 5. Modelo de classificação

Durante o desenvolvimento do projeto, foram testados três algoritmos de classificação:

- Regressão Logística;
- Árvore de Decisão;
- Random Forest.

O modelo selecionado foi a Regressão Logística.

A variável-alvo utilizada foi `PRESENCA_APOIO`, que representa o registro da presença de profissionais de apoio.

A divisão dos dados foi realizada em 80% para treinamento e 20% para teste, utilizando `random_state=42`.

### Resultados no conjunto de teste

- Acurácia: 66,67%.
- Precisão macro: 61,66%.
- Recall macro: 64,02%.
- F1-score macro: 61,84%.

O modelo foi salvo no arquivo `modelo_classificacao_2025.pkl`.

**Observação:** o modelo foi desenvolvido e avaliado separadamente. Sua integração ao painel Streamlit ainda não foi realizada.

## 6. Como executar o painel

Para executar o projeto localmente, siga as etapas:

1. Clone este repositório:

```bash
git clone https://github.com/002341/painel_inclus-o_pb.git
```

2. Entre na pasta do projeto:

```bash
cd painel_inclus-o_pb
```

3. Instale as dependências:

```bash
pip install -r requirements.txt
```

4. Execute o painel:

```bash
streamlit run app.py
```

## 7. Fontes dos dados

- INEP — Censo Escolar da Educação Básica 2025.
- IBGE — Malhas territoriais municipais.

## 8. Limitações da análise

Os indicadores utilizados representam aspectos gerais de acessibilidade e Educação Especial, não sendo exclusivamente específicos para estudantes com TEA.

A presença registrada de profissionais de apoio também não representa, isoladamente, a qualidade da inclusão escolar.

Os resultados devem ser interpretados considerando as limitações das informações disponíveis na base de dados.

## 9. Produto final

O projeto disponibiliza um painel interativo para exploração dos indicadores educacionais dos municípios paraibanos.

**Painel online:** https://painelinclus-opb-ad28pmzdgcvrkvfxxd47bj.streamlit.app/

**Repositório:** https://github.com/002341/painel_inclus-o_pb

---

Projeto Integrador — Ciência de Dados  
Análise baseada no Censo Escolar 2025.
