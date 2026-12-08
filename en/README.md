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
  <a href="https://www.pensarbem.com.br/ruby-one"><img src="https://img.shields.io/badge/Preview-Pensar_Bem-009739?style=for-the-badge" alt="Preview"></a>
  <a href="https://www.amazon.com.br/dp/B0H3BQVLQ5"><img src="https://img.shields.io/badge/Amazon-buy-FF9900?style=for-the-badge" alt="Amazon"></a>
</p>

## Architecture

```mermaid
flowchart LR
  CONTRATO[Contrato] --> APP[App Ruby]
  APP --> DB[(Banco)]
```


## Run this

The book is at pensarbem.com.br. This folder is the lab: code from each page, in chapter order. Open `../pt`, build the image, start a shell.

```bash
cd ../pt
docker build -t book .
docker run --rm -it -v "${PWD}:/projeto" book bash
```

In PowerShell the volume is `"${PWD}:/projeto"`. If `projeto-final/` (or `projeto/`) is there, that is the system at the last chapter.


Portuguese sources are in [`pt/`](../pt/). `capitulos/` follows the book. `projeto-final/`, if it's there, is the system at the last chapter.

## How this book connects

- **[SQL One](../../sql-one/en/README.md)** — the contract's database
- **[Docker One](../../docker-one/en/README.md)** — deploy
- **[PHP One](../../php-one/en/README.md)** — another web path with a similar story

## License

Companion code is MIT (Thiago Nogueira / Editora Pensar Bem). Book text, covers and art belong to the publisher.

— [Editora Pensar Bem](https://www.pensarbem.com.br) · [technology catalog](https://www.pensarbem.com.br/tecnologia)
