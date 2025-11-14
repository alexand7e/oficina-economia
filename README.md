# 🏛️ Oficina Economia - Análise de Dados Econômicos do Brasil

## 📋 Descrição

Plataforma completa de análise de dados econômicos brasileiros, integrando APIs do **Banco Central** e **IBGE** para gerar insights e relatórios automatizados. O projeto oferece análises abrangentes de indicadores econômicos, visualizações interativas e relatórios em HTML.

## 🏗️ Estrutura do Projeto

```
oficina-economia/
├── 📁 data/                    # Dados do projeto
│   ├── raw/                    # Dados brutos das APIs
│   ├── processed/              # Dados processados
│   └── exports/                # Dados exportados (CSV, JSON)
├── 📁 docs/                    # Documentação
│   ├── artigo ibge.pdf         # Documentação técnica
│   └── docs.txt                # Notas e especificações
├── 📁 src/                     # Código fonte
│   ├── analytics/              # Scripts de análise
│   │   ├── ibge_analytics.py           # Análise IBGE
│   │   ├── ibge_analytics_final.py     # Versão otimizada IBGE
│   │   ├── market_expectations_analytics.py  # Expectativas de mercado
│   │   ├── payment_methods_analytics.py      # Métodos de pagamento
│   │   └── pix_analytics.py            # Análise PIX
│   ├── api/                    # Integrações com APIs
│   ├── utils/                  # Utilitários e classes auxiliares
│   │   └── utils_bcb.py        # Utilitários Banco Central
│   └── web/                    # Interface web
│       ├── app.py              # Aplicação Streamlit
│       └── style.css           # Estilos CSS
├── 📁 notebooks/               # Jupyter notebooks para análise exploratória
├── 📁 tests/                   # Testes automatizados
├── 📁 reports/                 # Relatórios gerados
├── 📁 logs/                    # Arquivos de log
├── .gitignore                  # Arquivos ignorados pelo Git
├── requirements.txt            # Dependências Python
└── README.md                   # Este arquivo
```

## 🚀 Funcionalidades

### ✨ Análises Disponíveis
- **Indicadores IBGE**: PIB, IPCA, População, Produção Industrial
- **Dados Banco Central**: Expectativas de mercado, métodos de pagamento, PIX
- **Visualizações Interativas**: Gráficos, mapas e dashboards
- **Relatórios Automatizados**: HTML com análises completas
- **Exportação de Dados**: CSV, JSON para análises externas

### 📊 Principais Módulos

1. **📈 Analytics IBGE** (`src/analytics/ibge_analytics.py`)
   - Coleta dados de agregados IBGE
   - Processa séries temporais
   - Gera análises estatísticas
   - Cria visualizações automáticas

2. **🏦 Analytics Banco Central** (`src/analytics/`)
   - Expectativas de mercado
   - Análise de métodos de pagamento
   - Estatísticas PIX
   - Indicadores financeiros

3. **🌐 Interface Web** (`src/web/app.py`)
   - Dashboard interativo Streamlit
   - Filtros dinâmicos
   - Visualizações em tempo real
   - Layout responsivo

## 🛠️ Instalação e Configuração

### Pré-requisitos
- Python 3.8 ou superior
- pip (gerenciador de pacotes Python)
- Conexão com internet (para APIs)

### Instalação

1. **Clone o repositório**
   ```bash
   git clone <url-do-repositorio>
   cd oficina-economia
   ```

2. **Crie um ambiente virtual (recomendado)**
   ```bash
   python -m venv venv
   
   # Windows
   venv\\Scripts\\activate
   
   # Linux/Mac
   source venv/bin/activate
   ```

3. **Instale as dependências**
   ```bash
   pip install -r requirements.txt
   ```

## 🚀 Como Usar

### 1. Interface Web (Streamlit)
```bash
# Execute a aplicação web
streamlit run src/web/app.py
```
Acesse: `http://localhost:8501`

