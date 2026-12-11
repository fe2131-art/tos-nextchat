# nextchat for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for nextchat v2.16.1,
packaged unmodified from the official upstream Docker image.
Official site: https://nextchat.club
Help / documentation: https://github.com/ChatGPTNextWeb/NextChat
Source repository: https://github.com/fe2131-art/tos-nextchat
Publisher: fe2131-art

## Package contents

The submitted package (`nextchat-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `nextchat-fe2131art.lang`, `nextchat-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-nextchat#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-nextchat (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: when a user chats, their prompts, attachments and the provider API key they entered in the browser are sent to the model provider they selected (for example OpenAI, Azure OpenAI, Google Gemini, Anthropic Claude, DeepSeek or xAI), so that provider's terms, region and billing apply; plugins and MCP are off by default and WebDAV or Upstash sync connects only if a user configures it; the upstream build loads Google Analytics with the upstream project's measurement ID by default and it cannot be disabled by configuration, so page views are sent to Google. Root-start exemption: the entrypoint wrapper must generate the access code into the app data folder and hand /data and the Next.js cache to the image's node user (1000), then drops to user 1000 with su for NextChat itself; no fixed access code or provider API key is bundled

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: when a user chats, their prompts, attachments and the provider API key they entered in the browser are sent to the model provider they selected (for example OpenAI, Azure OpenAI, Google Gemini, Anthropic Claude, DeepSeek or xAI), so that provider's terms, region and billing apply; plugins and MCP are off by default and WebDAV or Upstash sync connects only if a user configures it; the upstream build loads Google Analytics with the upstream project's measurement ID by default and it cannot be disabled by configuration, so page views are sent to Google.
