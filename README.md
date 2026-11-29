# Projeto Integrador – Service Desk em Java

Programa de console, feito em **Java**, para registrar e controlar chamados de suporte de TI, desde a abertura até o encerramento.

Projeto Integrador: Laboratório de Programação – Engenharia de Software, Universidade Santo Amaro (UNISA).

**Autor:** Adriano de Moura Silva

## O que o programa faz

O usuário navega por um menu no console e pode:

| Opção | Função |
|-------|--------|
| 1 | Abrir um chamado (solicitante e descrição do problema) |
| 2 | Ver os chamados pendentes e delegar um deles |
| 3 | Atribuir um técnico a um chamado que ainda não tem responsável |
| 4 | Ver os chamados concluídos |
| 5 | Encerrar um chamado que está em progresso |
| 0 | Encerrar o acesso |

Cada chamado recebe um número único e passa por três status:

**Aguardando** → **Em progresso** (quando recebe um técnico) → **Concluído** (quando é encerrado)

Os chamados ficam guardados em uma lista (`ArrayList`) na memória. Ao fechar o programa, os dados são perdidos.

## Ambiente de desenvolvimento

- **Linguagem:** Java 25 (JDK 25)
- **IDE:** Spring Tools for Eclipse
- **Bibliotecas externas:** nenhuma (usa apenas classes que já vêm com o Java, como `ArrayList`, `List`, `Locale` e `Scanner`)

## Estrutura do projeto

```
Projeto_integrador/
└── src/
    ├── application/
    │   └── sistemaChamados.java   # menu e funções do programa (método main)
    └── entities/
        └── chamado.java           # classe que representa um chamado
```

## Como executar

**Pela IDE (Spring Tools for Eclipse):**

1. Importe o projeto como projeto Java.
2. Execute a classe `application.sistemaChamados` como *Java Application*.

**Pelo terminal** (a partir da pasta `Projeto_integrador`, com o JDK instalado):

```
javac -d bin src/entities/chamado.java src/application/sistemaChamados.java
java -cp bin application.sistemaChamados
```

## Limitações

- Os dados não são gravados em arquivo nem em banco de dados.
- Letras digitadas no lugar de números no menu fazem o programa encerrar com erro.
- Não há interface gráfica, login, data e hora ou prioridade dos chamados.
