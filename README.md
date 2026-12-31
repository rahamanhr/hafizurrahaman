# Personal website of Prof. Hafizur Rahaman

## What is inside
- `index.html`: the complete website in one file (photos and icons included). Open it in any browser.
- `photos/`: his photo and the student photos, named by person.
- `source/`: the editable parts, needed only for changes.

## Put it online with GitHub Pages
1. Sign in at https://github.com (or create an account for him).
2. Create a new public repository named `USERNAME.github.io`, with his GitHub user name in place of USERNAME.
3. Choose "Add file", then "Upload files", select `index.html` and commit.
4. Open the repository's Settings, then Pages. The source should be the `main` branch, folder `/ (root)`.
5. After a few minutes the site is live at `https://USERNAME.github.io`.

## Make changes
Edit the files in `source/`, then run (Python 3, no extra packages):

    cd source
    python3 build.py

This writes a new `index.html`. Upload it again to update the site.

- Text, projects, patents, awards: `tpl.html`
- Students: the list `ST` in `tpl.html`. Each entry is name, workplace, bio, IIEST profile number (0 if none), photo name (empty shows a blank box), links, serial number, PhD date.
- Student photos: `st/NAME.jpg` (224 x 224). Put NAME in the student's entry.
- His photo: `photo.jpg`
- Journals: `j.txt`. Conferences: `c1.txt`, `c2.txt`. Preprints: `p.txt`. Books: `b.txt`.
  One paper per line: `year|title|authors|venue|pages|link`. Separate authors with commas; full names and full links are fine.
  Add `*` after the year for "selected publications" or `+` for "latest papers".
