# Ruby One

<p align="center">
  <a href="../README.md"><img src="https://img.shields.io/badge/PT-Português-6b7280?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="README.md"><img src="https://img.shields.io/badge/EN-English-1D4ED8?style=for-the-badge" alt="English"></a>
</p>

<p align="center">
  <a href="https://www.pensarbem.com.br/ruby-one"><img src="../docs/covers/ruby-one.jpg" alt="Capa Ruby One" width="280"></a>
</p>


From the first `puts` to a contract in production. A system that must not lose the clause — objects, persistence, the screen, deploy.

<p align="center">
  [![Preview](https://img.shields.io/badge/Pensar_Bem-preview-009739?style=for-the-badge)](https://www.pensarbem.com.br/ruby-one)
  [![Amazon](https://img.shields.io/badge/Amazon-buy-FF9900?style=for-the-badge)](https://www.amazon.com.br/dp/B0H3BQVLQ5)
</p>

## Architecture

```mermaid
flowchart LR
  CONTRATO[Contrato] --> APP[App Ruby]
  APP --> DB[(Banco)]
```


## How to follow the book

The e-book teaches; this folder lets the program run. Open `../pt`, build the image and start a shell. Each chapter has an examples folder — the file **as it stood at that point in the story**, not the finished system.

```bash
cd ../pt
docker build -t book .
docker run --rm -it -v "${PWD}:/projeto" book bash
```

In PowerShell the volume is `"${PWD}:/projeto"`. The final project, when present, is the whole system at the last chapter — useful once you have built the pieces.


Portuguese sources live in [`pt/`](../pt/). Chapter folders follow the book; `projeto-final/`, when present, is the system at the last chapter.

## How this book connects

- **[SQL One](../../sql-one/en/README.md)** — the contract's database
- **[Docker One](../../docker-one/en/README.md)** — deploy
- **[PHP One](../../php-one/en/README.md)** — another web path with a similar story

## License

Companion code is MIT (Thiago Nogueira / Editora Pensar Bem). Book text, covers and art belong to the publisher.

— [Editora Pensar Bem](https://www.pensarbem.com.br) · [technology catalog](https://www.pensarbem.com.br/tecnologia)
