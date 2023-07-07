**Percy Dependencies:**

1. npm i @percy/cli

2. npm i @percy/playwright

**Percy Execution command in Package.json:**

"scripts": {
    **"test": "percy exec -- playwright test",**
  },

**Percy Token Command:**

1. set PERCY_TOKEN=<Project token>

2. **To execute in powershell**: $Env:PERCY_TOKEN="<Project token>"

**Percy Dashboard:**

https://percy.io/

**Percy Documentation:**

1. https://docs.percy.io/docs/cli-config

2. https://docs.percy.io/docs/playwright-tutorial
