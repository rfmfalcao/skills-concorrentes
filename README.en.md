# Competitor skills

[Leia em português](README.md)

Three skills that help Claude research competitors in Brazil and help you decide. When the evidence is weak, they refuse to conclude and show you how to get what is missing.

| Skill | Question it answers | Delivers |
|---|---|---|
| [find-competitors](skills/en/find-competitors/SKILL.md) | What do I really compete with? | A map of rivals, spreadsheets, WhatsApp and "living with it" |
| [profile-competitors](skills/en/profile-competitors/SKILL.md) | What do they promise and charge? | Comparable profiles, with prices in reais, links and dates |
| [listen-to-customers](skills/en/listen-to-customers/SKILL.md) | What are their customers missing? | Sourced statements and the decision, or the refusal |

Each one works on its own. In sequence, each reads what the previous one saved.

## Three possible decisions

- **Validate:** go, change or stop.
- **Position:** for whom, against whom and with what difference.
- **Build:** what to tackle first and what to ignore.

Each decision requires a minimum of evidence, described in the [evidence bar](skills/en/listen-to-customers/references/evidence-bar.md).

## Install

In Claude Code, copy the three folders from `skills/en/` to `~/.claude/skills/` (on Windows, `C:\Users\your-user\.claude\skills\`) and open a new session. In the Claude app, zip each folder and upload it in the skills area of the settings. Install one language only, so the skills do not compete with each other.

## Use

> I want to validate a scheduling app for small beauty salons in Brazil. Find the competitors, profile them and listen to their customers.

Have 20 to 30 reviews of the rivals ready to paste. Reclame Aqui (Brazil's main complaints site), Capterra and Google Play often block automatic reading, and without those voices the most likely answer is "not enough evidence to decide yet".

## Examples

Real companies and sources, read on 2026-12-24. The product in each case is made up. The examples are in Portuguese.

| Example | Decision | Outcome |
|---|---|---|
| [Conta Azul](exemplos/conta-azul/decisao.md) (finance software) | Build | Refused: no need was repeated enough |
| [Hotmart](exemplos/hotmart/decisao.md) (course sales) | Position | Refused: rivals already promise the claimed differences |
| [Trinks](exemplos/trinks/decisao.md) (salon scheduling) | Validate | Decided: go to the next test. 13 people ask for a reminder that sends itself |

Trinks also ended in a refusal on its first run, with search alone. It reached a decision after reading Google Play reviews and YouTube comments in a browser. The other two have not gone through that step yet. Prices change: check the links before using them.

## Limits

- This is desk research. It prepares customer conversations; it does not replace them.
- The minimums are practical, not statistical.
- This project is not affiliated with the companies mentioned.

## License

[MIT](LICENSE). See also the [credits](CREDITOS.md) (in Portuguese).
