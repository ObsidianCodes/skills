# Angular templates for the editor's UI

These are the only places that take a template. Nothing here puts Angular content in the text itself.

Everything here goes inside `<ngx-code-mirror-editor>` (or the field, or a diff editor). Import each class into the component. The library styles nothing: classes are yours.

Guides: https://ngx-codemirror.obsidiancodes.com/guide/panels.md, https://ngx-codemirror.obsidiancodes.com/guide/hover.md, https://ngx-codemirror.obsidiancodes.com/guide/search.md, https://ngx-codemirror.obsidiancodes.com/guide/lint.md, https://ngx-codemirror.obsidiancodes.com/guide/autocomplete.md, https://ngx-codemirror.obsidiancodes.com/guide/folding.md, https://ngx-codemirror.obsidiancodes.com/guide/i18n.md

## Panel, placeholder

From the root: `NgxCodeMirrorPanel`, `NgxCodeMirrorPlaceholder`. Panel is open while it exists: toggle with `@if`.

```html
@if (showStatus()) {
  <ngx-code-mirror-panel top>{{ editor.doc()?.lines }} lines</ngx-code-mirror-panel>
}
<ngx-code-mirror-placeholder>Type a query…</ngx-code-mirror-placeholder>
```

## Hover tooltip

`NgxCodeMirrorHoverTooltipDirective`, root. Without a source, `let-x` is the hovered word `{ text, from, to }`.

```html
<ng-template ngxCodeMirrorHoverTooltip let-symbol>
  <code>{{ symbol.name }}</code> {{ symbol.doc }}
</ng-template>
```

Own data: `withHoverSource()` in `provideCodeMirror()`. Return `null` for no tooltip. Never filter words with `@if` in the template: leaves an empty box.

```ts
withHoverSource(() => {
  const docs = inject(SymbolDocs); // factory runs once, in an injection context
  return ({ state }, pos) => {
    const range = state.wordAt(pos);
    if (!range) return null;
    const name = state.sliceDoc(range.from, range.to);
    const doc = docs.get(name);
    return doc ? { pos: range.from, end: range.to, data: { name, doc } } : null;
  };
})
```

`let-x` is `any` here. Typed: own directive with `hostDirectives` and `ngTemplateContextGuard`, see the hover guide.

## Lint, completion, folding

Behaviour is CodeMirror's: `linter(…)`, `autocompletion(…)`, `foldGutter()` and a language package go in `withExtensions`. These only render.

```html
<!-- …/lint: NgxCodeMirrorLintMessageDirective -->
<ng-template ngxCodeMirrorLintMessage let-diagnostic>
  <strong>{{ diagnostic.severity }}</strong> {{ diagnostic.message }}
</ng-template>

<!-- …/autocomplete: NgxCodeMirrorCompletionInfoDirective, shown for every completion -->
<ng-template ngxCodeMirrorCompletionInfo let-completion>{{ completion.label }}</ng-template>

<!-- …/autocomplete: NgxCodeMirrorCompletionOptionDirective. Icon 20, label 50, detail 80 -->
<ng-template ngxCodeMirrorCompletionOption [position]="90" let-completion>
  @if (completion.boost) { ★ }
</ng-template>

<!-- …/language: NgxCodeMirrorFoldPlaceholderDirective, NgxCodeMirrorUnfoldDirective -->
<ng-template ngxCodeMirrorFoldPlaceholder let-lines>
  <button type="button" ngxCodeMirrorUnfold>{{ lines }} lines</button>
</ng-template>
```

## Search panel

From `…/search`. Replaces CodeMirror's panel. Also add `keymap.of(searchKeymap)` to `withExtensions`, or nothing opens it. From code: `editor.run(openSearchPanel)`.

```html
<ngx-code-mirror-search-panel top>
  <input ngxCodeMirrorSearchInput aria-label="Find" />
  <button type="button" ngxCodeMirrorSearchNext>Next</button>
  <button type="button" ngxCodeMirrorSearchPrevious>Previous</button>
  <label><input ngxCodeMirrorSearchCaseSensitive /> Match case</label>
  <input ngxCodeMirrorReplaceInput aria-label="Replace" />
  <button type="button" ngxCodeMirrorReplaceAll>Replace all</button>
  <button type="button" ngxCodeMirrorSearchClose>Close</button>
</ngx-code-mirror-search-panel>
```

Each attribute is a directive to import: `ngxCodeMirrorSearchNext` → `NgxCodeMirrorSearchNextDirective`. Panel itself: `NgxCodeMirrorSearchPanel`.

## CodeMirror's own text

`withPhrases(map)` for a fixed map, `withPhraseFactory(() => source)` for a signal, observable or promise from DI. Keys are CodeMirror's English strings.

```ts
withPhraseFactory(() => inject(Language).phrases) // Signal<CodeMirrorPhrases>: editors update in place
```
