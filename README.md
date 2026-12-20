# NEET Practice Test: Genetics and Vectors

A free, single-page online mock test with 40 multiple-choice questions in the style of NEET: 20 on **Genetics** (Biology) and 20 on **Vectors** (Physics). It runs entirely in the browser and is hosted on GitHub Pages.

**Live test:** https://23prince.github.io/Neet-Test/

## Features

- 40 questions in two sections: Genetics (Q1–20) and Vectors (Q21–40)
- NEET-style marking: **+4** for a correct answer, **−1** for a wrong answer, **0** if unanswered (maximum 160)
- Question palette showing answered, seen and marked-for-review questions
- Previous, Next, Clear answer and Mark for review controls
- Confirmation step before submitting
- **Malpractice warning:** leaving the test screen (switching tabs or apps) shows a warning, and the test is submitted automatically on the 3rd time
- Score screen with correct, wrong and unanswered counts, plus Genetics and Vectors section scores
- Full answer review showing each question, the candidate's answer and the correct answer
- Shareable result text with Copy and WhatsApp buttons
- Optional automatic delivery of each result to the teacher (see below)
- Works on phones and computers, with light and dark mode

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole test: layout, questions, scoring and result sending |
| `README.md` | This file |

There is no build step and no dependencies.

## How to use

Share the live link with candidates. They enter their name, answer the questions and submit to see their score instantly.

## Hosting on GitHub Pages

1. Put `index.html` in the root of a **public** repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the **main** branch and the **/ (root)** folder, then save.
4. After a minute or two, the site is live at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

To update the test, edit `index.html` on GitHub (pencil icon), then **Commit changes**. The site updates within a couple of minutes. If you don't see the change, hard refresh with Ctrl+Shift+R.

## Editing the questions

Questions are stored in the `Q` array near the top of the `<script>` section of `index.html`. Each question has three parts: the question text, the four options, and the index of the correct option (`0` = A, `1` = B, `2` = C, `3` = D).

```javascript
["Okazaki fragments are joined by:", ["DNA polymerase","helicase","DNA ligase","primase"], 2],
```

Notes:

- The first 20 questions are counted as Genetics and the last 20 as Vectors. If you change the number of questions or the split, also update the `20` and `40` values in the code and the "out of 160" and "/ 80" labels.
- Use `<sub>` and `<sup>` for subscripts and superscripts, for example `F<sub>2</sub>` or `m/s<sup>2</sup>`.
- Keep the array format: every question line ends with a comma except the last.

## Receiving results automatically (optional)

By default, each candidate sees their score and can copy their result or share it on WhatsApp. To receive results directly, the page can send them to a form service when a candidate submits. The `send(p)` function in `index.html` does this.

Options that work with a static GitHub Pages site:

- **Formspree** (formspree.io): submissions are kept in a dashboard and emailed to you. Create a form, copy its endpoint, and use it as the `FORM_URL` in `send(p)`.
- **Web3Forms** (web3forms.com): results are emailed to you using an access key (`WEB3_KEY`).
- **Google Sheets** via Google Apps Script: each result becomes a row in a sheet. Deploy the script as a web app with access set to **Anyone**, and use its `/exec` URL.

Keys and form URLs are visible in the page source. Treat any received result as unverified: check the name and score with the candidate if it matters, and replace the key or URL if it is misused.

If automatic delivery fails, the result screen still shows the Copy and WhatsApp buttons so candidates can send their result manually.

## Limitations

- The correct answers are inside `index.html`, so a technical user can find them through "View source". This test is suitable for practice, not for a formal exam.
- The malpractice check only detects when the candidate leaves the page. It cannot see other devices or what the candidate does elsewhere. Phone notifications or clicking outside the page may also count as leaving.
- Results are not stored by the page itself. They exist only on the candidate's screen unless you set up automatic delivery.

## About the questions

The questions are practice items based on concepts and patterns commonly tested in NEET. They are not copies of past papers. For original papers, use the NTA website or a standard previous-year-questions book.

## License

Free to use and adapt for teaching and practice.
