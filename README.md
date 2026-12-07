# GitHub Actions — Operators and Type Conversion

## 1. Overview

O GitHub Actions possui um mecanismo de expressões que permite avaliar condições, manipular variáveis, comparar valores e controlar o comportamento de workflows.

As expressões são definidas utilizando a seguinte sintaxe:

```yaml
${{ expression }}
```

Essas expressões são avaliadas pelo mecanismo de expressões do GitHub Actions antes da execução dos comandos no shell, como Bash ou PowerShell.

## 2. Data Types

O mecanismo de expressões do GitHub Actions suporta os seguintes tipos de dados:

| Tipo    | Exemplo                   |
| ------- | ------------------------- |
| String  | `'Hello, World!'`         |
| Number  | `10`, `3.14`, `-5`        |
| Boolean | `true`, `false`           |
| Null    | `null`                    |
| Array   | `[1, 2, 3]`               |
| Object  | `{"name": "application"}` |

Arrays e objetos podem ser construídos a partir de strings JSON utilizando a função `fromJSON()`.

### Environment Variables

As variáveis de ambiente acessadas através do contexto `env` são tratadas como strings.

```yaml
env:
  NUMBER: "1"
  STRING: "Hello, World!"
  FALSO: "false"
  VERDADEIRO: "true"
  LISTA: "[1, 2, 3]"
  OBJECT: '{"name": "application", "replicas": 3}'
```

| Variável   | Valor             | Tipo no contexto `env` |
| ---------- | ----------------- | ---------------------- |
| NUMBER     | `"1"`             | String                 |
| STRING     | `"Hello, World!"` | String                 |
| FALSO      | `"false"`         | String                 |
| VERDADEIRO | `"true"`          | String                 |
| LISTA      | `"[1, 2, 3]"`     | String                 |
| OBJECT     | `"{...}"`         | String                 |

Para manipular esses valores utilizando seus respectivos tipos, podemos utilizar a função `fromJSON()`.

## 3. Operators

### Comparison Operators

| Operador | Descrição             |
| -------- | --------------------- |
| `==`     | Equal                 |
| `!=`     | Not equal             |
| `>`      | Greater than          |
| `>=`     | Greater than or equal |
| `<`      | Less than             |
| `<=`     | Less than or equal    |

Exemplos:

```yaml
${{ 1 == 1 }}  # true
${{ 1 != 1 }}  # false
${{ 1 > 0 }}   # true
${{ 1 >= 1 }}  # true
${{ 1 < 2 }}   # true
${{ 1 <= 1 }}  # true
```

### Logical Operators

| Operador | Descrição   |
| -------- | ----------- |
| `&&`     | Logical AND |
| `\|\|`   | Logical OR  |
| `!`      | Logical NOT |

Exemplos:

```yaml
${{ true && false }}  # false
${{ true || false }}  # true
${{ !false }}         # true
```

### Truth Table

| A     | B     | AND   | OR    | NOT A |
| ----- | ----- | ----- | ----- | ----- |
| false | false | false | false | true  |
| false | true  | false | true  | true  |
| true  | false | false | true  | false |
| true  | true  | true  | true  | false |

### Access Operators

| Operador | Descrição                 |
| -------- | ------------------------- |
| `[]`     | Acesso por índice         |
| `.`      | Acesso a propriedades     |
| `()`     | Agrupamento de expressões |
| `*`      | Object filter             |

Exemplos:

```yaml
${{ fromJSON(env.LISTA)[0] }}
${{ fromJSON(env.OBJECT).name }}
${{ github.event_name }}
${{ (true || false) && true }}
```

## 4. Type Conversion

O GitHub Actions possui dois mecanismos de conversão de tipos:

- **Implicit conversion (Type Coercion):** conversão realizada automaticamente pelo mecanismo de expressões.
- **Explicit conversion:** conversão realizada explicitamente pelo desenvolvedor, utilizando funções como `fromJSON()`.

### Implicit Conversion

O GitHub Actions realiza comparações utilizando _loose equality_. Quando os valores possuem tipos diferentes, o mecanismo de expressões tenta convertê-los para números.

As seguintes regras são utilizadas durante a conversão numérica:

| Tipo                | Conversão             |
| ------------------- | --------------------- |
| Null                | `0`                   |
| Boolean true        | `1`                   |
| Boolean false       | `0`                   |
| String vazia        | `0`                   |
| String numérica     | Número correspondente |
| String não numérica | `NaN`                 |
| Array               | `NaN`                 |
| Object              | `NaN`                 |

