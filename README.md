# MVP — Análise de Dados e Boas Práticas (PUC-Rio)

Análise exploratória e pré-processamento da base **Heart Failure Prediction** para entender quais medidas clínicas de rotina estão associadas ao diagnóstico de doença cardíaca e preparar os dados para uma classificação futura.

## Perguntas
- **H1:** a proporção de doença cardíaca é maior entre pacientes com dor no peito assintomática e com angina induzida por exercício?
- **H2:** pacientes com doença cardíaca atingem frequência cardíaca máxima menor e maior depressão do segmento ST?
- **H3:** os registros com colesterol igual a 0 se distribuem de forma semelhante entre pacientes com e sem doença?

## Estrutura
```
├── MVP_Insuficiencia_Cardiaca.ipynb   # relatório completo (código, figuras, decisões e conclusões)
├── data/
│   └── heart.csv                      # cópia fiel do arquivo do Kaggle (918 linhas, 12 colunas)
└── README.md
```

## Como executar
1. Abra o notebook no Google Colab (link na seção abaixo) ou em um Jupyter local.
2. Execute todas as células na ordem (*Ambiente de execução → Executar tudo*).

Os dados são lidos direto deste repositório pela URL raw, sem login nem credenciais. No Colab não é preciso instalar nada.

**Dependências:** Python 3.10+, pandas, numpy, matplotlib, seaborn e scikit-learn ≥ 1.2. As versões usadas são impressas na seção 3 do notebook. A semente aleatória é fixa (`SEMENTE = 42`).

## Etapas do trabalho
1. Problema, hipóteses e dicionário de dados
2. Diagnóstico de qualidade: tipos, ausências disfarçadas de zero, duplicidades e extremos
3. Estatísticas descritivas e 6 figuras ligadas às hipóteses
4. Divisão treino/teste estratificada **antes** de aprender qualquer parâmetro (prevenção de vazamento)
5. Decisões documentadas:
   - **D1:** colesterol = 0 como ausência, com comparação entre excluir e imputar pela mediana mais uma indicadora
   - **D2:** pressão arterial = 0 imputada pela mediana do treino
   - **D3:** manutenção justificada dos valores extremos plausíveis
   - **D4:** one-hot e padronização em um pipeline ajustado só no treino
6. Verificações antes e depois, conclusões e checklist

## Principais achados
[[BRENO: escrever 3 a 4 frases curtas com os achados de H1, H2 e H3, iguais aos da conclusão do notebook]]

## Fonte dos dados
fedesoriano (2021). *Heart Failure Prediction Dataset*. Kaggle. https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction. Licença: Open Database (ODbL), conteúdo © autores originais. A base combina cinco estudos do UCI Machine Learning Repository (Cleveland, Hungarian, Switzerland, Long Beach VA e Statlog).

## Links
- Google Colab: https://colab.research.google.com/github/brenoaxrmello/mvp-insuficiencia-cardiaca/blob/main/MVP_Insuficiencia_Cardiaca.ipynb
- Autor: [[BRENO: nome]]
