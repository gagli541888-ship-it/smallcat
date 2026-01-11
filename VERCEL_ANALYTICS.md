# Vercel Web Analytics Integration

This document describes the Vercel Web Analytics implementation for the smallcat project.

## Overview

Vercel Web Analytics has been integrated into the smallcat application to track user interactions, page views, and visitor metrics. This allows you to monitor how users engage with the cat game on the Vercel platform.

## Implementation Details

### What Was Added

The following code was added to `index.html` in the `<head>` section:

```html
<!-- Vercel Web Analytics -->
<script>
    window.va = window.va || function () { (window.vaq = window.vaq || []).push(arguments); };
</script>
<script defer src="/_vercel/insights/script.js"></script>
```

### Why This Approach

Since the smallcat project is a simple static HTML file without a package manager (npm/yarn/pnpm), we used the **plain HTML implementation** approach for Vercel Web Analytics. This approach:

- ✅ Requires no additional npm packages
- ✅ Works seamlessly with static HTML sites
- ✅ Automatically tracks page views and basic metrics
- ✅ Has minimal performance impact
- ⚠️ Does not support route tracking (not an issue for this single-page game)

## How It Works

1. **First Script**: Creates a global `va` function that queues analytics events
   - `window.va` is set to a function that pushes arguments to `window.vaq` array
   - This queues any events that occur before the analytics library loads

2. **Second Script**: Loads the actual analytics tracking script from Vercel
   - The `defer` attribute ensures the script loads asynchronously
   - The script is fetched from `/_vercel/insights/script.js` (available after deployment)
   - Once loaded, it processes all queued events

## Enabling Analytics in Vercel Dashboard

Before the analytics will function, you must:

1. Go to your [Vercel Dashboard](https://vercel.com/dashboard)
2. Select the "smallcat" project
3. Click the **Analytics** tab
4. Click **Enable** to activate Web Analytics

> **Note**: Analytics routes are scoped at `/_vercel/insights/*` and will be created after your next deployment.

## Deployment

To deploy with Web Analytics enabled:

```bash
vercel deploy
```

After deployment:
- The analytics script will automatically start tracking visitors
- Page views and visitor metrics will be recorded
- Data will appear in your Vercel Dashboard after a few days of traffic

## Verification

To verify analytics is working:

1. Deploy your app to Vercel
2. Visit your app in a browser
3. Open the browser's Network tab (F12 → Network)
4. Look for a request to `/_vercel/insights/view`
5. If present, analytics is working correctly

## Next Steps

### View Analytics Data

Once you have visitors:
1. Go to your Vercel Dashboard
2. Select the smallcat project
3. Click the **Analytics** tab
4. Explore metrics like:
   - Total page views
   - Unique visitors
   - Top pages (in this case, the root path)
   - Visitor countries and browsers

### Custom Events (Pro/Enterprise Plans)

If you upgrade to Vercel Pro or Enterprise plans, you can track custom events like:
- Button clicks
- Game milestones (score achieved, obstacles dodged)
- User interactions
- Custom metrics

Example of custom event tracking:

```javascript
window.va('event', {
    name: 'game_score',
    value: scoreValue
});
```

## Privacy & Compliance

Vercel Web Analytics complies with:
- GDPR requirements
- No cookies used
- Privacy-focused analytics
- CCPA compliant

For more information, see [Vercel's privacy policy](https://vercel.com/legal/privacy-policy).

## References

- [Vercel Web Analytics Documentation](https://vercel.com/docs/analytics)
- [Custom Events Guide](https://vercel.com/docs/analytics/custom-events)
- [Analytics Filtering](https://vercel.com/docs/analytics/filtering)
- [Troubleshooting Guide](https://vercel.com/docs/analytics/troubleshooting)

## File Changes

**Modified Files:**
- `index.html` - Added Vercel Web Analytics scripts in the `<head>` section

**No package.json changes were needed** as this implementation uses the zero-dependency HTML approach.
