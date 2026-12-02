# A Cauchy Limit for a Sawtooth Sum

This repository contains a proposed resolution of [Erdos Problem #1002](https://www.erdosproblems.com/1002).

For

$$
S_n(\alpha)=\sum_{k=1}^n\left(\frac12-\{k\alpha\}\right),
$$

the manuscript proves, for uniformly distributed $\alpha\in(0,1)$,

$$
\frac{S_n(\alpha)}{\log n}
\Longrightarrow
\mathrm{Cauchy}\left(0,\frac1{2\pi}\right).
$$

The limiting distribution function is therefore

$$
g(c)=\frac12+\frac1\pi\arctan(2\pi c).
$$

## Files

- `erdos1002_cauchy_limit.pdf` — compiled manuscript
- `erdos1002_cauchy_limit.tex` — LaTeX source
- `referee_report_2026-08-01.pdf` — referee report by Ibby Mian and Shayaan Siddique (Millennium Research), dated 1 August 2026

## Licence

The manuscript and its LaTeX source (`erdos1002_cauchy_limit.pdf`, `erdos1002_cauchy_limit.tex`) and this README are © Sangyoon Kwon and are licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0); see `LICENSE`. The referee report `referee_report_2026-08-01.pdf` is the work of its authors, Ibby Mian and Shayaan Siddique, and is included with their permission; it is not covered by this licence.

## Archived releases and DOIs

- All versions (concept DOI): [10.5281/zenodo.24737672](https://doi.org/10.5281/zenodo.24737672)
- v11, the reviewed manuscript on this branch: [10.5281/zenodo.24737691](https://doi.org/10.5281/zenodo.24737691)
- v1.0, the original public release of 13 July 2026 (`main` branch): [10.5281/zenodo.24737673](https://doi.org/10.5281/zenodo.24737673)

The Zenodo records were created on 2 December 2026. The 13 July 2026 date of first disclosure rests on the commit history and the chronology below.

## Chronology

- **13 July 2026.** This repository is created and the manuscript is made public (first commit [`5f00aa94bc`](https://github.com/ronut01/erdos-problem-1002-cauchy-limit/commit/5f00aa94bc6a725e8e93332e0d71b17752936100), 06:33 UTC). This is the first public disclosure of a proof of Erdős Problem 1002. The original release is kept unchanged on the `main` branch.
- **21 July 2026.** Shouqiao Wang publishes an independent proof ([ShouqiaoW/erdos `387fa90aa7`](https://github.com/ShouqiaoW/erdos/commit/387fa90aa7797f4184c54f85b5f2c1d76ef8d536)). The two proofs use different methods, and each author has publicly acknowledged the other's independence.
- **23 July 2026.** On the erdosproblems.com forum, the moderator [acknowledges](https://www.erdosproblems.com/forum/thread/proof-claim:5696d3e04e534ecb9499ca740088584a#post-7996) that this proposed solution was posted on 13 July, and explains that it was not listed then because of a moderation policy that changed the next day. The proof claim is listed the same day. This is why the forum shows a later submission time for this proof than for Wang's.
- **24 July 2026.** Wang [writes](https://www.erdosproblems.com/forum/thread/proof-claim:5696d3e04e534ecb9499ca740088584a#post-8036): "I am happy to acknowledge that you reached the proposed answer earlier. Our proof was developed independently." The same day he adds a Lean 4 formalization of his proof, the first formalization of the result ([`a4ae3a7cf4`](https://github.com/ShouqiaoW/erdos/commit/a4ae3a7cf494331ab5b297c4680456c95aa38a3b)).
- **23 August 2026.** A Lean 4 formalization of this manuscript's proof is completed.

## Review and formalization

- The referee report above is an AI-assisted, human-adjudicated line-by-line audit of the manuscript as it stood on 1 August 2026. Its verdict was "sound", with one expositional imprecision at display (55) and seven cosmetic notes. It was completed before its authors began collaborating on the Lean formalization. Their accompanying verification report is at <https://github.com/ibrahimmian36/Tesserarius/blob/main/reports/erdos-1002.md>.
- A Lean 4 formalization of the proof is at <https://github.com/ronut01/erdos1002-lean>.

## AI-use disclosure

The proposed answer was first obtained in a one-shot ChatGPT response using OpenAI GPT-5.6-sol Pro. The proof was subsequently developed and gaps were addressed through iterative prompting of that model. OpenAI Codex (GPT-5.6-sol) was used to assemble, edit, compile, and perform automated consistency audits of the manuscript.
