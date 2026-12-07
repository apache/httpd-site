Title: Translating the Documentation
license: https://www.apache.org/licenses/LICENSE-2.0

# Translating the Documentation

Thank you for considering a translation contribution! Translations make
the Apache HTTP Server documentation accessible to non-English-speaking
administrators worldwide.

## Contents

- [Before You Begin](#before)
- [Translating a File](#translating)
- [Review Standards](#review)
- [Maintaining Translations](#maintaining)
- [Questions?](#questions)

## Before You Begin {#before}

1. Read the general [documentation project information](./).
2. Subscribe to the [docs mailing list](index.html#ml).
3. Introduce yourself and say which language you'll work in. There may
   already be a team for your language who can help coordinate.
4. Set up your checkout and build tools as described in the
   [Git workflow](git.html). Start your translations in **trunk**;
   changes can be backported to 2.4.x afterward.

## Translating a File {#translating}

### 1. Choose a File

Check the [translation status](avail_translations.html) to see what's
translated and what's needed. Pick an untranslated file. In this
example, we translate `configuring.xml` into Spanish.

### 2. Create Your Translation File

Copy the English source file, adding your two-letter language code as
a file extension:

    cp configuring.xml configuring.xml.es

### 3. Translate

Open the new file in your editor and:

- **Set encoding to UTF-8.** The first line should read:
  `<?xml version="1.0" encoding="UTF-8" ?>`

- **Mark the English revision.** Replace `$LastChangedRevision:` with
  `English Revision:` followed by the revision number of the English
  file. The build uses this to tell when your translation is out of
  date.

- **Add translator credits** at the top of the file:

      <!-- Spanish translation: Your Name <email> -->
      <!-- Reviewed by: Reviewer Name <email> -->

- **Translate the text content** within `<p>`, `<title>`,
  `<description>`, `<name>`, `<compatibility>`, `<note>`, `<li>`,
  `<dd>`, and similar elements.

- **Leave code unchanged.** Directives, configuration examples, and
  other literal code stay in English.

- **Keep lines within 80 characters** where possible, so reviewers can
  read the files easily. Exceptions: complex XML tags, and languages
  without word spacing, such as Chinese and Japanese.

### 4. Validate and Submit

[Build and validate](docsformat.html#validation) your file, then submit
it as described in the [Git workflow](git.html). Non-committers open a
pull request; a committer reviews and merges it. Over time, you may gain
commit access yourself.

## Review Standards {#review}

The development team can't easily verify non-English content, so we
require another fluent speaker of the language to review every
translation before acceptance. Name both the translator and the reviewer
in each commit message, and in the credit comment at the top of the file.

## Maintaining Translations {#maintaining}

Once your initial translation is committed, the ongoing work is keeping
it up to date as the English source changes. The workflow:

1. Detect which English files changed since you last translated.
2. See what changed.
3. Apply the equivalent changes to your translated file.
4. [Build and validate](docsformat.html#validation).
5. Submit the update as described in the [Git workflow](git.html).

### Track Changes with Git

Use `git log` and `git diff` between the commit where you last synced
and the current state. If you last synchronized at commit `abc1234`:

    git log abc1234..HEAD -- docs/manual/mod/mod_rewrite.xml
    git diff abc1234..HEAD -- docs/manual/mod/mod_rewrite.xml

To find the current commit for a file when you finish an update:

    git log -1 --format=%h -- docs/manual/mod/mod_rewrite.xml

Put that hash in your commit message so you can find it next time. The
`English Revision:` line in the file header stays as the build's marker.

### Update Your Translation

With the diff showing what changed in the English source, apply the
equivalent changes to your translated file. Look for:

- New paragraphs or sections that need translating
- Changed examples or directive descriptions
- Removed content that should also be removed from your translation
- Corrected technical information

### Staying in Sync

- **Update regularly.** Small, frequent updates are easier than
  catching up after months of changes.
- **Watch the commits list** to see documentation changes as they
  happen.
- **Coordinate with other translators** for your language. Divide the
  work and communicate on the mailing list.

## Questions? {#questions}

If you get stuck, write to
[docs@httpd.apache.org](mailto:docs@httpd.apache.org). We're happy to
help.

## Related Information

- [Documentation Format and Build](docsformat.html)
- [Translation Status](avail_translations.html)
