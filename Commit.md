## Commit Message Format
We are using [GIT Commit Message Convention](https://docs.google.com/document/d/1QrDFcIiPjSLDn3EL15IJygNPiHORgU1_OOAqWjiDU5Y/) introduced by Angular team.  
It is very important to follow it since commit messages used to prepare release notes and for semantic-release workflow.

## Tools
### Create commit message
Wizard to prepare commit message.

#### Install
`npm i -D commitizen cz-customizable`
```js
// package.json
"config": {
  "commitizen": {
    "path": "node_modules/cz-customizable"
  }
}
```

#### Usage
Add files to stage, run `git-cz` and answer questions.

### Verify commit message
git hook to validate commit message

#### Install
`npm i -D ghooks verify-commit-msg`

#### Config
```js
// package.json
"config": {
  "ghooks": {
    "commit-msg": "validate-commit-msg"
  }
}
```

### Release workflow
Fully automated package publishing.

#### Install
`npm i -D semantic-release`

Person with access to both npm package and github repo should make one time setup with `semantic-release-cli setup`.  
Consider using `dead-majors` plugin to avoid major version bump if package not ready to strictly follow semver and has 0.x version:  
`npm i -D dead-majors`
```js
// package.json
"scripts": {
  "semantic-release": "semantic-release pre && npm publish && semantic-release post"
},
"release": {
  "analyzeCommits": "dead-majors"
}
```
