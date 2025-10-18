# 🧪 NF-e Validator - Suite de Testes Automatizados

Sistema completo de testes automatizados para o **NF-e Validator MVP** (Setor Sucroalcooleiro).

---

## 📋 Visão Geral

Este repositório contém toda a infraestrutura de testes do NF-e Validator, incluindo:
- ✅ **Testes Unitários** - Validadores individuais e repositórios
- ✅ **Testes de Integração** - Fluxos completos de validação
- ✅ **Testes E2E** - Casos de uso reais e regressão
- ✅ **Dados de Teste** - Datasets controlados com casos conhecidos

---

## 🏗️ Estrutura do Projeto

```
Teste-automatizado/
├── tests/
│   ├── unit/                      # Testes unitários
│   │   ├── test_ncm_validator.py
│   │   ├── test_pis_cofins_validator.py
│   │   ├── test_cfop_validator.py
│   │   ├── test_state_validators.py
│   │   ├── test_fiscal_repository.py
│   │   └── test_report_generator.py
│   ├── integration/                # Testes de integração
│   │   ├── test_validation_flow.py
│   │   └── test_csv_to_report.py
│   ├── e2e/                        # Testes end-to-end
│   │   ├── test_real_scenarios.py
│   │   └── test_regression.py
│   ├── data/                       # Fixtures e dados de teste
│   ├── conftest.py                 # Configurações pytest
│   ├── pytest.ini                  # Configuração pytest
│   ├── requirements-test.txt       # Dependências de teste
│   ├── run_tests.sh                # Script para executar testes
│   └── README_TESTES.md            # Documentação detalhada
└── test_data/
    └── nfe_teste_controlado.csv    # Dataset de 20 NF-es sintéticas

```

---

## 🚀 Instalação

### 1. Clonar Repositório

```bash
git clone https://github.com/ctadeu-almeida/Teste-automatizado.git
cd Teste-automatizado
```

### 2. Instalar Dependências de Teste

```bash
pip install -r tests/requirements-test.txt
```

**Dependências principais:**
- pytest 7.4+
- pytest-cov (cobertura de código)
- pytest-html (relatórios HTML)
- pytest-xdist (execução paralela)

---

## 🧪 Executando os Testes

### Todos os Testes

```bash
pytest tests/ -v
```

### Com Cobertura de Código

```bash
pytest tests/ --cov=src --cov-report=html
```

### Testes Unitários Apenas

```bash
pytest tests/unit/ -v
```

### Testes de Integração

```bash
pytest tests/integration/ -v
```

### Testes E2E

```bash
pytest tests/e2e/ -v
```

### Executar em Paralelo (mais rápido)

```bash
pytest tests/ -n auto
```

### Script Auxiliar (Linux/Mac)

```bash
chmod +x tests/run_tests.sh
./tests/run_tests.sh
```

---

## 📊 Dataset de Teste

O arquivo `test_data/nfe_teste_controlado.csv` contém **20 NF-es sintéticas**:

### Distribuição dos Casos:
- ✅ **5 NF-es corretas** - Conformidade 100%
- ⚠️ **5 NF-es com dados faltantes** - Teste de validação parcial
- 🔴 **5 NF-es com impostos pagos a mais** - Detectar overpayment
- 🟡 **5 NF-es com impostos pagos a menos** - Detectar underpayment

### Campos Testados:
- NCM (códigos válidos e inválidos)
- PIS/COFINS (alíquotas e CSTs corretos/incorretos)
- CFOP (territorialidade correta/incorreta)
- Totalizações (valores calculados vs. declarados)
- Regras estaduais SP e PE

---

## 📁 Estrutura de Testes

### 1. Testes Unitários (`tests/unit/`)

Testam componentes individuais isoladamente:

**`test_ncm_validator.py`**
- Validação de NCMs de açúcar (1701xxxx)
- Keywords na descrição
- Integração com repositório

**`test_pis_cofins_validator.py`**
- CSTs válidos (01, 06, 50, etc.)
- Alíquotas padrão (1.65% / 7.6%)
- Divergências de cálculo

**`test_cfop_validator.py`**
- CFOPs internos (5xxx) vs. interestaduais (6xxx)
- Validação de territorialidade

**`test_state_validators.py`**
- Regras de SP (ICMS 18%, redução BC)
- Regras de PE (crédito presumido 9%)

**`test_fiscal_repository.py`**
- Consulta em camadas (CSV → SQLite → LLM)
- Queries de NCM, CST, CFOP
- Referências legais

