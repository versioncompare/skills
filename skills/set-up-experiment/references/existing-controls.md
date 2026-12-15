# Existing controls

This guide addresses the site owner. Where it says "ask your agent", do that step yourself within the owner's approval.

Identify the button or link the owner wants to keep. For example, you can count clicks on a Delivery details button and compare two labels without replacing the button. Show the owner the draft in an unmeasured preview.

CMS guides: [Squarespace](squarespace.md), [WordPress](wordpress.md), [Webflow](webflow.md), [Shopify](shopify.md), and [Drupal](drupal.md).

## Choose what to count

- Use a **page goal** if arrival at a distinct destination, such as a confirmation page, is the outcome you want. If a matching page goal already measures that outcome, use it and leave the control alone.
- Use an **interaction goal** if activating the control is the outcome, such as opening delivery details. Clicking Submit does not prove that the form succeeded.
- Use a [server-confirmed completion goal](https://version.compare/docs/goals#server-completion) if only a successful server action should count and no reliable confirmation page records it.

Ask your agent to call `get_site` and reuse a goal with the right kind, target, and scope. Agree on any change to the goal or CMS with the owner. If you need a new interaction goal, call `add_goal` with `kind: "interaction"` and the exact event name as `target`, such as `"show-details"`. Use `{"scope":"site"}` only if the owner agrees it should apply to all sets. For selected sets, use `{"scope":"experiments","experiments":["experiment_ID_FROM_GET_SITE"]}` with one or more discovered IDs from `get_site`.

Keep the one integration already installed for the visitor's journey. Do not add a second embed or put a private key in the CMS. A goal says what to count. A version set says what visitors can see. A marked control does not need its own version set.

## Mark a control

If the CMS or template can add attributes, put `data-vc-goal="show-details"` on the actual button or link. The event name must match the configured target exactly. A CSS selector locates the element; it is not the goal target. Leave the control's link, form action, focus, and handlers in place.

If you cannot add the goal attribute at source, add it after the control renders. This adapter may mark a goal. It must not load the hosted embed or add versions. In this example, `#delivery-panel` is the stable region and `.delivery-details` identifies a control inside it. Use hooks you can verify in the rendered page, not generated classes, visible text, or list positions. Check the selector in desktop and mobile layouts.

```javascript
(() => {
  const panel = document.querySelector('#delivery-panel');
  if (!panel) return;

  function markGoal() {
    for (const control of panel.querySelectorAll('button.delivery-details, a.delivery-details[href]')) {
      if (control.hasAttribute('data-vc-goal')) continue;
      control.setAttribute('data-vc-goal', 'show-details');
    }
  }

  markGoal();
  // If needed, uncomment this line and install the observer once per page:
  // new MutationObserver(markGoal).observe(panel, { childList: true, subtree: true });
})();
```

Run the code in an approved CMS script area. If the control already has a different marker, the code leaves it intact. Check the existing goal before changing the marker. Version Compare handles activation, so do not add another click handler or send a synthetic event.

## Controls added or replaced later

Run the marker code from the CMS's after-render hook if it has one. If it does not, uncomment the observer in the example. Install it once, after the stable region exists. Watch the smallest region that stays in place when the CMS replaces the control. The observer checks once per batch of child changes and ignores attribute changes, including its own marker. If the region itself is replaced, use the render hook or choose a stable parent.

If the control is inside a cross-origin iframe, the parent page cannot mark or observe it. If you cannot edit the control's HTML or run approved code where it renders, use a suitable page or completion goal if one is available. If neither measures the right outcome, leave the control unchanged.

## Compare wording in place

Keep one button or heading, with the same button behaviour or heading level. If you can edit the template, put `data-vc` and a stable, unique `data-vc-id` on that element. Put `data-vc-version` on each wording's direct child `span`. Leave the CMS text visible as the fallback and put `hidden` on the alternative. Keep sets outside one another.

Put the version elements for all server-rendered content in the original response, including below-the-fold content. If the CMS cannot emit the spans, ask the owner whether to change the template or choose a different test. Do not wrap the original text after render. If a widget exists only in the client, add its versions to the widget's normal first render.

For a control with icons or formatted text, use its existing label container or edit the renderer. Keep the visible wording and accessible name in sync. Do not strip formatting or clone the control.

## Check the change

Use a recognised [CMS preview](https://version.compare/docs/script#check-setup) or [proxy development mode](https://version.compare/docs/proxy/local-development). To check a new test with the hosted script, follow [hosted test mode](https://version.compare/docs/script#test-mode) before the first save. Put `data-vc-test` on the existing hosted script on every page of the test journey. It keeps selection active on ordinary pages without recording views or goals. Automatic CMS previews still apply. Forms, payments, and navigation can still run, so use test destinations and test services.

1. For server-rendered wording, inspect the raw document response and check that the marked spans are direct children in the original HTML. In the rendered DOM, confirm one original control, one visible wording, and the exact goal marker on the intended control only. Check that CSS does not override `hidden`.
2. In a CMS preview, use **Show versions** to try each wording. Check the accessible name, layout, and styling at narrow and wide widths. Tab to the control, then activate a link with Enter or a button with Enter and Space. Check that focus and the original action still work. In the console, check `Version Compare preview: not recorded` for the expected interaction. Try an unmarked neighbouring control and confirm that it does not log the interaction.
3. Trigger the CMS rerender. Check that a replacement control keeps its goal marker. If it has versions, check that it keeps one set with the same ID.
4. Reload with JavaScript off and confirm the server-rendered fallback. A client-only control can still depend on JavaScript. To roll back, remove the goal adapter or your template changes, then reload. Ask before changing any shared goal.

`inspect_installation` and `catalogue_html` do not run JavaScript. They can check source evidence, but they cannot confirm a late marker, keyboard behaviour, or goal credit. Report what you saw in the browser separately from measured results. Publish or start measuring only with the owner's approval.
