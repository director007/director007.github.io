# Adding a project

Two steps. No build tools: you only edit text files.

## 1. Make the project page

1. In the `projects` folder, copy `_template.html` and rename the copy, for example `revision-tool.html`.
2. Open it and replace every line marked `CHANGE`.
3. In the **Artifacts** list, keep one line per artifact (demo, PRD, evals, teardown, code, anything). To add one, copy a `<li>...</li>` line and change its link and words.
4. For a YouTube demo, remove the comment marks around the Demo section and put the video ID (the part after `youtu.be/`) in both places.
5. Delete any section you don't need.

## 2. Show it on the home page

Open `projects.js`, copy the `{ ... }` block, paste it at the top of the list (newest first) and change the text:

```js
  {
    page: "projects/revision-tool.html",
    title: "A revision planner for exam students",
    summary: "One or two sentences on what it is and what you found.",
    status: "Built Jan 2027",
    figure: "",
    figureNote: "",
    tags: ["0 to 1", "User research"]
  },
```

Put a comma after each block's closing `}`. Leave `figure` as `""` if there's no headline number yet.

## Check it

Open the home page and the new page on your phone and on your laptop. The layout adapts by itself: cards stack into one column on phones.

## Links you send with applications

Add `?campaign=apply&ref=company-name` to the address, for example:

`https://director007.github.io/?campaign=apply&ref=zepto`

In GoatCounter, the company shows under **Campaigns** (as the source) and in the page list.
