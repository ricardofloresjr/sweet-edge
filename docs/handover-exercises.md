# Handover exercises: editing the SWEET EDGE website

These two exercises cover the tasks you will do most often:

1. Adding or correcting an entry on the **Publications** page.
2. Writing a **news post or event** in the website editor.

You only need your GitHub account and a web browser. You do not need a Netlify
account or any software on your computer.

**How publishing works:** the website is built from the `main` branch of the GitHub
repository `ricardofloresjr/sweet-edge`. When something changes on `main`, the site
rebuilds by itself and the change appears online a few minutes later. Everything
in these exercises is therefore set up to go through a review step before it
reaches `main`.

> **The repository is public.** Anything you save on GitHub, including drafts and
> unpublished branches, can be seen by anyone. Do not save confidential material.

---

## Exercise 1: Add a publication to the Publications page

**Goal:** add one new journal article to the list, and send it for review.

**Time:** about 20 minutes.

### Background

The Publications page is a single file: `results/publications.html`. Each
publication is one block of HTML that looks like this:

```html
<div class="pub-item" data-pub-item data-type="journal" data-year="2026">
  <span class="pub-year">2026</span>
  <div class="pub-body">
    <h4>Title of the article</h4>
    <p>First Author, Second Author &middot; <em>Journal Name, 06.08.2026</em></p>
    <a href="https://doi.org/10.xxxx/xxxxx" target="_blank" rel="noopener">View publication &rarr;</a>
  </div>
</div>
```

The parts you change:

| Part | What to write |
|---|---|
| `data-type="..."` | One of: `journal`, `conference`, `deliverable`, `thesis`, `other`. This drives the **Type** filter. |
| `data-year="..."` and `<span class="pub-year">` | The publication year. Write the same year in both places. |
| `<h4>...</h4>` | The title. |
| `<p>...</p>` | Authors, then `&middot;`, then the journal and date in `<em>...</em>`. Deliverables, theses and "other" entries usually put the full citation in the `<h4>` and have no `<p>` line. Copy an existing entry of the same type. |
| `href="..."` | The DOI link (`https://doi.org/...`) or the PDF link. Leave out the whole `<a ...>` line if there is no link. |

**Where entries go:** the list runs in this order: journal articles and conference
papers (mixed, newest first), then deliverables, then theses, then other
publications. Within each group, the newest is at the top. Put a new entry above
the first entry of its group that is older than it.

**Special characters:** write `&amp;` instead of `&` in titles, for example
`Energy &amp; Buildings`. Other accented letters (é, ü, ç) can be typed normally.

### Steps

1. Go to the repository on GitHub and open the file **results/publications.html**.
2. Click the **pencil icon** (Edit this file) at the top right of the file.
3. Use **Ctrl+F** (Windows) or **Cmd+F** (Mac) to find the right place. For a 2026
   journal article, the first entry in the file is already at the right place.
4. Copy an existing entry of the same type, from its `<div class="pub-item"` line
   down to its closing `</div>` two lines below `</a>`. Paste it as a new block
   in the right position.
5. Change the type, year (twice), title, authors, journal, date and link.
   Check that every `<div` you copied still has its matching `</div>`.
6. Click **Commit changes...**.
7. In the dialog:
   - Commit message: for example, `Add Smith et al. 2026 to publications`.
   - Choose **Create a new branch for this commit and start a pull request**.
     Do **not** choose "Commit directly to the main branch".
   - Click **Propose changes**, then **Create pull request**.
8. Ricardo reviews the pull request and merges it. The page updates a few minutes
   after the merge.

**Practice version for the handover session:** use a made-up title such as
`TEST – do not publish` and follow every step up to step 7. Ricardo will then
close the pull request without merging it, so nothing changes on the live site.

### Other edits to the same file

- **Correct a typo or a link:** find the entry, change the text, and commit it to
  a new branch with a pull request, as in steps 6 and 7.
- **Remove an entry:** delete its whole block, from `<div class="pub-item"` to the
  matching closing `</div>`.
