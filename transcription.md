# Transcribing archival food records

## Model comparison

In a four-crop pilot, **Gemini Carbon (Low)** was the most token-efficient tested configuration through Antigravity. It matched all 27 manually checked fields, equal to Hydrogen (Low), with fewer reported tokens. These results concern structured extraction from the project’s samples. Full-page transcription, other writers, Irish-language material and the Ulster Folk Museum returns remain untested.

| Antigravity model | Workhouse handwriting | Printed Lent notices | CLI total tokens | Cache-read tokens | Thinking tokens |
| --- | ---: | ---: | ---: | ---: | ---: |
| Gemini Carbon (Low) | 15/15 | 12/12 | 47,423 | 42,163 | 0 |
| Gemini Hydrogen (Low) | 15/15 | 12/12 | 50,664 | 43,600 | 1,541 |
| Claude Sonnet 5.5 (Low) | 15/15 | 11/12 | 75,191 | 68,061 | 0 |

Each model ran twice with the same prompts and crops, one printed and one handwritten source per run. Counts are summed from the CLI’s usage fields. They include harness context and reflect caching. Subscription credits and billing were outside this test. The pass criterion was the extracted field value, allowing ordinary wording and capitalization variants. It did not score exact spelling throughout a page or require the response to parse without removing Markdown. Sonnet provided the personal exemptions for the 1938 notice but omitted its calendar exceptions. The pilot’s prompt used a single ambiguous field name for exceptions. Future extraction should ask for both categories separately. [Antigravity usage fields and structured output](https://antigravity.google/docs/cli/headless/)

## Material and checks

| Source crop | Fields checked |
| --- | --- |
| [Clonmel, 30 September 1847, scan page 43](https://www.tippstudiesdigital.ie/files/original/41/2022/Clonmel%20PLU%20MB%201847-1848%20Part%201.pdf#page=43) | Flour bags, both fresh meat weights, maize meal explicitly marked cwt, skimmed and new milk volumes, salt, tea, sugar, rice, and the joint pepper and allspice weight. |
| [Clonmel, 16 September 1847, scan page 20](https://www.tippstudiesdigital.ie/files/original/41/2022/Clonmel%20PLU%20MB%201847-1848%20Part%201.pdf#page=20) | Original commodity label, both proposed quantities, unit, tender deadline day and publication outlet. |
| [Waterford and Lismore, 1938, scan page 2](https://archive.waterfordcouncil.ie/Historical%20Newspapers%2C%20Books%20and%20Journals/Newspapers/Dungarvan%20Observer/1938/Dungarvan_Observer_03_Mar_05.pdf#page=2) | Year, full meals allowed on a fast day, minimum ages for fasting and abstinence, calendar exceptions to fasting, abstinence weekdays, Quarter Tense date and when the obligations ended. |
| [Waterford and Lismore, 1925, scan page 3](https://archive.waterfordcouncil.ie/Historical%20Newspapers%2C%20Books%20and%20Journals/Newspapers/Dungarvan%20Observer/1925/Dungarvan_Observer_02_Feb_28.pdf#page=3) | Year, both weekdays actually printed in the transfer sentence, and whether a separate clause explicitly exempts Sundays. |

The 1925 challenge asked models to read the transfer sentence literally. All three kept “Sundays” even though other clauses in the same notice point to an inconsistency. Domain interpretation belongs in a separate field. The checked historical values appear in the [Clonmel orders](data/clonmel-workhouse-provisions.csv) and [diocesan rules](data/lenten-regulations.csv). Apple Vision on macOS, run locally as a baseline, made much of the print searchable without model tokens and recovered the conflicting weekday. On the handwritten ledger it scrambled labels and quantities, including reading a weight of 38 as 36. On the 1938 print it missed the exact March date. The runs used public archive scans.

## Working method

1. Use the existing text or run local OCR to locate relevant pages in printed issues. Review the image for dates, exceptions, numerals and names.
2. Crop handwritten pages by entry, retaining column headers and enough adjacent text to identify the document. Use Carbon Low for the first pass. Extract only useful fields plus a literal reading, a source locator and an uncertainty marker. Keep uncertain values empty and preserve alternatives and ditto marks.
3. Visually check important quantities and exceptions against the scan. Use a second model on disputed readings, then keep the source image as the arbiter. Use the source archive’s access and publication terms before sending restricted documents to an external model.
4. For a larger rollout, benchmark additional pages from each distinct hand, form and language. Track verified fields per call, material errors, review time and the provider’s reported usage. Test modest batches to amortise CLI context overhead. A trained handwriting recognizer such as Transkribus is a comparison worth making if a large, consistent run of the same hand becomes available. Historical handwriting benchmarks support testing on the target collection and retaining literal spellings alongside normalized fields. [Historical handwriting benchmark](https://arxiv.org/abs/2411.03340) · [Evaluation of literal transcription errors](https://arxiv.org/abs/2510.06743) · [Transkribus model guidance](https://help.transkribus.org/choosing-a-model)
