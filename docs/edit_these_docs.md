---
title: Edit These Docs
nav_order: 17
---

# Edit These Docs

This site is built from the [softdev-training](https://github.com/dpengineering/softdev-training) repo. Each page is a Markdown file. When a change merges into main, GitHub Actions rebuilds the site. The new version shows up after a few minutes.

This page shows how to add a page, see it on your computer, and send the change for review.

{: .warning }
This site is public. Never put passwords, Wi-Fi passwords, or keys in these docs.

## 1. Get the repo

1. Clone the repo:

   ```bash
   git clone https://github.com/dpengineering/softdev-training.git
   ```

2. Make a branch for your change:

   ```bash
   cd softdev-training
   git switch -c docs/my-change
   ```

## 2. Add a page

1. Make a .md file in the docs/ folder of the repo, in the folder it belongs in. For example, Pi pages go in docs/deploying_pi/.
2. Start the file with front matter. Only title is required:

   ```yaml
   ---
   title: My New Page
   ---
   ```

3. Write the page in Markdown below the front matter.

If a .md file has no front matter, Jekyll does not make a page from it.

### Put the page in the sidebar

Add these fields to the front matter to control where the page shows in the sidebar.

| Field | What it does |
|:--|:--|
| nav_order: 3 | Sets the position among the pages at the same level. Pages without a number go after the numbered pages, sorted by title. |
| parent: Flash the SD Card | Puts the page under another page. Use the exact title of that page. |
| has_children: true | Put this on the parent page. It also lists the child pages at the bottom of the parent. |
| nav_exclude: true | Hides the page from the sidebar. |

For example, this page shows under Flash the SD Card:

```yaml
---
title: Connect to Wi-Fi
parent: Flash the SD Card
nav_order: 1
---
```

### Link to another page

Link to the .html name of the page, not the .md name. From docs/deploying_pi/run_at_startup.md, a link to the SD card page is:

```markdown
[Flash the SD Card](flash_sd_card.html)
```

### Add images and videos

Put an image in the images folder next to the page that uses it. For example, an image for a page in docs/deploying_pi/ goes in docs/deploying_pi/images/. Videos and animations that you upload go in the same folder.

Link to the image with a path that starts from the page:

```markdown
![Deploy keys page](images/deploy-keys.png)
```

Files for the whole site, for example the logo, go in docs/assets/.

To embed a YouTube video, use its embed URL. To start the video at a time, add ?start= and the number of seconds:

```html
<iframe width="720" height="405" src="https://www.youtube.com/embed/VIDEO_ID" frameborder="0" allowfullscreen></iframe>
```

### Add a callout

Put note, tip, or warning on the line above a paragraph:

```markdown
{: .tip }
Press Ctrl + C to stop the server.
```

## 3. See your changes on your computer

The site uses Jekyll, which runs on Ruby. You install Ruby one time. After that, you only run the serve command.

### Install Ruby

Install the Ruby version in the .ruby-version file at the top of the repo. The build in GitHub Actions uses this version too.

**macOS**

1. Install [Homebrew](https://brew.sh) if you do not have it.
2. Install Ruby:

   ```bash
   brew install ruby@3.3
   ```

3. Add Ruby to your PATH. Homebrew does not do this for you:

   ```bash
   echo 'export PATH="$(brew --prefix ruby@3.3)/bin:$PATH"' >> ~/.zshrc
   ```

4. Open a new terminal. Run ruby -v and make sure it shows 3.3.

**Windows**

1. Download Ruby+Devkit 3.3 (x64) from [rubyinstaller.org](https://rubyinstaller.org/downloads/).
2. Run the installer and keep the default options.
3. On the last screen, keep **Run 'ridk install'** checked. In the window that opens, press Enter to install the default components.
4. Open a new Git Bash window. Run ruby -v and make sure it shows 3.3.

### Install the gems

In the repo folder, run:

```bash
bundle install
```

This installs Jekyll and the theme. Run it again if Gemfile.lock changes.

{: .note }
If bundle install says your platform is not in the lockfile, run the bundle lock --add-platform command that it prints. Then run bundle install again.

### Start the server

1. In the repo folder, run:

   ```bash
   bundle exec jekyll serve --livereload
   ```

2. Open [http://localhost:4000](http://localhost:4000) in your browser.
3. Edit a .md file and save it. The page in the browser reloads with your change.
4. When you are done, press Ctrl + C in the terminal to stop the server.

{: .note }
If you change _config.yml, stop the server and start it again. Jekyll reads that file only when it starts.

## 4. Send your change for review

1. Commit your change and push the branch:

   ```bash
   git add .
   git commit -m "docs: add my new page"
   git push -u origin HEAD
   ```

2. Open a pull request on GitHub.
3. Wait for the CI check to pass. It builds the site and fails if the build breaks.
4. GitHub asks the Mechatronics Programmers team to review the pull request. When one of them approves it and it merges, the site updates.
