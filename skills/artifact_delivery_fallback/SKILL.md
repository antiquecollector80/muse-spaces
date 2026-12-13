# Artifact Delivery Fallback

## Recognize a card that will not open on the phone

- Treat a report that a card, space or artifact will not open on the phone as a delivery failure, not as a styling detail.

- Treat a second report about the same card as proof the card itself is failing on that device.

- Do not ask the user to keep tapping the same card while you change its styling.

## Stop fixing after two attempts

- Try at most two targeted fixes for the same card.

- Stop editing the artifact after the second fix fails and move to file delivery.

- Tell the user in one short line that the card is not opening on the phone and that the file follows.

## Deliver the file directly

- Save the same content as a file the user can open on the phone and hand that file over directly.

- Open the file yourself and check that it matches the artifact content before you hand it over.

- Do not send an external image link as the fallback when a link already failed to load on the phone.

- Say plainly that the file also failed if it does not open, and ask the user how they want the content instead of trying a third card fix.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer the file first when the user is on the phone and the content matters more than the interactive card.

- Keep the card available for desktop viewing after the file is delivered.
