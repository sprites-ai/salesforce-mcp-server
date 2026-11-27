# Example prompts for the Salesforce MCP server

These work as written in Claude, ChatGPT, Cursor, Codex, Gemini CLI and the other clients listed in the README. Anything that changes the account comes back as an approval first.

## Read and report

- Ask Sprites how many new Salesforce leads came in this month next to our ad spend.
- Use Sprites to track Salesforce pipeline created against our LinkedIn budget.

## Change, create and launch

- With Sprites, set a goal of 20 won deals in Salesforce this quarter.

## Recurring

- Every Monday, have Sprites check the won-deals goal against last week’s ad spend.

## Tips

- Name the campaign, ad set or page in full. Sprites receives only the request, not the earlier chat.
- Say the period ("last 30 days", "this quarter"); your client passes today's date so it resolves correctly.
- Working on several businesses? Say "switch to <business name>" first (`choose_business`).
- To compare channels, ask about them in one request, for example "compare Google and Meta CPA last month".
