# Entry preview setup

## Location

The **Entry Preview** is located inside the **Entry Editor** (except when navigated to the `File annotations` or `{} biblatex source` tab):

![Entry Preview](../.gitbook/assets/entryeditor-preview.png)

You can display the entry preview as a separate tab (see screenshot above) by checking the box `Show preview as a tab in entry editor` in the entry preview settings `Options > Preferences > Entry preview > Current Preview` (see screenshot below).

## Layouts/Styles

The entry preview displays either the **Customized Preview Style** or a certain **Citation Style**. You can select the styles that should be available for display in **Options → Preferences → Entry preview**. In `Available` you find all styles selectable for display, in `Selected` all styles already selected for display:

![Entry Preview Settings](../.gitbook/assets/entryeditor-preview-settings.png)

You can switch between all selected styles (customized preview and citation styles) in the entry preview in the main window by pressing `F9`.

## Display Mechanism

The layout is automatically created using the same mechanism as used by the [Custom export filter](../collaborative-work/export/customexports.md) facility. When previewed, an entry is processed using one of the selected layouts/styles to produce HTML code which is displayed by the preview panel.

## Modification of the Customized Preview Style

To customize the appearance and contents of the customize entry preview you need to edit/modify the customized preview style in the entry preview settings (see screenshot above) using the custom export filter syntax described in the [Documentation](../collaborative-work/export/customexports.md).

## Book covers

JabRef can show the cover image of a book in the entry preview. This works for entries that have an ISBN.

This feature is disabled by default. To enable it, go to **File → Preferences → Entry preview** and check **Download cover images**. You can also enable it on the Welcome page using **Enable cover images download**.

### Privacy

{% hint style="warning" %}
When cover downloads are enabled, JabRef sends the ISBN of the entry to external services to find a cover image.
{% endhint %}

When you view or add an entry with an ISBN, JabRef:

1. Asks [bookcover.longitood.com](https://bookcover.longitood.com) for a cover image (for ISBN-13). This service returns a link to an image, which may be hosted on another website. JabRef then downloads the image from there.
2. If no cover is found, tries [Open Library Covers](https://covers.openlibrary.org) instead.

These services, and any website hosting the image, can see your IP address and the ISBNs of the books you look at. If you do not want this, keep **Download cover images** disabled.

Downloaded covers are stored locally in a `covers` folder in JabRef's user data directory. Covers that were already downloaded are still shown after you disable the setting; only new downloads stop. If no cover is available for an ISBN, JabRef waits 24 hours before trying again.
