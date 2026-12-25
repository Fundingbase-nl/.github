# .github

Het openbare GitHub-profiel van FundingBase en de standaardbestanden voor al onze repositories.

> [!IMPORTANT]
> Deze repository is bedoeld om openbaar te zijn. Zet hier geen interne informatie, klantgegevens of namen van privérepositories in.

| Bestand | Waarvoor |
| --- | --- |
| [`profile/README.md`](profile/README.md) | De tekst op [github.com/Fundingbase-nl](https://github.com/Fundingbase-nl) |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Werkafspraken voor branches, commits en pull requests |
| [`SECURITY.md`](SECURITY.md) | Hoe je een kwetsbaarheid meldt |
| [`SUPPORT.md`](SUPPORT.md) | Waar je met welke vraag terechtkunt |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | Hoe we met elkaar omgaan |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE) | Formulieren voor bugs, verzoeken en taken |
| [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md) | Standaardtekst voor pull requests |
| [`workflow-templates/`](workflow-templates) | Kant-en-klare GitHub Actions, te kiezen via **Actions > New workflow** |

## Hoe de standaardbestanden werken

GitHub gebruikt deze bestanden in elke repository die zelf geen eigen versie heeft. Dat werkt alleen zolang deze repository openbaar is.

Wil je in één repository iets anders, zet daar dan een eigen bestand met dezelfde naam. Heeft een repository een eigen map `.github/ISSUE_TEMPLATE`, dan gebruikt GitHub daar geen van de formulieren van hier.

De workflow-templates werken niet vanzelf: die voeg je per repository toe.
