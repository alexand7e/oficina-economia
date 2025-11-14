# Changelog

Todas as mudanças notáveis neste projeto serão documentadas neste arquivo.

O formato é baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.0.0/),
e este projeto adere ao [Versionamento Semântico](https://semver.org/lang/pt-BR/).

## [1.0.0] - 2025-11-03

### 🏗️ Reestruturação Completa do Repositório

#### Adicionado
- **Nova estrutura de pastas organizadas**:
  - `data/` - Dados brutos, processados e exportados
  - `docs/` - Documentação técnica e especificações
  - `src/` - Código fonte organizado por funcionalidade
    - `analytics/` - Scripts de análise (IBGE, Banco Central, PIX)
    - `api/` - Integrações com APIs externas
    - `utils/` - Utilitários e classes auxiliares
    - `web/` - Interface web (Streamlit)
  - `notebooks/` - Jupyter notebooks para análise exploratória
  - `tests/` - Testes automatizados
  - `reports/` - Relatórios HTML gerados
  - `logs/` - Arquivos de log do sistema

- **Arquivos `__init__.py`** em todos os pacotes Python para estrutura modular
- **`.gitignore` atualizado** com padrões Python e específicos do projeto
- **README.md completamente reescrito** com:
  - Estrutura detalhada do projeto
  - Instruções de instalação e uso
  - Exemplos de código
  - Convenções do projeto
  - Guia de solução de problemas

#### Movido
- `utils_bcb.py` → `src/utils/utils_bcb.py`
- `ibge_analytics.py` → `src/analytics/ibge_analytics.py`
- `ibge_analytics_final.py` → `src/analytics/ibge_analytics_final.py`
- `market_expectations_analytics.py` → `src/analytics/market_expectations_analytics.py`
- `payment_methods_analytics.py` → `src/analytics/payment_methods_analytics.py`
- `pix_analytics.py` → `src/analytics/pix_analytics.py`
- `app.py` → `src/web/app.py`
- `style.css` → `src/web/style.css`
- Arquivos CSV → `data/raw/`
- Relatórios HTML → `reports/`
- Arquivos de log → `logs/`
- Documentação → `docs/`

#### Removido
- **Arquivos de teste desnecessários**:
  - `ibge_simple_test.py`
  - `ibge_test_working.py`
  - `test_ibge_api.py`
  - `ia-new.md`
- **Pasta `__pycache__`** e arquivos temporários
- **Pasta `documentação`** (conteúdo movido para `docs/`)

#### Corrigido
- Nome do arquivo `.gitigore` → `.gitignore`
- Estrutura de imports para nova organização de pastas
- Padronização de nomenclatura de arquivos

### 📝 Padronização

#### Convenções Adotadas
- **Nomenclatura de arquivos**: snake_case
- **Classes**: PascalCase
- **Funções**: snake_case
- **Constantes**: UPPER_CASE
- **Encoding**: UTF-8 para todos os arquivos
- **Estrutura de imports**: stdlib, third-party, local

#### Documentação
- Docstrings em português para funções principais
- Comentários explicativos em código complexo
- Type hints quando apropriado
- Tratamento de erros com logging adequado

### 🔧 Melhorias Técnicas

#### Organização do Código
- Separação clara entre análise, utilitários e interface
- Estrutura modular com pacotes Python
- Imports organizados e otimizados
- Remoção de código duplicado

#### Sistema de Logs
- Centralização de logs na pasta `logs/`
- Diferentes níveis de log (INFO, WARNING, ERROR)
- Rotação automática de arquivos de log

#### Gestão de Dados
- Separação entre dados brutos e processados
- Pasta específica para exportações
- Estrutura clara para diferentes tipos de dados

### 🚀 Funcionalidades Mantidas

#### Análises IBGE
- Coleta de dados de agregados IBGE
- Processamento de séries temporais
- Geração de análises estatísticas
- Visualizações automáticas

#### Análises Banco Central
- Expectativas de mercado
- Métodos de pagamento
- Estatísticas PIX
- Indicadores financeiros

#### Interface Web
- Dashboard Streamlit interativo
- Filtros dinâmicos
- Visualizações em tempo real
- Layout responsivo

### 📋 Próximas Versões

#### Planejado para v1.1.0
- [ ] Testes automatizados completos
- [ ] Documentação API detalhada
- [ ] Configuração via arquivo de ambiente
- [ ] Cache inteligente para APIs
- [ ] Análises preditivas avançadas

#### Planejado para v1.2.0
- [ ] Interface web aprimorada
- [ ] Novos indicadores econômicos
- [ ] Exportação para múltiplos formatos
- [ ] Integração com mais APIs
- [ ] Sistema de alertas automáticos

---

### Formato das Entradas

- **Adicionado** para novas funcionalidades
- **Alterado** para mudanças em funcionalidades existentes
- **Descontinuado** para funcionalidades que serão removidas
- **Removido** para funcionalidades removidas
- **Corrigido** para correções de bugs
- **Segurança** para vulnerabilidades corrigidas

### Versionamento

Este projeto usa [Versionamento Semântico](https://semver.org/lang/pt-BR/):
- **MAJOR**: Mudanças incompatíveis na API
- **MINOR**: Funcionalidades adicionadas de forma compatível
- **PATCH**: Correções de bugs compatíveis