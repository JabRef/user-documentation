# Entry editor tabs

You can configure the entry editor's tabs under **File → Preferences → Entry Editor → Editor tabs**. The configuration has two columns: **Tabs** and **Fields**.

## Tabs

The **Tabs** column lists all tabs of the entry editor. There, you can

* untick a built-in tab (Main, Related articles, AI summary, AI chat, File annotations, LaTeX citations, Citations, Source, Fulltext search results) to hide it,
* reorder tabs by dragging them,
* add a custom tab by typing its name into the **Tab name...** box below the list and pressing Enter or clicking **+**, and
* remove a custom tab via its delete icon.

Custom tabs appear for all entry types. The **Extract field** checkbox next to a field controls where the field lives: when you check it, the field moves to the custom tab and the [Main tab](../advanced/entryeditor/#the-main-tab) no longer shows an editor or an add button for it. When you leave it unchecked (the default), the custom tab only mirrors the field and the Main tab keeps showing it. The choice exists only for plain names of known fields. A regular expression or an unknown field name always moves to the custom tab: JabRef shows its checkbox checked and disabled.

The Preview tab is not in this list. To show the entry preview as a separate tab, use the [entry preview settings](preview.md).

Below the two columns, **Reset to default tabs** restores the built-in tabs and removes all custom tabs. JabRef asks for confirmation first.

## Fields

Selecting a custom tab in the **Tabs** column shows its fields in the **Fields** column. There, you can add a field by typing its name into the **Field name** box and clicking **Add**, remove a field via its delete icon, and reorder fields by dragging. The content of built-in tabs is fixed, so they have no fields to configure.

A field name can also be a [regular expression](https://en.wikipedia.org/wiki/Regular_expression). For example, `comment-.*` shows all user-specific comment fields of an entry. A plain field name always appears on the tab (even while the field is empty); a regular expression shows the matching fields that have a value in the entry.

JabRef shows a warning sign next to a field that appears on more than one tab.

The capitalisation of a field's name does not matter. In the entry editor, JabRef normally capitalises a field's first letter, i.e. _abstract_ appears as _Abstract_ and _KEYwords_ as _Keywords_ (_DOI_, _ISBN_, _URL_ appear in all upper case). In the bibtex code, all field names use lower case: _KEYwords_ is _keywords_ in the entry's bibtex code.
