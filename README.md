# el101 ![${}](docs/el101_64x64.png) , Expression Language Evaluator for Apache NiFi®

el101 is a web tool for trying out and debugging the
[Apache NiFi Expression Language](https://nifi.apache.org/docs/nifi-docs/html/expression-language-guide.html)
without running a NiFi instance. Enter some Flow File attributes and parameters, write an expression, and see the
result right away.

![el101](docs/el101_32x32.png) https://el101.dev

![el101 evaluating a chain of prepend and append calls](docs/el101-public.png)

## Example

The screenshot builds an archive path from a file name. These Flow File attributes and parameter are the input:

```properties
# Flow File attributes
filename=report-2026-12.csv
customer=ACME
region=eu-west

# Parameters
archive.root=/data/archive
```

The expression combines a parameter reference with a chain of string functions. Each step works on the result of
the previous one, and nested expressions bring in further attributes:

```
#{archive.root}/${filename
    :substringBeforeLast('.')
    :prepend('/')
    :prepend(${customer:toLower()})
    :append('_')
    :append(${region:toUpper()})
    :append('.csv.gz')}
```

| Step                               | Value                                     |
|------------------------------------|-------------------------------------------|
| `filename`                         | `report-2026-12.csv`                      |
| `:substringBeforeLast('.')`        | `report-2026-12`                          |
| `:prepend('/')`                    | `/report-2026-12`                         |
| `:prepend(${customer:toLower()})`  | `acme/report-2026-12`                     |
| `:append('_')`                     | `acme/report-2026-12_`                    |
| `:append(${region:toUpper()})`     | `acme/report-2026-12_EU-WEST`             |
| `:append('.csv.gz')`               | `acme/report-2026-12_EU-WEST.csv.gz`      |
| `#{archive.root}/` in front        | `/data/archive/acme/report-2026-12_EU-WEST.csv.gz` |

Line breaks and indentation inside `${…}` are ignored, so long chains can be written one function per line.

## What el101 can do

- **Evaluate** expressions with the Expression Language library of Apache NiFi, including nested expressions,
  parameter references (`#{…}`) and literal text around them.
- **Flow File attributes and parameters** in `name=value` form, with an optional check that every referenced
  parameter is defined ("verify parameters").
- **Editor support**: syntax highlighting, completion of all Expression Language functions (Ctrl+Space),
  help on hover taken from the official guide, and Ctrl+Enter to run.
- **Darcula and light theme**. Your input stays in your browser between visits and is only sent to the server
  when you run an evaluation. No cookies, no tracking.

## Questions, ideas and bug reports

This repository holds no source code. It is the place to ask questions and to report problems with el101.
Please use the **Issues** of this repository.

When you report a wrong or unexpected result, please include:

1. the Flow File attributes and parameters you used,
2. the expression,
3. the result you expected and the result or error message el101 showed,
4. if possible, what your NiFi version returns for the same expression.

Please don't post confidential data such as real customer data, passwords or internal host names. Replace them
with made-up values that show the same behaviour.

---

Apache, Apache NiFi and NiFi are trademarks of The Apache Software Foundation.
el101 is not affiliated with or endorsed by The Apache Software Foundation.
