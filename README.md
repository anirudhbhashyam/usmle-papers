# Practice Exams

Choose **Form 16** or **Exam 2** on the start screen. Each exam contains 200 items. Exam 2 includes one reference-only item (79) with no answer choices. The response totals exclude that item.

Use **Exams** in the toolbar to switch at any time. Each exam saves its own answers, annotations, and block settings. Timers continue to run while you work on the other exam. To open Exam 2 directly, append `?exam=2` to the site URL.

## Run locally

Open `index.html` in a browser. For the same setup as GitHub Pages, serve this directory over HTTP.

```sh
python3 -m http.server 8000
```

Visit [localhost:8000](http://localhost:8000).

Drag across question or answer text to highlight it. Progress and annotations are stored in the browser on the current device. Each item includes a reference image. Results show completion and saved responses.

Select **Reset exam** in the top toolbar and confirm to erase only the selected exam’s saved attempt. You can do this during a block, between blocks, or after finishing.

## Publish on GitHub Pages

Put the contents of this directory at the repository root. In the repository's **Settings → Pages**, choose **Deploy from a branch**, then select the branch containing `index.html` and **/ (root)**. No build command is required. Keep the `assets` directory next to `index.html` so question images resolve at the repository's Pages URL.

The default uses 10 blocks of 20 questions and 30 minutes each. Choose **Original form sections** for four 50-question blocks of 75 minutes each, or **Custom** to set the questions and minutes per block.
