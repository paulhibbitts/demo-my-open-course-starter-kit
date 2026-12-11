# My Open Course

A course site made with [Docsify Site Starter](https://docsify-site-starter.hibbittsdesign.org/) from the Docsify Open Course Starter Kit, whose own README follows below.

The `LICENSE` file (MIT) covers the Starter Kit's code, not your pages.

## Publish it

1. Check that `docs/.nojekyll` is in this repository. If it isn't (uploads leave it out), in the `docs` folder choose **Add file › Create new file**, name it `.nojekyll` (with the dot) and choose **Commit changes** – it's empty, and GitHub Pages needs it to show the sidebar and menu.
2. In this repository's **Settings › Pages**, choose **Deploy from a branch**, then **main** and **/docs**, and **Save**.
3. After a minute or two, reload **Settings › Pages** – your course's web address appears at the top.
4. Optional: in the repository's **About** settings (⚙), tick **Use your GitHub Pages website**, so the address shows on its main page.

Not showing? Check that this repository is public and the `docs` folder is at its top level, not inside another folder, and that Pages uses **/docs**, then try again in a few minutes.

## Edit it

Each page is a Markdown file in the `docs` folder, such as `home.md` and `module-01.md`. The sidebar is `_sidebar.md` and the navbar `_navbar.md`.

To change a page, open its `.md` file in this repository, choose the pencil (**Edit**), then **Commit changes** – the course updates within a few minutes.

A few bits of a page style how it looks, such as `':class=banner-image'` after a banner and `<span class='badge'>` around a due date – leave them as they are when you edit the text around them.

New to Markdown? [Learn it in 60 seconds](https://commonmark.org/help/), and keep the [Markdown Guide cheat sheet](https://www.markdownguide.org/cheat-sheet/) handy.

Drafting with help from a generative AI tool? Markdown is the plain text these tools already use, so a draft drops straight in and stays easy to edit by hand. Ask it to reply in Markdown, then assess and modify as required before adding it to the page's `.md` file.

## Before you share it

The Quick Links in `docs/_sidebar.md` still point to example.edu – replace them with your own, or remove them.

Fill in `docs/contact.md` and `docs/syllabus.md`, and replace the sample reminder at the top of `docs/home.md`, the examples in `docs/module-01.md` (Week 1) and each week's learning objectives.

Swap a week's banner (`docs/images/module-01.jpg` and on, each named after its page) for your own photo of the same name, and change `Image Description` in the first line of that page to a few words describing it. The Course Welcome banner, `docs/images/course-welcome.jpg`, works the same way.

## Each week

At the start of each week, update the This Week box at the top of `docs/home.md` – its week, reminders, reading and View Week button – and Looking Ahead below it.

## When you want more

To change the same words in many files at once, such as a date or "Add an assignment", press `.` on this repository's page to open it in github.dev, use **Search** (the magnifying glass) to replace them in every file, then **Commit & Push** under **Source Control**. Turn on **Match Whole Word** (the `ab` button in the search box) first, so "Week 1" doesn't also change "Week 10".

To add a week later, copy the last week's file (such as `module-12.md` to `module-13.md`), change its heading and dates, then add a line for it in `_sidebar.md`, and its lines in `schedule.md` and `lms-schedule.md`. Once the weeks are written, an A–Z Topics page can link each concept to the week it's in: add `topics.md` and a line for it in `_navbar.md`, as in the [Open Course Starter Kit demo](https://hibbitts-design.github.io/demo-docsify-open-course-starter-kit/#/topics).

To show a week's topic, make it the heading in its file, such as `# Introduction`, and in `schedule.md` in place of its placeholder, such as **Add week 2's topic**.

Teaching it again? Open your setup in [Docsify Site Starter](https://docsify-site-starter.hibbittsdesign.org/) (it's kept in the browser you used, or open the copy you saved), change **First day** and download again. If you haven't edited `docs/_sidebar.md` or `docs/schedule.md`, upload just those two into your repository's `docs` folder to replace them, then update the dates in `docs/home.md`, the due-date badges in each week's file and the heading of any week without a topic. Edited `docs/schedule.md`? Put this term's topics and assignments into the form first, so the new one can replace yours – then copy over any notes you added.

To show Previous/Next as a bar at the bottom of phone screens, add `class="sticky-pagination"` to the `<html lang="en">` tag at the top of `docs/index.html`.

To show a preview card of an article or video under next week, such as a required reading, add a line like this to `docs/home.md`, with your own address in both places:

```html
<a class="embedly-card" data-card-theme="light" data-card-controls="0" data-card-align="left" href="https://example.com/an-article">https://example.com/an-article</a>
```

To add a license later, create `docs/_footer.md` with your license line, such as `This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).`, then change `var footer = false;` to `var footer = true;` in `docs/index.html`.

The LaTeX math and Mermaid diagram plugins are enabled. Write math between `$` signs, such as `$E = mc^2$` (or `$$` for a line of its own), and a dollar sign on its own as `\$`. A diagram is a `mermaid` code block, such as:

```mermaid
flowchart LR
  Read --> Discuss --> Apply
```

The same pages can be reused elsewhere, such as inside your LMS or another platform. For Week 1, use https://paulhibbitts.github.io/my-open-course/?embedded=true#/module-01 – change `module-01` to another page. Many LMSs show a page from its address alone, such as a Canvas External URL module item or a Moodle URL resource set to Embed, or add it in an `<iframe>` as in [Embedding Docsify-This Pages into Other Platforms](https://docsify-this.net/#/?id=embedding-docsify-this-pages-into-other-platforms). For an "On this page" box at the top of the page, add `&toc=true` to the address, as in https://paulhibbitts.github.io/my-open-course/?embedded=true&toc=true#/module-01.

Showing the schedule inside your LMS? `docs/lms-schedule.md` is a copy of the Schedule with links to your LMS's modules instead of this course's pages, so students stay in the LMS. Replace each `https://lms.example.edu/...` placeholder with the address of its LMS module, then show it as above, such as https://paulhibbitts.github.io/my-open-course/?embedded=true#/lms-schedule.

Outgrowing Docsify? The [Grav Docsify Bridge](https://grav-docsify-bridge.hibbittsdesign.org/) moves this course to Grav, as an Open Course Space site.

---

# Docsify Open Course Starter Kit

[![Docsify](https://img.shields.io/npm/v/docsify?label=docsify)](https://docsify.js.org/)

<a href="https://discord.gg/zT8eS8ZG">
    <img src="https://img.shields.io/badge/chat-on%20discord-7289DA.svg" alt="Docsify Discord Chat" />
</a>

> This is a starter kit to quickly create a Markdown-based open course site with the site generator [Docsify](https://docsify.js.org) (v5 Preview). Global navigation elements can be hidden for seamlessly embedding pages (i.e., into an LMS). Includes an optional "Edit this Page" link.

**Rather skip GitHub Pages?** The same kind of site works with [Docsify-This](https://docsify-this.net), straight from your Markdown files in any public repo – start from its [Course Site template](https://github.com/hibbitts-design/docsify-this-multiple-page-course-site). Choose this kit when you want your own web address and full control of styling; a site started with Docsify-This moves to it as it is.

**Want your own weeks and dates first?** The [Docsify Site Starter](https://docsify-site-starter.hibbittsdesign.org/) lays out a new course with your own weeks, dates and Quick Links, shows it live as you go, and downloads it as this kit, with your pages in its `docs/` folder.

Docsify sites draw their pages in the browser, with page addresses after a `#`, so search engines like Google, Bing, or DuckDuckGo index little more than the home page.

📸 Docsify Open Course Screenshots
---
<a href="https://cdn.jsdelivr.net/gh/hibbitts-design/docsify-open-course-starter-kit@2.3.11/screenshots/screenshot.webp"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/hibbitts-design/docsify-open-course-starter-kit@2.3.11/screenshots/screenshot-dark.webp"><img alt="Course home page with What's Happening This Week, reminders and Looking Ahead to Next Week, beside the course sidebar with LMS links" src="https://cdn.jsdelivr.net/gh/hibbitts-design/docsify-open-course-starter-kit@2.3.11/screenshots/screenshot.webp" width="49%"></picture></a> <a href="https://cdn.jsdelivr.net/gh/hibbitts-design/docsify-open-course-starter-kit@2.3.11/screenshots/screenshot-2.webp"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/hibbitts-design/docsify-open-course-starter-kit@2.3.11/screenshots/screenshot-2-dark.webp"><img alt="Course Welcome page with a banner image and links to get started" src="https://cdn.jsdelivr.net/gh/hibbitts-design/docsify-open-course-starter-kit@2.3.11/screenshots/screenshot-2.webp" width="49%"></picture></a><br>
<a href="https://cdn.jsdelivr.net/gh/hibbitts-design/docsify-open-course-starter-kit@2.3.11/screenshots/screenshot-3.webp"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/hibbitts-design/docsify-open-course-starter-kit@2.3.11/screenshots/screenshot-3-dark.webp"><img alt="Schedule page listing each week's topic, readings and due dates" src="https://cdn.jsdelivr.net/gh/hibbitts-design/docsify-open-course-starter-kit@2.3.11/screenshots/screenshot-3.webp" width="49%"></picture></a> <a href="https://cdn.jsdelivr.net/gh/hibbitts-design/docsify-open-course-starter-kit@2.3.11/screenshots/screenshot-4.webp"><picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/hibbitts-design/docsify-open-course-starter-kit@2.3.11/screenshots/screenshot-4-dark.webp"><img alt="Topics page with an A–Z index of the course's topics" src="https://cdn.jsdelivr.net/gh/hibbitts-design/docsify-open-course-starter-kit@2.3.11/screenshots/screenshot-4.webp" width="49%"></picture></a>

_Docsify Open Course Starter Kit – the course home and Course Welcome (top), and the Schedule and Topics pages (bottom). Explore a demo at [hibbitts-design.github.io/demo-docsify-open-course-starter-kit/](https://hibbitts-design.github.io/demo-docsify-open-course-starter-kit/#/)_

🗂 Variations
---
Each variation is built on this kit and is a template of its own – open its demo to see it, or start your own site from its template, as in the Quickstart below:

- **Dark** – a dark theme · [Demo](https://hibbitts-design.github.io/demo-docsify-open-course-starter-kit-dark/) · [Template](https://github.com/hibbitts-design/demo-docsify-open-course-starter-kit-dark)
- **Dark Mode Auto** – light or dark, following the reader's system setting · [Demo](https://hibbitts-design.github.io/demo-docsify-open-course-starter-kit-dark-mode-auto/) · [Template](https://github.com/hibbitts-design/demo-docsify-open-course-starter-kit-dark-mode-auto)
- **SFU styling** – an institution's look, with its font and colours, to match its LMS · [Demo](https://hibbitts-design.github.io/demo-docsify-open-course-starter-kit-sfu/) · [Template](https://github.com/hibbitts-design/demo-docsify-open-course-starter-kit-sfu)
- **SFU styling, dark** – the same look in a dark theme · [Demo](https://hibbitts-design.github.io/demo-docsify-open-course-starter-kit-sfu-styling-dark/) · [Template](https://github.com/hibbitts-design/demo-docsify-open-course-starter-kit-sfu-styling-dark)

🚀 GitHub Pages Quickstart
---
**Pre-flight Checklist**  

1. GitHub account

**Installation and Deployment**

1.  Sign in to [GitHub](https://github.com) if you have not already done so

2. Tap **Use this template** on the source repository (upper-right green button) and then choose **Create a new repository**
![ Docsify Open Course Starter Kit - Install Page 1](https://raw.githubusercontent.com/paulhibbitts/github-repo-images/master/docsify-oc-install-1.png)

3. Choose the name for your new repository to contain the copied site files and then tap **Create repository from template**
![ Docsify Open Course Starter Kit - Install Page 2](https://raw.githubusercontent.com/paulhibbitts/github-repo-images/master/docsify-oc-install-2.png)

4. Go to **Settings** of your newly created repository, tap the **Pages** tab (on the left-hand side), choose **main branch**, then **docs folder** and finally tap the **Save** button (see more details in the [Docsify documentation](https://docsify.js.org/#/deploy?id=github-pages))
![ Docsify Open Course Starter Kit - Install Page 3](https://raw.githubusercontent.com/paulhibbitts/github-repo-images/master/docsify-oc-install-3.png)

5. And you're done! (view your new site using the provided URL on the **Pages** tab - it can take up to 10 minutes for your site to be initially available)
![ Docsify Open Course Starter Kit - Install Page 4](https://raw.githubusercontent.com/paulhibbitts/github-repo-images/master/docsify-oc-install-4.png)

Do you use GitLab? You can also use Docsify with [GitLab Pages](https://docsify.js.org/#/deploy?id=gitlab-pages)!

✏️ Editing Your Docsify Site Pages on GitHub
---  

1. Go to the Docsify Markdown (.md) page in the `docs` folder of your repository you want to edit
![ Editing Your Docsify Site Pages 1](https://raw.githubusercontent.com/paulhibbitts/github-repo-images/master/docsify-page-edit-1.png)

2. Tap the **Pencil Icon** (top left-hand toolbar area) to start the editor
![ Editing Your Docsify Site Pages 2](https://raw.githubusercontent.com/paulhibbitts/github-repo-images/master/docsify-page-edit-2.png)

3. Scroll down to the bottom of the page and tap the **Commit changes** button to save your changes
![ Editing Your Docsify Site Pages 3](https://raw.githubusercontent.com/paulhibbitts/github-repo-images/master/docsify-page-edit-3.png)

[Learn more about creating pages in Docsify.](https://docsify.js.org/#/more-pages)

🔗 Activating the “Edit this Page” Link on Your Docsify Site
---   

1. At the top-level of your GitHub Repository copy the URL
![ Docsify Open Course Starter Kit - “Edit this Page” Link 1](https://raw.githubusercontent.com/paulhibbitts/github-repo-images/master/docsify-oc-gitlink-1.png)

2. Tap on the **docs** folder
![ Docsify Open Course Starter Kit - “Edit this Page” Link 2](https://raw.githubusercontent.com/paulhibbitts/github-repo-images/master/docsify-oc-gitlink-2.png)

2. Tap on the **index.html** file
![ Docsify Open Course Starter Kit - “Edit this Page” Link 3](https://raw.githubusercontent.com/paulhibbitts/github-repo-images/master/docsify-oc-gitlink-3.png)

3. Tap the **Pencil Icon** (top left-hand toolbar area) to start the editor
![ Docsify Open Course Starter Kit - “Edit this Page” Link 4](https://raw.githubusercontent.com/paulhibbitts/github-repo-images/master/docsify-oc-gitlink-4.png)

4. Find the line `var gitLinkRepoURL = '';` and enter the URL of your own GitHub Repository between the two quotes (replace `github.com` with `github.dev` to use the GitHub.dev web-based editor currently in Beta) and then scroll down to the bottom of the page and tap the **Commit changes** button to save your changes
![ Docsify Open Course Starter Kit - “Edit this Page” Link 5](https://raw.githubusercontent.com/paulhibbitts/github-repo-images/master/docsify-oc-gitlink-5.png)

To remove the “Edit this Page” link on your Docsify site, restore the value of `gitLinkRepoURL` to `''`.

To link each page to its Markdown instead, shown as plain text in the browser, change `var editThisPageLinkTo = 'edit';` to `'markdown'` and the link's text in `editThisPageLinkText`, such as to `'This page as Markdown (.md)'`. Enter your repository's URL as your browser shows it, starting with `https://github.com/` or `https://codeberg.org/`. After a page changes, GitHub can take a few minutes to show its latest Markdown.

💻 Locally Editing Your Docsify Site Pages
---  

**Editing Your Docsify Site Pages on Your Desktop**
1. Tap **Code** on your repository (upper-right green button)
2. Choose **Open Desktop** and follow the prompts, installing [GitHub Desktop](https://desktop.github.com/) if not already present
3. You will now be able to edit your Docsify site (in the `docs` folder) using the desktop editor of your choice (e.g. [Atom](https://atom.io/))
4. Use GitHub Desktop to push any changes to your repository.  

[Learn more about using GitHub Desktop](https://help.github.com/en/desktop/contributing-to-projects/committing-and-reviewing-changes-to-your-project).

You can also clone (i.e download) a copy of your repository to your computer and [run Docsify locally](https://docsify.js.org/#/quickstart) to preview your site. See the below video for details.

🧩 Embedding your Docsify Page Content into Other Systems
---  

![ Docsify Open Course Page Embedded into the Canvas LMS](https://raw.githubusercontent.com/paulhibbitts/github-repo-images/master/docsify-oc-canvas.png)
_Figure 2. Docsify Open Course Page Embedded into the Canvas LMS. Explore an example Canvas LMS course using Docsify Open Course pages for content at [https://canvas.sfu.ca/courses/3703/](https://canvas.sfu.ca/courses/3703)_

The optional `embedded` (all lowercase) URL parameter hides a site’s sidebar for seamlessly embedding Docsify page content within another platform such as Canvas LMS, Moodle, Microsoft Teams or being displayed in an existing or new Browser tab. The parameter `standalone` is supported as an alias for `embedded`.

To only display Docsify page content, add the following to a Docsify page URL:

`?embedded=true`

Example standard Docsify page:  
https://hibbitts-design.github.io/demo-docsify-open-course-starter-kit/#/resources  

Example Docsify page displaying only page content (i.e., no sidebar is shown):  
https://hibbitts-design.github.io/demo-docsify-open-course-starter-kit/#/resources?embedded=true  

To optionally show a page Table of Contents (based on included Headers), use the following:

`?embedded=true&toc=true`

Example Docsify page displaying only page content:  
https://hibbitts-design.github.io/demo-docsify-open-course-starter-kit/#/resources?embedded=true  

Example Docsify page displaying only page content with a page Table of Contents included:  
https://hibbitts-design.github.io/demo-docsify-open-course-starter-kit/#/resources?embedded=true&toc=true  

Showing the schedule inside your LMS? `docs/lms-schedule.md` is a copy of the Schedule with links to your LMS's modules instead of this site's pages, so students stay in the LMS. Replace its links with your own modules' addresses, then embed it like any other page:  
https://hibbitts-design.github.io/demo-docsify-open-course-starter-kit/#/lms-schedule?embedded=true  

To optionally override the hiding of the navbar when displaying only page content, use the following:

`?embedded=true&navbar=true`

Example Docsify page displaying only page content:  
https://hibbitts-design.github.io/demo-docsify-open-course-starter-kit/#/resources?embedded=true  

Example Docsify page displaying only page content with the navbar still displayed:  
https://hibbitts-design.github.io/demo-docsify-open-course-starter-kit/#/resources?embedded=true&navbar=true  

To optionally hide the 'Edit this Page' link, use the following:

`?embedded=true&hidegitlink=true`

Example Docsify page displaying only page content:  
https://hibbitts-design.github.io/demo-docsify-open-course-starter-kit/#/resources?embedded=true  

Example Docsify page displaying only page content with the 'Edit this Page' link hidden:  
https://hibbitts-design.github.io/demo-docsify-open-course-starter-kit/#/resources?embedded=true&hidegitlink=true  

To optionally show the footer ('_footer.md' file), use the following:

`?embedded=true&footer=true`

Example Docsify page without footer:  
https://hibbitts-design.github.io/demo-docsify-open-course-starter-kit/#/resources?embedded=true  

Example Docsify page with footer shown:  
https://hibbitts-design.github.io/demo-docsify-open-course-starter-kit/#/resources?embedded=true&footer=true  

🖼 Presenting your Docsify Page Content as Standalone Webpages
---  

In addition to using URL parameters when embedding Docsify page content into other systems, it is possible to permanently display all pages as standalone, and to also always display a page Table of Contents.

**To Display all Pages as Standalone**
1. Open the `index.html` file for editing.
2. Locate the line `var standalone = false;` and change it to `var standalone = true;`.
3. Save the `index.html` file and reload site.

**To Display Page Table of Contents**
1. Open the `index.html` file for editing.
2. Locate the line `var ToC = false;` and change it to `var showToC = true;`.
3. Save the `index.html` file and reload site.

Please note a page must have a series of Headings (#, ##, ###) for the Table of Contents to be displayed correctly.

❛❜ Setting the Name of your Docsify Site 
---  

1. Open the `index.html` file for editing.
2. Locate the line `<title>Docsify Open Course Starter Kit</title>` and change the text between the title tags to be displayed as the site name on the Browser tab
3. Locate the line `name: 'Docsify Open Course Starter Kit',` and change the text between the quotes to be displayed as the site name at the top of the Docsify Sidebar
4. Save the `index.html` file and reload site.

🎨 Sidebar Icons
---

Sidebar icons are loaded from [Iconify](https://iconify.design/), so their color can be changed by editing the `color` value in each icon URL within `_sidebar.md` (e.g. `color=%23808080`, where `%23` is the `#` character).

Local copies of the default icons are also included in the `docs/assets/icons` folder as a backup, such as when Iconify is unavailable or the site needs to work offline. To use them, replace an icon URL with its local path, e.g. `assets/icons/calendar.svg`.

⚠️ Troubleshooting
---
_Site not displaying on GitHub Pages_  
The most likely cause of not seeing your Docsify site on GitHub Pages is that the 'docs' folder is not selected as the source folder. Go to **Settings** of your repository, tap the **Pages** tab (on the left-hand side), choose **main branch**, then **docs folder** and finally tap the **Save** button.  

🛠 Using an LMS to Host a Docsify Open Course Site
---

As Docsify Open Course Starter Kit does not require a web server, it can actually be hosted on many LMSs that support file libraries such as Canvas and Moodle.

For example, here is a [Docsify Open Course Site hosted within a Canvas course](https://canvas.sfu.ca/courses/3703/files/223590/download). Single Docsify Open Course site pages can also be embedded while hosted on the same system.

**Hosting a Docsify Open Course Site on your LMS**
1. Tap **Download** on your repository page
2. Upload to your LMS file storage area, and unzip the upload file
3. Based on your LMS, determine the external URL required to load the `index.html` file within the Docsify `Docs` folder. In Canvas, an example URL would look similar to `https://canvas.sfu.ca/courses/3703/files/223590/download`.

| :warning: | Once hosted within your LMS, changes made to the source GitHub repository are no longer automatically reflected on your hosted Docsify site. Any GitHub repository updates must be manually uploaded to the LMS file library area. |
|---|:--|

🧭 AI Use of Your Pages
---

Your pages' Markdown files are public at your site's address. To point AI tools to them, add an `llms.txt` file to the `docs` folder; to ask AI crawlers not to use your pages, add a `robots.txt` file there instead. Either takes effect once your site has its own domain, as AI tools look for them only at its top level. The [Docsify Site Starter](https://docsify-site-starter.hibbittsdesign.org/) can make either one when you start a new site.

📚 Docsify and Markdown Resources
---
**Docsify**  
[Docsify Documentation](https://docsify.js.org/#/?id=docsifyg)  
[Docsify Basics by MichaelCurrin](https://michaelcurrin.github.io/docsify-js-tutorial/#/?id=docsify-basics)  

**Markdown**  
[Markdown Here Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Here-Cheatsheet)  
[Markdown Guide](https://www.markdownguide.org/)  

Drafting with help from a generative AI tool? Markdown is the plain text these tools already use, so a draft drops straight in and stays easy to edit by hand. Ask it to reply in Markdown, then assess and modify as required before adding it to a page's `.md` file in the `docs` folder.

💡 Content Display Tips and Techniques
---
**Including Code Blocks**  
Using [Prismjs](https://prismjs.com/) code blocks with syntax highlighting is supported for the languages [included with Docsify](https://docsify.js.org/#/language-highlight?id=language-highlighting) and as well Bash, Go, Java, Kotlin, PHP, Python and Swift. To embed a code block use the Markdown standard of triple backticks and start the block with the name of the language, for example to embed a block of Javascript code with syntax highlight the following would be used:

<pre>
```javascript
function test() {
  console.log("Hello world!");
}
```
</pre>
Which would then appear as:
```javascript
function test() {
  console.log("Hello world!");
}
```

**Displaying Images in a Grid**  
3 or more images can be transformed into a responsive grid gallery by including them in lists. For example:
```markdown
- ![image1](path/to/image1.jpg)
- ![image2](path/to/image2.jpg)
- ![image3](path/to/image3.jpg)
```

**Continue Where You Left Off Link**  
To show returning students a **Continue where you left off** link on a course's home page, to the last Sidebar page they read (kept only in their own browser), uncomment the Keep My Place line in `docs/index.html`. It goes right above the This Week box (`announcement`) – without one, below the page's heading.

**Previous/Next Bar on Phones**  
To keep Previous/Next in a bar at the bottom of the screen on phones, as in a guide, add `class="sticky-pagination"` to the `<html>` tag in `docs/index.html`.

🧰 Useful Markdown CSS Classes
---

`accordion`

```html
<div class="accordion">

<details>
  <summary>Topic One</summary>
  
  Topic one details here.
  
</details>

<details>
  <summary>Topic Two</summary>
  
  Topic two details here.
  
</details>

</div>
```

`announcement`  
When the Docsify v5 theme is enabled, to style Blockquotes similarly to the default Docsify-This style.  

```html
<blockquote class="announcement">
  <h2>What’s Happening This Week</h2>
  <h3>How to explore and communicate possible design solutions?</h3>
  <h4>Important Reminders</h4>
  <ul>
    <li><a href="#">Journey Map</a> assignment <span class='badge'> Sun Jun 12th 11:59pm PDT</span></li>
    <li><a href="#">Course Reflection Log</a> assignment <span class='badge'> Wed Aug 3rd 11:59pm PDT</span></li>
  </ul>

  <h4>Required Reading</h4>
  <ul>
    <li>
      <a href="https://www.smashingmagazine.com/2014/10/the-skeptics-guide-to-low-fidelity-prototyping/">
        The Skeptic’s Guide To Low-Fidelity Prototyping
      </a>
    </li>
  </ul>

  <p>
    <a href="https://canvas.sfu.ca/courses/3703/quizzes/10787" class="button primary">
      Required Reading Quiz due Jun 4th
    </a>
  </p>
</blockquote>
```

`badge`  

```html
<span class='badge'> Sun Jun 12th 11:59pm PDT</span>
```

```html
<span class='badge' style='--badge-bg-color: #0164db;'> Sun Jun 12th 11:59pm PDT</span>
```

```html
<span class='badge' style='--badge-bg-color: #e7c500; --badge-text-color: #000;'> Sun Jun 12th 11:59pm PDT</span>
```

```html
<span class='badge'> [Mon May 16 2:30pm PT](https://www.timeanddate.com/worldclock/fixedtime.html?msg=CMPT-363+Mini-lectures+and+Activities&iso=20220516T1430&p1=256&ah=1&am=50)</span>  
```

`banner-image` (cropped to height of 250px on large screens, 125px on small screens)  

```markdown
![UX - User Experience](images/12650723674_d5c85af332_k.jpg ':class=banner-image')
```

`banner-tall-image` (cropped to height of 350px on large screens, 175px on small screens)  

```markdown
![UX - User Experience](images/12650723674_d5c85af332_k.jpg ':class=banner-tall-image')
```

`button`  

```markdown
[Required Reading Quiz due Jun 4th](https://canvas.sfu.ca/courses/3703/quizzes/10787 ':class=button')
```

`button-rounded`  

```markdown
[Required Reading Quiz due Jun 4th](https://canvas.sfu.ca/courses/3703/quizzes/10787 ':class=button-rounded')
```

`button-secondary`  

```markdown
[Required Reading Quiz due Jun 4th](https://canvas.sfu.ca/courses/3703/quizzes/10787 ':class=button-secondary')
```

`button-rounded-secondary`  

```markdown
[Required Reading Quiz due Jun 4th](https://canvas.sfu.ca/courses/3703/quizzes/10787 ':class=button-rounded-secondary')
```

`card`

```html
<div class="card">

  ## [Card Title](#)
  ![Card Image](images/example.jpg)
  Card content goes here.

</div>
```

`card-list`

```html
<div class="card-list">
 <div class="card">

 ## [Blog Post Title Link](#)
 ![Blog Post Image](images/mountain.jpg)

 Blog post preview text goes here with more details about the content.  

 Jan 1, 1970. 

 [Read More](# ":class=navpill")

 </div>
 <div class="card">

 ## [Another Blog Post](#)
 ![Blog Post Image](images/forest.jpg)

 Another blog post preview with different content.  

 Jan 1, 1970. 

 [Read More](# ":class=navpill")
    
 </div>
</div>
```

`card-list-guides` / `card-list-courses` / `card-list-sections` (three cards in a row, for a list of guides, a list of courses or a guide's sections; for just two cards, use `card-list`)

```html
<div class="card-list-guides">
 <div class="card">

 ![First Guide](images/example.jpg)

 ## [First Guide](#)

 A short guide to getting started.

 </div>
 <div class="card">

 ![Second Guide](images/example.jpg)

 ## [Second Guide](#)

 Another guide.

 </div>
 <div class="card">

 ![Third Guide](images/example.jpg)

 ## [Third Guide](#)

 One more guide.

 </div>
</div>
```

`card-list-rows` (one card per row, for cards without images, such as a guide's sections)

```html
<div class="card-list-rows">
 <div class="card">

 ## [First Section](#)

 A short description of this section.

 </div>
 <div class="card">

 ## [Second Section](#)

 </div>
</div>
```

`card-lines-2` / `card-lines-3` (add to any card list to trim each card's text to two or three lines)

```html
<div class="card-list card-lines-2">
 <div class="card">

 ![First Guide](images/example.jpg)

 ## [First Guide](#)

 A short guide to getting started.

 </div>
 <div class="card">

 ![Second Guide](images/example.jpg)

 ## [Second Guide](#)

 A longer description, trimmed to two lines so the cards stay a similar size.

 </div>
</div>
```

`card-rounded`

```html
<div class="card-rounded">

  ## [Card Title](#)
  ![Card Image](images/example.jpg)
  Card content goes here.

</div>
```

`embedly-card` (for linked article previews, embedded slides/videos, etc.)  

```markdown
<a class="embedly-card" data-card-theme="light" data-card-controls="0" data-card-align="left" href="https://blog.prototypr.io/defining-usability-e7bf42e8abd0">Defining usability</a>
```

`header-image-fade` (suggested width of 1200px to 2000px)  

```markdown
![Photo of Mountain](images/mountain.jpg ':class=header-image-fade')
```

`header-image-fade-full-width` (suggested size of 1200px to 2000px, and display of Table of Contents is not available)  

```markdown
![Photo of Mountain](images/mountain.jpg ':class=header-image-fade-full-width')
```

`header-image-full-width` (suggested size of 1200px to 2000px width and 400px to 600px height, and display of Table of Contents is not available)  

```markdown
![Photo of Mountain](images/mountain.jpg ':class=header-image-full-width')
```

`header-tall-image-full-width` (suggested size of 1200px to 2000px width and 400px to 600px height, and display of Table of Contents is not available)  

```markdown
![Photo of Mountain](images/mountain.jpg ':class=header-tall-image-full-width')
```

`header-image-full-width-headings-overlay` (Suggested size of 1200px to 2000px width and 400px to 600px height, and display of Table of Contents is not available)

```markdown
![Photo of Mountain](images/mountain.jpg ":class=header-image-full-width-headings-overlay")

# Page Title
```

`header-tall-image-full-width-headings-overlay` (Suggested size of 1200px to 2000px width and 400px to 600px height, and display of Table of Contents is not available)

```markdown
![Photo of Mountain](images/mountain.jpg ":class=header-tall-image-full-width-headings-overlay")

# Page Title
```

`image-75` (scale image to 75%)

```markdown
![Photo of Mountain](images/mountain.jpg ':class=image-75')
```

`image-50` (scale image to 50%)

```markdown
![Photo of Mountain](images/mountain.jpg ':class=image-50')
```

`image-25` (scale image to 25%)

```markdown
![Photo of Mountain](images/mountain.jpg ':class=image-25')
```

`image-75-border`

```markdown
![Photo of Mountain](images/mountain.jpg ':class=image-75-border')
```

`image-50-border`

```markdown
![Photo of Mountain](images/mountain.jpg ':class=image-50-border')
```

`image-25-border`

```markdown
![Photo of Mountain](images/mountain.jpg ':class=image-25-border')
```

`image-border`

```markdown
![Photo of Mountain](images/mountain.jpg ':class=image-border')
```

`image-border-rounded`

```markdown
![Photo of Mountain](images/mountain.jpg ':class=image-border-rounded')
```

`navpill`

```markdown
[GitHub](https://github.com/hibbitts-design/docsify-this ':class=navpill')
```

```html
<a class="navpill" href="https://github.com" target="_blank"><i class="fab fa-github fa-fw"></i>GitHub</a>
```

`responsive`

```html
<img src="https://raw.githubusercontent.com/hibbitts-design/publishing-with-docsify-this/main/images/docsify-this-web-page-builder.jpg" width="910" height="682" class="responsive image-border" alt="Docsify-This Web Page Builder">
```

`row` & `column`  

```html
<div class="row">
<div class="column">

Lorem ipsum dolor sit amet, consectetur adipiscing elit.

</div>
<div class="column">

Lorem ipsum dolor sit amet, consectetur adipiscing elit.

</div>
</div>
```

```html
<div class="row reverse-columns">
<div class="column">

Lorem ipsum dolor sit amet, consectetur adipiscing elit.

</div>
<div class="column">

Lorem ipsum dolor sit amet, consectetur adipiscing elit.

</div>
</div>
```

```html
<div class="row">
<div class="column">

Lorem ipsum dolor sit amet, consectetur adipiscing elit.

</div>
<div class="column-right">

Lorem ipsum dolor sit amet, consectetur adipiscing elit.

</div>
</div>
```

`video-container-4by3`  

```html
<div class="video-container-4by3"><div class="video-container-16by9"><iframe width="560" height="315" src="https://www.youtube.com/embed/lJIrF4YjHfQ"></iframe></div>
```

`video-container-16by9`  
Automatically added to all iFrames with the source domains 'youtube.com' or 'docs.google.com'.  
```html
<div class="video-container-16by9"><iframe width="560" height="315" src="https://www.youtube.com/embed/lJIrF4YjHfQ"></iframe></div>
```

🎨 Visual Customization
---

A Docsify Open Course Starter Kit site can be visually customized using CSS within the `custom.css` file located in the folder `docs/assets/css`. Using this file new Markdown CSS classes can be defined.

CSS:  
```css
.markdown-section .mybutton, .markdown-section .mybutton:hover {
  cursor: pointer;
  color: #CC0000;
  height: auto;
  display: inline-block;
  border: 2px solid #CC0000;
  border-radius: 4rem;
  margin: 2px 0px 2px 0px;
  padding: 8px 18px 8px 18px;
  line-height: 1.2rem;
  background-color: white;
  font-family: -apple-system, "Segoe UI", "Helvetica Neue", sans-serif;
  font-weight: bold;
  text-decoration: none;
}
```

Markdown:  
```markdown
[Required Reading Quiz due Jun 4th](https://canvas.sfu.ca/courses/3703/quizzes/10787 ':class=mybutton')
```

Docsify theme settings can also be configured, as seen in the examples provided in the default `custom.css` file.

CSS:  
```css
:root {
    --link-color: #0F6CBF!important;
}
*/
```

It is also possible for dual CSS styling to be configured, with CSS applied to when viewing the site (with overriding custom CSS included in a `STYLE` tag in the `_sidebar.md` file) and then other CSS settings within the `custom.css` file applied to when viewing standalone pages (i.e. `?embedded=true`)

CSS in Sidebar file (`_sidebar.md`):  
```css
<style>
  :root {
    --link-color: #CC0633;
    --link-text-decoration: none;
    --link-text-decoration--hover: underline;
  }
</style>
```

🌐 Using MAMP to View Docsify Sites Locally
---

An alternative to installing Docsify locally (as described following this section) is to use MAMP to view your Docsify sites locally on your own computer.

1. Download [MAMP](https://www.mamp.info/)
2. Move your local Docsify site to the **htdocs** folder of MAMP
3. Turn MAMP on, tap **WebStart** and then tap **My Website**
4. Tap on the folder containing your local Docsify site and then tap on the **docs** folder

📼 Video Walkthrough of Local Docsify Install/Config
---
[![Generating Documentation Sites with GitHub and Docsify - Alysson Alvaran](https://raw.githubusercontent.com/paulhibbitts/github-repo-images/master/youtube.png)](https://www.youtube.com/watch?v=TV88lp7egMw)  
_Video 1. Generating Documentation Sites with GitHub and Docsify - Alysson Alvaran_

🙇‍Credits and Special Thanks
---
All past and current Docsify.js.org maintainers and contributors.
