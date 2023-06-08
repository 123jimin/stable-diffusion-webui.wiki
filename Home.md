This fork contains my custom tweaks for [WebUI](https://github.com/AUTOMATIC1111/stable-diffusion-webui).

I personally use this version, and at the same time my Discord bot also uses this version over the API.

## Features
- `feat-request-id`: Each job request may have their own `request_id` set by clients. This is used to implement real-time status for the Discord bot.

## Branches
- `master` is the unmodified original.
- `feat-foo` is my modifications for the feature `foo`, rebased whenever `master` gets an update.
- `custom` is the version I use.