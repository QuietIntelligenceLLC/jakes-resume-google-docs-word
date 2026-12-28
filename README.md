# Jake's Resume for Google Docs, Word and Overleaf

The look of [Jake's Resume](https://github.com/jakegut/resume), the LaTeX template that software engineers copy from each other, without the LaTeX. And a repaired copy of the LaTeX file. Free, no sign-up.

| Format | Take it |
| --- | --- |
| Google Docs | [Make a copy](https://docs.google.com/document/d/1IIHmsI7ZW9WzY8oJMGPEtKLBM_dxg7-WnHlKKhCLcMM/copy) |
| Word | [Download jakes-resume.docx](https://raw.githubusercontent.com/QuietIntelligenceLLC/jakes-resume-google-docs-word/main/jakes-resume.docx) |
| LaTeX | [Open in Overleaf](https://www.overleaf.com/docs?snip_uri=https%3A%2F%2Fraw.githubusercontent.com%2FQuietIntelligenceLLC%2Fjakes-resume-google-docs-word%2Fmain%2Fjakes-resume.tex) or take [jakes-resume.tex](jakes-resume.tex) |

![The template filled in with a made-up person](preview.png)

## You already use the original? Click your own email address

The original has three links in its first lines. Each one has two parts: where the click goes, and the words that you see. The first part is a sample:

```latex
\href{mailto:x@x.com}{\underline{jake@su.edu}}
\href{https://linkedin.com/in/...}{\underline{linkedin.com/in/jake}}
\href{https://github.com/...}{\underline{github.com/jake}}
```

Change only the words, and the page looks right. But a recruiter who clicks your address writes to x@x.com. We read the public resumes on GitHub that were made from the template and have an email link: 650 accounts.
In 66 of them, at least one link goes somewhere else than the page says, and 25 still send their mail to x@x.com (counted on 2026-12-26, no names kept).

Put these two lines above `\begin{document}`, and the link is always the words that you typed:

```latex
\newcommand{\mail}[1]{\href{mailto:#1}{\underline{#1}}}
\newcommand{\web}[1]{\href{https://#1}{\underline{#1}}}
```

```latex
\mail{you@example.com} $|$ \web{linkedin.com/in/you} $|$ \web{github.com/you}
```

Or drop your PDF into this [free check in your browser](https://interviewwhisperer.app/tools/ats-resume-checker?utm_source=github&utm_medium=list&utm_campaign=jake). It compares each link with the words on the page, and the file stays on your computer.

## Is it ATS friendly?

Mostly. One column, real text, plain headings: no word gets lost. The weak spot is the right edge, where the dates stand. We asked 5 programs for the text of the original's PDF. 2 of them gave some of the 7 dates to another job.

| Dates that stay with their job | Original | Repaired |
| --- | --- | --- |
| PDF.js | 7 of 7 | 7 of 7 |
| PyMuPDF | 7 of 7 | 7 of 7 |
| pypdf | 7 of 7 | 7 of 7 |
| pdfminer.six | 4 of 7 | 7 of 7 |
| pdftotext | 3 of 7 | 7 of 7 |

So in all three files here, the date stands right behind the job. To keep your own LaTeX file, put this above `\begin{document}`:

```latex
\renewcommand{\resumeSubheading}[4]{
  \vspace{-2pt}\item
    \textbf{#1} $|$ #2 \\
    \textit{\small #3 $|$ #4}\vspace{-6pt}
}
\renewcommand{\resumeSubSubheading}[2]{
    \item
    \textit{\small #1 $|$ #2}\vspace{-6pt}
}
\renewcommand{\resumeProjectHeading}[2]{
    \item
    \small #1 $|$ #2\vspace{-6pt}
}
```

Try it yourself: `pdftotext resume.pdf -`

## Who made this

The original is by the author of [jakegut/resume](https://github.com/jakegut/resume), based on [sb2nov/resume](https://github.com/sb2nov/resume). We have nothing to do with them. We make InterviewWhisperer, an AI interview assistant.
The longer version, with the questions that each line of a resume gets: [Jake's resume template](https://interviewwhisperer.app/jakes-resume-template?utm_source=github&utm_medium=list&utm_campaign=jake). 91 free resume templates, each one tested the same way: [the list](https://interviewwhisperer.app/ats-friendly-resume-templates?utm_source=github&utm_medium=list&utm_campaign=jake).

The LaTeX file is under the [MIT license](LICENSE) of the original. With the Google Doc and the Word file, do what you like.
