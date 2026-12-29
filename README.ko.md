# TransLegos PDF 읽기 벤치마크

[English](README.md)

[TransLegos](https://www.translegos.com/)는 맥에서 문서와 책을 번역하는 앱으로, 1인 개발자가 만들고 있습니다. 번역문을 제자리에 넣으려면 먼저 PDF를 사람처럼 읽어야 합니다. 문단은 순서대로, 표는 칸 단위로, 수식은 수식으로 읽어야 합니다. 이 페이지는 TransLegos의 PDF 파서가 그 일을 얼마나 잘하는지 공개 벤치마크 네 가지로 보여 줍니다. 벤치마크마다 무엇을 시험하는지, TransLegos의 수준이 어디인지, 결과와 채점 로그를 함께 실었습니다.

## 한눈에 보는 TransLegos의 수준

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/overview-ko-dark.svg">
  <img src="images/overview-ko-light.svg" alt="벤치마크마다 TransLegos와 다른 파서의 점수를 50~100 눈금에 나타낸 그래프. 숫자는 아래 표에 있습니다" width="760">
</picture>

| 벤치마크 | 무엇을 시험하나 | TransLegos | 공개된 점수 가운데 순위 |
|---|---|---:|---|
| [opendataloader-bench](#opendataloader-bench-일상에서-보는-pdf) | 글자를 선택할 수 있는 보통 PDF | **0.907** (1 만점) | 13개 중 **공동 1위** |
| [olmOCR-bench](#olmocr-bench-까다로운-페이지) | 까다로운 페이지: 수식, 표, 오래된 스캔 | 품질 **79.8%**, 빠름 **74.8%** | 11개 중 **4위**와 6위 |
| [OmniDocBench](#omnidocbench-그림으로만-주어진-페이지) | 그림으로만 주어진 페이지 | 품질 **96.6**, 빠름 **91.8** (100 만점) | 47개 중 **10위**와 28위 |
| [PDFluent layout ground truth](#pdfluent-layout-ground-truth-문단과-읽는-순서) | 문단의 경계와 읽는 순서 | 정확히 읽음 **91.7%**, 순서 **0.993** (1 만점) | 공개된 다른 점수를 찾지 못함 |

**한 문장으로:** 글자를 선택할 수 있는 보통 PDF에서는 공식 순위표의 최고점과 같고, 스캔이나 그림으로 된 페이지에서는 품질 모드가 최상위 점수에 가까우며, 빠른 모드는 정확도가 조금 낮은 대신 빠릅니다.

**PDF를 읽는 방법과 속도**

| PDF 종류 | 읽는 방법 | 한 쪽에 걸린 시간(평균) |
|---|---|---:|
| 보통 PDF(글자를 선택할 수 있음) | PDF 안의 글자를 바로 읽음 | **0.13초** |
| 스캔한 PDF, *빠른 모드* | 그림에서 글자를 알아봄 | **약 0.2초** |
| 스캔한 PDF, *품질 모드* | 앱에 들어 있는 읽기 모델로 글자를 알아봄 | **약 2.4초** |

M5 Max에서 잰 평균이며, 스캔은 여러 쪽을 함께 읽은 값입니다. 보통 PDF에는 표, 그림, 수식이 있는 쪽도 들어 있습니다. PDF를 읽을 때 클라우드 서비스를 쓰지 않습니다.

다른 파서의 점수는 공개된 값이며, 제가 직접 돌려 잰 것이 아닙니다. [비교를 읽는 방법](#비교를-읽는-방법)을 참고해 주세요.

## opendataloader-bench: 일상에서 보는 PDF

**어떤 시험인가.** 책, 논문, 보고서 등에서 뽑은 PDF 200쪽이며, 대부분 글자를 선택할 수 있는 PDF입니다. 채점기가 쪽 전체를 정답과 견주어 읽는 순서, 표(구조와 글), 제목에 0~1점을 줍니다. 쪽마다 해당하는 점수를 평균하고, 이를 전체 쪽에서 다시 평균한 것이 종합 점수입니다.

**무엇을 알 수 있나.** 사람들이 매일 여는 PDF를 얼마나 잘 읽는지 보여 줍니다. 스캔을 읽는 실력은 거의 알 수 없습니다.

**TransLegos의 수준.** 0.907로 공식 순위표의 최고점과 같습니다. 제목 점수는 순위표의 어떤 파서보다 높고, 읽는 순서와 표 읽기는 최고점 바로 다음입니다.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/opendataloader-bench-ko-dark.svg">
  <img src="images/opendataloader-bench-ko-light.svg" alt="opendataloader-bench에서 파서 13개의 종합 점수와 읽는 순서, 표, 제목 점수" width="760">
</picture>

파일: [결과](opendataloader-bench/results.csv), 로그 [머리글·바닥글 포함](opendataloader-bench/scoring-with-headers-footers.log)(0.907, 위에서 쓴 값), [제외](opendataloader-bench/scoring-without-headers-footers.log)(0.895).

## olmOCR-bench: 까다로운 페이지

**어떤 시험인가.** 한 쪽짜리 PDF 1,403개에 "이 수식이 있는가", "이 칸이 저 칸의 오른쪽에 있는가", "쪽 번호가 빠졌는가"처럼 맞다·틀리다로 답하는 문항이 7,019개 있습니다. 점수는 분야마다 통과한 문항의 비율입니다. 수식이나 표의 칸은 거의 맞아도 틀린 것으로 칩니다.

**무엇을 알 수 있나.** 수식, 오래된 스캔, 아주 작은 글씨, 빽빽한 표처럼 가장 까다로운 페이지를 얼마나 잘 읽는지 보여 줍니다. 지금은 80% 안팎이 가장 높은 수준입니다.

**TransLegos의 수준.** 품질 모드는 11개 중 4위로 1위와 1점 차이이고, 빠른 모드는 6위입니다. 논문 수식(83.8%)과 작은 글씨(품질 모드 92.8%)에 강합니다. 글자가 흐리거나 손으로 쓴 오래된 스캔은 빠른 모드의 약점입니다(26.2%). 품질 모드는 48.5%이고, 점수가 가장 높은 파서는 50.4%입니다.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/olmocr-bench-ko-dark.svg">
  <img src="images/olmocr-bench-ko-light.svg" alt="olmOCR-bench에서 결과 11개의 평균과 7개 분야의 점수" width="760">
</picture>

`*`는 그 파서를 만든 곳이 스스로 밝힌 점수입니다. 파일: [결과](olmocr-bench/results.csv), 로그 [빠른 모드](olmocr-bench/scoring-fast.log), [품질 모드](olmocr-bench/scoring-quality.log).

## OmniDocBench: 그림으로만 주어진 페이지

**어떤 시험인가.** 논문, 책, 신문, 필기, 슬라이드, 시험지 등 주로 중국어와 영어로 된 문서 1,651쪽을 그림으로만 줍니다. 종합 점수는 글자, 표, 수식 점수의 평균이며 0~100입니다.

**무엇을 알 수 있나.** 그림만 보고 읽는 실력입니다. PDF 안의 글자를 쓸 수 없어서 큰 시각 언어 모델이 상위권을 차지합니다.

**TransLegos의 수준.** 품질 모드는 96.6으로 47개 중 10위이고 1위와 0.9점 차이입니다. 빠른 모드는 91.8로 28위이며, 순위표에 있는 파이프라인 방식 도구 두 개(MinerU-Pipeline 86.5, Marker 78.4)보다 높습니다. 빠른 모드는 표를 읽는 데서 점수를 가장 많이 잃습니다.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/omnidocbench-ko-dark.svg">
  <img src="images/omnidocbench-ko-light.svg" alt="OmniDocBench에서 다른 파서 9개와 TransLegos의 종합 점수, 전체 파서의 글자, 표, 수식 점수" width="760">
</picture>

위쪽 그래프는 일부만 골라 보여 주며, 이름 앞의 숫자가 전체 47개 중 순위입니다. 파일: [결과](omnidocbench/results.csv), 로그 [빠른 모드](omnidocbench/scoring-fast.log), [품질 모드](omnidocbench/scoring-quality.log).

## PDFluent layout ground truth: 문단과 읽는 순서

**어떤 시험인가.** 문서 330개의 PDF 1,618쪽에 문단, 제목, 그림·표 설명, 목록 등 글 블록 14,077개와 그 순서가 표시되어 있습니다. 블록이 시작하고 끝나는 곳과 글이 모두 맞을 때만 정확히 읽은 것으로 셉니다.

**무엇을 알 수 있나.** 문단이 잘리거나 섞이지 않고 순서대로 나오는지 보여 줍니다. 번역 앱에는 이것이 가장 중요합니다. 문단이 둘로 잘리면 깨진 문장 두 개로 번역되기 때문입니다.

**TransLegos의 수준.** 블록의 91.7%를 정확히 읽고, 읽는 순서는 1점 만점에 0.993입니다. 1,614쪽 가운데 94.6%는 순서가 정답과 똑같고, 2단 문서도 0.990입니다. 다른 파서의 공개된 점수를 찾지 못했고 공식 채점기도 없어서, 비교 없이 TransLegos의 점수만 보여 줍니다.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/pdfluent-layout-ko-dark.svg">
  <img src="images/pdfluent-layout-ko-light.svg" alt="글 블록의 종류별로 정확히 읽은 비율" width="760">
</picture>

파일: [결과](pdfluent-layout/results.csv), [로그](pdfluent-layout/scoring.log).

## 비교를 읽는 방법

- 다른 파서의 점수는 [opendataloader-bench](https://github.com/opendataloader-project/opendataloader-bench), [olmOCR-bench](https://github.com/allenai/olmocr/tree/main/olmocr/bench), [OmniDocBench](https://github.com/opendatalab/OmniDocBench)의 공식 순위표에서 가져왔습니다(2026년 12월 29일 기준).
- 이 순위는 공식 순위가 아닙니다. TransLegos의 점수는 제가 직접 쟀으며, 세 프로젝트가 확인하거나 순위표에 올린 값이 아닙니다.
- 공식 순위표에 없는 파서는 빠져 있습니다. 그중에는 opendataloader-bench에서 더 높은 점수를 스스로 밝힌 곳도 있습니다.
- olmOCR-bench는 *Base* 분야를 재지 않아서, 모든 파서의 평균을 7개 분야로 다시 계산했습니다. 그래서 공식 순위표의 평균과 다릅니다.
- 다른 파서는 예전 버전이나 다른 컴퓨터에서 잰 값일 수 있습니다.

## 측정 방법

- 2026년 12월 27일, TransLegos 1.3.1 개발 중 빌드(파서 버전 108, OmniDocBench는 107)를 M5 Max 맥에서 쟀습니다. 모두 직접 쟀습니다.
- olmOCR-bench, opendataloader-bench, OmniDocBench는 공개된 채점기를 고치지 않고 썼습니다(olmocr 0.4.0, opendataloader-bench `7af1d8f`, OmniDocBench `66489b1`). PDFluent 자료에는 공식 채점기가 없어 직접 만든 비교 방법으로 채점했습니다.
- olmOCR-bench 평균에는 공식 평균에 들어가는 *Base* 분야가 빠져 있습니다. arXiv 수식은 빠른 모드로 한 번 재서 두 모드에 함께 썼습니다.
- 시험 결과의 오류를 분석해 일반적인 파서 버그를 고치는 데 사용했습니다.
- 로그에는 문항, 문서 또는 쪽마다 결과가 있습니다. olmOCR-bench 로그에서 200자가 넘는 이유는 잘랐습니다.

## 시험 자료

- [allenai/olmOCR-bench](https://huggingface.co/datasets/allenai/olmOCR-bench), Allen Institute for AI, [ODC-BY 1.0](https://opendatacommons.org/licenses/by/1-0/). 로그에 문항 ID와 문항의 짧은 인용이 들어 있습니다.
- [opendataloader-project/opendataloader-bench](https://github.com/opendataloader-project/opendataloader-bench), Apache-2.0.
- [opendatalab/OmniDocBench](https://github.com/opendatalab/OmniDocBench): 채점기는 Apache-2.0이고, 데이터는 연구 목적으로만 쓸 수 있으며 상업적으로 쓸 수 없습니다. 데이터의 내용은 여기에 넣지 않았습니다. 로그에는 쪽 이름, 블록 번호와 TransLegos의 점수만 있습니다.
- [PDFluent document layout ground truth](https://huggingface.co/datasets/PDFluent/pdf-document-layout-ground-truth): Innovation Trigger B.V., PDFluent ground-truth annotations (2026), https://pdfluent.com, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). 로그에는 문서 이름, 블록의 역할과 번호, TransLegos의 결과만 있습니다.
