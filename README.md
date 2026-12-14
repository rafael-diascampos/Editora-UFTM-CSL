# CSL Styles Collection

A collection of Citation Style Language (CSL) styles for academic and professional citations.

## Styles Included

### Editora UFTM - Nota

A note-based citation style designed for publications from UFTM Editora (Federal University of Triângulo Mineiro). This style uses Portuguese (Brazil) localization and is suitable for books, book chapters, journal articles, conference papers, legal cases, and theses.

- **Format:** Note-based citations with bibliography
- **Language:** Portuguese (Brazil)
- **Author:** Rafael Dias Campos
- **License:** CC BY-SA 3.0

### Editora UFTM (In-text)

Author-date citation style for UFTM Editora publications.

- **Format:** In-text author-date citations
- **Language:** Portuguese (Brazil)
- **License:** CC BY-NC-SA 4.0

---

### Based on:

### FCSH-UNL History Department

Historical reference style for FCSH-UNL (School of Social Sciences, New University of Lisbon) history department publications was the base of this CSL style.

- **Format:** Note-based citations
- **Language:** Portuguese
- **License:** CC BY-NC-SA 4.0

---

## Adaptations (Zotero limitations)

Zotero does not offer a dedicated field for every piece of information that Brazilian references require. To work around this, the style reads some fields for a different purpose than their original label. When filling in the item in Zotero, follow the table below.

| Item type (Zotero, pt-BR)                       | Zotero field                 | What to write there                                                                       | How it appears                                                                                                                                                                                             |
| ----------------------------------------------- | ---------------------------- | ----------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Tese                                            | Tipo                         | Degree, e.g. `Mestrado`                                                                   | `Mestrado, Lisboa, …`                                                                                                                                                                                      |
| Tese                                            | Série                        | Field of study, e.g. `História`                                                           | `Mestrado (História), Lisboa, …`                                                                                                                                                                           |
| Caso                                            | Relator                      | Only the judge's name, e.g. `Nancy Andrighi`                                              | `Relatoria: Nancy Andrighi, …`                                                                                                                                                                             |
| Caso                                            | Autor / Corte                | Author is optional; the court is printed first                                            | `Superior Tribunal de Justiça. …`                                                                                                                                                                          |
| Estatuto                                        | Autor                        | Issuing body, e.g. `Brasil`                                                               | `Brasil. Título. 13 jul. 1990.`                                                                                                                                                                            |
| Estatuto                                        | Nome do ato / Número público | Title and number of the act (also used for portarias, decrees, constitutional amendments) | `Brasil. Lei nº 8.069. …`                                                                                                                                                                                  |
| Carta, Correio eletrônico, Mensagem instantânea | Destinatário                 | Recipient                                                                                 | Franklin, Benjamin *et al*. [para President of the Congress]. The Commissioners to the President of the Congress, 7 November 1778. 7 nov. 1778. http://founders.archives.gov/documents/Adams/06-07-02-0129 |
| Obra de arte                                    | Meio                         | Technique and, when relevant, support, in Portuguese, e.g. `Óleo s/ tela`, `Aquarela`     | `…, 1788. Metropolitan Museum of Art, Gallery 633, Óleo s/ tela, 259.7 x 194.6 cm. …`                                                                                                                      |

### Notes

- **Case, judge:** the field labeled **Relator** in the interface is the one the style reads. Write only the name; the style adds the `Relatoria:` label. The **Conselho** (counsel) field is not exported by Zotero, so it cannot be used.
- **Statute:** Zotero has no dedicated type for portarias or decrees. Register them as **Estatuto** (not **Legislação**, which Zotero reserves for bills still under consideration).
- **Artwork, medium:** the field labeled **Meio** is used for the **technique** (and, when relevant, the support), as in art cataloguing, not for the medium in the strict sense. Write it in Portuguese and keep the same wording across items (e.g. `Óleo s/ tela`, `Água-forte com aquarela`). Use a hyphen in `água-forte`.
- **Institutional authors:** enter bodies such as `Brasil` or `Superior Tribunal de Justiça` as a single-field name, so the style does not invert them as `Surname, Name`.
- **Different roles in the authorship group:** when the authorship group has people with different roles (for example, director and screenwriter in a film), the roles are separated by `;`, not by a comma. Names are inverted (`Surname, Name`), so a comma between roles would be ambiguous. Example: `Spielberg, Steven (dir.); Kushner, Tony (rot.)`. The same rule applies to broadcasts (guest; director) and interviews (interviewee; interviewer). Names within the same role are still separated by commas.

---

## Installation

### Zotero

1. Download the `.csl` file
2. In Zotero, go to **Edit → Preferences → Cite → Styles**
3. Click the "+" button and select the downloaded file

---

## Documentation

For usage guidelines and formatting specifications, refer to the [UFTM Editorial Guidelines](https://editora.uftm.edu.br/index.php/new/catalog/book/37).

## Contributing

Found an issue or have suggestions? Please open an issue or submit a pull request.

## License

The **Editora UFTM - Nota** style is licensed under the [Creative Commons Attribution-ShareAlike 3.0 Unported](https://creativecommons.org/licenses/by-sa/3.0/) license, as required by the CSL style repository.

## Developed by

[![Developed with ❤️ in Uberaba, Brazil, by Rafael Dias Campos](https://img.shields.io/badge/Developed%20by-Rafael%20Dias%20Campos-A71930?style=for-the-badge&labelColor=000000&logoColor=white)](https://rafael-diascampos.github.io/)

## Repository Registration

[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.20030760-1D79B7?style=flat&labelColor=555555)](https://doi.org/10.5281/zenodo.20030760)