**`test_report_generator.py`**
- Geração de relatórios JSON
- Geração de relatórios Markdown
- Extração de referências legais

---

### 2. Testes de Integração (`tests/integration/`)

Testam fluxos completos:

**`test_validation_flow.py`**
- Pipeline completo: CSV → Parsing → Validação → Report
- Integração entre validadores
- Propagação de erros

**`test_csv_to_report.py`**
- Upload CSV → DataFrame → NFeEntity
- Validação em lote
- Geração de múltiplos relatórios

---

### 3. Testes E2E (`tests/e2e/`)

Testam cenários reais:

**`test_real_scenarios.py`**
- Casos de uso completos
- Validação com IA (Gemini)
- Fluxo de consulta à base legal

**`test_regression.py`**
- Dataset de 20 NF-es controladas
- Comparação com resultados esperados
- Assertividade de detecção

---

## 📈 Cobertura de Código

### Meta: 80%+ de cobertura

**Comandos:**

```bash
# Gerar relatório de cobertura
pytest tests/ --cov=src --cov-report=html

# Visualizar relatório
open htmlcov/index.html  # Mac/Linux
start htmlcov/index.html # Windows
```

**Áreas Cobertas:**
- ✅ Validadores (NCM, PIS/COFINS, CFOP, Estaduais)
- ✅ Repositórios (FiscalRepository, LocalCSVRepository)
- ✅ Parsers (CSVParser, ColumnMapper)
- ✅ Report Generator
- ✅ Agentes IA

---

## 🔧 Configuração

### `pytest.ini`

```ini
[pytest]
testpaths = tests
python_files = test_*.py
python_classes = Test*
python_functions = test_*
addopts =
    -v
    --strict-markers
    --tb=short
    --disable-warnings
markers =
    unit: Testes unitários
    integration: Testes de integração
    e2e: Testes end-to-end
    slow: Testes lentos (com IA)
```

### `conftest.py`

Fixtures compartilhadas:
- `fiscal_repo` - Repositório fiscal com dados de teste
- `sample_nfe` - NF-e de exemplo
- `sample_nfe_with_errors` - NF-e com erros conhecidos

---

## 🐛 Debug de Testes

### Executar um teste específico

```bash
pytest tests/unit/test_ncm_validator.py::test_valid_sugar_ncm -v
```

### Mostrar prints

```bash
pytest tests/ -v -s
```

### Parar no primeiro erro

```bash
pytest tests/ -x
```

### Executar testes por marcador

```bash
pytest -m unit          # Apenas unitários
pytest -m integration   # Apenas integração
pytest -m "not slow"    # Excluir testes lentos
```

---

## 📝 Escrevendo Novos Testes

### Template de Teste Unitário

```python
import pytest
from src.validators.my_validator import MyValidator

def test_valid_case(fiscal_repo):
    """Teste caso válido"""
    validator = MyValidator(fiscal_repo)

    result = validator.validate(valid_input)

    assert result.is_valid
    assert len(result.errors) == 0

def test_invalid_case(fiscal_repo):
    """Teste caso inválido"""
    validator = MyValidator(fiscal_repo)

    result = validator.validate(invalid_input)

    assert not result.is_valid
    assert len(result.errors) > 0
    assert result.errors[0].code == "EXPECTED_ERROR_CODE"
```

---

## 🚦 CI/CD

Os testes podem ser integrados ao GitHub Actions:

```yaml
name: Tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-python@v4
      with:
        python-version: '3.10'
    - run: pip install -r tests/requirements-test.txt
    - run: pytest tests/ -v --cov=src
```

---

## 📚 Documentação

Para mais detalhes sobre os testes, consulte:
- **`tests/README_TESTES.md`** - Documentação completa dos testes

---

## 🤝 Contribuindo

### Adicionando Novos Testes

1. Criar arquivo `test_*.py` na pasta apropriada
2. Adicionar fixtures em `conftest.py` se necessário
3. Executar `pytest` para garantir que passam
4. Verificar cobertura com `pytest --cov`

### Padrões de Código

- Usar type hints
- Docstrings em todos os testes
- Nomes descritivos de testes
- Seguir padrão AAA (Arrange, Act, Assert)

---

## 📄 Licença

MIT License

---

## 👥 Autores

**Desenvolvido para validação fiscal do setor sucroalcooleiro brasileiro** ❤️

*Versão: 1.0.0*
*Última atualização: Outubro 2025*
