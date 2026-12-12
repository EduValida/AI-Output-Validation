# AI Output Validation

Pipeline para **avaliar a qualidade das saídas de modelos de linguagem (LLMs)** na tarefa de fazer o **match de competências** entre um **plano de ensino** e um **roadmap de competências**.

Dado o JSON produzido por um modelo (um item por conhecimento do roadmap, classificado como `presente`, `indireto` ou `ausente`), o pipeline:

1. agrupa os itens por competência e calcula a cobertura de cada uma;
2. decide se cada competência está "concluída" a partir de limiares configuráveis;
3. calcula médias simples e ponderada de cobertura;
4. compara a saída do modelo com a **avaliação humana** (`correto` / `incorreto` / `parcial`) e gera **matriz de confusão e métricas** (acurácia, precisão, recall e F1);
5. consolida tudo em arquivos JSON por execução e em um CSV comparativo entre modelos.

---

## 📑 Sumário

- [Contexto](#-contexto)
- [Como funciona](#-como-funciona)
- [Estrutura do repositório](#-estrutura-do-repositório)
- [Requisitos e instalação](#-requisitos-e-instalação)
- [Uso](#-uso)
- [Formato dos dados](#-formato-dos-dados)
- [Configuração](#-configuração)
- [Saídas geradas](#-saídas-geradas)
- [Métricas](#-métricas)
- [Exemplo de dados](#-exemplo-de-dados)
- [Pontos de atençãi](#-pontos-de-atenção)
- [Contribuindo](#-contribuindo)
- [Licença](#-licença)

---

## 🎯 Contexto

O projeto compara a saída de diferentes modelos (ex.: Gemma 4, GPT) ao analisar:

- **Roadmaps de competências**: grafo de tópicos da trilha *Network Engineer*, com competências (`target`) e itens de conhecimento atômicos.
- **Planos de ensino**: planos de disciplinas em formato PDF.
- **Prompt**: instruções dadas ao modelo, que exigem avaliar **cada item atômico** do roadmap e devolver um único array JSON com evidências literais do plano.

Depois que um humano revisa a saída do modelo e preenche o campo `avaliação`, este pipeline mede o quanto o modelo acertou.

## ⚙️ Como funciona

```
JSON do modelo
      │
      ▼
 entrada.py ──► lê, normaliza e valida a estrutura
      │
      ▼
 agrupar_json.py ──► agrupa por competência, calcula % de cobertura
      │
      ▼
 at_status.py ──► status 1/0 conforme "completion threshold"
      │
      ├──► simples.py ──► média simples de cobertura
      ├──► ponderada.py ──► média ponderada por importância
      │
      ▼
 correto_incorreto.py ──► separa itens por avaliação humana
      │
      ▼
 confusion_matrix.py ──► TP/FP/FN/TN + métricas
      │
      ▼
 saida.py ──► JSONs por execução + resumo_geral.csv
```

Se os itens **não tiverem** o campo `avaliação`, o pipeline ainda calcula agrupamento e médias (status `sem_avaliacao`), mas não gera a matriz de confusão.

## 📁 Estrutura do repositório

Os módulos formam o pacote Python **`avaliacao`**:

| Arquivo | Responsabilidade |
|---|---|
| `__init__.py` | Expõe `executar` e `EntradaInvalida` para uso como biblioteca |
| `__main__.py` | Interface de linha de comando (`python -m avaliacao`) |
| `pipeline.py` | Orquestra todas as etapas na função `executar()` |
| `entrada.py` | Leitura do JSON, normalização de campos e validação de estrutura |
| `config.py` | Chaves obrigatórias, níveis válidos e `DICIONARIO` de competências |
| `agrupar_json.py` | Agrupa itens por competência e calcula o percentual de cobertura |
| `at_status.py` | Define o `status` (1/0) comparando cobertura e limiar |
| `simples.py` | Média simples da cobertura |
| `ponderada.py` | Média ponderada pela importância das competências |
| `correto_incorreto.py` | Separa itens em corretos, incorretos e parciais |
| `confusion_matrix.py` | Matriz de confusão e métricas |
| `saida.py` | Gravação de JSONs e do CSV comparativo |

Arquivos de apoio e dados de exemplo:

| Arquivo | Descrição |
|---|---|
| `prompt_7.txt` | Melhor prompt alcançado e usado nos modelos |
| `Net.json` | Exemplo de roadmap de competências (entrada do modelo) |
| `Redes_de_Comunicação.pdf` | Exemplo de plano de ensino avaliado |
| `output23_Gemma4.json`, `output24_gpt6-Luna.json` | Exemplos de saídas de modelos |

> Para usar `python -m avaliacao`, mantenha os módulos dentro de uma pasta chamada `avaliacao/`.

## 🔧 Requisitos e instalação

- **Python 3.10+** (o código usa a sintaxe `list[dict]` e `X | None`)
- Nenhuma dependência externa: apenas a biblioteca padrão

```bash
git clone https://github.com/EduValida/AI-Output-Validation.git
cd AI-Output-Validation
```

## ▶️ Uso

### Linha de comando

```bash
# Processa todos os .json de uma pasta (busca recursiva). Padrão: entradas/
python -m avaliacao entradas/

# Processa um único arquivo
python -m avaliacao entradas/output23_Gemma4.json

# Define a pasta de saída (padrão: resultados/)
python -m avaliacao entradas/glm4/redes.json --saida resultados_glm4
```

Se a pasta `entradas/` não existir, ela é criada e o comando pede que você coloque os `.json` dos modelos nela.

Exemplo de saída no terminal:

```
[completo] output23_Gemma4: itens=107 competências=19 média=42.3% acc=0.850 prec=0.880 rec=0.910 f1=0.895
```

### Como biblioteca

```python
import json
from avaliacao import executar, EntradaInvalida

with open("entradas/output23_Gemma4.json", encoding="utf-8") as f:
    itens = json.load(f)

try:
    resultado = executar(itens)
except EntradaInvalida as e:
    print("Entrada inválida:", e)
else:
    print(resultado["media_cobertura_pct"], resultado["media_ponderada"])
    print(resultado["confusion_matrix"]["metricas"])
```

## 🧾 Formato dos dados

### Entrada

O arquivo pode ser uma **lista de objetos** ou um **objeto cujos valores são listas** de itens. Cada item deve ter:

| Campo | Obrigatório | Descrição |
|---|---|---|
| `nivel` | ✅ | `presente`, `indireto`, `ausente` (também reconhecido nos primeiros prompts: `transferivel`) |
| `competencia` | ✅ | Nome da competência (`target` do roadmap) |
| `conhecimento` | ✅ | Nome do item atômico do roadmap |
| `evidencias` | – | Trecho literal do plano (vazio quando `ausente`) |
| `avaliação` | – | Avaliação humana, iniciando com `correto`, `incorreto`, `parcial` ou `indireto` |

`avaliacao` (sem acento) e `evidências` (com acento) são aceitos e normalizados automaticamente.

```json
[
  {
    "nivel": "presente",
    "competencia": "OSI Model",
    "conhecimento": "Physical",
    "evidencias": "Conteúdo programático: '4.1. Modelo de referência OSI'.",
    "avaliação": "correto"
  },
  {
    "nivel": "ausente",
    "competencia": "Switching",
    "conhecimento": "VLANs",
    "evidencias": "",
    "avaliação": "correto"
  }
]
```

### Regra de níveis (definida no prompt)

- **presente**: o item aparece ou é trabalhado no plano.
- **indireto**: o item não aparece, mas faz parte do vocabulário básico de um tópico literal do plano.
- **ausente**: nenhuma das situações acima.

## 🛠️ Configuração

Edite `config.py` para adaptar o pipeline a outro roadmap ou disciplina:

```python
DICIONARIO = [
    {"competencia": "OSI Model", "importance": 90, "completion threshold": 65},
    {"competencia": "Routing",   "importance": 95, "completion threshold": 65},
    # ...
]
```

- `importance`: peso da competência na média ponderada.
- `completion threshold`: percentual mínimo de cobertura para a competência ser considerada concluída (`status = 1`).

Os nomes em `competencia` devem ser **idênticos** aos do roadmap/saída do modelo.

## 📤 Saídas geradas

Na pasta de saída (padrão `resultados/`):

```
resultados/
├── resumo_geral.csv              # uma linha por execução (para comparar modelos)
└── <nome_da_execucao>/
    ├── agrupado.json             # cobertura por competência
    ├── correto_incorreto.json    # itens separados pela avaliação humana
    ├── confusion_matrix.json     # contagens, matriz e métricas
    └── resumo.json               # resumo da execução
```

Colunas do `resumo_geral.csv`: `execucao`, `status`, `n_itens`, `n_competencias`, `media_cobertura_pct`, `media_ponderada`, `TP`, `FP`, `FN`, `TN`, `acuracia`, `precisao`, `recall`, `f1`, `avisos`.

### Exemplo de `agrupado.json`

```json
{
  "nivel": 70,
  "competencia": "What are Networks",
  "status": 1,
  "conhecimento": ["LAN", "WAN", "MAN"],
  "evidencias": ["Conteúdo programático: 'Unidade 2 – ...'"],
  "faltantes": ["SAN", "VPN", "Cloud"]
}
```

## 📊 Métricas

**Cobertura por competência**: `nivel = 100 × (presente + indireto) / total de itens da competência`.

**Média simples**: média aritmética do `nivel` de todas as competências.

**Média ponderada**: soma de `nivel × importance` das competências com `status = 1`, dividida pela soma de `importance` de **todas** as competências do dicionário.

**Matriz de confusão**: o modelo é tratado como classificador binário, onde "positivo" é qualquer nível diferente de `ausente`.

| Resultado | Condição |
|---|---|
| **TP** | Modelo marcou como coberto e a avaliação humana **não** é `incorreto` |
| **FP** | Modelo marcou como coberto e a avaliação humana é `incorreto` |
| **FN** | Modelo marcou `ausente` e a avaliação humana é `incorreto` |
| **TN** | Modelo marcou `ausente` e a avaliação humana **não** é `incorreto` |

A matriz retornada tem três linhas: `[TP sem indiretos, FP sem indiretos]`, `[FN, TN]` e `[positivos indiretos, negativos indiretos]`.

Métricas: **acurácia** = (TP+TN)/total · **precisão** = TP/(TP+FP) · **recall** = TP/(TP+FN) · **F1** = média harmônica de precisão e recall. Quando o denominador é zero, o valor é `null`.

## 🧪 Exemplo de dados

Para testar rapidamente:

1. Crie a pasta `entradas/` e copie para ela `output23_Gemma4.json` e `output24_gpt6-Luna.json`.
2. Rode `python -m avaliacao entradas/`.
3. Compare os modelos em `resultados/resumo_geral.csv`.

## ⚠️ Pontos de Atenção

- Avaliações `parcial` **não** são tratadas como categoria própria na matriz: contam como não-`incorreto`, ou seja, entram em TP ou TN.
- O `DICIONARIO` em `config.py` deve ser alterado sempre que um match com uma nova trilha é avaliada.
- Competências ausentes do `DICIONARIO` não recebem `status` e não entram na média ponderada.
- O agrupamento usa o nome da competência como chave, então grafias diferentes entre modelo e dicionário são tratadas como competências distintas.

## 🤝 Contribuindo

1. Faça um fork do projeto
2. Crie uma branch: `git checkout -b feature/minha-feature`
3. Commit: `git commit -m "feat: minha feature"`
4. Push: `git push origin feature/minha-feature`
5. Abra um Pull Request

## 📄 Licença

MIT License

Copyright (c) 2026 EduValida

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## 👤 Autor

**EduValida** · [github.com/EduValida](https://github.com/EduValida)
