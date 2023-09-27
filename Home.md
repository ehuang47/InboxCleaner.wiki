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

There's a list of emails I recorded back in 2021 (may not be reliable) whose links could not be used to unsubscribe from, or it "fails"...
  - noreply-maps-timeline@google.com
  - noreply@em.overwatchleague.com
  - retail_survey@feedback-vanguard.com
  - news@e.cottonon.com
  - email@swagbucksemail.com
  - newsletter@reliablerxpharmacyemail.com
  - email@engage.windows.com
  - fortnite@epicgames.com

Some emails have a non-standard text that contains the hyperlink for redirecting you for unsubscribing. Some example phrases are:
  - Venmo emails have that word, but there's no link to unsubscribe. Says "You cannot unsubscribe from these emails".
  - Vanguard has specific steps, with the phrase "To customize your preferences or unsubscribe from alerts, follow these steps"
  - When the thread message is clipped, you need to navigate to the full page to find the unsubscribe link.
  - Unsubscribe link appears in the header, titled <u>Unsubscribe</u>.
    - Sometimes, if clicked, it's not redirecting, but pops up: **Are you sure you'd like to stop receiving similar messages from Verizon Fios? If so, you'll be taken to <u>this</u> link to unsubscribe.**
  - Unsubscribe link appears in the body of the thread message, in various phrases, with various href innerText.
    - "Click here to <u>unsubscribe</u>".
    - "Click <u>here</u> to unsubscribe".
    - "<u>Click here</u> to unsubscribe".
    - "<u>Click here to unsubscribe</u>".
    - "<u>Unsubscribe from CARFAX Messages</u>"
    - "<u>Unsubscribe here</u>"
    - Unsubscribe: https://www.lifetime.life/en/membership/unsubscribe.html
    - Unsubscribe from this campaign <u>here</u>
    - You can unsubscribe by clicking <u>here</u>
    - To unsubscribe, please click <u>here</u>