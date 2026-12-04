---
title: Access Tokens
---

Access tokens let you use the MapRoulette API from your own scripts, for example to replace the tasks in a challenge. They only work with the `/api/v3/` endpoints, which are still experimental.

![Settings, Access tokens tab, with one token listed](/media/mr4-settings-access-tokens.png){: .only-light}
![Settings, Access tokens tab, with one token listed](/media/mr4-settings-access-tokens-dark.png){: .only-dark}

To create one, open the **Access tokens** tab of your [Settings](https://maproulette.org/settings/tokens) and click **New token**. Give it a name, pick its scopes and when it should expire, and click **Create token**.

| Scope              | Allows                                                        |
| ------------------ | ------------------------------------------------------------- |
| `challenges:write` | Replace tasks or update metadata of challenges you can edit. |

The token is only shown once, so copy it before closing the dialog. Anyone who has it can act as you.

To use a token, send it in an `Authorization: Bearer <token>` header.

Tokens expire automatically if they have not been used for 90 days. To stop a token working right away, click the trash icon next to it and choose **Revoke token**.
