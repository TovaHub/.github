# TovaHub

We offer self-managed Linux VPS hosting. You can fund your team's USD balance with USDC or USDT on supported networks. Standard email signup doesn't ask for your legal name or an ID upload.

### My transfer is confirmed. Where's my server?

A confirmed transfer doesn't automatically create a VPS.

1. Check whether the deposit has been credited to the right team's USD balance.
2. Open that team's order history. If an order is pending, don't place it again.
3. If the funds are available and you haven't placed an order yet, choose a plan and check the full price for the term before you confirm.

If you're unsure whether a payment or order went through, check its status before trying again.

[Check the network, full price and steps to place an order](https://tovahub.com/guides/usdc-vps-buying-checklist/)

### My remote MCP server returns HTTP 200. Why can't I see any tools?

Check the response body. A login page can return 200, and so can a JSON-RPC error. Look for a successful response to `initialize` before debugging tool discovery.

[Run the endpoint check and compare your response](https://tovahub.com/guides/remote-mcp-endpoint-preflight/)

[Subscribe to TovaHub Guides via RSS](https://tovahub.com/guides.xml)
