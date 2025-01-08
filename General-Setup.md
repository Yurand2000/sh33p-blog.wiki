### General info

The current version of the application provides a simple interface through files to configure your application.
The blog's data files are those located at `flask/data` and `file-server/static`, by just editing and/or creating and deleting files in these folders, your applications is completely customizable.

While pages are generated automatically by using the content provided in `flask/data`, the files in `file-server/static` are instead served as _static_ files (who would've guessed), at the same relative path starting from `file-server/` (As an example, the file `file-server/static/sheeps.jpg` is served by your blog at `example.sh33p-blog.com/static/sheeps.jpg`)

### General configuration

Take a look at the file `flask/data/config.json`, it configures the general appeareance of your blog.
The fields are self explanatory:
- `blog-name`
- `blog-icon`, usually a path into `/static`
- `blog-icon-alt`, the alt name shown into the page if the image cannot be retrieved
- `footer-text`
- `about-page`, the name of the blog article which will be linked to the about page.