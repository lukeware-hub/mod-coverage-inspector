# mod-coverage-inspector

[English](README.md) | Português

Um mod do Claude Code que mostra a saúde dos testes do seu projeto numa faixa acima do prompt e a atualiza toda vez
que o agente roda os testes.

Funciona com qualquer linguagem. Ele não roda os seus testes e não os altera: quando o agente roda um comando de
teste, o mod lê o que o executor deixou para trás (relatórios de cobertura e de resultado) e o final da saída do
comando.

## Sumário

- [Como funciona](#como-funciona)
- [O que você vê](#o-que-você-vê)
- [Requisitos](#requisitos)
- [Instalação](#instalação)
- [Como usar](#como-usar)
- [O que cada linha significa](#o-que-cada-linha-significa)
- [Relatórios que ele lê](#relatórios-que-ele-lê)
- [Configurações](#configurações)
- [Atualizar e desinstalar](#atualizar-e-desinstalar)
- [Nome antigo: coverage-inspector](#nome-antigo-coverage-inspector)
- [Se algo der errado](#se-algo-der-errado)
- [Limites](#limites)
- [Privacidade e segurança](#privacidade-e-segurança)
- [Desenvolver e testar](#desenvolver-e-testar)

## Como funciona

1. **Observa.** O agente roda um comando pela ferramenta Bash ou PowerShell. O mod observa as linhas da conversa (a
   linha tool_use e depois a linha tool_result), então nunca fica na frente da ferramenta: o Bash mantém a saída ao
   vivo e o modo em segundo plano.
2. **Lê.** Se o comando é de teste, o mod procura no repositório os arquivos de relatório escritos durante a
   execução e os lê. Sem relatório de resultado, a linha de totais que o executor imprimiu (Jest, Vitest, pytest,
   `cargo test`, `dotnet test`, `go test`, RSpec, Maven) dá as contagens. Sem nada para ler, a faixa avisa e não
   mostra número que não possa comprovar.
3. **Compara.** Nas execuções com cobertura, ele também roda `git diff -U0 HEAD` para ver quais das linhas que você
   mudou estão cobertas, e confere se algum arquivo mudou depois da execução.
4. **Desenha.** A faixa acima do prompt é atualizada.

## O que você vê

Uma faixa acima do prompt, desenhada como as faixas do Session Inspector e do Git Inspector e empilhada logo acima
do Git Inspector. No terminal é uma tabela com borda; no desktop, linhas de cartões. Quando a faixa fica baixa
demais, `Trend`, `Slow`, `Flaky` e `Command` saem primeiro.

Uma ilustração do layout (a largura das colunas se adapta ao terminal):

```
╭────────────────────────────────────────────────────────────────────────────────╮
│ Coverage Inspector                                    vitest   ● failed 14:02 │
│          ╭─────────────────────┬──────────────────────┬──────────────────────╮ │
│ Run      │ runner vitest       │ took 12 s            │ scope full           │ │
│          ├─────────────────────┴──────────────────────┴──────────────────────┤ │
│ Command  │ npx vitest run --coverage                                         │ │
│          ├──────────────┬───────────────┬─────────────────┬──────────────────┤ │
│ Tests    │ total 148    │ passed 146    │ failed 2        │ skipped 0        │ │
│          ├──────────────┴─┬─────────────┴───┬─────────────┴──────────────────┤ │
│ Coverage │ lines 87.4% ▲1.2 │ branches 71%  │ functions 90.2%                │ │
│          ├────────────────┴─┬───────────────┴────┬───────────────────────────┤ │
│ Patch    │ changed lines 18/24 75% │ uncovered 6 │ worst src/auth.ts (4)       │ │
│          ├──────────────────┴─────┴──────────────┴───────────────────────────┤ │
│ Failing  │ auth > rejects an expired token  src/auth.test.ts:42  +1 more     │ │
│          ├───────────────────────────────────────────────────────────────────┤ │
│ Next     │ fix 2 failing tests, then cover 6 changed lines in src/auth.ts    │ │
│          ╰───────────────────────────────────────────────────────────────────╯ │
╰────────────────────────────────────────────────────────────────────────────────╯
```

Antes de qualquer execução de teste, a faixa diz "no test run yet, the band reads each run the agent makes" (ainda
não houve teste; a faixa lê cada execução do agente). Isso é normal.

## Requisitos

| precisa de | para quê |
|------------|----------|
| [Claude Code](https://claude.com/claude-code) com suporte a plugins (uma versão que tenha `claude plugin`) | o mod roda dentro dele |
| Um terminal com pelo menos 5 linhas de altura | abaixo disso a faixa esconde a moldura e mantém as linhas |
| O seu executor de testes com cobertura ligada | a faixa precisa de um relatório em disco para mostrar os números de cobertura |

O mod não tem dependências de execução, não usa rede e não precisa de build.

## Instalação

**Opção A: dentro do Claude Code** (digite na caixa de mensagem):

```
/plugin marketplace add lukeware-hub/mod-coverage-inspector
/plugin install mod-coverage-inspector@mod-coverage-inspector
```

**Opção B: pelo terminal:**

```
claude plugin marketplace add lukeware-hub/mod-coverage-inspector
claude plugin install mod-coverage-inspector@mod-coverage-inspector
```

Para definir as opções já na instalação, acrescente `--config coverageTarget=80` (veja
[Configurações](#configurações)).

**Opção C: peça ao Claude.** Diga: "instala o plugin mod-coverage-inspector do marketplace
lukeware-hub/mod-coverage-inspector". O Claude roda os comandos da opção B.

Depois **abra uma sessão nova do Claude Code** (ou digite `/reload-plugins`) para o mod carregar. Para conferir, rode
`claude plugin list`: deve aparecer `mod-coverage-inspector@mod-coverage-inspector`, ativo.

## Como usar

1. Num projeto, peça ao Claude Code para rodar os testes (por exemplo `npm test`, `pytest` ou `go test ./...`).
2. Quando os testes terminam, a faixa **Coverage Inspector** aparece acima da faixa do Git Inspector com o resultado.
3. Para ver números reais de cobertura, rode os testes com cobertura ligada (`--coverage`, `--cov`, `-coverprofile`).

| você faz | você recebe |
|----------|-------------|
| Pede ao Claude para rodar `npm test` ou `pytest --cov` | a faixa se atualiza com contagens, cobertura e o próximo passo |
| Digita `/coverage` | o mod lê agora os relatórios mais novos do disco e atualiza a faixa, para testes que você rodou fora da sessão |
| Pergunta ao Claude "como estão os testes?" | o Claude chama a ferramenta `coverage_status` e lê os mesmos dados em JSON |
| Edita código depois de uma execução | a faixa marca os números como desatualizados |

Comandos de teste que ele conhece: scripts npm, pnpm, yarn e bun chamados `test` ou `coverage`, vitest, jest, mocha,
playwright, cypress, deno, pytest, tox, nox, `coverage run`, go, dotnet, Maven, Gradle, cargo (test, nextest,
llvm-cov, tarpaulin), rspec, rails, phpunit, pest, flutter, dart, ctest, swift, mix, sbt e `make test`. Acrescente os
seus nas configurações.

## O que cada linha significa

- **Run**: o executor, quanto tempo levou e o escopo. `full` é o projeto inteiro; `partial` é um arquivo, uma pasta
  ou um filtro de nome (um palpite a partir do comando, na cor de aviso). Uma execução parcial nunca vira a base para
  a variação da cobertura.
- **Command**: o comando que rodou, cortado no meio quando é longo.
- **Tests**: total, passaram, falharam e pulados. Os pulados aparecem porque uma contagem crescente de pulados
  esconde risco.
- **Coverage**: linhas, ramos e funções em porcentagem, e `▲`/`▼` a variação desde a última execução completa. Com
  uma meta definida, as linhas ficam na cor de aviso abaixo dela.
- **Patch**: quantas das linhas que você mudou desde o último commit (`git diff -U0 HEAD`) os testes executaram,
  quantas não, e o arquivo com mais linhas sem cobertura. Só contam as linhas que algum relatório conhece; um arquivo
  mudado que nenhum relatório cita (um documento, um teste, um arquivo que o executor ignora) fica de fora, não é
  contado como sem cobertura.
- **Failing**: o primeiro teste que falhou, com arquivo e linha quando o relatório tem, e quantos mais.
- **Slow**: o teste mais lento e o tempo dele (aviso a partir de 5 s).
- **Flaky**: testes que alternaram entre passar e falhar pelo menos duas vezes nos últimos dez resultados.
- **Trend**: as últimas execuções em barras, para a cobertura e para a taxa de aprovação.
- **Stale**: arquivos que mudaram depois que a última execução terminou, então os números podem não descrever mais o
  código.
- **Next**: o que fazer, em ordem: consertar testes que falham, cobrir linhas mudadas, chegar à meta, rodar de novo.
- **Note** ou **Error**: o que deu errado na leitura, em palavras simples.

## Relatórios que ele lê

| Tipo | Arquivos | Escrito por |
| --- | --- | --- |
| LCOV | `lcov.info`, `*.lcov` | c8, nyc, vitest, jest, Dart, Rust llvm-cov, gcov, lcov |
| Cobertura | `cobertura*.xml`, `coverage*.xml` | coverage.py, pytest-cov, coverlet (.NET), muitas ferramentas de CI |
| JaCoCo | `jacoco*.xml` | Maven e Gradle (Java, Kotlin, Scala) |
| Istanbul | `coverage-final.json`, `coverage-summary.json` | nyc, c8, vitest, jest |
| coverage.py | `coverage.json` | `coverage json` |
| Go | `cover.out`, `coverage.out`, `coverage.txt` | `go test -coverprofile` |
| JUnit XML | `junit*.xml`, `TEST-*.xml`, `results.xml` | pytest, jest-junit, vitest, surefire, Gradle, go-junit-report, rspec, phpunit |
| TRX | `*.trx` | `dotnet test --logger trx` |

## Configurações

| Opção | Significado |
| --- | --- |
| `testCommands` | Expressões regulares separadas por vírgula para comandos de teste que a lista embutida não conhece, como `^\./ci\.sh, make verify`. Comparadas com cada parte de um comando composto. |
| `coverageTarget` | A cobertura de linhas que o projeto deve alcançar, em porcentagem. `0` desliga a meta. |

Para mudar as opções depois, digite `/plugin configure mod-coverage-inspector@mod-coverage-inspector` no Claude Code.

## Atualizar e desinstalar

Atualizar (depois abra uma sessão nova):

```
claude plugin marketplace update mod-coverage-inspector
claude plugin update mod-coverage-inspector@mod-coverage-inspector
```

Desinstalar:

```
claude plugin uninstall mod-coverage-inspector@mod-coverage-inspector
claude plugin marketplace remove mod-coverage-inspector
```

## Nome antigo: coverage-inspector

Até a versão 0.1.5 este mod se chamava `coverage-inspector`. Se você instalou com esse nome, tire a instalação
antiga e instale de novo com os comandos acima:

```
claude plugin uninstall coverage-inspector@coverage-inspector
claude plugin marketplace remove coverage-inspector
```

O mod é o mesmo; só o nome do plugin mudou.

## Se algo der errado

- **A faixa não aparece:** digite `/reload-plugins` e confira `claude plugin list`. A faixa precisa de um terminal
  com pelo menos 5 linhas de altura.
- **"Marketplace file not found" ou "not found in marketplace":** rode primeiro a linha `marketplace add` e confira
  se digitou `lukeware-hub/mod-coverage-inspector` exatamente.
- **A faixa diz "no coverage report":** a sua execução de testes não escreveu relatório. Ligue a cobertura no seu
  executor (`--coverage`, `--cov`, `-coverprofile`).
- **Nada acontece depois de rodar testes:** o comando pode não estar na lista embutida. Acrescente na opção
  `testCommands`, por exemplo `make verify`.
- **A faixa aparece duas vezes ou uma linha se repete:** o mod está carregado de dois lugares. Fique com um e rode
  `/reload-plugins`.
- **Para testar a partir de uma cópia local, sem instalar:** `claude --plugin-dir .` dentro da pasta do repositório.

## Limites

- Ele vê os comandos que o agente roda pelo Bash ou PowerShell, não os testes que você roda em outro terminal. Use
  `/coverage` depois desses.
- A cobertura precisa de um relatório em disco: ligue a cobertura no seu executor (`--coverage`, `--cov`,
  `-coverprofile`, JaCoCo, coverlet) e deixe-o escrever um dos formatos acima.
- Um comando que inicia testes em segundo plano é acompanhado até os relatórios aparecerem, por até dez minutos.
- Ele olha no máximo sete pastas de profundidade, ignora `node_modules`, `.git`, `vendor`, ambientes virtuais e
  caches de build, e lê no máximo os 40 relatórios mais novos de uma execução.
- O histórico por teste (para os instáveis) guarda os últimos dez resultados de no máximo 300 testes que já falharam.

As [notas de release](https://github.com/lukeware-hub/mod-coverage-inspector/releases) dizem o que mudou em cada
versão.

## Privacidade e segurança

- Ele nunca altera um arquivo do projeto, um branch, um commit ou a árvore de trabalho, nunca roda os seus testes e
  nunca bloqueia nem altera uma chamada de ferramenta.
- Não usa rede.
- Ele guarda, no armazenamento próprio do mod dentro da pasta de configuração do Claude Code, por raiz de projeto:
  das últimas 20 execuções só o horário, a cobertura de linhas, a taxa de aprovação e o escopo; o resumo da última
  execução; e os últimos dez resultados dos testes que já falharam. Nunca guarda a saída de um comando, o ambiente,
  conteúdo de arquivos nem conteúdo de relatórios. A linha de comando é guardada como foi digitada, então não coloque
  segredo nos argumentos de um comando de teste.
- O Git roda com `GIT_OPTIONAL_LOCKS=0`, `GIT_TERMINAL_PROMPT=0` e `LC_ALL=C`, sem shell, e para depois de 20
  segundos.
- Os padrões de `testCommands` só são comparados com o texto do comando; nunca são executados.

Veja o `SECURITY.md` para a lista completa e como relatar uma vulnerabilidade.

## Desenvolver e testar

```
claude plugin validate .
claude plugin test .
bun run coverage
```

- `claude plugin test .` roda os testes dentro do Claude Code, contra o motor real.
- `bun run coverage` roda os mesmos fontes no [Bun](https://bun.sh) com pequenos substitutos do motor
  (`bun-tests/shim.ts` e `bun-tests/fake.ts`) e mostra a cobertura de cada arquivo de `hooks/`. O Bun mede cobertura
  de linhas e de funções, não de ramos. Hoje está em 100% das duas.
- `tsc -p .` confere os tipos do mod depois que o Claude Code o carrega e escreve os tipos em
  `.claude-plugin/types/`.

## Licença

MIT
