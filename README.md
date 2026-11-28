# Hackathon SENAI · Cadastro de Imóveis (C#, WPF e MySQL)

Aplicativo desktop feito em dupla no primeiro hackathon de C# do curso Técnico em Desenvolvimento de Sistemas do SENAI. O desafio era montar, com prazo curto, um sistema de imobiliária com banco de dados.

**Equipe:** Arthur Henrique Kochan e Fernando · **Meus commits:** 23 de 30

## O que o sistema faz

- Cadastro de imóveis com localização, área, preço, andares, quartos, banheiros e se é mobiliado.
- Gravação no MySQL com consultas parametrizadas.
- Exibição dos imóveis cadastrados em cards na tela inicial, com paginação.
- Menu lateral e tema escuro.

## Como rodar

1. Instale o MySQL ou o MariaDB na porta `3306`.
2. Crie o banco:

```sql
CREATE DATABASE store;
USE store;

CREATE TABLE houses (
  id INT NOT NULL AUTO_INCREMENT,
  location VARCHAR(255) NOT NULL,
  area VARCHAR(255) NOT NULL,
  price DOUBLE NOT NULL DEFAULT 0,
  floors INT NOT NULL,
  bedrooms INT NOT NULL DEFAULT 1,
  bathrooms INT NOT NULL DEFAULT 1,
  furnished TINYINT(1) NOT NULL DEFAULT 0,
  PRIMARY KEY (id)
) ENGINE = InnoDB;
```

3. Ajuste a `connectionString` em `Desafio_CRUD/global.cs` com o seu usuário e senha do banco.
4. Abra `Desafio_CRUD.slnx` no Visual Studio e rode o projeto.

## Tecnologias

C#, WPF/XAML, MySQL (MySql.Data) e Git/GitHub com trabalho em dupla.

---

Arthur Henrique Kochan · [GitHub](https://github.com/KrathK9722)
