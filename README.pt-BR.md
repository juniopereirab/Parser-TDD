[English](README.md) · **Português**

# Parser-TDD

**Um parser de linha de comando em Java que transforma arquivos de saída de benchmarks em tabelas delimitadas, construído com os testes primeiro.**

![Status: concluído](https://img.shields.io/badge/status-conclu%C3%ADdo-16a34a)
![Universidade: UnB · TPPE · 2021](https://img.shields.io/badge/universidade-UnB%20%C2%B7%20TPPE%20%C2%B7%202021-003366)

## Objetivo

Este foi um trabalho em grupo (outubro de 2021) da Universidade de Brasília (UnB), Engenharia de Software, na disciplina *Técnicas de Programação em Plataformas Emergentes*. O foco não era o parser em si, mas o processo: construir cada funcionalidade com **desenvolvimento orientado a testes** (teste falhando, fazer passar, refatorar) e depois aplicar **refatorações** catalogadas ao código pronto.

Fiz o trabalho com o [João Gabriel Antunes](https://github.com/flyerjohn).

## O que ele faz

A entrada é um arquivo de análise dividido em blocos por linhas como `---------- Evolution 0 ----------`, cada uma seguida de um valor por linha (veja `assets/analysisTime.out`).

1. O programa pede o arquivo de entrada, um delimitador de um caractere, a orientação da saída (`h` ou `v`) e o arquivo de saída.
2. **Horizontal:** cada evolução vira uma linha, começando pelo seu número: `1;1110;3200;934;...`
3. **Vertical:** a tabela é transposta, então cada evolução vira uma coluna. Colunas mais curtas são completadas com células vazias.
4. O resultado é gravado no arquivo de saída, e o programa mostra quantas evoluções encontrou e quantos valores cada uma tinha.

Os erros têm exceções próprias: `ArquivoNaoEncontradoException`, `DelimitadorInvalidoException`, `OrientacaoInvalidaException` e `EscritaNaoPermitidaException`.

## Como trabalhamos

- Cada funcionalidade virou uma issue no GitHub (#1 leitura do arquivo, #2 delimitador, #3 caminho de saída, #4 orientação da saída, #5 parser, #6 salvar os dados) desenvolvida em uma feature branch própria com o padrão `[<numero_da_issue>] - Nome da funcionalidade`, e depois integrada na branch `Dev`.
- O histórico de commits segue o ciclo do TDD: "teste falhando", "teste passando", "refatoração ciclo 1".
- Na segunda fase aplicamos refatorações com nome, cada uma registrada com origem e impactos na mensagem de commit: **Extrair Método** (#13), **Substituir Método por Objeto-Método** (#14) e **Extrair Classe**, que tirou a leitura e a escrita de arquivos do `Parser` e levou para `Persistencia`.

## O que aprendi

- Escrever o teste antes e deixar que ele defina a API, como nas validações de `setDelimiter`/`setOrientation`, que surgiram de testes falhando.
- Testar os caminhos de erro com `@Test(expected = ...)` e exceções de runtime próprias.
- Arquivos de exemplo pequenos (`assets/reducedExample1.out`, `assets/reducedExample2.out`) deixam os testes do parser legíveis: a saída esperada cabe em uma string.
- Refatorar com rede de segurança: como os testes já existiam, extrair a `Persistencia` não mudou nenhum comportamento.
- Dividir o trabalho em dupla com issues, feature branches e pull requests.

## Olhando para trás

- O `removeInvalidChars` monta uma regex direto a partir do delimitador (`replaceAll(this.delimiter + "$", "")`). Um caractere especial de regex, como `|` ou `.`, quebraria a saída. Hoje eu usaria `Pattern.quote` e escreveria um teste para isso.
- A validação de `setDelimiter` e `setOrientation` tem testes, mas o `Main` passa o `charAt(0)` direto para o construtor, então o programa nunca a usa. Qualquer orientação diferente de `v` vira horizontal sem aviso.
- O `FileHandlerTests` grava `teste` em `assets/final.out`, então rodar os testes sobrescreve a saída de exemplo do repositório. Os testes deveriam escrever em um arquivo temporário.

## Stack

Java 17 · JUnit 4 · IntelliJ IDEA

## Rodando localmente

Precisa do JDK 17. Rode a partir da raiz do repositório, porque os testes usam caminhos relativos a ela.

```bash
javac -d build src/*.java
java -cp build Main
```

Quando o programa pedir, você pode usar `assets/analysisTime.out` como arquivo de entrada, `;` como delimitador, `v` ou `h` como orientação e qualquer caminho como arquivo de saída.

Os testes (`tests/`) usam o JUnit 4.13.1. O projeto é um módulo do IntelliJ (`Parser-TDD.iml`), então o jeito mais simples de rodá-los é abrir a pasta no IntelliJ e executar o diretório `tests`.
