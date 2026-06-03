# Pipeline de ETL - Análise de Subscrições Xbox Game Pass 🎮

Este projeto foi desenvolvido como parte do plano de estudos em Engenharia de Dados na plataforma DIO. O objetivo principal foi construir um pipeline de **ETL (Extração, Transformação e Carregamento)** totalmente automatizado em Python para processar, limpar e enriquecer dados reais de vendas de subscrições do ecossistema Xbox.

## 🛠️ Como Funciona o Pipeline de ETL?

O guião desenvolvido em Python (`pipeline_xbox.py`) executa automaticamente as três etapas fundamentais da Engenharia de Dados:

1. **Extração (Extract):** - O sistema faz uma busca inteligente nas pastas locais para encontrar de forma dinâmica o ficheiro de dados original (`Bases.csv`).
   - Carrega e faz a leitura estruturada de mais de 290 registos de subscritores.

2. **Transformação (Transform):**
   - **Limpeza de Cabeçalhos:** Remove quebras de linha ocultas (`\n`) e espaços desnecessários nas colunas do ficheiro.
   - **Padronização:** Formata os nomes dos clientes para que comecem sempre com letras maiúsculas.
   - **Regra de Negócio (Segmentação):** Cria uma nova métrica chamada `Perfil_Receita`, categorizando automaticamente os clientes com base no valor gasto (*Premium*, *Intermediário* ou *Essencial*).
   - **Métrica de Engajamento:** Analisa de forma lógica o comportamento dos utilizadores para identificar quem consome serviços adicionais de Add-ons (como EA Play e Minecraft Season Pass).

3. **Carregamento (Load):**
   - Exporta e guarda uma base de dados perfeitamente limpa e tratada num novo ficheiro chamado `Bases_Processadas_Xbox.csv`.
   - Este ficheiro final está estruturado e otimizado para alimentar diretamente Dashboards analíticos no Excel ou Power BI.

## 🚀 Tecnologias Utilizadas

- **SO:** Linux Ubuntu 24.04 LTS
- **Linguagem:** Python 3 (com ambiente virtual `.venv`)
- **Bibliotecas:** Pandas (Tratamento de Dados) e OS (Manipulação de Pastas do Sistema)
- **Controlo de Versão:** Git & GitHub

## 📂 Estrutura do Projeto

```text
├── dio.projeto/                   # Pasta raiz do projeto
│   ├── .gitignore                 # Proteção para não enviar a pasta .venv
│   ├── Bases_Processadas_Xbox.csv # Ficheiro final tratado pelo Python
│   ├── README.md                  # Documentação do repositório
│   └── xbox_bases/                # Subpasta com os ficheiros de desenvolvimento
│       ├── pipeline_xbox.py       # Guião principal do Pipeline de ETL
│       └── Bases.csv              # Base de dados original (vendas)
