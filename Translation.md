# Translation

OpenSuperClone uses [gettext](https://www.gnu.org/software/gettext/) for localization. Template files are in `src/opensuperclone/locale` and `src/oscviewer/locale` in the source tree.

The supported locales and exact submission workflow depend on the source repository. Confirm the target locale and source revision before making a translation change.

## Translation Workflow

1. Obtain the source tree and identify the target locale.
2. Update or create the gettext translation files in the locale directories.
3. Preserve command names, format strings, variable placeholders, and device labels.
4. Review safety warnings and destructive-operation labels carefully.
5. Build OpenSuperClone and OSCViewer using [[Compiling from Source]].
6. Inspect menus, buttons, status fields, warnings, and error messages in the translated build.

## Review Checklist

- Format strings and placeholders are unchanged.
- Technical identifiers and command names remain recognizable.
- Safety warnings retain their original meaning and strength.
- Text fits in the interface without hiding controls or status information.
- The tested source revision and locale are recorded.

For more information about creating gettext files, see the [gettext documentation](https://www.gnu.org/software/gettext/manual/gettext.html#Creating).
