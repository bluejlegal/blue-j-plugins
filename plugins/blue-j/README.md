# Blue J

Use Blue J's tax intelligence to power your tax work: research, review returns, respond to notices, analyze agreements, draft client communications, and more. Requires a Blue J account.

## Who it's for

Blue J is for tax and accounting professionals. Answers are AI-generated research, not professional advice: review them, and check the cited sources, before you rely on them or advise anyone.

## What you need

- **A paid Blue J subscription.** Your plan determines which jurisdictions and content you can access.
- **Access from your agent, turned on for your organization in Blue J.** If you are not sure whether access is enabled, contact Blue J support.

## What's included

- **The Blue J connector** (an MCP server). The connector gives the agent access to Blue J's tools (`blue-j-ask-us`, `blue-j-ask-ca` and `blue-j-ask-uk`), depending on your subscription. It also lets the agent open the Blue J sources it cites.
- **The [`blue-j-tax-research` skill](skills/blue-j-tax-research/SKILL.md)** (included with the plugin). The skill guides the agent in sending your tax questions to Blue J and in keeping Blue J's source citations in its answers.

## Install

### Claude connector

1. In claude.ai, go to **Customize › Connectors** and click **+** next to **Connectors**.
2. Find **Blue J**, select it, and click **Connect**.
3. Sign in with your Blue J account.
4. In a chat, check that Blue J is turned on under **+ › Connectors**.

On Team and Enterprise plans, an Owner first adds Blue J for the organization: in **Organization settings › Connectors**, click **Browse connectors**, select **Blue J**, and click **Add to your team**. Each member then connects it and signs in with their own Blue J account, as in steps 1 to 3.

You can also add the connector by URL. In **Customize › Connectors**, choose **Add custom connector**, enter `https://mcp.askbluej.com/mcp`, and sign in with your Blue J account. On Team and Enterprise plans, an Owner adds it under **Organization settings › Connectors** instead.

## Your data

Your prompts go to Blue J, along with any facts and document excerpts the agent includes in them. See Blue J's [privacy notice](https://www.bluej.com/privacy-notice) and Blue J’s [data processing agreement](https://www.bluej.com/uk/data-processing-agreement).

## Terms of Service
Your use of Blue J is subject to Blue J's [terms of use](https://www.bluej.com/terms-of-use).

## Troubleshooting

- **You signed in, but the agent still can't reach Blue J.** Your organization may not have access from this agent enabled in Blue J. Contact Blue J support.
- **A jurisdiction's research tool is missing.** Your subscription may not include it. The agent uses another Blue J tool where its sources cover the prompt, and says when coverage is limited.

## Support

For help with your Blue J account or access, contact Blue J support at support@bluej.com. To report a security concern, email security@bluejlegal.com.
