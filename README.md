# CarScout for Claude

CarScout watches used-car listings for the exact car you want, down to trim and color. Each scout is checked about every 24 hours, and new matches and price drops arrive in one daily email. This plugin lets you run your scouts from a Claude chat.

Scout tools require a [CarScout](https://usecarscout.com) subscription ($5/week, $15/month, or $99/year). VIN, recall, and market tools work without one.

## What you can do

- Create, edit, or delete a scout: make, model, trim, years, price, mileage, colors, features, and distance from your ZIP code. For example: "a 2019–2022 Subaru Outback Touring in Ice Silver, under 60,000 miles, within 50 miles of 94107."
- Review the matches your own scouts saved, and dismiss the ones you don't want.
- Decode a VIN, check model-year NHTSA recalls, and see dated average asking prices and EPA fuel economy for a model year.

The first time you use a scout tool, Claude asks you to sign in to CarScout.

## What the plugin connects to

The plugin adds one remote MCP server, `https://mcp.usecarscout.com/mcp`, run by CarScout. It has no hooks, scripts, or local commands. Its skills only tell Claude how to use the tools, and send nothing on their own.

When Claude calls a tool, it sends that tool's inputs to the server: scout criteria, a scout or match ID, a VIN, or a make, model, and year. Sign-in uses OAuth with CarScout's account system, so Claude never sees your password. The server returns only your own scouts and matches.

## Privacy and support

- Privacy policy: https://usecarscout.com/privacy
- Terms: https://usecarscout.com/terms
- Support: support@usecarscout.com

## License

MIT
