# 🛠 Quick scaffold (Node.js)

```
mkdir tree-sitter-app && cd tree-sitter-app
npm init -y
npm i tree-sitter tree-sitter-javascript
mkdir -p src queries bin
```

package.json

```
{
  "name": "tree-sitter-app",
  "version": "0.1.0",
  "type": "commonjs",
  "bin": {
    "tsit": "./bin/tsit"
  },
  "scripts": {
    "ts": "node ./bin/tsit"
  },
  "dependencies": {
    "tree-sitter": "^0.22.6",
    "tree-sitter-javascript": "^0.20.1"
  }
}
```

bin/tsit (CLI entry)

```
#!/usr/bin/env node
require('../src/index.js');
```

```
chmod +x bin/tsit
```

src/index.js

```
const fs = require('fs');
const path = require('path');
const Parser = require('tree-sitter');
const JavaScript = require('tree-sitter-javascript');

function usage() {
  console.log(`tsit <file> [--query queries/<file>.scm] [--watch]
  Examples:
    tsit demo.js
    tsit demo.js --query queries/js-functions.scm
    tsit demo.js --watch
  `);
}

const args = process.argv.slice(2);
if (args.length === 0) { usage(); process.exit(1); }

const file = args[0];
let queryPath = null;
let watch = false;

for (let i = 1; i < args.length; i++) {
  if (args[i] === '--query') queryPath = args[++i];
  else if (args[i] === '--watch') watch = true;
}

if (!fs.existsSync(file)) {
  console.error(`No such file: ${file}`);
  process.exit(1);
}

const parser = new Parser();
parser.setLanguage(JavaScript);

function printTree(tree) {
  // pretty-print with node types & byte ranges
  function walk(node, depth = 0) {
    const ind = '  '.repeat(depth);
    const range = `[${node.startPosition.row + 1}:${node.startPosition.column}–${node.endPosition.row + 1}:${node.endPosition.column}]`;
    console.log(`${ind}${node.type} ${range}`);
    for (let i = 0; i < node.namedChildCount; i++) {
      walk(node.namedChild(i), depth + 1);
    }
  }
  walk(tree.rootNode);
}

function run(filePath) {
  const src = fs.readFileSync(filePath, 'utf8');
  const tree = parser.parse(src);

  console.log(`\n=== Syntax Tree: ${path.basename(filePath)} ===`);
  printTree(tree);

  if (queryPath) {
    const Query = Parser.Query;
    const qText = fs.readFileSync(queryPath, 'utf8');
    const query = new Query(JavaScript, qText);
    const captures = query.captures(tree.rootNode);
    console.log(`\n=== Query: ${path.basename(queryPath)} (${captures.length} captures) ===`);
    for (const cap of captures) {
      const n = cap.node;
      const loc = `${n.startPosition.row + 1}:${n.startPosition.column}`;
      const text = src.slice(n.startIndex, n.endIndex).replace(/\s+/g, ' ').slice(0, 120);
      console.log(`- ${cap.name} @ ${loc} → ${n.type} :: ${text}`);
    }
  }
}

run(file);

if (watch) {
  console.log('\nWatching for changes…');
  fs.watch(file, { persistent: true }, (_, evtFile) => {
    if (!evtFile) return;
    try { run(file); } catch (e) { console.error(e.message); }
  });
}

queries/js-functions.scm

; capture function names and parameters
(
  function_declaration
    name: (identifier) @func.name
    parameters: (formal_parameters) @func.params
)

(
  call_expression
    function: (identifier) @call.name
)
```

Tiny demo file

demo.js

```
function greet(name) { return "Hi " + name; }
greet("Spoon");
```

---

▶️ Run it

### print the syntax tree

```
npx tsit demo.js
```

### run with a Tree-sitter query

```
npx tsit demo.js --query queries/js-functions.scm
```

### live re-parse as you edit the file

```
npx tsit demo.js --watch
```

You’ll see a clean tree of nodes (with ranges), plus query captures like function names and calls.

---

Bonus: one-key launcher in zsh

Add to your ~/.zshrc:

```
tsit() { node "$(npm root -g 2>/dev/null)/tree-sitter-app/bin/tsit" "$@"; }
```

- or just `npm i -g .` inside the project to install the tsit command globally.

---

Where this can go next (pick one and I’ll wire it up)

-	Electron mini-viewer: parse + render the tree in a sidebar; click nodes to highlight source ranges.

- VS Code extension: reuse the same parser + queries to show a “Syntax Tree” panel.

- Krita-style hotkeys: bind Emacs/VS Code keys to jump between captured nodes (e.g., next function, next call).

- Query lab: load/modify .scm queries live and see captures update instantly.
