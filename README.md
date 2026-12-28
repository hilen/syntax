# Syntax

Choose a language by name or file path and highlight source code. The [tests](src/syntax_tests.hl) show how to update highlighting after edits.

In shell scripts, the highlighter marks a command at the start of a line with the function color. It leaves variable assignments and arguments out of that rule.

For Hilen, syntax highlighting distinguishes constants, async declarations,
and calls with type arguments before semantic colors arrive.

See [export.hl](export.hl) for the public interface. Run `hl test .` from the package root with the [Hilen compiler](https://github.com/hilen/hilen).
