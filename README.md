# Envoy Stacks

Version-controlled runtime stack definitions for Envoy.

Each publishable stack must live at `<name>/<name>.estack`. The filename is
the stack name; `.estack` documents do not declare a separate `name` field.

Publish a stack with Engit:

```powershell
engit publish stack -o R:\studio\envoy\stack .\build\build.estack --dry-run
```

Successful publishes use
`<root>\<name>\<timestamp>\<name>.estack`; `<root>\<name>\latest.estack`
is a relative symlink to that file.

Custom stack files that are loaded directly do not need to follow the matching
parent-directory convention. That convention is enforced only when publishing.
