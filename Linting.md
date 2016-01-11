## Tools

We decided to use [`standard`][standard-npm] as linting tool across organisation repositories.
Use of [shareable standard eslint config][eslint-config-standard-npm] with tweaks is acceptable when `standard` is fails for some reason (Eg., `snabbdom`) until (if) it solved in `standard`.

Configuration instructions and links to editor plugins could be found in [documentation][standard-npm].

## Package config

All source and test files written in `javascript` should be covered by lint tool.
`package.json` `scripts` section should contain related records:
```js
  "lint": "standard src/**/*.js test/**/*.js",
  "pretest": "npm run lint"
```

## Automatic formatter

Just run `standard --format` to get most of work automaticallly, then resolve messages from output.

[standard-npm]: https://npmjs.com/package/standard
[eslint-config-standard-npm]: https://npmjs.com/package/eslint-config-standard