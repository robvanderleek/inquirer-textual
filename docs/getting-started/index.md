# Getting Started

## Install

The first step is to install Inquirer-Textual.

Inside a virtual environemnt, this library can be installed with:

```shell
pip install inquirer-textual
```

Or, if you're using the [`uv`](https://docs.astral.sh/uv/) package manager:

```shell
uv add inquirer-textual
```

## Examples by task

Each example uses the public imports shown in the code and can be run in a
terminal after installation. The prompt functions return a result object;
use its `.value` property when you want the answer itself.

### Single prompt

Ask for one value with the [text prompt](../prompts/text.md):

```python
--8<-- "docs/getting-started/single_prompt.py"
```

![Single prompt](single_prompt.gif)

### Multiple prompts

Ask for one answer at a time by calling the prompt functions in sequence:

```python
--8<-- "docs/getting-started/multiple_prompts.py"
```

![Multiple prompts](multiple_prompts.gif)

To show the fields in one form, use the [multi prompt](../prompts/multi.md)
with a dictionary of named widgets. On submission, the result's `.value`
contains the answers keyed by the same names.

```python
--8<-- "docs/getting-started/multi_prompt.py"
```

![Multi prompt](multi_prompt.gif)

### Validate a text answer

Pass validators to `prompts.text()`. This example rejects blank names and
names already in the list. Try submitting `Alice`, then replace it with
`Charlie` to submit a name that is not in the list.

```python
--8<-- "examples/validators.py"
```

[View the validation example](https://github.com/robvanderleek/inquirer-textual/blob/main/examples/validators.py).

### Add keyboard shortcuts

Pass `Shortcut` objects through `PromptSettings.shortcuts`. In this
[select prompt](../prompts/select.md), move the highlight with the arrow
keys and press `Escape` to select that item. The example also binds `q`
to `quit`; use the result's `.command` to distinguish the two actions.

```python
--8<-- "examples/shortcuts.py"
```

[View the shortcuts example](https://github.com/robvanderleek/inquirer-textual/blob/main/examples/shortcuts.py).

### Change the theme

Set `PromptSettings.theme` to change the prompt's appearance. This example
uses [Catppuccin Latte](../themes/index.md#catppuccin-latte); the
[Themes page](../themes/index.md) lists the other built-in choices.

```python
--8<-- "examples/theme-catppuccin-latte.py"
```

[View the theme example](https://github.com/robvanderleek/inquirer-textual/blob/main/examples/theme-catppuccin-latte.py).

## Prompt settings

All prompts have a `settings` parameter of type `PromptSettings`.
The following fields can be configured on this class:

### clear

A boolean indicating whether to clear the prompt and result from the screen
after an answer was submitted (`True`), or (`False`, default) leave the prompt
and answer on the screen.

### mandatory

A boolean indicating whether a prompt needs to be ansewered (`True`), or
(`False`, default) a prompt can be skipped with `ctrl+C` and a `None` value is
returned.

### mouse

A boolean indicating whether mouse support is active (`True`), or (`False`,
default) a mouse is not supported.
