# Initial findings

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

## Auto-fixed result


