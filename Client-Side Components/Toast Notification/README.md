# Toast Notification (Client-Side)

Lightweight, reusable client-side toast notifications for ServiceNow forms and Service Portal.

## What it is
A tiny UI script that exposes `window.SnToast.showToast(type, message, opts)` for showing non-blocking toast messages (success, error, warning, info).

## Files
- `toast.js` — UI Script code (copy into a ServiceNow UI Script or include in Service Portal / widget).
- `demo_client_script.js` — Example client script showing how to call the toast.

## Usage
1. Add `toast.js` as a UI Script (global or scoped).
2. From any client script or widget, call:
```js
SnToast.showToast('success', 'Saved successfully');
