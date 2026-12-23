# Volley

A Postman-style API testing desktop app for Mac. Not affiliated with or endorsed by Postman.

## Install

1. Download the `.pkg` file from the [latest release](https://github.com/Vishvshah16/volley/releases/latest) and open it.
2. macOS will say it can't verify the file, because Volley isn't registered with Apple yet. Click **Done**, not Move to Trash.
3. Open **System Settings → Privacy & Security** and scroll down to **Security**.
4. Next to the message about Volley, click **Open Anyway**. Confirm, and enter your Mac password if asked.
5. Follow the installer, then open Volley from your Applications folder.

If you don't see **Open Anyway**, open the `.pkg` file again and go back to Settings. The button only shows for about an hour.

Needs macOS 11 or later and a Mac with Apple silicon (M1 or newer). A Windows version is coming soon.

## Features

- All common HTTP methods, with query params, headers and JSON, raw or form bodies
- Bearer, Basic and API key authentication
- Collections and folders, with search and tabs
- Environments and `{{variables}}`, including dynamic ones like `{{$guid}}` and `{{$timestamp}}`
- Tests on status, response time, JSON values, headers and body
- Request chaining: use a value from one response in later requests
- Collection Runner with a pass/fail report
- Import cURL commands and Postman v2.1 collections; export to Postman v2.1
- Copy a request as cURL, Python, JavaScript or HTTPie
- Cookie jar and request history
- Light, dark and follow-system themes
- Your collections and history are stored on your Mac, in `~/.volley`

## License

Copyright © 2026 Vishva Shah. Free to download and use. Modification and redistribution are not permitted; see
[LICENSE](LICENSE). Third-party components are listed in
[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
