**English** · [Português](README.pt-BR.md)

# Parser-TDD

**A Java command-line parser that turns benchmark output files into delimited tables, built test-first.**

![Status: completed](https://img.shields.io/badge/status-completed-16a34a)
![University: UnB · TPPE · 2021](https://img.shields.io/badge/university-UnB%20%C2%B7%20TPPE%20%C2%B7%202021-003366)

## Goal

This was a group assignment (October 2021) for the University of Brasília (UnB), Software Engineering, course *Técnicas de Programação em Plataformas Emergentes* (Programming Techniques for Emerging Platforms). The point was not the parser itself but the process: build every feature with **test-driven development** (failing test, make it pass, refactor), then apply catalogued **refactorings** to the finished code.

I built it with [João Gabriel Antunes](https://github.com/flyerjohn).

## What it does

The input is an analysis file split into blocks by lines like `---------- Evolution 0 ----------`, each followed by one value per line (see `assets/analysisTime.out`).

1. The program asks for the input file, a one-character delimiter, the output orientation (`h` or `v`) and the output file.
2. **Horizontal:** each evolution becomes one row, starting with its number: `1;1110;3200;934;...`
3. **Vertical:** the table is transposed, so each evolution becomes a column. Shorter columns are padded with empty cells.
4. The result is written to the output file, and the program prints how many evolutions it found and how many values each one had.

Errors have their own exceptions: `ArquivoNaoEncontradoException`, `DelimitadorInvalidoException`, `OrientacaoInvalidaException` and `EscritaNaoPermitidaException`.

## How we worked

- Each feature was a GitHub issue (#1 read file, #2 delimiter, #3 output path, #4 output orientation, #5 parser, #6 save parsed data) developed on its own feature branch named `[<issue_number>] - Feature name`, then merged into the `Dev` branch.
- The commit history follows the TDD cycle: "failing test", "test passing", "refactoring cycle 1".
- In the second phase we applied named refactorings, each recorded with its origin and impact in the commit message: **Extract Method** (#13), **Replace Method with Method Object** (#14) and **Extract Class**, which moved file reading and writing out of `Parser` into `Persistencia`.

## What I learned

- Writing the test first and letting it drive the API, for example the `setDelimiter`/`setOrientation` validations that came from failing tests.
- Testing failure paths with `@Test(expected = ...)` and custom runtime exceptions.
- Small fixture files (`assets/reducedExample1.out`, `assets/reducedExample2.out`) keep parser tests readable: the expected output fits in one string.
- Refactoring with a safety net: because the tests already existed, extracting `Persistencia` did not change any behavior.
- Splitting work in a pair with issues, feature branches and pull requests.

## Looking back

- `removeInvalidChars` builds a regex directly from the delimiter (`replaceAll(this.delimiter + "$", "")`). A regex character such as `|` or `.` would break the output. Today I'd use `Pattern.quote`, and add a test for it.
- The validation in `setDelimiter` and `setOrientation` is tested, but `Main` passes `charAt(0)` straight to the constructor, so the program never uses it. Any orientation other than `v` silently becomes horizontal.
- `FileHandlerTests` writes `teste` to `assets/final.out`, so running the tests overwrites the sample output in the repo. Tests should write to a temporary file.

## Stack

Java 17 · JUnit 4 · IntelliJ IDEA

## Run locally

Requires JDK 17. Run from the repo root, since the tests use paths relative to it.

```bash
javac -d build src/*.java
java -cp build Main
```

When asked, you can use `assets/analysisTime.out` as the input file, `;` as the delimiter, `v` or `h` as the orientation and any path as the output file.

The tests (`tests/`) use JUnit 4.13.1. The project is an IntelliJ module (`Parser-TDD.iml`), so the easiest way to run them is to open the folder in IntelliJ and run the `tests` directory.
