# Sistema de Gerenciamento de Notas de Alunos

Projeto simples em Python executado pelo terminal para cadastro de alunos, cadastro de disciplinas, lançamento de notas, cálculo de média, verificação de aprovação/reprovação e exportação de boletim em arquivo Excel.

## Como executar o programa

### 1. Pré-requisitos

Antes de executar o sistema, é necessário ter o Python instalado na máquina.

Também é necessário instalar a biblioteca `openpyxl`, usada para gerar o boletim em Excel:
 
```bash
pip install openpyxl
```

### 2. Estrutura esperada do projeto

A estrutura do projeto deve estar parecida com esta:

```text
notas/
│
├── main.py
│
├── views/
│   └── menu.py
│
├── controller/
│   ├── alunoController.py
│   ├── disciplinaController.py
│   └── notaController.py
│
├── model/
│   ├── aluno.py
│   ├── disciplina.py
│   └── nota.py
│
└── data/
    └── arquivo.py
```

### 3. Executando o sistema

Abra o terminal na pasta principal do projeto, onde está o arquivo `main.py`.

Depois execute:

```bash
python main.py
```

Caso o comando acima não funcione, tente:

```bash
py main.py
```

ou:

```bash
python3 main.py
```

### 4. Usando o menu

Ao iniciar o sistema, será exibido o menu:

```text
===== SISTEMA DE NOTAS =====
1 - Cadastrar aluno
2 - Listar alunos
3 - Cadastrar disciplina
4 - Lançar notas
5 - Verificar média
6 - Gerar relatório
0 - Sair
```

Digite apenas o número da opção desejada.

Exemplo:

```text
1
```

para cadastrar um aluno.

### 5. Ordem recomendada de uso

Para testar o sistema corretamente, siga esta ordem:

1. Cadastrar aluno
2. Cadastrar disciplina
3. Lançar notas
4. Verificar média
5. Gerar relatório/boletim
6. Sair do sistema para salvar os dados

Ao escolher a opção `0 - Sair`, os dados são salvos automaticamente no arquivo usado como banco de dados.

---

## Funcionalidades implementadas

### Cadastro de alunos

O sistema permite cadastrar alunos informando:

- Nome
- Matrícula
- Curso

A matrícula é usada para identificar o aluno no lançamento de notas e na geração do boletim.

### Listagem de alunos

O sistema permite listar os alunos cadastrados no terminal.

Essa funcionalidade utiliza uma função recursiva para percorrer e exibir a lista de alunos.

### Cadastro de disciplinas

O sistema permite cadastrar disciplinas informando:

- Nome da disciplina
- Código da disciplina

O código da disciplina é usado para vincular as notas à matéria correta.

### Lançamento de notas

O sistema permite lançar notas para um aluno em uma disciplina cadastrada.

Para isso, o usuário informa:

- Matrícula do aluno
- Código da disciplina
- Quantidade de notas
- Valores das notas

As notas são armazenadas em uma lista.

### Cálculo de média

O sistema calcula a média do aluno com base nas notas lançadas.

A fórmula utilizada é:

```text
media = soma das notas / quantidade de notas
```

### Verificação de aprovação ou reprovação

Após calcular a média, o sistema verifica a situação do aluno.

A regra utilizada é:

```text
Média maior ou igual a 7: Aprovado
Média menor que 7: Reprovado
```

### Geração de boletim em Excel

O sistema permite exportar o boletim de um aluno informando a matrícula.

O arquivo gerado contém uma tabela com:

- Nome do aluno
- Matrícula
- Matéria
- Notas
- Média final
- Situação

O nome do arquivo é gerado com:

```text
data do relatório + nome do aluno + matrícula
```

Exemplo:

```text
10-06-julia-001.xlsx
```

### Persistência de dados em arquivo

Os dados cadastrados são salvos em um arquivo que funciona como um banco de dados simples.

Esse arquivo armazena:

- Alunos
- Disciplinas
- Notas lançadas

Quando o sistema é iniciado novamente, os dados são carregados automaticamente.

### Modularização do código

O projeto foi organizado em módulos para separar responsabilidades:

- `main.py`: inicia o sistema
- `views/menu.py`: exibe o menu no terminal
- `controller/alunoController.py`: controla as funções dos alunos
- `controller/disciplinaController.py`: controla as funções das disciplinas
- `controller/notaController.py`: controla notas, médias e boletim
- `model/`: contém as funções de criação dos dados
- `data/arquivo.py`: salva e carrega os dados do arquivo

### Conceitos de programação utilizados

O projeto utiliza os seguintes conceitos básicos de Python:

- Variáveis
- Constantes
- Operadores matemáticos e lógicos
- Estruturas condicionais com `if`, `elif` e `else`
- Estruturas de repetição com `while` e `for`
- Listas
- Dicionários
- Funções
- Recursividade
- Manipulação de arquivos
- Exportação de arquivo Excel com `openpyxl`

---

## Observações

Este projeto foi desenvolvido de forma simples para fins de estudo, usando terminal e arquivos como forma de armazenamento.

Não foi utilizado banco de dados real, interface gráfica ou orientação a objetos avançada.
