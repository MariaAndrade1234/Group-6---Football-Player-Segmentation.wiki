## 📁 Estrutura de Diretórios

```plaintext
football-dataset/
├── data/
│   ├── images/                  # Imagens originais do dataset
│   └── masks/                   # Máscaras pixel a pixel para segmentação
├── annotations/
│   ├── metadata.csv             # Metadados das imagens (nome, dimensões, classes, etc.)
│   └── class_distribution.json  # Distribuição das classes por imagem
├── notebooks/
│   ├── validate_dataset.ipynb   # Validação da integridade e qualidade do dataset
│   ├── training_baselines.ipynb # Execução de modelos da literatura
│   └── custom_models.ipynb      # Testes com modelos e métodos próprios
├── results/
│   ├── metrics/                 # Métricas quantitativas (mIoU, accuracy, etc.)
│   └── visualizations/          # Imagens e gráficos de resultados
├── reports/
│   └── slides/                  # Apresentações das etapas e resultados
├── scripts/
│   ├── check_integrity.py       # Script para verificar integridade, duplicatas, etc.
│   ├── train_model.py           # Script de treinamento de modelos
│   └── evaluate_model.py        # Script de avaliação de modelos treinados
├── README.md                    # Descrição geral do projeto
└── LICENSE                      # Licença do projeto

