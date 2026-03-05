# Our Finances - a long-term decision planner

A private planning app for two people to compare big money decisions over
decades: pay cash or take credit, rent or buy, when to retire, what kids cost.

- Compare tab: net worth of several scenarios on one chart, month-by-month.
- Scenarios: household + planned events (property, moves, purchases, kids,
  retirement), optional inflation.
- Data lives in the browser and (next step) syncs between devices through a
  private GitHub repository.

## Development

```bash
npm install
npm run dev     # local dev server
npm test        # calculation engine tests
npm run build   # type-check + production build
```

Code layout: `src/engine` pure calculation engine, `src/model` data model,
`src/sync` GitHub storage, `src/state` app state, `src/ui` React screens.