`NaN` significa _Not a Number_.

#### Comparing Numbers

```yaml
env:
  NUMBER: "1"
```

```yaml
run: echo "${{ env.NUMBER == 1 }}"
```

O mecanismo realiza a seguinte conversão:

```text
"1" == 1

     ↓ Type coercion

1 == 1

     ↓ Result

true
```

Nesse cenário, não é obrigatório utilizar `fromJSON()`.

#### Comparing Booleans

```yaml
env:
  FALSO: "false"
```

```yaml
run: echo "${{ env.FALSO == false }}"
```

O mecanismo realiza a seguinte conversão:

```text
"false" == false

     ↓ Type coercion

NaN == 0

     ↓ Result

false
```

A string `"false"` não pode ser convertida implicitamente para um número.

Podemos resolver esse comportamento comparando duas strings:

```yaml
${{ env.FALSO == 'false' }}
```

Ou realizando uma conversão explícita:

```yaml
${{ fromJSON(env.FALSO) == false }}
```

Ambas as expressões retornam `true`.

## 5. JSON Functions

### fromJSON()

A função `fromJSON()` converte uma string contendo JSON válido em seu respectivo tipo de dado.

Esse processo é chamado de **deserialization**.

```text
JSON String → fromJSON() → Data Type
```

| Entrada       | Saída       | Tipo    |
| ------------- | ----------- | ------- |
| `'1'`         | `1`         | Number  |
| `'true'`      | `true`      | Boolean |
| `'false'`     | `false`     | Boolean |
| `'null'`      | `null`      | Null    |
| `'[1, 2, 3]'` | `[1, 2, 3]` | Array   |
| `'{"id": 1}'` | `{"id": 1}` | Object  |
| `'"hello"'`   | `hello`     | String  |

#### Number

```yaml
${{ fromJSON(env.NUMBER) == 1 }}
```

#### Boolean

```yaml
${{ fromJSON(env.FALSO) == false }}
```

#### Array

```yaml
env:
  LISTA: "[10, 20, 30]"
```

```yaml
${{ fromJSON(env.LISTA)[1] }}
```

Resultado:

```text
20
```

#### Object

```yaml
env:
  OBJECT: '{"name": "application", "replicas": 3}'
```

```yaml
${{ fromJSON(env.OBJECT).name }}
${{ fromJSON(env.OBJECT).replicas }}
```

Resultado:

```text
application
3
```

> **Note:** O conteúdo fornecido ao `fromJSON()` precisa ser um JSON válido. Uma string como `Hello, World!`, sem aspas JSON internas, não pode ser desserializada diretamente.

### toJSON()

A função `toJSON()` converte um valor em sua representação textual JSON.

Esse processo é chamado de **serialization**.

```text
Data Type → toJSON() → JSON String
```

É especialmente útil para inspecionar objetos e contextos durante o troubleshooting de workflows.

```yaml
- name: Inspect GitHub context
  env:
    EVENT_CONTEXT: ${{ toJSON(github.event) }}
  run: echo "$EVENT_CONTEXT"
```

> **Warning:** Evite imprimir contextos completos indiscriminadamente, pois eles podem conter informações sensíveis.

### Serialization vs Deserialization

```mermaid
flowchart LR
    A[JSON String] -->|fromJSON| B[Data Type]
    B -->|toJSON| A
```

| Função       | Operação        | Finalidade                         |
| ------------ | --------------- | ---------------------------------- |
| `fromJSON()` | Deserialization | Converter JSON em um tipo de dado  |
| `toJSON()`   | Serialization   | Converter um valor em JSON textual |

## 6. Truthy and Falsy Values

Durante a avaliação de condicionais, o GitHub Actions considera determinados valores como verdadeiros ou falsos.

### Falsy Values

```text
false
0
-0
""
''
null
```

Os demais valores são considerados _truthy_, incluindo strings não vazias como `"false"` e `"0"`.

### Common Mistake

```yaml
env:
  ENABLE_DEPLOY: "false"

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Deploy application
        if: ${{ env.ENABLE_DEPLOY }}
        run: echo "Deploying application"
```

Apesar de `ENABLE_DEPLOY` possuir o conteúdo `"false"`, o step será executado porque a variável contém uma string não vazia.

### Correct Approach

```yaml
if: ${{ fromJSON(env.ENABLE_DEPLOY) }}
```

Alternativamente:

```yaml
if: ${{ env.ENABLE_DEPLOY == 'true' }}
```

### Logical NOT

O mesmo comportamento se aplica ao operador de negação lógica.

