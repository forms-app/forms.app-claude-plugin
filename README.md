# forms.app for Claude

Create any online form from a conversation with Claude, collect unlimited responses, and turn the results into insight. The plugin connects Claude to your [forms.app](https://forms.app) account and adds a skill that teaches Claude how to build, edit, and analyze forms well.

## What you can do

- **Create forms from a description.** "Create an onboarding survey for a branding agency with contact details, brand personality questions, and must-haves."
- **Edit existing forms.** Add or rewrite questions, set up conditional logic, scoring, thank-you pages, design, and publishing schedules.
- **Preview forms in the chat.** Claude can show an interactive preview of a published form, or open your form library to pick one.
- **Evaluate performance.** "Look at my job application form's content, drop-off rates, and statistics, and tell me how to improve conversions."
- **Analyze submissions.** "Based on our employee survey responses, what should we prioritize to improve morale and collaboration?"
- **Visualize results.** "Get the statistics and drop-off rates of my feedback form and create visuals I can use in a presentation."

## Getting started

Connect **forms.app** from the plugin's **Connectors** tab. You sign in to your forms.app account on forms.app's own sign-in page. If you don't have an account yet, you can create one there for free. Then ask Claude to create or analyze a form.

## What's included

| Component | Purpose |
| --- | --- |
| forms.app connector | The remote forms.app server at [api.forms.app/mcp](https://api.forms.app/mcp) |
| forms-app skill | Instructions for creating, editing, previewing, and analyzing forms with the connector's tools |

## What the connector's tools can do

Besides reading your forms, responses, and statistics, the connector's tools can make changes to your forms.app account:

- **Create and change:** create new forms, copy public forms.app forms into your account, and edit questions, logic, design, and other form options.
- **Publish:** make a form live or take it offline, and set when it opens and closes. A published form can be reached by anyone with its link.
- **Change access:** change who can fill in a form, for example with a password, response limits, or a private list of allowed email addresses.
- **Send:** turn on or change email notifications that forms.app sends when someone submits a form.
- **Delete:** set data retention rules that automatically delete submissions after a period.
- **Workflows:** create and edit workflows that run after each submission, including removing or disconnecting their steps. Once a workflow is published in forms.app, its steps can send email and pass submission data to other services.

The connector has no payment tools.

## Data and privacy

- The plugin contains no code that runs on your device. It holds only Markdown, JSON, and an icon.
- All actions go through the forms.app MCP server at `https://api.forms.app/mcp`, which acts on your forms.app account after you sign in. Form content, form options, and the submissions and statistics you ask about are exchanged between Claude and forms.app.
- The plugin sends no data to any other service and stores nothing itself. forms.app stores your forms and responses under its [Privacy Policy](https://forms.app/en/privacy-policy) and [Terms of Service](https://forms.app/en/terms).

## Support

Contact the forms.app team at [forms.app/en/contact-us](https://forms.app/en/contact-us).
