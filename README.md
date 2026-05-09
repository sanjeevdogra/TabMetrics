# TabMetrics

TabMetrics is a Chrome and Microsoft Edge extension that gives you a lightweight tab-time view of browser usage.

## Features

- Tracks active browser time only while a browser window is focused.
- Aggregates time spent on the active tab.
- Highlights the top tab by total active time.
- Shows a ranked top-10 tab list in a polished popup UI.
- Lets you refresh the summary or reset all captured usage data.

## How it works

The extension uses a Manifest V3 background service worker to record elapsed time whenever the active tab changes, the browser window focus changes, or a periodic heartbeat alarm fires. Usage data is stored locally with `chrome.storage.local`.

## Install locally

1. Open Chrome or Edge and go to the extensions page.
2. Turn on **Developer mode**.
3. Choose **Load unpacked**.
4. Select the `TabMetrics` folder.

## Usage

1. Keep a browser window focused while you browse.
2. Open the TabMetrics popup.
3. Click **Refresh** to fetch the latest summary.
4. Review total browser time, the top tab, and the ranked list.
5. Click **Reset data** if you want to clear all usage history.

## Notes

- Internal browser pages such as `chrome://` or `edge://` may appear with their full internal URL.
- Because Manifest V3 service workers can suspend between events, the extension uses a one-minute heartbeat alarm to keep elapsed-time totals moving forward while a tab remains active.