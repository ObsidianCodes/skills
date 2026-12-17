# Forms and diff

Guides: https://ngx-codemirror.obsidiancodes.com/guide/forms.md, https://ngx-codemirror.obsidiancodes.com/guide/diff.md

## Form field

`NgxCodeMirrorField` from `…/forms`. Value is a string, rebuilt on every edit: for large documents use the editor and `getText()`.

```ts
import { Component, signal } from '@angular/core';
import { FormField, form, required } from '@angular/forms/signals';
import { NgxCodeMirrorField } from '@obsidiancodes/ngx-codemirror/forms';

@Component({
  selector: 'app-query-form',
  imports: [FormField, NgxCodeMirrorField],
  template: `<ngx-code-mirror-field [formField]="form.query" aria-label="Query" />`,
})
export class QueryForm {
  protected readonly model = signal({ query: 'SELECT 1' });
  protected readonly form = form(this.model, (path) => required(path.query));
}
```

Without a form: `<ngx-code-mirror-field [(value)]="query" aria-label="Query" />`. Templates and panels work inside it too.

## Unified diff

From `…/diff/unified`. Inputs are one-way. Read back with `diff.getText()` and `diff.getOriginal()`. `diff.chunks()` = pending changes.

```html
<ngx-code-mirror-unified-diff-editor
  [original]="before()"
  [doc]="after()"
  aria-label="Changes"
  #diff="ngxCodeMirrorUnifiedDiff"
>
  <ng-template ngxCodeMirrorChunkControls>
    <button type="button" ngxCodeMirrorAcceptChunk>Keep</button>
    <button type="button" ngxCodeMirrorRejectChunk>Undo</button>
  </ng-template>
</ngx-code-mirror-unified-diff-editor>
```

- Imports: `NgxCodeMirrorUnifiedDiffEditor`, `NgxCodeMirrorChunkControlsDirective`, `NgxCodeMirrorAcceptChunkDirective`, `NgxCodeMirrorRejectChunkDirective`.
- Accept/reject buttons outside the template (a panel) act on the change at the cursor.
- CodeMirror styles buttons there. Override with selectors starting `.cm-editor .cm-chunkButtons`, or `!important`.
- Options: `provideCodeMirror({}, withUnifiedDiff({ collapseUnchanged: { margin: 2 } }))`. Fixed once created.

## Split diff

From `…/diff/split`. Give it a height: both sides scroll together.

```html
<ngx-code-mirror-split-diff-editor
  [original]="before()"
  [doc]="after()"
  original-aria-label="Before"
  aria-label="After"
  #diff="ngxCodeMirrorSplitDiff"
>
  <ng-template ngxCodeMirrorRevertControl let-direction>
    <button type="button" aria-label="Revert this change">
      {{ direction === 'a-to-b' ? '→' : '←' }}
    </button>
  </ng-template>
</ngx-code-mirror-split-diff-editor>
```

- Imports: `NgxCodeMirrorSplitDiffEditor`, `NgxCodeMirrorRevertControlDirective`.
- Content for 1 side: wrap in `<ngx-code-mirror-split-original>` or `<ngx-code-mirror-split-doc>`.
- Handles per side: `diff.originalEditor`, `diff.docEditor`.
- Options: `withSplitDiff({ revertControls: 'a-to-b' })`.
