## 2023-09-27

- Added progress updates through the butter bar, and decided to use the built in timer for messages. Update progress made to last for 60s in case query limits cause user to wait a minute or so.
- Added simple hover styling for table rows to help clarify what you're selecting, and highlighting background of clickable cells.
- Prevented users from starting multiple sync and trash operations concurrently to avoid query rate limits. Used inboxsdk widget to notify the users and extracted logic into a `checkProcessing` function, which could be named better..
- Seems like `identity.getAuthToken` only works on the current profile? 
  - One source said to remove access permissions for the extension at [myaccount.google.com/permissions](https://myaccount.google.com/permissions). This broke the app and now does not ask for tokens, visit <u>chrome://identity-internals</u> and revoke tokens. Then it should re-request permissions.
  - One said you'll need to implement OAuth2 on your own, possibly using `identity.launchWebAuthFlow`. See [stack overflow](https://stackoverflow.com/questions/28675959/login-to-chrome-extension-with-a-google-user-other-than-the-one-in-use-by-chrome) and [github example](https://github.com/mdn/webextensions-examples/tree/1e984e6f2174873cf37f03378825984766ad4e9e/google-userinfo)
  - I thought I'd be able to use manifest "identity.email" permission and access the user info via identity.getProfileUserInfo, but this is just the user's chrome profile. 
  - One workaround: Must reset the cached token at identity internals and also remove and re-install the extension, which lets me re-grant permission for a gmail account of my choice. Since newly issued token should be for the selected auth token, just use the response from gmail api, which contains the email address. Causes delay and pretty unworkable. The other alternative is implement OAuth myself, or switch chrome profiles.
- Annoying refactor: i need message passing for all content script requests that need to retrieve from storage, so it can tell the service worker to make a request to access the current user email, then retrieve from storage, then send a response back asynchronously. My worker receives the message but the response sent is null, even though I log properly.
  - Edit: turns out my offscreen document is sending a response before the service worker, because runtime.sendMessage goes to everyone
- Submitted for review on web store.


## 2023-09-26

- Deciding to add [search query](https://support.google.com/mail/answer/7190?hl=en) for "unsubscribe", which can filter out several thousand threads and thus that many HTTP requests. In my case, dropped from 3400 to 2018. This will then let my senderThreads map to contain all emails for those subscriptions, and I can use this directly for the populated table.
- Going to batch my requests to 250 at a time, and wait for those all to finish, before sending the next 250, for retrieving thread data. Tried 500 but got some 3second timeouts. Even with 250, ill have few errors (query rate limit exceeded). Similarly for trashing threads, i'll batch it to 5 at a time. This should avoid my exceeding the query limits. 10 was too high, I still had timeouts here and there.
- Different reasons that I might be missing the unsubscribe link.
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
- Had to update my regex to not filter out links starting with trk, not sure why its like that. Added logging for successful and error email body message parsing. Adding regex searches to find unsubscribe links
- Finally fixed why my code couldn't extract unsub links, it's because i didn't call the function to parse the payload recursively.

## 2023-09-25

- Got limited by the google api query rate, will avoid sending 3.6k requests. Instead, try to increase the starting point for exponential backoff, beginning at 2^5=32 seconds, and up to 3 retries. This longer initial delay is put in place for getting thread data and thread list. Cannot have threadList querying and failing before threadData finishes. 
- For some reason, when I switch between google accounts, the gmail api still requests the other gmail account's mailbox. Looking at chrome identity, it seems to use the [chrome profile](https://developer.chrome.com/docs/extensions/reference/identity/). Find a way to switch, so I can test with other gmail accounts. At this rate, also move storage to depend on the current user. Then, the reset button should only affect that user entry.
- Decided to separate the map of sender email address to all of its email threads, so it's easier to manage. It helps with consistency, I'm missing some of the threads.
- Limiting max number of threads to parse to 2500, which will avoid query limits. Still keeping the retry logic just in case.
- Bugfix: strange, cannot destructure object properties "name" in for loop like so: `for (const {name, value} of headers)`, probably because name is special or something. Works in console though?
- Some email headers have a "from" property, switching to regex to find it.
- Sending emails to trash takes some time to respond so with a 3sec timeout, I just add a delay of 10 seconds before retrying. Must check axios code of `ECONNABORTED` and also often runs into "too many concurrent requests". No matter what, the requests can take much longer than 3 seconds to complete, I had to raise the timeout to 15 seconds. Seems like moving 141 threads to the trash is my limit. I wonder if I can simplify this with [google apps script](https://medium.com/@maxchuquimia/use-google-appsscript-to-move-old-emails-to-the-bin-automatically-8e0ba5a6b627), programmatically calling it from my chrome extension. 


## 2023-09-24

- Adding custom axios configurations [ref](https://stackoverflow.com/questions/56074531/how-to-retry-5xx-requests-using-axios) to retry requests after 1 second, which hopefully throttles the request rate.
- Rate limit exceeded was fixed by [exponential backoff](https://developers.google.com/gmail/api/guides/handle-errors#exponential-backoff), using up to 5 retried requests for 3000 queries, which took 1.169 minutes.
- Bugfix: `chrome.tabs.query` could not find the active tab if querying after syncing all threads, not sure why.
- Added a method to retrieve the user's profile so I can dynamically request all threads based on their total mailbox size
- Refactored log messages to go through the logger, so it can be turned on/off through the env file.
- Added stylistic changes to make buttons match google's style
- Fixing loading & error handling between content script and service worker to properly notify users via inboxsdk butterbar
- Able to mass-trash threads, adding total thread count for better visibility. Issue? Moving to trash does not update the subscription count of how many there are.
- Forgot to update `manifest.json` after changing permissions to let me move to trash. Should figure out how to manually reset this for testing purpose.
- Reached query rate limit and got timed out for ~20 minutes after 130k requests. Does batching help reduce this?

## 2023-09-21

- Set up the code for trashing threads, updating permissions for the extension to .modify, which is a bit less than being able to permanently delete threads.
- Bugfix: axios response interceptor used the wrong variable "error" instead of e.
- Bug?: [rate limit exceeded](https://developers.google.com/gmail/api/guides/handle-errors#:~:text=An%20error%20403%20occurs%20when,The%20daily%20limit%20was%20exceeded.), so queries result in errors. View the logged axios.data error messages and reasons for more details. Also, click service worker dev tools network tab and double click the failed request to open JSON information. For some reason, a request is unauthorized? Either way, after 2500 thread requests, it hits the query limit.

## 2023-09-20

- CustomListRoutes don't work, they require you to have actual email message/thread IDs to generate the list. Documentation was vague, refer to [github examples](https://github.com/InboxSDK/InboxSDK/blob/main/examples/nav-menu/content.js) on how to use the API.
- Migrating to raw HTML/CSS/JS UI for generating the subscription list page. Easily added custom css with my own stylesheets by linking through manifest.json's `content_scripts` property array.
- Adding new icons for subscriptions and extension logo. Using flaticons, sources linked in readme
- Creating separate functions to load UI components like buttons, separating renderUI logic into sub count vs page contents.
- Hesitating on keeping top-level references to the inboxsdk views, to access them when page needs to update. For now it's ok?
- Using inboxsdk's ButterBar for easy display of notifications for when syncing emails and successfully loading them. Errors are not notified atm. Widget seems intrusive, I don't need it atm.
- Auto-searching feature: had trouble creating and dispatching my custom keyboard event for pressing enter, which didn't trigger the search. Instead, I just loop through that search form's elements, which will populate the input field first, then click the search button.
- Had to fix duplication of subscription tags on thread previews, because I did not remove the handler it's registered with.
- Adding delete subscription feature was really simple, styling was harder.
- Clicking the container of the trash icon would delete because it has the name, but clicking anything within it would not delete. Is there a way to simplify this by making the container overlay? But I still want its background to change color when hovering.
- Bugfix: clicking on the checkbox itself did not seem to trigger the check. What really happened was it would properly check the box, but the event bubbles up to my event listener that will check it again programmatically, undoing the default behavior. Fixed by checking for the event target being an input.
- Intended feature that I mistook as a bug: when syncing, it tracks the timestamp. If in the future, you decide to sync again, it will stop checking when it comes across an email whose timestamp is later than the time you synced. This prevents unnecessary scanning.

## 2023-09-19

- Refactoring: deleted unused code for setup OAuth2.0 on my own, changed the thread parsing data to one chained .then, updating axios timeout to 5s because loading requests takes some time
- Instead of reloading when content script receives updated subscriber message, run the reset function and UI init code. Makes use of section view's remove method.
- Working on creating a custom list route + nav menu heading, to be under Inbox, which says "Subscriptions". UI will basically mimic the inbox seamlessly.

## 2023-09-14

- Switching from fetch to axios with req/res interceptors in the service worker for my API requests simplifies a lot of code. New issue: in the browser, axios tries to use an adapter to XHR. XHR is not accessible in service_workers, hence `Adapter xhr is not supported by the environment`. Using a fetch adapter to make it work [tool](https://www.npmjs.com/package/@vespaiach/axios-fetch-adapter) to make it use fetch requests.
- Bugfix: As of 9/14/23, axios is at v1.5, and the fetch adapter was written two years ago, requiring axios v0.27.2. The source code changed, the axios export paths were remapped to start with `/unsafe`, and `isStandardBrowserEnv` moved to another file. Luckily, the fetch adapter is all one file, so for now, I can copy paste the code and use the updated script with the proper paths. I also needed to change the way imports were made
  - [Unable to use axios in service worker](https://github.com/axios/axios/issues/4458)
  - [Making axios compatible using fetch adapter](https://stackoverflow.com/questions/66305856/typeerror-adapter-is-not-a-function-error-when-using-axios-and-webpack-in-chrom/70206333#70206333) with [repo](https://github.com/vespaiach/axios-fetch-adapter)
  - `isStandardBrowserEnv` paths: [axios v0.27.2](https://github.com/axios/axios/blob/v0.x/lib/utils.js) vs [axios v1.x](https://github.com/search?q=repo%3Aaxios%2Faxios%20isStandardBrowserEnv&type=code)
  - [`import default` in order to access export default { a, b, c }](https://stackoverflow.com/questions/74812205/whats-causing-export-default-imported-as-axios-was-not-found-in-axios)
- Note: Make more use of `console.trace()` for error stack trace logging? I still feel like console.log is more specific though.

## 2023-09-11

- Everything works as expected, but I'm manually setting up the OAuth2 workflow. Switched to use chrome.identity, as recommended. Fixed the issue, `Unchecked runtime.lastError: OAuth2 request failed: Service responded with error: 'bad client id: 142584390652-mue36fi88oto69q6a1nr9891udikaqrh.apps.googleusercontent.com'`. I referred to these sources to help create a consistent extension ID, after paying for the chrome dev account $5 signup fee. [Source1](https://developer.chrome.com/docs/extensions/mv3/tut_oauth/) [Source1.5](https://developer.chrome.com/docs/apps/app_identity/#how) [Source2](https://stackoverflow.com/questions/24987951/chrome-identity-getauthtoken-returning-bad-client-id-0-error) [Source3](https://stackoverflow.com/questions/21497781/how-to-change-chrome-packaged-app-id-or-why-do-we-need-key-field-in-the-manifest/21500707#21500707)
- Removed any old code related to manually handling OAuth2.0 workflow
- View currently cached tokens at `chrome://identity-internals/`.
- Updating manifest.json, removing this still works, not sure what it does. though...?
```
  "content_security_policy": {
    "extension_pages": "script-src 'self'; object-src 'self'"
  },
```
- Refactored majority of thread parsing code into singleton services, loggers, daos, and util functions for anything private or abstracted.
- Issues with DOMParser not being accessible in service_workers (v3) due to not having DOM access. Switching to offscreen documents for limited chrome.runtime API usage. Added `offscreen` permissions to manifest. Could not have 1 html file and inline script, it violated `script-src: self` security reasons and required some hash or nonce. Instead, I created a separate external script and linked it to html, and moved my `getUnsubLinkFromHtml` function to the script because it required DOM apis. [Source](https://stackoverflow.com/questions/68964543/chrome-extension-domparser-is-not-defined-with-manifest-v3)
- Bug: `undefined is not iterable`, whenever I'm re-syncing when I already have subscription list


## 2023-09-10

- Came across workona notes on the extension from a while back, updating the list of issues
- Failed links
  - noreply-maps-timeline@google.com
  - noreply@em.overwatchleague.com
  - retail_survey@feedback-vanguard.com
  - news@e.cottonon.com
  - email@swagbucksemail.com
  - newsletter@reliablerxpharmacyemail.com
  - email@engage.windows.com
  - fortnite@epicgames.com
- Issues
  - not auto-deleting unless i want extra gmail permissions, or i apply for >15k quota
- Switching from appending access token through query param, to an Authorization HTTP header Bearer value because query strings tend to be visible in server logs.
- Bug: Currently, the OAuth process begins when loading the page, as long as there's no token. Instead, switch to doing it lazily or as needed, so add some middleware code that checks for a token before doing operation, and if fails, then it triggers the auth process. This means we only need to redirect to OAuth server when user actually wants to use our feature, and they don't already have auth token. Will cause another issue: the browser takes care of redirects, so we should have some script be executed on each page load to parse the url for any possible access token. We might not be able to rely on sending a message and having the service worker access the `sender.url`. Refer to the bottom code [snippet](https://developers.google.com/identity/protocols/oauth2/javascript-implicit-flow).
- Bugfix: Manually clearing chrome.storage or token expiration, refreshing the page, redirecting through OAuth, verifying, and redirecting back to gmail does not re-execute the code to inject sdk components into the DOM. Confirmed that the entire auth setup code runs fine.
  - Might not be. I think it's fixed by just having the service worker sendResponse(), preventing content script from hanging.
- Bugfix: Unable to query google api because I was doing url + urlSearchParams, which does not include the `?`. I need to compose my own string for it to be a proper url with query params. 
- Potentially my problem: `An iframe which has both allow-scripts and allow-same-origin for its sandbox attribute can escape its sandboxing.`

## 2023-09-09

- Added auth token expiration checking prior to redirecting to Google OAuth server.
- Bugfix: When our token is expired, it tries to redirect to the oauth server, but content script's `window.location.hash` is just our redirected url for gmail, excluding the access token. Is it because we are too late? And somehow, the service worker can find the token in `sender.url`, so for now, I just extract the hash myself via `new URL()`.
- Bugfix: After switching from gapi-based APIs to raw http with fetch + including tokens, I get `blocked by CORS policy. No 'Access-Control-Allow-Origin' header is present on the requested resource. If an opaque response serves your needs, set the request's mode to 'no-cors' to fetch the resource with CORS disabled.` Also plan to add axios for interceptor + json decoding.

## 2023-09-08

- Bugfix: Trying to redirect to google's OAuth server caused `error 400 "response_type" required`, mainly because my redirect_uri param contained a hash "#inbox", ruining the entire url. 
- Bugfix: `redirect_uri_mismatch`, because my google dev console's client ID was for type chrome extension, and it does not allow any options to specify a list of authorized redirect urls. Creating a new one for "web application" solves the issue. [Source](https://stackoverflow.com/questions/11485271/google-oauth-2-authorization-error-redirect-uri-mismatch) 
- Bugfix: If all is good, my extension still hasn't been verified, so users get a warning before clicking the redirect, `Google hasn’t verified this app`.
- Note: We cannot view an extensions `chrome.storage` in devtools like we do localStorage, so one alternative is to use the background page's (service worker) console and enter `chrome.storage.local.get(console.log)`.

## 2023-09-07

- While working more on my AuthService and separating auth setup into their own functions, I realized how messy my message passing can be with lack of typing & structure, and the code isn't self-documenting in terms of whether the constants are for messages or for storage keys. Will refactor into typescript + static classes + message creators.
- Running into bugs with sendMessage, the awaited result was undefined because of my async runtime.onMessage listener. I instead need to use a regular callback that returns true, and inside, call some async wrapper with the handler logic. 


## 2023-09-05

- Updating error handling to use try-catch for async-await style, rather than .catch()
- Moved documentation to the github wiki
- Dev workflow: Getting into the habit of making code changes > clicking `Update` in chrome://extensions, and reloading the Gmail page to see new results. Then look at `Inspect views service worker` link to read console from service worker script.
- Updating `content_security_policy` because we're not allowed to load/execute remote libraries/scripts, like GAPI. Must include in the extension bundle. Still figuring out the keys `extension_pages` and `sandbox`, and how to use things like `script-src` vs `object-src` vs `default-src` vs `worker-src`. 
- Removed `inboxsdk.js` from `content_scripts` in manifest because it would load and do unsafe eval calls.
- **WITHOUT WEBPACK** Migrated to modularized js files, which requires specific import handling for content script and service workers
  - Content script needs dynamic import() & `web_accessible_resources` key in `manifest.json`. [Source](https://stackoverflow.com/questions/48104433/how-to-import-es6-modules-in-content-script-for-chrome-extension)
  - Service worker doesn't allow dynamic import due to potential offline loading, so it must use es6 `import` (which hides errors and only says `Service worker registration failed` ) or a synchronous `importScripts()` method. I create a wrapper try-catch with `importScripts()` for error handling. [Source 1](https://stackoverflow.com/questions/66406672/how-do-i-import-scripts-into-a-service-worker-using-chrome-extension-manifest-ve/66408379#66408379) [Source 2](https://groups.google.com/a/chromium.org/g/chromium-extensions/c/lLb3EJzjw0o?pli=1)
- Incorporated InboxSDK's v3 compatible setup, where it is installed as an NPM package. Requires npm and webpack setup. [Source 1](https://github.com/InboxSDK/InboxSDK) [Source 2](https://github.com/InboxSDK/hello-world) [Explanation](https://groups.google.com/g/inboxsdk/c/MAT_zImFu5I/m/N_7nDojRAgAJ)
  - Needed to adjust `webpack.common.js` so that CopyWebpackPlugin copies any image assets to the `/dist` folder, which is used for `Load unpacked` button. Still wondering how to incorporate my service worker, and whether I need inboxsdk's `pageWorld` and `background` scripts.
  - Added `scripting` permission for `background` to inject `pageWorld.js`, which seems to have the core inboxsdk code.
  - Moving all content/service worker scripts and helpers into `/src`, since webpack bundles things nicely. Removing `web_accessible_resources` from manifest.
  - Learned that webpack resolves imports, all code is packed into final bundle. Made my service_worker file import `@inboxsdk/core/background.js`, and so it still injects `pageWorld` and allows InboxSDK api to work, while running my service worker logic.
- Can no longer integrate the Google API client libraries (no cloud one for JS, and the client library must be remotely loaded, so it's incompatible with v3 manifest). Switching to raw HTTP requests.
- Needed to enable Gmail api for my developer account on my [console](https://console.cloud.google.com/apis/credentials) and also add scopes for what permissions I can do. Using raw HTTP requests means I should handle OAuth 2.0 myself, relied on the [tutorial](https://developers.google.com/identity/protocols/oauth2/javascript-implicit-flow) and [playground](https://developers.google.com/oauthplayground/).
- Service workers do not have direct access to the window object, so I need to pass messages to content script to redirect for OAuth and retrieve access token.


## 2023-09-04

- Moving main scripts to root and modules to `/scripts`
- Updating to v3 manifest, changing `background.js` to `service_worker.js`
  - Getting rid of any global variables and scoping them within functions
  - Taking out any functions related to emails, thread parsing to `EmailService.js`
    - Had to update their parameters because they were impure and updated global variables
- Migrating from long-lived port connection to one-time messaging because service_workers should not add listeners in callbacks/promises. [Source](https://developer.chrome.com/docs/extensions/migrating/to-service-workers/#register-listeners)
  - May potentially move back, if I can figure out service worker message passing with `postMessage`. [Source](https://developer.mozilla.org/docs/Web/API/ServiceWorkerGlobalScope/message_event)
  - Might not work though, since web service worker isnt registered like extension service worker. [Source](https://developer.chrome.com/docs/extensions/mv3/service_workers/basics/#register)
- Moved string constants to a constants file
- Switching more code to promise and async-await style
- Updating "global variables" style to read from and update `chrome.storage` because service workers are ephemeral

## 2021-12-22

- Listed file hierarchy in flow.md
- Moved background.js to /js folder.
- Polishing README.md with html section to display logo.

## 2021-12-21

- Removed test files (popup script and page, jquery script, css folder).
  - Removed related code in background and content script.
- Added a flow document to explain the self-defined functions and the chronological execution of code during user interaction.
- Adding table of contents for markdown pages, rearranging file locations.

## 2021-12-16

- I thought I was clever by checking email headers for the sender (to see if we've already scanned their email before) to filter out earlier and improve performance. It caused more errors and underreported how many subscriptions there were. Thankfully for github commit reversions, I got rid of that.
- I learned that I need to catch all my promises or the extension will crash, and I learned that not all header senders were uniform.

## 2021-12-15

- Created HTML elements from scratch to put as instructions in the collapsible section.
- I had issues with the row onclick function callback being unable to correctly navigate to the respective row's unsubscribe link. There was no event parameter, meaning I am unable to figure out which row the click corresponds to. This forced me to manually scan the document for the html injected by inbox and assign javascript onclick listeners to the text element.

## 2021-12-12

- Successfully implemented functions that extract the sender, email address, and unsubscribe link
- Took a while to realize how asynchronous functions worked in this context, and how to wait for
  all the promises to resolve before entering the next loop to get a list of threads. Switched to an
  'async' 'await' model, where calls to thread.list must be synchronous, because the next while loop
  iteration depends on the nextPageToken.

## 2021-12-09

- Used recursion for parsing email messageparts, which condensed code and was more accurate.
- Switched to non-deprecated api requests (google requests using discovery services urls)
- Miserably failing to create a raw http batch request (the format was not well documented) and
  gave up. Requests were received but met with 400, probably due to incorrect format. Unsure of
  effects on performance by not batching.
- Removed B64 library because atob works just fine, if you manually replace -+ \_/

## 2021-12-05

- Imported a B64 library because google responses encode/decode with base64_url.
- Had to read up on email parsing, mime types, etc. to figure out how to properly parse emails.
- Gapi's batch API had issues with deprecation and it using the global path origin
- I began naively parsing messages, their parts and payloads with a while loop.

## 2021-12-03

- Gapi requests had previously failed because I never set the token obtained by chrome.identity.
- Responses from gapi requests were of strange format, so it took trial and error of logging it to
  understand how to parse it correctly and obtain the objects documented in the gmail API.

## 2021-12-02

- Set up gapi and my sync button using a flag to indicate the token is available. I planned out the
  order of events in TODO comments. I decided to stick with just the subscriptions section instead of
  other ideas for the extension.

## 2021-12-01

- Created custom 'man' icon with Google logo color scheme, but icons wouldn't load in inboxsdk
  buttons.
- Managed to create the collapsible "subscriptions" UI and add labels to every thread row view.
  After understanding the general structure of their API, I realized inboxsdk lacked an efficient way
  to extract the email message contents from the front page inbox. I could only wait for the user to
  click on a thread before I could access messages.
- I decided to use gapi so that I could load all threads and parse their emails directly from the
  inbox page. I luckily found a code sample explaining how to load gapi client library in a chrome
  extension. It was redundant by using chrome.identity and gapi.authorize to obtain an oauth2 token.
  I condensed the code, resulting in chrome.identity > xmlhttprequest load client script > load client.
- Manifest required 'content_security_policy' to explicitly allow google api urls and unsafe-eval
  if I wanted to load the gapi client. I also needed to set oauth client id and scopes. I proceed
  with gmail.modify because it only lets me view and read, not delete (security???)


## 2021-11-01

- Understanding html files should load javascript files at the bottom so they have knowledge of the
  DOM elements. First experience with jQuery syntax $() and CSS syntax.
- After completing the tutorial, I began migrating back to v2 in order to play with inboxsdk and
  make sense of their documentation.

## 2021-10-20

- Beginning to learn about communication between content/popup/background script through single-time
  messaging and long-lived ports. Background scripts execute immediately when first unpacking or
  updating, content scripts load when accessing webpages, and popup scripts are based on clicking
  the browser button. Starting to get the hang of callback functions and content script limitations.
- Followed a basic chrome extension tutorial on popup scripts for opening a new tab equal to the
  current tab.

## 2021-09-07

- First setting up the Chrome extension. Unaware of manifest.json and the difference between
  background, content, and popup scripts. I was confused about why inboxsdk (v2) would not work with
  manifest v3, until reading the chrome documentation.
