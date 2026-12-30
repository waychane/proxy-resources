# Surge-Files

Public resources for Surge profiles.

## Contents

- [Icons](Icons/) contains PNG policy-group icons.
- [Rule Sets](Rule%20Sets/) contains Surge rule sets grouped by service.

Each `.list` file contains rules without an outbound policy. Choose the policy in the profile that references the file. Some lists include process names, user agents or IP ranges, so use `RULE-SET` for these files.

## Usage

Use the raw file URL in a Surge profile. Encode spaces as `%20` and preserve filename case.

```ini
[Rule]
RULE-SET,https://raw.githubusercontent.com/waychane/Surge-Files/main/Rule%20Sets/GitHub/GitHub.list,Proxy
```

The example assumes a policy or policy group named `Proxy`. Select a policy appropriate to your own profile. See the [Surge rule set reference](https://manual.nssurge.com/rules/ruleset.html) for supported syntax.

## Maintenance

- Keep credentials, subscription URLs, device addresses and private profiles out of this repository.
- Keep policy names in the consuming profile. Preserve rule order and review broad keyword or shared CDN matches before changing them.
- Rule headers record the list purpose, last maintenance date and rule count. Comments are ignored by Surge.
- Publish a new path before changing existing references. Keep old paths until consumers have migrated.

