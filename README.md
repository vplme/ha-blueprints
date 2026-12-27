# ha-blueprints

Home Assistant automation blueprints. Import one with Settings > Automations &
scenes > Blueprints > Import blueprint, using the link to its file.

| Blueprint | What it does |
| --- | --- |
| [Auto-install updates](auto_install_updates.yaml) | Installs updates at night, optionally after a waiting period |
| [Update notifications](update_notifications.yaml) | Reports installed updates and waiting device firmware |
| [Auto-off below power threshold](auto_off_below_power_threshold.yaml) | Turns switches off when their combined power stays low |
| [Staged power-on](staged_power_on_toggle.yaml) | Turns switches on one by one from a toggle |

## Automatic updates

Add a Local to-do list for the waiting period, then make one automation per
kind of update from the auto-install blueprint:

| | Core | OS | Marketplace |
| --- | --- | --- | --- |
| Update entities | Home Assistant Core | Home Assistant Operating System | |
| Whole integrations | | | `marketplace` |
| Install time | 04:00 | 03:30 | 03:00 |
| Waiting period | 4 days | 0 days | 7 days |
| Install patch releases immediately | on | off | off |
| Restart Home Assistant afterwards | off | off | on |

Installations without the Supervisor (Container) have no Core or OS update
entities, so only the Marketplace automation applies there. Apps update through
their own auto-update switch.

Example notification action for the mobile app:

```yaml
- action: notify.mobile_app_your_phone
  data:
    title: "{{ notify_title }}"
    message: "{{ notify_message }}"
    data:
      url: "{{ notify_url }}"
      push:
        interruption-level: "{{ notify_level }}"
```
