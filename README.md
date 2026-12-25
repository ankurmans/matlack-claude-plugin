# Matlack for Claude

Matlack is for sending proposals, quotes and agreements and getting them signed. This plugin connects Claude to your Matlack account and adds four skills for using it.

## What it does

- Drafts a proposal or quote from your notes, with a pricing table, terms and a signature block.
- Tells you who has opened and signed a document, and what they spent time on.
- Prepares a small PDF for signature, or points you to the upload page for a larger one.
- Gives you a link to check a draft and send it yourself.

No tool can send, sign or delete a document.

## Setup

You need a Matlack account, which you can create at https://matlack.io.

1. Add the plugin and connect Matlack when Claude asks. Your browser opens Matlack, where you sign in and choose what Claude may do.
2. Say "Help me get started with Matlack".
3. To disconnect it, open Settings in Matlack, then Connected AI apps.

## What it runs and connects to

The plugin is four instruction files and the address of one remote server, `https://matlack.io/api/mcp`, run by KMF Ventures. It has no hooks and no scripts, and it installs nothing.

Claude sends that server what a request needs: the text and prices of a proposal, a PDF you choose, and the names and email addresses of the people it is for. The server returns the titles, totals and status of your documents, the names of clients and signers, when they opened or signed, and how they read them. What Matlack keeps, and for how long, is in the [privacy policy](https://matlack.io/privacy).

## Limits

- The lists show your 10 most recent proposals and your 10 most recent signature requests.
- A draft can't be edited from Claude. Open its link to change it.
- Matlack is made for ordinary business agreements. It isn't for wills, family law, court papers or consumer notices with their own legal rules.

## Help

[Tool reference](https://matlack.io/mcp) · [Contact](https://matlack.io/contact) · support@matlack.io
