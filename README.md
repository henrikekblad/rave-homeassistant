# Rave for Home Assistant

[Rave](https://github.com/henrikekblad/rave) is a self-hosted webmail with calendar, contacts, tasks, notes, files and chat (Matrix, with bridges to WhatsApp, Signal, Telegram and more). This repository holds Rave as a Home Assistant app (add-on), for Home Assistant OS and Supervised installs.

[![Add the repository to your Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fhenrikekblad%2Frave-homeassistant)

Or add `https://github.com/henrikekblad/rave-homeassistant` under **Settings → Apps → App store → ⋮ → Repositories**, then install **Rave**.

With the app, Home Assistant finds Rave's MCP server by itself (Assist can search your mail and read your calendar), a Rave filter rule can send mail to an automation, automations can post to a chat as you, and Rave's calendars and task lists sync over CalDAV.

- Documentation: [Home Assistant](https://github.com/henrikekblad/rave/blob/main/docs/homeassistant.md) (also in the app's Documentation tab)
- Blueprints: [deploy/homeassistant/blueprints](https://github.com/henrikekblad/rave/tree/main/deploy/homeassistant/blueprints)
- Source, issues and releases: [henrikekblad/rave](https://github.com/henrikekblad/rave)

This repository is a copy of [deploy/homeassistant](https://github.com/henrikekblad/rave/tree/main/deploy/homeassistant) in the main repository, updated with each release; changes go there.
