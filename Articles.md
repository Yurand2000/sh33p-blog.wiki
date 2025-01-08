### Articles list

Take a look at the file `flask/data/articles.json`, this file lists all the articles that the blog must process, along with a variety of metadata. The file itself is a map _article-name_ -> _article-data_. The article-name is a unique identifier used to identify the article page (in fact the article _my-first-article_ will be available at `example.sh33p-blog.com/articles/my-first-article`). This is also used to identify the about page in the `flask/data/config.json` configuration file.

### Article data

Each article data object is composed by several fields:

- `title`, the title of the article
- `subtitle`, the subtitle of the article
- `date`, either in format `"YYYY-MM-DD"` or `null`
- `authors`, the possibly empty list of authors of the article. Just put the authors' ids.
- `content`, the file containing the content of the article. This requires a relative path starting from `flask/`.
- `content-type` _[optional]_, either `markdown` or `html`, defaults to `html`.
- `hidden` _[optional]_, a boolean field. If hidden is true, this article will not be shown in the main page. It will still be reachable by direct link.

Whenever you create a new article, just add a new entry in the `articles.json` file, and a new file in `flask/data/articles/` linked to the `content` field. This will be automatically loaded by the application.

### Html vs Markdown

The content is by default included as html, so that you can craft your blog pages independently of the whole infrastructure. A markdown processor is also included (using `content-type = "markdown"`), so that markdown files are converted to html by the server automagically.
Take a look at `flask/data/articles/example_md.md`.