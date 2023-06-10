# Overview

This document describes the architecture of the `fresha-openapi-lint` tool.

# Key parts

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
      /jsonapi
      /openapi
    api.ts
    cli.ts
    types.ts
```

- `bin/fresha-openapi-lint.js` - this file is run by `npx fresha-openap-lint`. All it does is to require `build/cli.js` (the transpiled version of the `src/cli.ts`)
- `src/api.ts` - This is what gets required by `import '@fresha/openapi-lint';`, it exports the public API of the linter.
- `src/cli.ts` - This is linter CLI. It:
    1. parses the command line
    2. loads linter configuration file and initializes a `LinterConfig` object
    3. constructs `Linter` and `LintResult` objects
    4. reads OpenAPI documents specified in the command line, and invokes `Linter.run` method on each of them
    5. creates a `ResultFormatter` instance and formats the linter result
- `src/types.ts` - contains public types used in this package
- `src/linter` - contains implementation of the linter functionality
- `src/rules` - contains built-in rules and rulesets
    - `src/rules/openapi` - generic OpenAPI 3.x rules
    - `src/rules/jsonapi` - generic JSON:API rules
    - `src/rules/fresha` - rules specific to Fresha

# Public types

```ts
// if errors are present
type RuleSeverity = 'error' | 'warning';

// these are passed to rules at the time of construction
interface RuleOptions {
  autoFix?: boolean; // should rule automatically fix stuff when run with --fix option
  severity?: RuleSeverity | false; // false disables this rule
}

// tests a single aspect of API documents
interface Rule {
  readonly id: string; // human-readable ID, must be unique
  readonly autoFixable: boolean; // can this rule automatically fix issues ?
  readonly severity: RuleSeverity; // how severely we treat issues from this rule

  run(openapi: OpenAPI, result: LintResult): boolean;
}

// a set of logically related rules
interface Ruleset {
  readonly id: string; // human-readable ID, must be unique
  readonly rules: ReadonlyArray<Rule>; // rules that will be applied

  run(openapi: OpenAPIModel, result: LintResult, config: LinterConfig): void;
}

interface LinterConfig {
  autoFix?: boolean;
  verbose?: boolean;

  // combined rules and rulesets
  rules(): IterableIterator<Rule>;
}

interface Linter {
  run(openapi: OpenAPIModel);
  print(formatter: ResultFormatter): void;
}

interface LinterIssue {
  readonly ruleId: string; 
  readonly severity: RuleSeverity;
  readonly file: string;
  readonly line: number;
  readonly pointer: JSONPointer;
  readonly message: string;
  readonly link: URLString;
}

interface LintResult {
  readonly issueCount: number;
  issues(): IterableIterator<LinterIssue>;

  addError(message: string): LinterIssue;
  addWarning(message: string): LinterIssue;
}

interface ResultFormatter {
  print(result: LintResult): void;
}
```

# Command line options

- `--config <FILE>` - path to the configuration file
- `--verbose` - prints more information
- `--fix` - automatically fix problems
- `--format <NAME>` - use specified output format
- `--help` - show help
- `--version` - show package version
- `--init` - initializes a configuration wizard that helps to create a config file
- `--max-warnings <N>` - minimal number of warnings to trigger non-zero exit code
- `--print-config` - prints configuration used
