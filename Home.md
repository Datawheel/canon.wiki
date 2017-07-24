Welcome to the datawheel-canon wiki!

# Getting Started
`npm i datawheel-canon`

Add to your package.json
```
  "scripts": {
    "dev": "canon-dev",
    "build": "canon-build",
    "start": "canon-start",
  },
```

Make 2 directories
/app
/app/components
/app/pages

Create routes.jsx

Create reducers
index.js

Adding support for language:
Create `LANGUAGES` environment variable

# Deployment

_The following is assuming Ubuntu 16.04 or similar OS_

1. Install necessary software: `nginx`, `supervisor`
2. Clone repo in directory of choosing
3. Build app in cloned dir: `npm run build`
4. Create new nginx site (see instructions [here](https://github.com/Datawheel/company/wiki/Google-Cloud-Compute-Instance-Setup)). _Dont forget to set your custom domain AND port_.
5. Setup supervisor (see instructions [here](https://github.com/Datawheel/company/wiki/Google-Cloud-Compute-Instance-Setup))
6. Restart nginx