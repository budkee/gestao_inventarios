# estudos/ufms/estrutura_de_dados/gestao_inventarios — Gestão de Inventários

> Trabalho de Estrutura de Dados (UFMS): gestão de inventários em C, com Dockerfile e Makefile.

**Status:** `pausado` (trabalho acadêmico concluído) · **Domínio/cliente:** acadêmico (UFMS, Estrutura de Dados) · **Herança:** submódulo de `estudos`

## O que é / Para que serve

Implementação em C de um sistema de gestão de inventários (disciplina de Estrutura de Dados). Pode ser compilado localmente ou via Docker.

## Features e status

- [x] Implementação em C (`main.c`)
- [x] `Makefile` (`make compile`, `make run`)
- [x] `Dockerfile` para compilar/executar em container

## Stack

- C (gcc)
- Docker (imagem base de build C) / Make

## Como instalar e executar (Docker)

```sh
# via Docker
docker build -t gestao-inventarios .
docker run --rm -it gestao-inventarios
```

Execução local (sem Docker):

```sh
make compile
make run
# ou: gcc -o sistema main.c && ./sistema
```

## Estrutura do repo

```text
gestao_inventarios/
├── main.c
├── Dockerfile
├── makefile
└── README.md
```

## Pendências / próximos passos

- [ ] Confirmar o comando CMD/ENTRYPOINT do Dockerfile (garantir execução interativa quando aplicável).

## Links

- Repositório: https://github.com/budkee/gestao_inventarios
