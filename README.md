### Hi, I'm Junpyo

I work on financial data: collecting it, checking it, and making it readable.

- **Now:** founder of [Seoul Tape](https://seoultape.com), which turns Korean companies' regulatory filings into verified English summaries for overseas investors.
- **Studying:** M.S. in Analytics at Georgia Tech.
- **Background:** B.S. in Energy Business and Finance from Penn State, minors in Economics and Earth and Sustainability.

#### Featured project

**[seoultape-pipeline](https://github.com/Junpyo0924/seoultape-pipeline)**: an automated pipeline that collects new DART filings every 15 minutes, translates them, and publishes a summary only if every number matches the Korean original. About 690 summaries and 100 company pages so far, at near-zero running cost.

#### In progress

**NumGuard** (started December 2026): deciding which AI-written financial summaries need a human check.
An LLM summary of a Korean filing can get a number wrong in two ways. The figure itself can be wrong
(a 억/조 scale slip, a dropped minus sign), or a correct figure can be attached to the wrong thing
(a joint contract's total reported as the company's own share). NumGuard checks every number in an
English summary against the Korean source, estimates how likely each summary is to contain an error,
and sends only the risky ones to a reviewer.

- Same filings summarized by four models (Claude, GPT, Gemini, an open-weight model run locally)
- Hand-labeled ground truth; LLM judges are scored against it, not trusted as ground truth
- Status: data layer and number checker built; generation runs and labeling underway
- Python · DuckDB/dbt · scikit-learn/LightGBM

#### Tools

Python (standard library) · REST APIs (DART Open API, Bank of Korea ECOS) · GitHub Actions · Cloudflare Workers · AI coding agents

#### Elsewhere

[seoultape.com](https://seoultape.com) · [LinkedIn](https://www.linkedin.com/in/junpyo-hong-3abb0b346)
