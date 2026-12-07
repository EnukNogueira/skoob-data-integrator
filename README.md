# Skoob Data Integrator

Fiz este projeto na matéria de Raciocínio Computacional da PUCPR. A primeira ideia não era sobre livros, mas, como eu gosto de ler e uso o Skoob, acabei transformando o exercício num jeito de organizar minhas leituras pelo terminal.

O programa não se conecta ao Skoob. Ele mantém uma biblioteca local, feita com Python e sem bibliotecas externas.

## Pra testar

Com Python 3, rode o [script](somativa_enuk_skoob.py) na raiz do repositório:

```bash
python somativa_enuk_skoob.py
```

Experimente cadastrar um livro com `ADD`, marcar como lido com `UPDATE` e conferir o resultado com `LIST` ou `STATS`. Use `N` pra sair: é nesse momento que as mudanças são gravadas em [biblioteca.json](biblioteca.json).

| Comando | O que faz |
| --- | --- |
| `ADD` | Cadastra um livro pelo título, com autor opcional. |
| `LIST` | Mostra os livros, o status de leitura e o histórico. |
| `UPDATE` | Altera título, autor ou status de leitura. |
| `DELETE` | Remove um livro pelo título. |
| `SEARCH` | Busca por parte do título, sem diferenciar maiúsculas de minúsculas. |
| `STATS` | Mostra o total de livros e a contagem por status. |
| `ABOUT` / `N` | Mostra informações do projeto / salva e sai. |

Cada atualização guarda a data, o título e o status resultante no histórico do livro. Foi a parte em que pratiquei carregar e salvar a mesma estrutura em JSON sem perder o que já estava cadastrado.

**Enuk Nogueira** — desenvolvimento e implementação.  
**Guilherme Biassi** — ideias e concepção.
