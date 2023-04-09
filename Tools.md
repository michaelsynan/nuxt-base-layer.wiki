**Design System config tools are located in `/config`.**
## generateColors.js

Run with:

```
node ./config/generateColors.js
```

Uses chroma-js to produce color palettes for the following values: 

- Primary (default, light, dark)
- Secondary (default, light, dark)
- Tertiary (default, light, dark)

The above values get written to `design_tokens.yaml`. 

## addColors.js

Run with:

```
node ./config/addColors.js
```

Imports `design_tokens.yaml` values into `nuxt.config.ts`. 

> You can edit `design_tokens.yaml` directly if you want to provide your own color palette.