```yaml
env:
  FALSO: "false"
```

Sem conversão:

```yaml
${{ !env.FALSO }}
```

```text
"false" → truthy → !true → false
```

Com conversão:

```yaml
${{ !fromJSON(env.FALSO) }}
```

```text
"false" → fromJSON() → false → !false → true
```

## 7. Hands-on Lab

Crie o arquivo:

```text
.github/workflows/operators.yaml
```

Adicione o seguinte workflow:

```yaml
name: Operators

on:
  push:
    branches:
      - main
  workflow_dispatch:

env:
  NUMBER: "1"
  STRING: "Hello, World!"
  FALSO: "false"
  VERDADEIRO: "true"
  LISTA: "[1, 2, 3]"

jobs:
  operators:
    runs-on: ubuntu-latest
    steps:
      # Equal
      - name: operator_step_equal
        run: echo "${{ fromJSON(env.NUMBER) == 1 }}"

      # Not equal
      - name: operator_step_not_equal
        run: echo "${{ fromJSON(env.NUMBER) != 1 }}"

      # Greater than
      - name: operator_step_greater_than
        run: echo "${{ fromJSON(env.NUMBER) > 0 }}"

      # Greater than or equal
      - name: operator_step_greater_than_or_equal
        run: echo "${{ fromJSON(env.NUMBER) >= 1 }}"

      # Less than
      - name: operator_step_less_than
        run: echo "${{ fromJSON(env.NUMBER) < 2 }}"

      # Less than or equal
      - name: operator_step_less_than_or_equal
        run: echo "${{ fromJSON(env.NUMBER) <= 1 }}"

      # String comparison
      - name: operator_step_string_equal
        run: echo "${{ env.STRING == 'Hello, World!' }}"

      # Boolean false
      - name: operator_step_boolean_equal_false
        run: echo "${{ fromJSON(env.FALSO) == false }}"

      # Boolean true
      - name: operator_step_boolean_equal_true
        run: echo "${{ fromJSON(env.VERDADEIRO) == true }}"

      # Array index
      - name: operator_step_list_index
        run: echo "${{ fromJSON(env.LISTA)[0] }}"

      # Logical OR
      - name: operator_step_or
        run: echo "${{ fromJSON(env.FALSO) == false || fromJSON(env.VERDADEIRO) == true }}"

      # Logical AND
      - name: operator_step_and
        run: echo "${{ fromJSON(env.NUMBER) == 1 && env.STRING == 'Hello, World!' }}"

      # Logical NOT
      - name: operator_step_not
        run: echo "${{ !fromJSON(env.FALSO) }}"
```

### Expected Output

| Step                  | Resultado esperado |
| --------------------- | ------------------ |
| Equal                 | `true`             |
| Not equal             | `false`            |
| Greater than          | `true`             |
| Greater than or equal | `true`             |
| Less than             | `true`             |
| Less than or equal    | `true`             |
| String equal          | `true`             |
| Boolean equal false   | `true`             |
| Boolean equal true    | `true`             |
| List index            | `1`                |
| Logical OR            | `true`             |
| Logical AND           | `true`             |
| Logical NOT           | `true`             |

## 8. Practical DevOps Use Cases

### Conditional Deployment

Controlar a execução de um deploy utilizando múltiplas condições.

```yaml
name: Conditional Deployment

on:
  workflow_dispatch:

env:
  ENABLE_DEPLOY: "true"
  MAINTENANCE: "false"

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Deploy application
        if: >-
          github.ref == 'refs/heads/main' &&
          fromJSON(env.ENABLE_DEPLOY) &&
          !fromJSON(env.MAINTENANCE)
        run: echo "Deploying application..."
```

O deploy somente será executado quando:

- A branch selecionada for `main`.
- O deploy estiver habilitado.
- O modo de manutenção estiver desabilitado.

### Dynamic Matrix

A função `fromJSON()` também permite construir matrizes dinâmicas utilizando outputs de outros jobs.

```yaml
name: Dynamic Matrix

on:
  workflow_dispatch:

jobs:
  configure:
    runs-on: ubuntu-latest
    outputs:
      environments: ${{ steps.config.outputs.environments }}

    steps:
      - name: Configure environments
        id: config
        run: |
          echo 'environments=["dev","hml","prd"]' >> "$GITHUB_OUTPUT"

  deploy:
    needs: configure
    runs-on: ubuntu-latest

    strategy:
      matrix:
        environment: ${{ fromJSON(needs.configure.outputs.environments) }}

    steps:
      - name: Deploy
        run: echo "Deploying to ${{ matrix.environment }}"
```

