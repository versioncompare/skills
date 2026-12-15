# Drupal

This guide addresses the site owner. Where it says "ask your agent", do that step yourself within the owner's approval.

Ask your agent to find the Drupal template or module that renders your button, link, or menu. It can mark that control for a goal, or compare its wording, while keeping the content editable and its action unchanged.

## Mark a native control

If reaching a destination is the result you care about, reuse a [page goal](goals.md). To count an action such as opening delivery details, create a [named interaction](goals.md) with the exact event name `show-details`. Keep your existing Version Compare script. The goal name goes on the actual control in `data-vc-goal`.

In an [owned Twig template or a scoped theme override](https://www.drupal.org/docs/develop/theming-drupal/twig-in-drupal/working-with-twig-templates), add `data-vc-goal="show-details"` to the existing `<button>` or `<a>`. If that tag already prints its own [Drupal attribute object](https://www.drupal.org/node/2513632), use its `setAttribute('data-vc-goal', 'show-details')` method. Keep the classes and other attributes. A block's wrapper attributes do not mark a button inside the block.

For example, in a [menu template](https://api.drupal.org/api/drupal/core%21modules%21system%21templates%21menu.html.twig/11.x) such as `menu--main.html.twig`, `item.attributes` belongs to the `<li>`. For the intended item only, pass the goal attribute to [`link()`](https://api.drupal.org/api/drupal/core%21lib%21Drupal%21Core%21Template%21TwigExtension.php/function/TwigExtension%3A%3AgetLink/11.x) instead. Match the menu item by stable identity, not its visible title. Keep its existing title and URL:

```twig
{{ link(item.title, item.url, {'data-vc-goal': 'show-details'}) }}
```

Use the event that describes the action. If the menu link leads to a page and arrival is the goal, use the page goal instead.

## Mark a control Drupal inserts later

If a module renders the control and you cannot set its attributes at the source, mark it in place. For example, add `attributes.addClass('vc-delivery-block')` where your dedicated block template prints the existing wrapper attributes. Confirm that the real toggle is `button.delivery-details-toggle` inside that wrapper. For a generated menu toggle, use the same approach with a hook on just that menu and the toggle selector from your theme.

For a theme called `my_theme`, add this entry to `my_theme.libraries.yml`. Attach it in the block template with `{{ attach_library('my_theme/vc-delivery') }}`. See [Drupal theme libraries](https://www.drupal.org/docs/develop/theming-drupal/adding-assets-css-js-to-a-drupal-theme-via-librariesyml#attach-library-specific-twig).

```yaml
vc-delivery:
  js:
    js/vc-delivery.js: {}
  dependencies:
    - core/drupal
```

In the theme's `js/vc-delivery.js`, use [Drupal behaviours](https://www.drupal.org/docs/drupal-apis/javascript-api/javascript-api-overview) to check the initial document and content inserted by Drupal AJAX or BigPipe:

```js
(function (Drupal) {
  const selector = '.vc-delivery-block button.delivery-details-toggle:not([data-vc-goal])';
  const mark = (button) => { button.dataset.vcGoal = 'show-details'; };

  Drupal.behaviors.vcDelivery = {
    attach(context) {
      if (context.matches?.(selector)) mark(context);
      context.querySelectorAll(selector).forEach(mark);
    },
  };
})(Drupal);
```

The behaviour checks the context itself and its descendants. It skips marked controls, so this attribute change needs no `once()` call or click listener. Use it only to mark goals. Do not load the embed or build version spans in a behaviour.

## Compare the wording

Keep the fallback in the current node or block field, or in the [menu link title](https://www.drupal.org/docs/user_guide/en/menu-link-from-content.html). Store the alternative in a separate plain-text field. In the template that renders the label, use [the wording recipe](existing-controls.md) inside the same heading or control. For a Twig `link()` call, capture the version spans in a `{% set %}` block and pass that markup as the link text. Put `data-vc` in the link's attributes. Keep the existing Drupal `Url` object and options. Print the text with normal Twig escaping, never `|raw`. Leave icons and other controls outside the version spans.

Render every version in Twig so the initial HTML and any replacement fragment contain both labels. Keep field editing with the usual editor role. Have the theme maintainer add the markup and assets rather than widening access to [text formats](https://www.drupal.org/docs/user_guide/en/structure-text-formats.html) such as Full HTML.

## Preview and publish

1. Use the content form's [Preview](https://www.drupal.org/docs/user_guide/en/content-create.html) if enabled. In a recognised node preview, try both labels in **Show versions**. Activate the marked control with mouse and keyboard. Inspect the real control for `data-vc-goal="show-details"` and look for `Version Compare preview: not recorded` in the console.
2. Use [test mode](https://version.compare/docs/script#test-mode) with `data-vc-test` on the hosted script for ordinary pages. After the owner approves publishing, rebuild Drupal caches for the template or library changes. Check the public page while signed out, including the control after an AJAX refresh or BigPipe insertion if it uses one. Check that focus and the original action still work. Leave test mode on every page until the owner separately approves removing the attribute. Reload after removal.
