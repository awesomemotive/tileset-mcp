# TileSet

TileSet puts live feeds and reviews on any website: Instagram and Facebook posts, Google reviews, YouTube videos, testimonials and more. This plugin connects Claude Code to the TileSet MCP server, so Claude can connect a source, build a widget, give you the code that puts it on your site and check that it's live. Smash Balloon makes TileSet.

The plugin has two parts:

- The TileSet MCP server, which TileSet hosts. Nothing runs on your computer.
- The TileSet skill, which tells Claude when to use the server and how: set up the widget, place the code it returns, check the page, and ask before deleting, publishing or spending credits.

## Getting started

After you add the plugin, open the plugin menu in Claude Code, find TileSet and choose Sign in. You sign in with Google or by email and allow access. Then ask for what you want, such as "Add my Google reviews to the homepage, below the booking button."

Instagram and Facebook ask you to sign in to them once. Claude gives you the link and carries on after you approve. Instagram needs a professional account (Business or Creator), and Facebook shows a Page you manage.

## What the server's tools can do

The tools below can publish, send, delete, spend credits or change access. The rest only read.

### Publish

- setup_widget, create_widget and update_widget create or change a widget. A change shows wherever that widget is already on your site.
- create_bio_page puts a public Link in bio page online. update_bio_page and add_bio_blocks change the live page.
- add_testimonials adds testimonials that wait for your approval in the dashboard. They don't show on your site until you approve them.
- No tool posts to your social accounts.

### Send

- create_automation sets up an alert for new posts or reviews, a new testimonial, or a source that needs reconnecting. TileSet then sends each alert to the account owner's email, or to a webhook address you give.
- test_automation sends one sample alert right away, to the same place.
- update_automation pauses or resumes an automation.
- No tool sends email to anyone but the account owner.

### Delete

- delete_widget permanently deletes a widget. A page that still has it shows nothing in its place.
- delete_source permanently deletes a source and every widget built only on it.
- delete_bio_page permanently deletes a Link in bio page.
- delete_automation deletes an automation and its alert history, and its alerts stop.
- delete_source_webhook turns off a source's webhook address.
- Deleted items can't be brought back. The skill tells Claude to get your clear go before it deletes anything.

### Pay

- No tool buys a plan, buys credits or charges a card. That only happens in the dashboard.
- update_source_now spends credits from your balance to update a source right away.
- connect_source and setup_widget can add a source, and update_source changes how often one updates. Both affect how many credits you use each month.
- set_credit_limits sets or removes your monthly credit cap, and sets the time zone for schedules.

### Change access

- connect_source and setup_widget give you a sign-in link for Instagram or Facebook. Nothing connects until you approve it in your browser.
- create_source_webhook creates or replaces a secret address. Anyone who has it can update that one source, which spends its credits.
- No tool changes your account, your plan or how you sign in.

### Read only

verify_install, get_embed_code, list_sources, list_widgets, list_testimonials, list_bio_pages, list_automations, describe_widget_options, describe_source_content, get_credits, get_source_schedule, get_update_status and get_bio_analytics.

discover lists optional setup steps you haven't done yet. It changes nothing except adding a few free credits for steps you have finished.

## Your data

Claude sets up and runs your widgets, but it doesn't read your content. No tool returns a post or a review, or its words, names, pictures or links. Claude gets counts, settings and a preview link. It never gets your platform passwords or tokens. This listing links to TileSet's privacy policy and to its website, where you can reach support.
