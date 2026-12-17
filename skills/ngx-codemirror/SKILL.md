---
name: ngx-codemirror
description: Build code editors in Angular with `@obsidiancodes/ngx-codemirror`, the CodeMirror 6 adapter. Use when code imports `@obsidiancodes/ngx-codemirror` or any of its entry points (`/forms`, `/diff/unified`, `/diff/split`, `/search`, `/lint`, `/autocomplete`, `/language`, `/i18n`), or when the user wants a code editor, diff view or CodeMirror panel, tooltip, lint, completion or search UI in an Angular 22+ app.
---

# ngx-codemirror

Angular adapter for CodeMirror 6: config through DI, state as signals, Angular templates for specific parts of CodeMirror's UI. Not an abstraction layer: extensions, commands and types come from `@codemirror/*`, unchanged.

Docs index for agents: https://ngx-codemirror.obsidiancodes.com/llms.txt (whole site in one file: `/llms-full.txt`). Every page also served as markdown: append `.md` to the URL.
Runnable source, 1 file per feature: https://github.com/ObsidianCodes/ngx-codemirror-examples

## Pick entry points

Always: `@obsidiancodes/ngx-codemirror @codemirror/state @codemirror/view`. Needs Angular `^22.2.0`.

| Need | Import from | Extra install |
| --- | --- | --- |
| Editor, config, theme, panel, placeholder, hover | `@obsidiancodes/ngx-codemirror` | |
| String value, signal forms, `[(value)]` | `…/forms` | `@angular/forms` |
| Diff in 1 editor / side by side | `…/diff/unified` / `…/diff/split` | `@codemirror/merge` |
| Own search panel | `…/search` | `@codemirror/search` |
| Lint message template | `…/lint` | `@codemirror/lint` |
| Completion info box, row content | `…/autocomplete` | `@codemirror/autocomplete` |
| Fold placeholder | `…/language` | `@codemirror/language` |
| Translate CodeMirror's text | `…/i18n` | |

Import each symbol from its own entry point. The root doesn't re-export the others.

## Core pattern

1. Configure once, usually `app.config.ts`. Works in any `providers`: app, route, component, directive.

```ts
import { defaultKeymap, history, historyKeymap } from '@codemirror/commands';
import { keymap, lineNumbers } from '@codemirror/view';
import { provideCodeMirror, withExtensions } from '@obsidiancodes/ngx-codemirror';

provideCodeMirror(
  { tabSize: 2 },
  withExtensions([lineNumbers(), history(), keymap.of([...defaultKeymap, ...historyKeymap])]),
);
```

2. Place the editor. Read the text when needed.

```ts
import { Component, signal } from '@angular/core';
import { NgxCodeMirrorEditor } from '@obsidiancodes/ngx-codemirror';

@Component({
  selector: 'app-source',
  imports: [NgxCodeMirrorEditor],
  template: `
    <ngx-code-mirror-editor [doc]="source()" aria-label="Source" #editor="ngxCodeMirror" />
    <button type="button" (click)="save(editor.getText())">Save</button>
  `,
})
export class SourceEditor {
  protected readonly source = signal('const answer = 42;\n');
  protected save(text: string): void {}
}
```

3. Put sockets inside the editor element: panels, `ng-template` directives, search panel. Patterns: [references/templates.md](references/templates.md). Diff and forms: [references/diff-and-forms.md](references/diff-and-forms.md).

## The handle (`CodeMirrorEditor`)

Get it: `#editor="ngxCodeMirror"` in a template, `viewChild(CODE_MIRROR_EDITOR)` in a class, `inject(CODE_MIRROR_EDITOR)` in anything on or inside the editor. Type it as `CodeMirrorEditor`, not `NgxCodeMirrorEditor`: the component class has none of these members.

| Do | Use |
| --- | --- |
| Read text (save, submit) | `getText()` |
| Live line/char count | `doc()?.lines`, `doc()?.length` (no string built) |
| Any other live state | `select((state) => …)`: returns a signal. Call once, keep in a field |
| Open another file | `[doc]` or `open(doc)`: resets history, cursor, folds |
| Formatter/server rewrote same file | `setDoc(doc)`: keeps cursor, folds, history |
| Run a CodeMirror command | `run(undo)` |
| Transaction | `dispatch(spec)` |
| Add an extension to 1 editor | `extension(() => …)` from a directive, in injection context |
| Anything else | `view()`: raw `EditorView`, `null` before render. Never `destroy()` or `setState()` it |

`doc()` and `select()` signals are `undefined` until the editor has rendered.

## Rules that shape code

- **`[doc]` is one-way.** No `[(doc)]`, no change output. Need a synced string → `<ngx-code-mirror-field>`.
- **Only `provideCodeMirror()`.** No `provideCodeMirrorTheme()` and the like: everything else is a `with*()` feature. Same feature twice in 1 call throws in dev.
- **Levels combine.** Values merge by key, closest wins. `withExtensions` adds ahead of the parent's. `withTheme` and the diff options replace the parent's.
- **Don't configure the same extension at 2 levels with different options** → "Config merge conflict". List it once as an `InjectionToken<Extension>`, provide the token again lower down. `useValue: []` removes it.
- **Extension needs services or changes at runtime** → put an `InjectionToken<Extension>` or `InjectionToken<Signal<Extension>>` in `withExtensions`. Don't rebuild the editor.
- **Theme follows `CODE_MIRROR_THEME_MODE`**, a `Signal<'light' | 'dark'>` the app provides. Default is constant `'light'`.
- **Editor needs a height to scroll**: set it on the host element.
- **Name every editor**: `aria-label` or `aria-labelledby`. `<label for>` can't reach it.

```ts
withTheme({ light: myLight, dark: oneDark }),
// next to provideCodeMirror():
{ provide: CODE_MIRROR_THEME_MODE, useFactory: () => inject(AppTheme).mode }
```

## Limits (don't work around them)

- Templates go in those places only. Your own Angular content can't be placed in the text itself (no inline widgets or custom gutter markers).
- Signal forms only. No `ControlValueAccessor`: `formControl`, `formControlName` and `ngModel` don't work.
- No wrapper for CodeMirror extensions or language packages. "Which extension do I need?" → https://codemirror.net/docs/ref/
- Before 1.0: API can change. Check the docs for the installed version when something doesn't compile.

## Docs

- Configuration: https://ngx-codemirror.obsidiancodes.com/guide/configuration.md
- Editor and handle: https://ngx-codemirror.obsidiancodes.com/guide/editor.md
- Scope: https://ngx-codemirror.obsidiancodes.com/guide/scope.md
- API reference: `https://ngx-codemirror.obsidiancodes.com/api/<core|forms|diff-unified|diff-split|search|lint|autocomplete|language|i18n>.md`
