---
name: translate-po
description: Translates PO file entries from English to Traditional Chinese (zh_TW) following project conventions. Use when translating new PO files or untranslated entries.
argument-hint: <path-to-po-file>
---

# translate-po

Translate English PO msgid entries to Traditional Chinese msgstr following all project rules.

## Prerequisites

1. Read the full msgid before translating
2. Check msgctxt and translator comments for context
3. Look up terminology in `references/terminology.md`
4. Check `references/forbidden-terms.md` for zh_CN terms to avoid

## Translation Memory Lookup

Before translating an entry that contains prose, look up how similar text was
already translated in this repo:

```bash
.scripts/translation_memory.sh query "<msgid text or its key English terms>"
```

- Prints up to 5 translated, non-fuzzy entries as `path:line` followed by
  `msgid:` / `msgstr:` lines (use `--top-k N` for more).
- To see how one term is rendered elsewhere, query the term alone
  (e.g. `"context manager"`) or a candidate Chinese rendering of 2+ characters
  (e.g. `"情境管理器"`).
- Treat hits as reference for phrasing and term choice, not as authority:
  `references/terminology.md`, `glossary.po`, and the rules below win when they
  disagree, and existing translations may contain mistakes.
- Skip the lookup for code-only entries and very short entries.
- If the command fails or prints nothing (for example, the engine is not
  installed), continue without it and do not report the failure.

## Translation Process

### Step 1: Content Analysis
Identify content type:
- **Pure prose:** Translate normally
- **Code-only:** Preserve exactly (no translation)
- **Mixed:** Translate prose, preserve code/roles
- **reST structural:** Preserve directives, translate display text

### Step 2: Apply Rules

**Punctuation:**
- Chinese text: Full-width `「」（）、，。：；！？`
- English text: Half-width `(),.;:!?`

**CJK-Latin Spacing:**
- Add space between Chinese and Latin: "使用 CPU 運算" (correct)
- No space with symbols: "使用「CPU」運算" (correct)

**Parentheses:** Chinese inside -> full-width `（）`; English only inside ->
half-width with spaces around, e.g. "全域直譯器鎖 (GIL) 被停用". Annotate a term
only at its first occurrence on the page.

**Line Width:** Max 79 characters (use multi-line format for longer text)

### Step 3: reST Handling

See `references/rst-cheatsheet.md` for complete rules.

**Key patterns:**
- `:mod:`os`` -> Keep unchanged
- `:term:`iterator`` -> `:term:`疊代器 <iterator>``
- Role renders Latin (`:mod:`, `:func:`, `:class:`, `:ref:` without a title): plain space, "參閱 :mod:`os`"
- Role renders Chinese (`:term:`/`:ref:` with a translated title): `\\ ` separator, "一個\\ :term:`情境管理器 <context manager>`"
- `\\ ` renders as nothing, so never put it before a role that renders Latin (it removes the required CJK-Latin space). See `references/rst-cheatsheet.md`
- After `::` markers: "範例： ::"

### Step 4: Terminology Workflow

1. Check term in `references/terminology.md`
2. If not found, check `glossary.po` in project root
3. If still not found, run `.scripts/translation_memory.sh query "<term>"` and
   follow the dominant existing rendering
4. If uncertain, add `#, fuzzy` flag
5. Never use zh_CN terms from `references/forbidden-terms.md`

### Step 5: Check Against Past Review Corrections

Reviewers of this repo keep asking for the same fixes. Before finishing,
re-read every changed msgstr against `references/review-corrections.md`
(mined from ~1,500 review comments). The most frequent ones:

1. **Phrasing and meaning:** no English word order, piles of 的 or needless
   被; the meaning must match the source exactly (most common correction)
2. **Terms reviewers enforce:** argument→引數 / parameter→參數, 回傳 (not
   傳回/返回), 你 (not 您), 引發 (raise), 設定例外 (C API "set an
   exception"), 透過, 協定, 命令列, 用戶端, 執行 (not 運行), 產生 (not 生成),
   串列 only for a Python list (otherwise 清單); see the table in the reference
3. **Spacing:** no space next to full-width punctuation, after 。, or
   between CJK characters
4. **`\\ `:** use it between CJK and markup, but not next to `，。、：；）「」`
   (a full-width `（` right after markup still needs it)
5. **Punctuation:** `、` for enumerations; keep `...` as in the source; keep
   ASCII quotes around literal values
6. **Markup:** re-add ``literal`` markup Poedit drops; balanced backticks
7. **Completeness:** no omissions (qualifiers, parentheticals, second
   occurrences) and no additions the source does not state (超譯)
8. **Keep English:** socket, token, runtime, yield, library names, and words
   that are really parameter names; translate comments in code samples
9. **Consistency:** one rendering per term within a page; search existing
   translations (translation memory) before coining a term
10. **PO mechanics:** never just strip `#, fuzzy` without updating the
    translation; index-only entries as `English（譯文）`

### Step 6: Review the Rendered Page

After the PO file is saved, build and read the rendered page with the
`review-rendered-html` skill (`python3 .scripts/render_review.py <file>.po`,
then Playwright screenshots of the changed sections). Spacing around
literals, roles and links can only be judged on the rendered page.

## Output Format

```
msgid "Original English text"
msgstr "翻譯後的中文內容"
```

For uncertain translations, add `#, fuzzy` flag before the entry.

## Quality Checklist

Before outputting, verify:
- [ ] Line length <= 79 characters
- [ ] Full-width punctuation in Chinese text
- [ ] CJK-Latin spacing correct (also across roles: no `\\ ` before roles that render Latin)
- [ ] Parentheses: English-only content uses half-width `( )` with spaces
- [ ] reST syntax preserved
- [ ] Terminology matches glossary
- [ ] No forbidden zh_CN terms
- [ ] Consistent with translation memory hits, unless they conflict with the glossary
- [ ] Checked against past review corrections (`references/review-corrections.md`)
- [ ] Rendered page reads naturally and its layout is correct (`review-rendered-html`)

## Examples

### Simple Prose
```
msgid "Python is a programming language."
msgstr "Python 是一種程式語言。"
```

### With Terminology
```
msgid "This function returns an iterator."
msgstr "此函式回傳一個疊代器。"
```

### With reST Role
```
msgid "See :func:`len` for details."
msgstr "詳情請參閱 :func:`len`。"
```

### With Link
```
msgid "Visit the `Python website <https://python.org>`_."
msgstr "請造訪 `Python 網站 <https://python.org>`_。"
```

### With Term Reference
```
msgid "Returns a :term:`context manager`."
msgstr "回傳一個\\ :term:`情境管理器 <context manager>`。"
```

### Mixed Content
```
msgid "The :class:`list` type is a :term:`mutable` sequence."
msgstr ":class:`list` 型別是一個\\ :term:`可變物件 <mutable>` 序列。"
```

### Multi-line Format
```
msgstr ""
"第一行翻譯內容"
"第二行繼續翻譯。"
```

### Fuzzy Flag
Add `#, fuzzy` when translation is uncertain or needs human review:
```
#, fuzzy
msgid "Original text"
msgstr "可能需要審核的翻譯"
```

## References

- `references/terminology.md` - Key term translations (186 terms)
- `references/forbidden-terms.md` - zh_CN to zh_TW mappings
- `references/rst-cheatsheet.md` - reST syntax rules
- `references/review-corrections.md` - What reviewers most often correct, with examples and enforced terms
- `.scripts/translation_memory.sh` - Translation memory lookup over this repo's .po files
- `.scripts/render_review.py` - Build pages and check the rendered text (see `review-rendered-html`)