- **First publication of a new year:** also add the year to the **Year** filter
  near the top of the file, newest first:

  ```html
  <option value="2027">2027</option>
  ```

### Check yourself

- [ ] The new entry is in the right group and in date order.
- [ ] `data-type` is one of the five allowed values.
- [ ] The year is the same in `data-year` and in `<span class="pub-year">`.
- [ ] The link opens the right publication.
- [ ] You opened a pull request and did not commit to `main`.

---

## Exercise 2: Write a news post in the website editor

**Goal:** create a news post with an image, preview it, and save it as a draft
without publishing it.

**Time:** about 20 minutes.

### Background

News posts and events are written in the website editor at
**https://sweet-edge.ch/admin/**. You sign in with your GitHub account.
The editor stores each post as a file in the repository, so you never have to
touch any code.

Every post moves through three columns on the editor's **Workflow** page:

| Column | Meaning |
|---|---|
| **Drafts** | Work in progress. Not on the website. |
| **In Review** | Finished and waiting to be checked. Not on the website. |
| **Ready** | Approved and waiting to go live. Not on the website until **Publish** is clicked. |

**Agreed rule:** you move your posts up to **Ready**. Ricardo clicks **Publish**.

### Steps

1. Go to **https://sweet-edge.ch/admin/** and click **Login with GitHub**.
   Approve access if GitHub asks. If the login fails, tell Ricardo; do not
   try other workarounds.
2. Click **News & Events**, then **New Post**.
3. Fill in the English version:
   - **Title:** `TEST – handover exercise`
   - **Type:** News
   - **Hide from website:** leave off
   - **Publication date:** today
   - **Card summary:** one or two sentences. This text appears on the homepage
     and the News & Events page.
   - **Cover image:** upload any landscape photo. Then fill in **Image
     description** (what the picture shows, for blind readers) and **Image
     credit** (the photographer or source).
   - **Article:** write two short paragraphs. Use the toolbar to add one heading,
     one **bold** word and one link.
4. Use the **Writing in EN** control at the top of the editor to switch to
   **DE**, then **FR**. Fill in
   the title, summary and article in each language. If you skip a language,
   the website shows the English text with a notice, which is acceptable.
   Do not leave a translation half done.
5. Click **Save**. The post is now a draft.
6. Look at the preview panel on the right of the editor and check the text and
   image.
7. Go back to the **Workflow** page. Find your post in **Drafts** and drag it to
   **In Review**.
8. **For this exercise, stop here.** Open the post again and choose **Delete
   unpublished entry** to remove it. Ricardo will check that it is gone.

### For a real post

Follow steps 1 to 7, then drag the post to **Ready** and tell Ricardo. After he
clicks **Publish**, the post appears on the website a few minutes later.

**For an event:** choose **Type: Event** and fill in **Event start date** (and
**Event last date**, time, location and registration link if there are any).
You can leave the publication date empty.

**News dated in the future:** a post with a future publication date stays hidden
until the site is rebuilt on or after that date.

**Hide from website:** this switch takes an already published post off the
website. Do not use it for drafts; drafts are never shown.

**Do not change the title of a published post** without asking Ricardo. The post's
web address comes from its title, and links to it would break.

### Check yourself

- [ ] You can sign in at `/admin/` with your GitHub account.
- [ ] Your post has a title, type, date, summary, cover image with description
      and credit, and article text.
- [ ] You saved it as a draft and checked the preview.
- [ ] You moved it to **In Review** and know that only **Ready** + **Publish**
      makes it public.
- [ ] You deleted the test post.

---

## When something goes wrong

- **The page looks broken after a publications edit:** a `<div>` or `</div>` is
  probably missing or extra. Compare your block with the one above it.
- **The change is not on the website:** wait five minutes and reload the page.
  If it is still missing, tell Ricardo; the site build may have failed.
- **The editor will not save or log in:** tell Ricardo. Do not edit
  `content/posts/` files directly on GitHub unless he asks you to.

Further detail for the site owner is in [publishing.md](publishing.md).
