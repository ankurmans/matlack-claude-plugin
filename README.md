# Matlack for Claude

[Español](README.es.md)

Matlack is for sending proposals, quotes and agreements and getting them signed. This plugin connects Claude to your Matlack account and adds nine skills for using it.

## What it does

- Drafts a proposal, quote or statement of work from your notes or a call transcript, with a pricing table, terms and a signature block.
- Tells you who has opened and signed a document, what they spent time on, and what is waiting on whom across your recent documents.
- Writes a message to a client who has gone quiet, for you to send yourself.
- Prepares a small PDF for signature, or points you to the upload page for a larger one.
- Gives you a link to check a draft and send it yourself.

No tool can send, sign or delete a document.

## Setup

You need a Matlack account, which you can create on the Matlack website.

1. Add the plugin and connect Matlack when Claude asks. Your browser opens Matlack, where you sign in and choose what Claude may do.
2. Say "Help me get started with Matlack".
3. To disconnect it, open Connected AI apps in your Matlack account.

## What it runs and connects to

The hosted MCP endpoint is `https://matlack.io/api/mcp`. Connect it using the authorization flow described in the [MCP guide](https://matlack.io/mcp).

The plugin is nine sets of written instructions and a connection to one remote server: Matlack's own, run by KMF Ventures. It runs no code on your computer.

Claude sends that server what a request needs: the text and prices of a proposal, a PDF you choose, and the names and email addresses of the people it is for. The server returns the titles, totals and status of your documents, the names of clients and signers, when they opened or signed, and how they read them. What Matlack keeps, and for how long, is in Matlack's privacy policy, which this listing links to.

## Limits

- The lists show your 10 most recent proposals and your 10 most recent signature requests.
- A draft can't be edited from Claude. Open its link to change it.
- Matlack is made for ordinary business agreements. It isn't for wills, family law, court papers or consumer notices with their own legal rules.

## Help

The tool reference and the contact page are linked from this listing and from the Matlack website.
