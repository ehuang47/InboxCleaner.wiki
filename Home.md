Welcome to the InboxCleaner wiki!

## What is InboxCleaner?

A Google Chrome extension that will:
1. parse all emails in your Gmail inbox
2. display a list of email addresses that you're subscribed to
3. enable you to easily unsubscribe from and/or delete all emails from that address, **with one click of a button**.

## What problem does it solve?

I've used the same emails for years, and after submitting many forms or registering many accounts, I've accumulated a lot of email subscriptions to services I am not interested in. I created this extension to help me clean it up, so my inboxes only get emails about services that I actually use.

## How does it accomplish its goals?

- InboxSDK: for selecting & injecting DOM elements into Gmail's UI to add custom Gmail-themed UI more seamlessly
- Gmail API: for fine-grain control over operations like email parsing, reading, deleting

## What is not supported?

There's a currently-known list of emails that cannot be unsubscribed from, or it "fails"...
  - noreply-maps-timeline@google.com
  - noreply@em.overwatchleague.com
  - retail_survey@feedback-vanguard.com
  - news@e.cottonon.com
  - email@swagbucksemail.com
  - newsletter@reliablerxpharmacyemail.com
  - email@engage.windows.com
  - fortnite@epicgames.com