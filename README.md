# Visão Computacional — Exercícios-Programa (EPs)

Repositório dedicado aos Exercícios-Programa da disciplina de **Visão Computacional**.

### Integrantes do Grupo
- **Integrante 1:** *[Preencher Nome Completo e RA/NUSP]*
- **Integrante 2:** *[Preencher Nome Completo e RA/NUSP]*
- **Integrante 3:** *[Preencher Nome Completo e RA/NUSP]*

---

## Estrutura do Repositório

```text
visao-computacional/
├── EP1/
│   ├── dados/
│   │   ├── caneca/
│   │   ├── chave/
│   │   ├── escova_de_dente/
│   │   ├── relogio/
│   │   └── tenis/
│   ├── metadados/
│   │   └── metadados.csv
│   └── EP1_dataset.ipynb
├── .gitignore
└── README.md
```

---

## EP1 — Base de Imagens de Objetos Domésticos

Criação, organização e análise exploratória de um dataset original de objetos domésticos fotografados em diferentes superfícies de fundo e condições de iluminação.

### Características da Base
- **Número de classes:** 5 (`caneca`, `chave`, `escova_de_dente`, `relogio`, `tenis`)
- **Objetos e fundos por classe:** 3 objetos distintos por classe, cada um em um fundo distinto (3 variações de fundo por classe)
- **Condições de iluminação (4 combinações):**
  - `dentro_dia`: Dentro de casa — Dia
  - `dentro_noite`: Dentro de casa — Noite
  - `fora_dia`: Fora de casa — Dia
  - `fora_noite`: Fora de casa — Noite
- **Repetições:** 1 repetição por condição (`rep1`)
- **Total de imagens:** 60 imagens originais (12 por classe, ~187,42 MB em resoluções nativas)

### Padrão de Nomenclatura e Metadados
Os metadados são representados de forma dupla:
1. **No nome padronizado de cada arquivo `.jpg`:**
   ```text
   <classe>_obj<X>_fundo<Y>_<ambiente>_<periodo>_rep<Z>.jpg
   ```
   Exemplo: `chave_obj1_fundoTapete_dentro_dia_rep1.jpg`
2. **Na tabela estruturada [`EP1/metadados/metadados.csv`](EP1/metadados/metadados.csv):** contendo caminho relativo, nome do arquivo, classe, objeto, código e descrição do fundo, ambiente, período, iluminação, repetição, largura, altura e tamanho em bytes.

### Tabela Sumária por Classe

| Classe | Objetos | Fundos | Iluminações | Repetições | Total |
| :--- | :---: | :--- | :--- | :---: | :---: |
| **Caneca** | 3 | Tapete bege, Piso cerâmico cinza, Tecido claro | Dentro/Fora × Dia/Noite (4) | 1 | 12 |
| **Chave** | 3 | Tapete bege, Piso cerâmico cinza, Tecido claro | Dentro/Fora × Dia/Noite (4) | 1 | 12 |
| **Escova de dente** | 3 | Tapete bege, Piso cerâmico cinza, Concreto rústico | Dentro/Fora × Dia/Noite (4) | 1 | 12 |
| **Relógio** | 3 | Tapete bege, Piso cerâmico cinza, Toalha colorida | Dentro/Fora × Dia/Noite (4) | 1 | 12 |
| **Tênis** | 3 | Tapete bege, Piso cerâmico cinza, Piso cimentado | Dentro/Fora × Dia/Noite (4) | 1 | 12 |

### Como Executar o Jupyter Notebook
1. Instale as dependências básicas do Python (3.9+):
   ```bash
   pip install numpy pandas matplotlib pillow jupyter
   ```
2. Abra e execute o notebook [`EP1/EP1_dataset.ipynb`](EP1/EP1_dataset.ipynb):
   ```bash
   jupyter notebook EP1/EP1_dataset.ipynb
   ```
   *(O notebook já possui todas as tabelas e visualizações `MNIST-like` salvas em suas células de saída).*
