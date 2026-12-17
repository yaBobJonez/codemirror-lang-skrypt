# Skrypt extension for CodeMirror 6

[Skrypt](https://github.com/yaBobJonez/Skrypt) is a domain-specific text transformation language, designed to facilitate pattern-based transliteration and transcription.
This package aims to provide Skrypt language support for the [CodeMirror](https://codemirror.net/) editor. It includes:

- Syntax highlighting (with a custom style)
- Options autocompletion
- Expression value hover tooltips
- Basic linting:
  - Incorrect syntax
  - Undefined option and template usage
  - Unused options and templates
  - Invalid Unicode escapes

## Installation

`npm install codemirror-lang-skrypt`

## Usage

```ts
import { skrypt } from "codemirror-lang-skrypt"

new EditorView({
    extensions: [skrypt()],
});
```

This will enable all the features by default, but you can also import any of the extensions selectively to define a
customized LanguageSupport yourself.

```ts
import { LanguageSupport } from "@codemirror/language"
import { SkryptLanguage, skryptHighlighting, skryptLint, skryptTooltip } from "codemirror-lang-skrypt"

new EditorView({
  extensions: [new LanguageSupport(SkryptLanguage, [skryptHighlighting, skryptLint, skryptTooltip])],
});
```

## Development

Automated tests are not yet included in this package, so changes should be verified manually against a live EditorView instance.
To build the package locally or contribute:

1. Clone the repository: `git clone https://github.com/yaBobJonez/codemirror-lang-skrypt`
2. Install the dependencies: `npm install`
3. Prepare a dist using Rollup: `npm run prepare`

## License

This project is licensed under the [MIT License](LICENSE.txt), simple and permissive. It is based on a
[template](https://github.com/codemirror/lang-example) created by Marijn Haverbeke, also under the MIT License.
