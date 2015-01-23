The [Symphony Documentation](http://docs.getsymphony.com) site is written in Markdown, hosted on GitHub pages and transformed into HTML by Jekyll:

- Markdown transforms plain text into HTML. It makes \*\*this\*\* become `<strong>this</strong>`. The specific type of Markdown used is [Kramdown](http://kramdown.gettalong.org/quickref.html).
- [Jekyll](http://jekyllrb.com) is a simple but powerful tool – it turns simple Markdown files into fully-fledged static websites based on templates.
- GitHub Pages makes it easy for webpages stored on GitHub to be served as websites. GitHub Pages supports Jekyll, so whenever a Markdown file is updated in the repository, the change is reflected on the documentation site immediately.

## Creating or editing pages
*Very basic git/GitHub experience is assumed.*
- Begin by forking the repository.
- If the page already exists, locate the file, then edit it. If you're adding a new page, create it in the relevant folder of the repository (beneath /docs/), being sure to use the extension `.md`. Filenames should contain hyphens not underscores and be similar to your page headline without being excessively long.
- Each page must include [Jekyll front matter](http://jekyllrb.com/docs/frontmatter/), which provides Jekyll with some essential information about your page. Your front matter should look like this:
<pre>
---
id: a-symphony-workflow
title: A Symphony Workflow
layout: docs
---
</pre>
- If you're adding a new page, or edit the id of an existing page, you'll need to update the site navigation accordingly. The site navigation file is located at `_data/nav_docs.yml`, and looks like this:
<pre>
\- id: parent-page
&nbsp;&nbsp;title: Parent Page
&nbsp;&nbsp;items:
&nbsp;&nbsp;\- id: child-page
&nbsp;&nbsp;&nbsp;&nbsp;title: Child Page
</pre>
Note that child pages are indented below their parent.
- When you've finished creating/updating your page. Submit a pull request so that your submission can be reviewed and merged.