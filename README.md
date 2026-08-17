# Skoob Data Integrator

Aplicação de linha de comando desenvolvida em Python para gerenciamento de uma biblioteca pessoal de livros.

O projeto utiliza JSON para persistência dos dados e mantém um histórico das alterações realizadas nos livros.

---

## Sobre o projeto

A aplicação permite cadastrar e organizar livros diretamente pelo terminal.

O projeto foi desenvolvido como trabalho acadêmico na PUCPR e teve como objetivo praticar manipulação de dados, estruturas de repetição, funções, coleções e persistência de informações.

---

## Funcionalidades

- Adicionar livros
- Listar livros cadastrados
- Atualizar informações dos livros
- Remover livros
- Buscar livros pelo título
- Alterar o status de leitura
- Exibir estatísticas da biblioteca
- Registrar histórico de alterações
- Salvar os dados em arquivo JSON

---

## Comandos disponíveis

| Comando | Descrição |
|---|---|
| `ADD` | Adiciona um novo livro |
| `LIST` | Lista os livros cadastrados |
| `UPDATE` | Atualiza informações de um livro |
| `DELETE` | Remove um livro |
| `SEARCH` | Busca livros pelo título |
| `STATS` | Exibe estatísticas da biblioteca |
| `ABOUT` | Exibe informações sobre o projeto |
| `N` | Salva os dados e encerra a aplicação |

---

## Tecnologias utilizadas

- **Python 3**
- **JSON** — persistência dos dados
- **OS** — manipulação de arquivos
- **Datetime** — registro das alterações

O projeto não utiliza bibliotecas externas.

---

## Estrutura do projeto

- `somativa_enuk_skoob.py` — código principal
- `biblioteca.json` — arquivo utilizado para persistência dos dados
- `README.md` — documentação do projeto

---

## Estrutura dos dados

Cada livro é armazenado no arquivo `biblioteca.json` com informações como:

- Título
- Autor
- Status de leitura
- Histórico de alterações

O histórico é atualizado automaticamente quando informações de um livro são modificadas.

---

## Como executar

Clone o repositório:

```bash
git clone https://github.com/EnukNogueira/skoob-data-integrator.git
cd skoob-data-integrator
```

Execute a aplicação:

```bash
python somativa_enuk_skoob.py
```

O menu de comandos será apresentado no terminal.

---

## Conceitos praticados

- [x] Estruturas de dados
- [x] Listas
- [x] Funções
- [x] Estruturas condicionais
- [x] Estruturas de repetição
- [x] Manipulação de arquivos
- [x] JSON
- [x] CRUD
- [x] Busca e filtragem
- [x] Registro de histórico

---

## Objetivo do estudo

O projeto foi desenvolvido para praticar Python através da criação de uma aplicação funcional de gerenciamento de dados.

Além dos conceitos de programação, também foi praticada a persistência de informações em arquivos JSON.

---

## Autores

**Enuk Nogueira** — desenvolvimento e implementação

**Guilherme Biassi** — ideias e concepção

[![LinkedIn](https://img.shields.io/badge/linkedin-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/enuknogueira/)

[![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white)](https://github.com/EnukNogueira)
