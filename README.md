# ts-model-checker

[![version](https://img.shields.io/npm/v/@ts-model-checker/core?style=flat&colorA=004D40&colorB=004D40)](https://npmjs.com/package/@ts-model-checker/core)
[![downloads](https://img.shields.io/npm/dt/@ts-model-checker/core.svg?style=flat&colorA=004D40&colorB=004D40)](https://npmjs.com/package/@ts-model-checker/core)

A TLA+-style formal model checker in TypeScript with an eval-free AST evaluator, BFS state-space explorer, Tarjan SCC liveness checker, TLA+ & JSON import/export, and a visual no-code React UI.

![Template verification demo](./example.gif)

## Packages

- `@ts-model-checker/core` [![version](https://img.shields.io/npm/v/@ts-model-checker/core?style=flat&colorA=004D40&colorB=004D40)](https://npmjs.com/package/@ts-model-checker/core) [![downloads](https://img.shields.io/npm/dt/@ts-model-checker/core.svg?style=flat&colorA=004D40&colorB=004D40)](https://npmjs.com/package/@ts-model-checker/core) — Pure formal engine (AST validator, evaluator, BFS model checker, liveness checker, trace validator, `.tla`/`.cfg` & JSON import/export).
- `@ts-model-checker/worker` [![version](https://img.shields.io/npm/v/@ts-model-checker/worker?style=flat&colorA=004D40&colorB=004D40)](https://npmjs.com/package/@ts-model-checker/worker) [![downloads](https://img.shields.io/npm/dt/@ts-model-checker/worker.svg?style=flat&colorA=004D40&colorB=004D40)](https://npmjs.com/package/@ts-model-checker/worker) — Web Worker wrapper with progress updates and `AbortSignal` support.
- `@ts-model-checker/react` [![version](https://img.shields.io/npm/v/@ts-model-checker/react?style=flat&colorA=004D40&colorB=004D40)](https://npmjs.com/package/@ts-model-checker/react) [![downloads](https://img.shields.io/npm/dt/@ts-model-checker/react.svg?style=flat&colorA=004D40&colorB=004D40)](https://npmjs.com/package/@ts-model-checker/react) — Visual React Flow editor, structured expression builder, properties panel, and time-travel `TracePlayer`.

## Installation

```bash
# Headless verification & CI
pnpm add @ts-model-checker/core

# Visual editor + Web Worker
pnpm add @ts-model-checker/core @ts-model-checker/worker @ts-model-checker/react @xyflow/react lucide-react
```

## Quick Start

### 1. Headless Verification (`@ts-model-checker/core`)

```ts
import { verifySpec, transpileToTla, parseTlaToSpec, type VisualSpecIR } from "@ts-model-checker/core";

const spec: VisualSpecIR = {
  schemaVersion: 1,
  moduleName: "Counter",
  variables: [{ name: "count", type: "number" }],
  initialStates: [{ count: 0 }],
  actions: [
    {
      id: "inc",
      name: "Increment",
      guard: {
        kind: "BinaryOp",
        op: "<",
        left: { kind: "Var", name: "count" },
        right: { kind: "Literal", value: 3 },
      },
      effects: [
        {
          targetVar: "count",
          expression: {
            kind: "BinaryOp",
            op: "+",
            left: { kind: "Var", name: "count" },
            right: { kind: "Literal", value: 1 },
          },
        },
      ],
    },
  ],
  invariants: [
    {
      id: "non_negative",
      description: "count >= 0",
      predicate: {
        kind: "BinaryOp",
        op: ">=",
        left: { kind: "Var", name: "count" },
        right: { kind: "Literal", value: 0 },
      },
    },
  ],
  livenessProperties: [],
  terminalCondition: {
    kind: "BinaryOp",
    op: "==",
    left: { kind: "Var", name: "count" },
    right: { kind: "Literal", value: 3 },
  },
};

const result = verifySpec(spec);
console.log(result.status); // "PASSED"

const { tlaFileContent, cfgFileContent } = transpileToTla(spec);
```

### 2. Visual Editor (`@ts-model-checker/react`)

```tsx
import { useState } from "react";
import "@xyflow/react/dist/style.css";
import "@ts-model-checker/react/styles.css";
import { createBlankSpec } from "@ts-model-checker/core";
import { FormalCanvas, PropertiesPanel, useModelChecker } from "@ts-model-checker/react";

export function ModelStudio() {
  const [spec, setSpec] = useState(() => createBlankSpec("MySystem"));
  const { verify, result } = useModelChecker();

  return (
    <div>
      <button onClick={() => verify(spec)}>Verify</button>
      <FormalCanvas spec={spec} onChange={setSpec} />
      <PropertiesPanel spec={spec} onChange={setSpec} />
      {result && <pre>{JSON.stringify(result, null, 2)}</pre>}
    </div>
  );
}
```

### 3. Run the Local Playground

```bash
pnpm install
pnpm dev
```

## Saved Models & Output Files (`models/`)

When you click **Save Model** or **Verify Model** in the playground (or run verification via the agent skill), outputs are saved locally in `models/<project>/` (git-ignored):

- **`<Model>.formal.json`** — The **input specification** (`VisualSpecIR`: variables, actions, invariants, liveness). Import this file back into the visual studio (**Import → JSON**).
- **`<Model>.report.json`** — The **verification output** (`VerificationResult`: status, explored states/transitions, and shortest counterexample trace).
- **`<Model>.tla` / `<Model>.cfg`** — Transpiled TLA+ module and TLC configuration.
- **`REPORT.md`** — Consolidated human-readable summary table (`Module | Model | Result | Key Finding`) across all models in a project.

See [docs/tutorial.md](./docs/tutorial.md) for a step-by-step guide, built-in templates, and real-world use cases.

## Contributing

Contributions are welcome! Feel free to open issues or submit pull requests.
