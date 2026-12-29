# Practice Exams

Choose **Exam 1**, **Exam 2**, or **Exam 3** on the start screen. Exams 1 and 2 each contain 200 items. Exam 3 contains 318 original Step 2 CK practice questions. Exam 2 includes one reference-only item (79) with no answer choices. The response totals exclude that item.

Use **Exams** in the toolbar to switch at any time. Each exam saves its own answers, annotations, and block settings. Timers continue to run while you work on the other exam. Append `?exam=2` or `?exam=3` to the site URL to open that exam directly.

## Run locally

Open `index.html` in a browser. For the same setup as GitHub Pages, serve this directory over HTTP.

```sh
python3 -m http.server 8000
```

Visit [localhost:8000](http://localhost:8000).

Drag across question or answer text to highlight it. Progress and annotations are stored in the browser on the current device. Select an exhibit to enlarge it. Results show completion and saved responses.

Select **Reset exam** in the top toolbar and confirm to erase only the selected exam’s saved attempt. You can do this during a block, between blocks, or after finishing.

## Publish on GitHub Pages

Put the contents of this directory at the repository root. In the repository's **Settings → Pages**, choose **Deploy from a branch**, then select the branch containing `index.html` and **/ (root)**. No build command is required. Keep the `assets` directory next to `index.html` so question images resolve at the repository's Pages URL.

## Timing

The default uses 30-minute blocks. Exams 1 and 2 have ten blocks of 20 items. Exam 3 has sixteen blocks, with 19 questions in blocks 8 and 16 and 20 in every other block.

Exam 3 includes an optional five-minute tutorial. Block 1 starts when the tutorial expires or when you select **Start block 1**. The break allowance begins at 55 minutes and accrues unused tutorial and block time. Breaks are self-paced, so you can start the next block even if the allowance has expired.

Alternatively, choose 50-question blocks of 75 minutes each or **Custom** to set the questions and time per block. The last block contains the remaining questions.
