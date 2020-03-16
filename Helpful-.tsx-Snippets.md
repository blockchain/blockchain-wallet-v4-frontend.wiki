## Setup

In VSCode go to cmd+opt+p -> Preferences: Configure User Snippets -> typescriptreact.json

### TypeScript React Functional Component

```
"TypeScript React FC": {
  "prefix": "tsrfc",
  "body": [
    "import React from 'react'",
    "",
    "type Props = {",
    "  ",
    "}",
    "",
    "const $1: React.FC<Props> = () => {",
    "  return (",
    "    <div>",
    "      ",
    "    </div>",
    "  )",
    "}",
    "",
    "export default $1",
    ""
  ],
  "description": "TypeScript React FC"
}"
```

### TypeScript React Pure Component (for Remote Types)

```
"TypeScript React Redux PC": {
  "prefix": "tsrreduxpc",
  "body": [
    "import { connect } from 'react-redux'",
    "import { Dispatch } from 'redux'",
    "import { RootState } from 'data/rootReducer'",
    "import React, { PureComponent } from 'react'",
    "",
    "type OwnProps = {}",
    "type SuccessStateType = {}",
    "type LinkDispatchPropsType = {}",
    "type LinkStatePropsType = {}",
    "type Props = OwnProps & LinkDispatchPropsType & LinkStatePropsType",
    "type State = {}",
    "",
    "class $1 extends PureComponent<Props, State> {",
    "  state = {}",
    "",
    "  render() {",
    "    return <div />",
    "  }",
    "}",
    "",
    "const mapStateToProps = (state: RootState): LinkStatePropsType => ({})",
    "",
    "const mapDispatchToProps = (dispatch: Dispatch): LinkDispatchPropsType => ({})",
    "",
    "export default connect(",
    "  mapStateToProps,",
    "  mapDispatchToProps",
    ")($1)",
    ""
  ],
  "description": "TypeScript React Redux PC"
}
```