O job `configure` retorna uma string JSON através de seu output.

O job `deploy` utiliza `fromJSON()` para converter essa string em um array, criando três execuções através da estratégia de matriz.

```mermaid
flowchart TD
    A[Configure Job] --> B[JSON Output]
    B --> C[fromJSON]
    C --> D[Matrix]
    D --> E[Deploy DEV]
    D --> F[Deploy HML]
    D --> G[Deploy PRD]
```

## 9. Best Practices

- Declare variáveis de ambiente explicitamente como strings.
- Utilize `fromJSON()` quando precisar manipular tipos de dados estruturados.
- Evite depender exclusivamente de conversões implícitas.
- Não utilize diretamente strings que representam booleanos em condicionais.
- Utilize `toJSON()` para inspecionar objetos durante troubleshooting, evitando expor informações sensíveis.
- Valide se o conteúdo é um JSON válido antes de utilizar `fromJSON()`.
- Diferencie expressões do GitHub Actions de expressões executadas pelo Bash ou PowerShell.
- Priorize expressões simples, legíveis e de fácil manutenção.

## 10. Summary

| Cenário                                     | Utilizar fromJSON()? |
| ------------------------------------------- | -------------------- |
| Comparação entre strings                    | Não                  |
| Comparação numérica                         | Opcional             |
| Comparação com literal booleano             | Sim                  |
| Condicionais com booleanos em strings       | Recomendado          |
| Negação de booleanos em strings             | Sim                  |
| Acesso a índices de arrays JSON             | Sim                  |
| Acesso a propriedades de objetos JSON       | Sim                  |
| Matrizes dinâmicas a partir de outputs JSON | Sim                  |

```text
toJSON()    → Data Type  → JSON String
fromJSON()  → JSON String → Data Type
```

Entender os tipos de dados, as conversões implícitas e explícitas e os operadores lógicos é fundamental para desenvolver pipelines CI/CD previsíveis, confiáveis e de fácil manutenção.

## 11. Concorrência em workflows

Por padrão, o GitHub Actions pode executar vários workflows e jobs em paralelo. A chave `concurrency` limita a execução a um workflow ou job por vez dentro do mesmo grupo. O campo `group` identifica o grupo no repositório. Workflows diferentes que usam o mesmo nome de grupo compartilham esse limite.

| Configuração | Comportamento |
| --- | --- |
| `cancel-in-progress: false` (padrão) | A execução em andamento continua. Por padrão, apenas uma execução fica pendente. Uma nova execução substitui a que já estava pendente. |
| `cancel-in-progress: true` | Uma nova execução cancela a que estiver em andamento no mesmo grupo e substitui qualquer execução pendente. |
| `queue: max` | Até 100 execuções podem aguardar no grupo. Ao atingir esse limite, novas execuções são canceladas. Para usar essa opção, mantenha `cancel-in-progress` como `false` ou omita o campo. |

### Concorrência no nível do workflow

Coloque `concurrency` na raiz do YAML, no mesmo nível de `on` e `jobs`, para aplicar o limite ao workflow inteiro. Em CI, agrupar pelo nome do workflow e pela referência permite cancelar verificações obsoletas após um novo push na mesma branch. Branches diferentes formam grupos independentes.

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

### Concorrência no nível do job

Coloque `concurrency` dentro de `jobs.<job_id>` para aplicar o limite ao job. O exemplo do repositório usa um grupo fixo, então o job `concurrency-example` disputa o mesmo grupo em todas as branches. [Workflow Concurrency](.github/workflows/concurrency.yml)

```yaml
jobs:
  concurrency-example:
    runs-on: ubuntu-latest
    concurrency:
      group: "concurrency-example"
      cancel-in-progress: true
    steps:
      - run: sleep 30
```

Para observar o cancelamento, abra **Actions → Workflow Concurrency** e clique em **Run workflow**. Assim que o primeiro job entrar nos 30 segundos de espera, dispare o workflow novamente. Quando o segundo job entrar no mesmo grupo, o GitHub Actions cancela o primeiro.

## 12. References

- [GitHub Actions — Expressions](https://docs.github.com/en/actions/reference/workflows-and-actions/expressions)
- [GitHub Actions — Contexts](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts)
- [GitHub Actions — Variables](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-variables)
- [GitHub Actions — Workflow Syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
- [GitHub Actions — Matrix Strategy](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/run-job-variations)
- [GitHub Actions — Controle de concorrência em workflows e jobs](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency)
