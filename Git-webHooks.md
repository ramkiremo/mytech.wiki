Basic Setup

Source: https://support.hockeyapp.net/kb/third-party-bug-trackers-services-and-webhooks/how-to-set-up-a-webhook-in-github
Follow these steps to set up the webhook:

In HockeyApp:
Click on your app on the Dashboard, then on Manage App > Bug Tracker.
If not already done, configure your GitHub account.
After successfully authenticating against GitHub, copy the webhook URL from the HockeyApp page for GitHub settings to your clipboard.
In GitHub:
Sign in, then select the related repository you own.
Click on "Settings" on the right panel.
Then click on "Webhooks & Services" on the left panel.
Click on the "Add WebHook" Button.
Paste the copied URL in the URL form field.
Select "application/json" as the content type.
Select "Let me select individual events" and check "Issues".
Remain the "Active" checkbox checked.
Click on "Add webhook" to save the webhook.
Your configuration should look similar to this screenshot:
GitHubWebhook.png