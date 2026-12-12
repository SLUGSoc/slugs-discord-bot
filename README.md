# slugs-discord-bot

### A.K.A.:

- **slugsnet**
- **S.P.U.D**
- **R.O.N.**
- **dipshit**

This is an updated version of the Discord bot created for the SLUGSoc server by [@Bravewave](https://github.com/Bravewave). It serves as an upgrade of the bot from discord.py to [Pycord](https://pycord.dev), as well as an opportunity to bring its functionality in line with current needs.

It currently performs the following basic moderation tasks:

- Audit logging for message edits/deletes
- Shared access authenticator for 2FA

## Acknowledgements

The original version of this bot was written by [@RaptureAwaits](https://github.com/RaptureAwaits "one of the programmers of all time"). Most of the functionality is replicated in the new library from his work, which served the SLUGSoc Discord indispensably for 6 years.
Containerisation and GitHub Actions work was done by [@Jack-Gledhill](https://https://github.com/Jack-Gledhill).

~~## Requirements~~

**Python >= 3.10**

This project makes use of the pipe operator (`|`) for defining unions in typehints,
[added in 3.10](https://docs.python.org/3/library/stdtypes.html#types-union "Python docs 🔥🔥🔥"). Anything lower
will throw errors.

## Basic Usage

## Configuration Specifics

### Setting the token

Create a `.env` file with the line `TOKEN="bot_token_here"`.

### Configuring a server

~~On startup, **slugsnet** will read each file in `server_configs/` and store the contents in memory. This config file
contains the guild ID for the guild (server) being configured, as well as a lot of ID fields and some strings.~~

~~To create a new config for a server, copy the `config_template.yaml` file into `server_configs/`, rename it to
something vaguely descriptive (or don't, the filename has no bearing on anything), and populate the fields within.~~

~~IDs for channels, guilds, and roles can be retrieved by right-clicking elements in the Discord client after
[enabling developer mode](https://discord.com/developers/docs/activities/building-an-activity#step-0-enable-developer-mode).~~

~~Configs are stored in memory as a standard dictionary keyed by guild ID. This means that providing multiple config
files for the same server will simply cause the latest one in the load order to take effect. Best not to do this.~~

~~Currently, **slugsnet** will only read config files on startup, and so must be restarted for config changes to take
effect.~~
