# Year Digit Calculator

Each New Year our family has a challenge to create sums for positive integers using maths operations and all the digits in the year. This is an attempt to automate this process.

## Examples

- Year: 2021, Example: 1 = 2 - 2 + 0 + 1
- Year: 2022, Example: 1 = (2 * 0) + 2 / 2

## Development

This project has no cloud CI. All checks run locally when you commit, via [prek](https://github.com/j178/prek) pre-commit hooks: the pytest suite, trailing-whitespace trimming, and large-file rejection.

Set them up once per clone:

```bash
uv tool install prek
prek install
```

Until you run those, your commits are not checked.

To commit while skipping the checks once (escape hatch):

```bash
git commit --no-verify
```

If you prefer the standard `pre-commit` tool, the same config works unchanged:

```bash
pip install pre-commit
pre-commit install
```
