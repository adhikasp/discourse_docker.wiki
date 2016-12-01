# Task 1

## Initial findings

https://travis-ci.org/adhikasp/discourse_docker/builds/179221827

Status: Red

## File types

Which file extensions did you enable linting, and which bears were used?

| Ext.  | Bears used
| ----- | -----------
| .*    | FilenameBear
| .yml  | YAMLLintBear
| .md   | MarkdownBear, LineLengthBear
| .rb   | RubySyntaxBear, RuboCopBear

Which file types are not supported? `Dockerfile`

Which file types had errors? Almost all the checked file has error

## Errors

See [this gist](https://gist.github.com/adhikasp/e11da633ca881e07b5d13311b751fe57) for the detailed coala log finding.

Summary:
- Markdown: line exceeding 80 char, raw url link in text (without tag), extra line above heading
- YAML: line exceeding 80 char, inconsistent indentation
- Ruby: line exceeding 80 char, long method/function body, redundant return syntax, redundant parenthesis 
  when calling method without argument, using double quote `"` in simple string constant, extra lines, etc

## Auto-fixed result

- [apply-patches-sans-whitespace-changes.diff](https://gist.github.com/adhikasp/b98b4688e72b6bc5f0f5f548aea843de)
- [apply-patches-with-whitespace-changes.diff](https://gist.github.com/adhikasp/898e0b29ec79f945fa55106a1509fbff)

Auto fix only work in markdown file, specifically altering raw url to proper markdown url e.g. `www.example.com` to `<www.example.com>`.


# Task 2

## Manual lint removal results

[Lates Travis build](https://travis-ci.org/adhikasp/discourse_docker/builds/177599558)

[View diff](https://github.com/adhikasp/discourse_docker/commit/cf32568c037d38a883b820e2908c0cc6bf1592f8)

Status: Green

## File types

Which file types did you succeed to lint (clean)? md, yaml, and ruby

Which file types still have errors? shell

Which bears still report errors? none

## Analysis

Because of some complicated code, I disable some of linting rules to make sure the build successful, doesn't introduce regression bugs, and minimalising the change for easier PR review.

### Markdown

All errors is resolved without problem.

### YAML

- Long line (exceeding 80 char) rules is disabled 

### Ruby

See this [rubocop config file](https://github.com/adhikasp/discourse_docker/blob/coala-integration/.rubocop.yml) for detailed list of disabled rules

I don't have enough understanding of code base to make non-trivial refactoring.

## Error log

`none`

# Task 3

The clean branch is here <https://github.com/adhikasp/discourse_docker/tree/coala-integration>  
The PR <https://github.com/discourse/discourse_docker/pull/312>