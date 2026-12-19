---
name: data-driven-ui-states
description: Design and implement data-driven UI screens covering five states (loading, empty, error, overflow, and loaded). Use when building, refactoring, or reviewing lists, tables, dashboards, forms, charts, and views that load data asynchronously.
---

# Data-driven UI states

Apply these rules to any screen that loads, filters, displays, or saves data asynchronously.

## 1. Core principle

- Account for five states on every data-loading screen: **loading**, **empty**, **error**, **overflow**, and **loaded**.
- Design the **loading** state first, before implementing the loaded state.
- An empty state can appear without an account. For example, a signed-out YouTube home screen displays a simple card because there is no user data.

## 2. Loading state

### Keep the layout shell visible
- Do not replace the entire screen with a spinner.
- Keep the sidebar, page title, search bar, and static labels visible.
- Swap only the data region while loading.

### Avoid spinner flicker
- Wait about **500 ms** before showing a spinner, because requests often complete in around one third of a second.
- If a spinner appears, keep it visible for at least **200 ms** so it does not flash.

### Show progress for long operations
- For long-running tasks (for example, an initial sync after connecting five bank accounts that takes over 10 seconds), show what is currently happening and how far along the task is.

### Match skeletons to real data
- Match skeleton structure, row height, and column widths to the actual content to prevent layout shifts. Layout shifts are measured by Google and interrupt users when they click.
- Do not dim or gray out static elements such as titles, sidebars, or existing labels.

### Preserve existing data on refresh
- When refreshing data that is already on screen, keep the existing rows visible and dimmed until the new data arrives. Do not replace them immediately with a skeleton.

### Use optimistic updates selectively
- Use optimistic updates (update the UI immediately and roll back on failure) for low-risk actions such as checking off an item.
- Do not use optimistic updates for payments or delete actions.

### Initialize lists as `null`
- Initialize data lists as `null` while they are loading.
- Reserve an empty array (`[]`) for a completed request that returned zero items.
- Do not reset a list to an empty array when a request fails.

```ts
type DataState<T> = {
  items: T[] | null // null = loading, [] = loaded with zero items
  error: { message: string; errorId?: string } | null
  isRefreshing: boolean
}
```

## 3. Empty state

Never show a generic "No data" message.

### Separate the three empty cases
1. **New account on day one:** The user has not created any data yet.
2. **Search with no matches:** Data exists, but nothing matches the current query (for example, searching for "gym").
3. **All done or paid:** Items existed, but nothing is currently open or pending.

### Empty state structure
- Write a short heading of about 3 to 4 words.
- Add one sentence explaining what belongs in this view and how items get created.
- Include one primary button for that exact action.

### Search with no results
- Display the search term that returned no matches.
- Provide a button to reset or clear the search.

## 4. Error state

### Explain the failure clearly
- Avoid vague copy like "Something went wrong".
- Explain what failed and make it clear that the user did not cause the error.

### Provide recovery and support details
- Include a **Try again** button.
- For persistent errors, display a **copyable error ID** so users do not have to retype long codes into support chat.

### Isolate failures
- Isolate errors to the section that failed. For example, if a price chart loads separately and fails, keep the price and rules panel intact.

### Surface partial sync errors persistently
- For partial failures (for example, 4 of 5 accounts synced), state clearly which account failed.
- Provide a dedicated reconnect button for the affected account.
- Show a persistent indicator in the sidebar, because toasts disappear after they are dismissed.

### Build reliable forms
- **Saving:** Keep the submit button width fixed, show a spinner inside the button, and block repeated clicks (for example, to prevent accidental duplicate gym memberships).
- **Save failures:** Preserve all user input and display the error at the top of the form.
- **Validation:** Start field validation when the user leaves the field (`onBlur`). Clear the error as soon as the user fixes the value.
- **Accessibility:** Pair red error styling with both an icon and a text message. Roughly 1 in 12 men have color vision deficiency.

## 5. Overflow and edge-case state

- Test the loaded state with incomplete and extreme real-world data, not just ideal mock data.

### Handle missing fields
- If an icon is missing, render a fallback icon (for example, a category icon) instead of `undefined`.
- If a price is missing, display "Not set" instead of `NaN`.
- Sum only the values that are present.

### Format very large numbers
- Display numbers exactly below a threshold (for example, 1,000) and round them compactly above the threshold (for example, large account balances) so they do not push labels or names out of place.

### Wrap and truncate long strings
- Allow long strings without spaces (such as domain names) to wrap, clamp them to a small line limit (for example, two lines), and truncate the overflow.
- Set `min-width: 0` on flex and grid children so ellipsis works and elements do not overflow their panel.

### Pluralize accurately
- Handle **0**, **1**, and **multiple** items separately (for example, "No results", "1 result", "5 results", never "1 results" or "one results").

## Checklist before finishing

- [ ] All five states are implemented: loading, empty, error, overflow, and loaded.
- [ ] Loading was designed first. The layout shell, sidebar, title, and search bar stay visible.
- [ ] Spinners wait about 500 ms before appearing and stay visible for at least 200 ms.
- [ ] Long operations display progress and describe the current step.
- [ ] Skeletons match real row heights and columns with no layout shift.
- [ ] Refresh dims existing rows instead of immediately replacing them with a skeleton.
- [ ] Optimistic updates are not used for payments or delete actions.
- [ ] Lists start as `null`, and failed requests never overwrite them with `[]`.
- [ ] Empty states distinguish a new account, a search with no matches (showing the query and a reset button), and all items completed.
- [ ] Error states explain what failed without blaming the user, include a Try again button, and show a copyable error ID for persistent errors.
- [ ] Partial failures are isolated. Sync errors include a reconnect button and a persistent sidebar indicator.
- [ ] Forms lock button width, block double clicks, validate on blur, clear errors immediately on fix, preserve input on failure, and combine red with an icon and text.
- [ ] Missing icons and prices, large numbers, long strings (`min-width: 0`), and pluralization for 0, 1, and many items are tested.
