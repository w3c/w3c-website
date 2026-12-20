# W3C website feedback and bug reports

This GitHub repo is used to manage feedback and bug reports on the W3C website.

We welcome feedback from the community. You can submit feedback or issues via GitHub or email.

Submitted issues are triaged and then actioned by the W3C team.

You can also:
* View [existing issues](https://github.com/w3c/w3c-website/issues)
* Learn more about the [W3C website redesign project](https://w3c.studio24.net/)

## Sending feedback via email

Sending feedback via GitHub is preferred, but if you cannot use GitHub please send us an email at [site-comments@w3.org](mailto:site-comments@w3.org). All emails are [publicly archived](https://lists.w3.org/Archives/Public/site-comments/).

## Sending feedback via GitHub

If you don't already have an account, please [sign up to GitHub](https://github.com/signup) before submitting an issue.

### Feedback about the website

The new W3C website has been published to [www.w3.org](https://www.w3.org/). 

* [Submit an issue about content on the website](https://github.com/w3c/w3c-website/issues/new?assignees=&labels=content&template=content.md&title=)
* [Submit an issue about something else on the website](https://github.com/w3c/w3c-website/issues/new?assignees=&labels=website&template=website.md&title=)

GitHub repo: https://github.com/w3c/w3c-website-frontend

### Feedback about the Design System

The [design system](https://design-system.w3.org/) contains accessible HTML/CSS templates and components for use when creating W3C websites.

* [Submit an issue about the Design System](https://github.com/w3c/w3c-website/issues/new?assignees=&labels=design+system&template=design_system.md&title=)

GitHub repo: [w3c/w3c-website-templates-bundle](https://github.com/w3c/w3c-website-templates-bundle/)

### Feedback about the CMS

We use [Craft CMS](https://craftcms.com/) to manage content for the main W3C website.

* [Submit an issue about the CMS](https://github.com/w3c/w3c-website/issues/new?assignees=&labels=cms&template=cms.md&title=)

GitHub repo: [w3c/w3c-website-craft](https://github.com/w3c/w3c-website-craft/) (this repo is currently private)

## CMS user documentation

### Heading IDs for the Table of Contents component

The Table of Contents (ToC) component generates its links from the headings on a page. Each link targets the heading's `id` attribute. By default the `id` is derived from the heading text, so changing the text also changes the link target.

To keep the ToC links unchanged when the text of a heading changes, add an explicit `id` to the heading element. For example:

```html
<h2 id="custom-id">Heading text</h2>
```

The ToC link will continue to point to `#custom-id` even if "Heading text" is updated later.
