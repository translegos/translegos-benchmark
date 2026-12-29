# TransLegos PDF reading benchmarks

[한국어](README.ko.md)

[TransLegos](https://www.translegos.com/) translates documents and books on the Mac. It is made by a solo indie developer. To put a translation back in its place, the app first has to read the PDF the way a person does: paragraphs in order, tables cell by cell, formulas as formulas. This page shows how well its PDF parser does that on four public benchmarks: what each one tests, where TransLegos stands, and the results and grading logs.

## Where TransLegos stands, at a glance

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/overview-en-dark.svg">
  <img src="images/overview-en-light.svg" alt="TransLegos and other parsers on one scale from 50 to 100 for each benchmark; the numbers are in the table below" width="760">
</picture>

| Benchmark | What it tests | TransLegos | Place among the published scores |
|---|---|---:|---|
| [opendataloader-bench](#opendataloader-bench-everyday-pdfs) | Everyday PDFs that contain text | **0.907** of 1 | **Tied for 1st** of 13 |
| [olmOCR-bench](#olmocr-bench-hard-pages) | Hard pages: formulas, tables, old scans | Quality **79.8%**, Fast **74.8%** | **4th** and 6th of 11 |
| [OmniDocBench](#omnidocbench-pages-as-pictures) | Pages given only as pictures | Quality **96.6**, Fast **91.8** of 100 | **10th** and 28th of 47 |
| [PDFluent layout ground truth](#pdfluent-layout-ground-truth-paragraphs-and-reading-order) | Paragraph borders and reading order | **91.7%** exact, order **0.993** of 1 | No other published scores found |

**In one sentence:** on PDFs that contain text, TransLegos matches the highest score in the official table; on scans and page pictures, Quality mode comes close to the best reading models, and Fast mode trades some accuracy for speed.

**How PDFs are read, and how fast**

| Kind of PDF | How it is read | Time per page (average) |
|---|---|---:|
| Regular PDF (its text can be selected) | The text inside the PDF is read directly | **0.13 s** |
| Scanned PDF, *Fast* mode | Text recognition on the page picture | **about 0.2 s** |
| Scanned PDF, *Quality* mode | A reading model built into the app reads the page picture | **about 2.4 s** |

Average times on an M5 Max; for scans, several pages were read at once. Regular PDFs include pages with tables, pictures and formulas. Reading a PDF calls no cloud service.

The scores of the other parsers are the published ones; I did not run those parsers. See [How to read the comparison](#how-to-read-the-comparison).

## opendataloader-bench: everyday PDFs

**What it is.** 200 single PDF pages, for example from books, papers and reports, most of them with real text inside. The grader compares the whole page with a correct version and gives three scores from 0 to 1: reading order, tables (structure and text) and headings. Each page gets the average of the scores that apply to it, and the overall score is the average over all pages.

**What it shows.** How well a parser handles the PDFs people open every day. It says little about scans.

**Where TransLegos stands.** 0.907, the same as the highest score in the official table. The heading score is the highest listed; reading order and tables are just behind the best.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/opendataloader-bench-en-dark.svg">
  <img src="images/opendataloader-bench-en-light.svg" alt="opendataloader-bench overall scores of 13 parsers, and reading order, tables and headings" width="760">
</picture>

Files: [results](opendataloader-bench/results.csv), logs [with headers and footers](opendataloader-bench/scoring-with-headers-footers.log) (0.907, used above) and [without](opendataloader-bench/scoring-without-headers-footers.log) (0.895).

## olmOCR-bench: hard pages

**What it is.** 1,403 single-page PDFs with 7,019 yes-or-no questions, such as "is this formula there?", "is this cell to the right of that one?" or "is the page number left out?". The score is the share of questions passed in each category. A formula or cell that is almost right counts as wrong.

**What it shows.** How a parser copes with the hardest pages: formulas, old scans, tiny print and dense tables. Scores near 80% are the top of the table today.

**Where TransLegos stands.** Quality mode is 4th of 11, one point behind the best. Fast mode is 6th. Formulas in papers (83.8%) and small print (92.8% in Quality mode) are strong. Old scans with faded or handwritten text are the weak spot of Fast mode (26.2%); Quality mode reaches 48.5%, and the best parser 50.4%.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/olmocr-bench-en-dark.svg">
  <img src="images/olmocr-bench-en-light.svg" alt="olmOCR-bench averages of 11 results, and the scores in seven categories" width="760">
</picture>

`*` reported by the maker of that parser. Files: [results](olmocr-bench/results.csv), logs [Fast](olmocr-bench/scoring-fast.log) and [Quality](olmocr-bench/scoring-quality.log).

## OmniDocBench: pages as pictures

**What it is.** 1,651 pages given only as pictures: papers, books, newspapers, notes, slides and exam papers, mostly in Chinese and English. The overall score is the average of text, tables and formulas, from 0 to 100.

**What it shows.** Pure reading from pixels. Nothing can be taken from text inside a PDF, so large vision-language models lead this table.

**Where TransLegos stands.** Quality mode is 10th of 47 with 96.6, 0.9 points behind the best. Fast mode is 28th with 91.8, above both pipeline tools in the table (MinerU-Pipeline 86.5, Marker 78.4). Tables are what costs Fast mode the most.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/omnidocbench-en-dark.svg">
  <img src="images/omnidocbench-en-light.svg" alt="OmniDocBench overall scores of nine other parsers and TransLegos, and text, tables and formulas for all" width="760">
</picture>

The upper chart shows a selection; the number before each name is its place among all 47. Files: [results](omnidocbench/results.csv), logs [Fast](omnidocbench/scoring-fast.log) and [Quality](omnidocbench/scoring-quality.log).

## PDFluent layout ground truth: paragraphs and reading order

**What it is.** 1,618 PDF pages from 330 documents on which 14,077 blocks of text (paragraphs, headings, captions, lists) are marked with their order. I count a block as exact only if it starts and ends where it should and its text is right.

**What it shows.** Whether paragraphs stay whole and in order. For a translation app this matters most: a paragraph cut in two is translated as two broken sentences.

**Where TransLegos stands.** 91.7% of the blocks are exact, and the reading order scores 0.993 of 1. 94.6% of 1,614 pages come out in exactly the right order; pages with two columns reach 0.990. I found no published scores of other parsers and the data has no official grader, so this one shows the TransLegos scores without a comparison.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/pdfluent-layout-en-dark.svg">
  <img src="images/pdfluent-layout-en-light.svg" alt="Share of text blocks read exactly, by type of block" width="760">
</picture>

Files: [results](pdfluent-layout/results.csv), [log](pdfluent-layout/scoring.log).

## How to read the comparison

- The other parsers' scores come from the official tables of [opendataloader-bench](https://github.com/opendataloader-project/opendataloader-bench), [olmOCR-bench](https://github.com/allenai/olmocr/tree/main/olmocr/bench) and [OmniDocBench](https://github.com/opendatalab/OmniDocBench), as they stood on 29 December 2026.
- These places are not an official ranking. I measured TransLegos myself, and none of the three projects has checked or listed its scores.
- Parsers that are not in the official tables are missing. Some of them report higher scores on opendataloader-bench themselves.
- For olmOCR-bench I recalculated the average of every parser over seven categories, because I did not measure the *Base* category. The averages therefore differ from the official table.
- The other parsers may have been measured with older versions and on other computers.

## How it was measured

- On 27 December 2026 with a development build of TransLegos 1.3.1 (parser version 108; OmniDocBench with 107) on a Mac with an M5 Max chip. I ran all the tests myself.
- olmOCR-bench, opendataloader-bench and OmniDocBench were graded with the published graders, unchanged (olmocr 0.4.0, opendataloader-bench `7af1d8f`, OmniDocBench `66489b1`). The PDFluent data has no official grader, so its scores come from my own comparison.
- The olmOCR-bench average leaves out the *Base* category, which the official average includes. The arXiv formulas were run once, in Fast mode, and count for both modes.
- I analysed the errors in these results and used them to fix general parser bugs.
- The logs name every question, document or page. In the olmOCR-bench logs, reasons longer than 200 characters are cut.

## Test data

- [allenai/olmOCR-bench](https://huggingface.co/datasets/allenai/olmOCR-bench), Allen Institute for AI, [ODC-BY 1.0](https://opendatacommons.org/licenses/by/1-0/). The logs contain its question IDs and short quotes from its questions.
- [opendataloader-project/opendataloader-bench](https://github.com/opendataloader-project/opendataloader-bench), Apache-2.0.
- [opendatalab/OmniDocBench](https://github.com/opendatalab/OmniDocBench): grader Apache-2.0; the dataset is for research purposes only and not for commercial use. Nothing of the dataset is included here: the logs contain only page names, block numbers and the TransLegos scores.
- [PDFluent document layout ground truth](https://huggingface.co/datasets/PDFluent/pdf-document-layout-ground-truth): Innovation Trigger B.V., PDFluent ground-truth annotations (2026), https://pdfluent.com, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The log contains only document names, block roles and block numbers with the TransLegos results.