### 2. Análises IBGE
```bash
# Execute análise completa IBGE
python src/analytics/ibge_analytics.py
```

### 3. Análises Banco Central
```bash
# Análise PIX
python src/analytics/pix_analytics.py

# Expectativas de mercado
python src/analytics/market_expectations_analytics.py

# Métodos de pagamento
python src/analytics/payment_methods_analytics.py
```

### 4. Usando como Módulo Python
```python
from src.analytics.ibge_analytics import IBGEAnalytics
from src.utils.utils_bcb import APIClient, DataProcessor

# Inicializar análise IBGE
ibge = IBGEAnalytics()
dados = ibge.fetch_aggregate_data(1612, "2020|2021|2022|2023")

# Cliente API Banco Central
client = APIClient()
processor = DataProcessor()
```

## 📋 Dependências Principais

- **streamlit**: Interface web interativa
- **pandas**: Manipulação de dados
- **plotly**: Visualizações interativas
- **requests**: Requisições HTTP para APIs
- **numpy**: Computação numérica
- **matplotlib/seaborn**: Visualizações estáticas

## 🔧 Configuração

### APIs Utilizadas
- **IBGE**: `https://servicodados.ibge.gov.br/api/v3/agregados/`
- **Banco Central**: `https://olinda.bcb.gov.br/olinda/servico/`

### Estrutura de Logs
Os logs são salvos em `logs/` com diferentes níveis:
- `INFO`: Operações normais
- `WARNING`: Avisos e problemas menores
- `ERROR`: Erros que impedem execução

### Dados Exportados
- **CSV**: `data/exports/` - Dados processados
- **HTML**: `reports/` - Relatórios completos
- **Logs**: `logs/` - Registros de execução

## 🤝 Contribuição

1. Faça um fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📝 Convenções do Projeto

### Nomenclatura
- **Arquivos**: snake_case (ex: `ibge_analytics.py`)
- **Classes**: PascalCase (ex: `IBGEAnalytics`)
- **Funções**: snake_case (ex: `fetch_data`)
- **Constantes**: UPPER_CASE (ex: `API_BASE_URL`)

### Estrutura de Código
- Imports organizados (stdlib, third-party, local)
- Docstrings em português para funções principais
- Type hints quando apropriado
- Tratamento de erros com logging

## 📊 Exemplos de Uso

### Análise Rápida IBGE
```python
from src.analytics.ibge_analytics_final import IBGEAnalytics

# Inicializar
analytics = IBGEAnalytics()

# Buscar dados PIB
dados_pib = analytics.fetch_aggregate_data(1612, "2020|2021|2022|2023")

# Processar e analisar
df = analytics.process_ibge_data(dados_pib)
analytics.generate_report(df, "Análise PIB")
```

### Dashboard Personalizado
```python
import streamlit as st
from src.utils.utils_bcb import DataProcessor

st.title("Meu Dashboard Econômico")

# Carregar dados
processor = DataProcessor()
dados = processor.load_data("data/processed/indicadores.csv")

# Criar visualizações
st.plotly_chart(processor.create_time_series(dados))
```

## 🐛 Solução de Problemas

### Erro de API
- Verifique conexão com internet
- Confirme se as URLs das APIs estão acessíveis
- Consulte logs em `logs/` para detalhes

### Dependências
```bash
# Reinstalar dependências
pip install -r requirements.txt --force-reinstall
```

### Limpeza de Cache
```bash
# Limpar cache Python
find . -type d -name "__pycache__" -delete
```

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo `LICENSE` para detalhes.

## 👥 Autores

- **Oficina Economia Team** - Desenvolvimento inicial

## 🙏 Agradecimentos

- **IBGE** - Fornecimento de dados estatísticos
- **Banco Central do Brasil** - APIs de dados econômicos
- **Comunidade Python** - Bibliotecas e ferramentas

---

**📞 Suporte**: Para dúvidas ou problemas, abra uma issue no repositório ou consulte a documentação em `docs/`.