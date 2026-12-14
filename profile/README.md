# TovaHub

We offer self-managed Linux VPS hosting. You can fund your team's USD balance with USDC or USDT on supported networks. Standard email signup doesn't ask for your legal name or an ID upload.

### Can I check prices before creating a TovaHub account?

Yes. [View prices, stock and deposit networks](https://tovahub.com/pricing/) in your browser. Choose a region and billing term. If you only need one month, select **1 month** and compare the total due. A lower monthly average can require paying for a full year or two upfront.

[日本語](https://tovahub.com/ja/pricing/) · [한국어](https://tovahub.com/ko/pricing/) · [繁體中文](https://tovahub.com/zh-TW/pricing/) · [Español](https://tovahub.com/es/pricing/)

Open **Supported USDC and USDT deposit networks**. Check the row for the token you hold. A network listed for USDC may be missing from the USDT row. If your wallet or exchange doesn’t offer a matching pair, don’t send funds.

### Can I check the same details in Codex?

If you use [Codex CLI](https://developers.openai.com/codex/mcp/), add this block once to your user-level `config.toml` and start a new session. It enables just two public queries for this connection. Neither needs a TovaHub token.

```toml
[mcp_servers.tovahub_catalog]
url = "https://tovahub.com/mcp"
enabled_tools = ["list_vps_plans", "get_deposit_options"]
```

Try asking:

> I have USDC on Base. Using only tovahub_catalog, find an in-stock EU plan with 4 vCPUs and 8 GB RAM. What is the listed one-month price? Is USDC on Base currently available for deposits? If either check fails, say which one.

In the raw response, `periods[].usdAmount` is the full term in cents. For example, `"2500"` would mean $25.00 for the entire term. For deposits, check that the network is available and lists your token. Always get your deposit address from Billing. Don’t use a token contract or mint address as the recipient.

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
