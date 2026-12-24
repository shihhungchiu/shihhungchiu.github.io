# Personal and lab website

GitHub Pages builds this site by itself. Edit a file on github.com, commit, and the change is live a minute or two later.

| To change | Edit |
|---|---|
| Add a student or researcher | `_data/people.yml`, photo in `assets/img/people/` |
| Add a paper | `_data/publications.yml` |
| Add news | `_data/news.yml` |
| Lab name, email, Google Scholar link | `_config.yml` |
| Menu | `_data/navigation.yml` |
| Home, Research, CV | `index.html`, `research.html`, `cv.html` |
| Chinese Home, Research, CV | the same file names inside `zh/` |
| Colors and fonts | top of `assets/style.css` |

People and news hold both languages in one entry: the `_zh` lines are the Chinese version. Without them, the Chinese page shows the English text.

In `.yml` files, indent with spaces and put quotes around any text that contains a colon followed by a space.
