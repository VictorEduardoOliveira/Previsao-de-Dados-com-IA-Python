# 🤖 Previsão de Dados com IA em Python

Projeto de ciência de dados que usa **Machine Learning** para prever o score de crédito de clientes (Bom, Ok ou Ruim) a partir de suas informações cadastrais e financeiras.

## 📋 Sobre o projeto

A ideia central é treinar um modelo de IA capaz de classificar automaticamente novos clientes de acordo com o risco de crédito, com base no histórico de clientes já classificados. O fluxo geral do notebook é:

1. **Importar e explorar** a base de dados histórica (`clientes.csv`);
2. **Tratar os dados**, transformando colunas de texto em valores numéricos (`LabelEncoder`), já que os modelos de IA não entendem texto diretamente;
3. **Separar** a base em dados de treino e teste;
4. **Treinar modelos de Machine Learning** (como Random Forest e KNN) para aprender os padrões que definem um bom ou mau pagador;
5. **Avaliar a acurácia** dos modelos e escolher o melhor;
6. **Aplicar o modelo escolhido** em uma base de clientes novos (`novos_clientes.csv`), prevendo o score de crédito de cada um.

## 🛠️ Tecnologias utilizadas

- [Python 3](https://www.python.org/)
- [Jupyter Notebook](https://jupyter.org/)
- [Pandas](https://pandas.pydata.org/) — leitura e tratamento dos dados
- [Scikit-learn](https://scikit-learn.org/) — pré-processamento (`LabelEncoder`) e algoritmos de Machine Learning (`RandomForestClassifier`, `KNeighborsClassifier`)

## 📁 Estrutura do projeto

```
Previsao-de-Dados-com-IA-Python/
├── inicial.ipynb          # Notebook com todo o desenvolvimento do projeto
├── clientes.csv           # Base histórica de clientes (usada para treinar o modelo)
├── novos_clientes.csv     # Base de clientes novos (usada para prever o score)
└── README.md
```

## ⚙️ Como executar

### Pré-requisitos

- Python 3 instalado
- Jupyter Notebook ou uma IDE compatível (VS Code, Google Colab, etc.)

### Instalação das dependências

```bash
pip install pandas scikit-learn jupyter
```

### Execução

1. Clone o repositório:
   ```bash
   git clone https://github.com/VictorEduardoOliveira/Previsao-de-Dados-com-IA-Python.git
   cd Previsao-de-Dados-com-IA-Python
   ```
2. Abra o notebook:
   ```bash
   jupyter notebook inicial.ipynb
   ```
3. Execute as células em ordem, do início ao fim.

> ⚠️ **Atenção:** o arquivo `clientes.csv` é uma base de dados grande, então o carregamento inicial pode levar alguns segundos.

## 📊 Resultado esperado

Ao final da execução, o notebook aplica o modelo treinado sobre `novos_clientes.csv` e retorna a previsão do **score de crédito** (Bom, Ok ou Ruim) para cada cliente novo, permitindo à empresa decidir com mais segurança sobre concessão de crédito, limites e condições de pagamento.

## 👤 Autor

Desenvolvido por [Victor Eduardo Oliveira](https://github.com/VictorEduardoOliveira).

## 📄 Licença

Este projeto está disponível livremente para fins de estudo.
