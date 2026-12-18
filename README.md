# CarScout for Claude

CarScout watches used-car listings for the exact car you want, down to trim and color. Each scout is checked about every 24 hours, and new matches and price drops arrive in one daily email. This plugin lets you run your scouts from a Claude chat.

Scout tools require an active [CarScout](https://usecarscout.com) Search Pass ($19 one-time for 30 days or $49 one-time for 90 days; both expire automatically) or Annual plan ($99/year). Every plan includes 3 scouts. VIN, recall, and US/Brazil market tools work without an account.

## What you can do

- Create, edit, or delete a scout: make, model, trim, years, price, mileage, colors, features, and distance from your ZIP code. For example: "a 2019–2022 Subaru Outback Touring in Ice Silver, under 60,000 miles, within 50 miles of 94107."
- Review the matches your own scouts saved, and dismiss the ones you don't want.
- Decode a VIN, check model-year NHTSA recalls, and see dated average asking prices and EPA fuel economy in the US or asking prices in BRL in Brazil.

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
