# proxy-resources

Public routing rules and policy icons for Surge, Mihomo, OpenClash and Stash.

| Directory | Contents |
| --- | --- |
| [icons](icons/) | PNG icons for policies and groups |
| [rules/shared](rules/shared/) | Domain rules shared across clients |
| [rules/surge](rules/surge/) | Surge rule sets |
| [rules/classical](rules/classical/) | Classical rule providers in plain text for Mihomo, OpenClash and Stash |

## Usage

Choose the outbound policy in the consuming profile. A Surge profile can reference a rule set directly.

~~~ini
[Rule]
RULE-SET,https://raw.githubusercontent.com/waychane/proxy-resources/main/rules/surge/github.list,Proxy
~~~

For a classical provider, use the text format and a local cache path.

~~~yaml
rule-providers:
  comics:
    type: http
    behavior: classical
    format: text
    url: https://raw.githubusercontent.com/waychane/proxy-resources/main/rules/shared/comics.list
    path: ./ruleset/comics.list
    interval: 86400
~~~

## Maintenance

- Keep filenames lowercase and separate words with hyphens. Preserve native file extensions.
- Keep rule order and matching options intact. Check keyword and shared CDN coverage before removing entries.
- Publish and verify new paths before migrating consumers.
- Reserve `scripts/` for public scripts and `clients/<client>/` for client-specific resources.
- Keep private profiles, credentials, subscription links and device addresses out of this repository.
