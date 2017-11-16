`LanguageRepository` is the core component about localization for all NyaaCat plugins.
It's extensively used so you can check any of our plugin for usages.

# Language Items
A language item is the minimal single element can be translated.
I can be a word, a sentence or a paragraph.
Language items are stored in YAML files. For example:
``` yaml
root:
  item1: This is a sentence
  item2: This is another sentence
```
This YAML file consists of two language items:
- `root.item1`: `This is a sentence`
- `root.item2`: `This is another sentence`

Language items are also referred to as language key-value pairs. In the example above,
`root.item1` and `root.item2` are the language keys.
`This is a sentence` and `This is another sentence` are their values.

# Internal section & normal section
Language items have their keys start with `internal.` are internal language items.
These language items are usually used for internal error message or common prompt shown by
other components of NyaaCore (e.g. CommandReceiver).

So the internal items are mainly provided bundled together with NyaaCore and get shared across all
plugins using NyaaCore.
