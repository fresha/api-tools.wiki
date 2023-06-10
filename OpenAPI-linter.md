# Overview

This document describes the architecture of the `fresha-openapi-lint` tool.

```yaml
/openapi-lint
  /bin
    fresha-openapi-lint.js
  /src
    /linter
      Linter.ts
      LinterConfig.ts
      LintResult.ts
      ResultFormatter.ts
    /rules
      /fresha
        index.ts
      /jsonapi
        index.ts
      /openapi
        index.ts
    api.ts
    index.ts
    types.ts
```

# Key parts

## bin/fresha-openapi-lint.js

entry point for `npx`.

## src/api.ts

This is entry point for linter API. This is what gets required by `import '@fresha/openapi-lint';`. 
The module exposes the `Configuration`, the `Linter` and the `LintResult`.

## src/index.ts

This is an entry point for linter CLI. It:

- parses the command line
- constructs a `Configuration` object (either default or loads its content from a file)
- constructs `Linter` and `LintResult` objects
- reads schemas specified in the command line, and invokes `Linter.run` method on each of them
- formats the `LintResult` object using specific formatter

## src/types.ts

Contains public types used in this package. Most notably, includes:

```ts
type RuleSeverity = 'error' | 'warning';

interface RuleOptions {
  autoFix?: boolean;
  severity?: RuleSeverity | false;
}

interface Rule {
  readonly id: string;
  readonly autoFixable: boolean;
  readonly severity: RuleSeverity;

  run(openapi: OpenAPI, result: LintResult): boolean;
}

interface Ruleset {
  readonly id: string;
  readonly rules: ReadonlyArray<Rule>;

  run(openapi: OpenAPIModel, result: LintResult, config: LinterConfig): void;
}

interface LinterConfig {}

interface Linter {
  run(openapi: OpenAPIModel);
  print(formatter: ResultFormatter): void;
}

interface LintResult {
  readonly count: number;
  
  addError(message: string): void;
  addWarning(message: string): void;
}

interface ResultFormatter {
  printError(): void;
  printWarning(): void;
  printSummary(): void;
}
```

## src/linter

Contains implementations of linter, lint result and linter configuration classes.

## src/rules

Contains built-in rules and rulesets
