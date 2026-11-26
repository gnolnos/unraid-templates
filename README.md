# Unraid Community Apps — gnolnos Templates

Docker templates for [Unraid Community Apps (CA)](https://ca.unraid.net) for apps published by `gnolnos` that are not packaged upstream.

## Install

In the Unraid **Apps** tab, find the app by name, or add this repo URL in **Settings → Docker → Templates** (optional). CA indexes the repo at `<url>/templates/*.xml`.

## Templates

| App | Port(s) | Image | Notes |
|-----|---------|-------|-------|
| [Gnolnos Portfolio](https://github.com/gnolnos/gnolnos-Portfolio) | 80 | `gnolnos/my-portfolio:latest` | Static React portfolio, Nginx |
| [Piper FastAPI Wrapper](https://github.com/gnolnos/piper-fastapi-wrapper) | 5002 | `gnolnos/piper-fastapi-wrapper:latest` | REST TTS bridge → Piper Wyoming |
| [Wyoming Vietnamese ASR](https://github.com/gnolnos/Wyoming-Vietnamese-ASR) | 10301 / 8090 | `gnolnos/wyoming-vietnamese-asr:latest` | Vietnamese STT; `MODE=wyoming` or `MODE=fastapi` |

## Repository layout

```
templates/
  gnolnos-portfolio.xml
  piper-fastapi-wrapper.xml
  wyoming-vietnamese-asr.xml
ca_profile.xml
LICENSE
README.md
```

Each `<Container>` XML follows the CA starter layout with a valid `Repository`, human-readable `Overview`, detailed `Description`, and `TemplateURL` pointing at this repo's raw file.

## License

[MIT](LICENSE). Each XML references the MIT-licensed upstream project it deploys.
