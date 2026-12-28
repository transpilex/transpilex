<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo.svg" alt="TranspileX" width="360">
  </picture>
</h1>

Transpilex is a command-line tool that converts a static HTML template into a working project for the web framework of your choice.

Point it at an HTML template built with Bootstrap or Tailwind and it will:

- scaffold a new project from a framework-specific starter
- turn your pages into the framework's views (Blade, Jinja, Razor, ERB, Twig, Thymeleaf, EJS and others)
- rewrite HTML includes, variables, page links and asset paths in the framework's own syntax
- generate routes or controllers where the framework needs them
- copy your assets and merge your `package.json` dependencies

<p align="center">
  <a href="assets/demo-small.mp4">
    <img src="assets/demo-preview.png" alt="Watch the TranspileX demo video" width="800">
  </a>
  <br>
  <em>Watch the demo (1:51): one Bootstrap template converted to all 16 frameworks</em>
</p>

## Contents

- [Supported frameworks](#supported-frameworks)
- [Requirements](#requirements)
- [Installation](#installation)
- [Quick start](#quick-start)
- [Preparing your HTML template](#preparing-your-html-template)
- [Usage](#usage)
- [Output](#output)
- [Running the generated project](#running-the-generated-project)
- [Troubleshooting](#troubleshooting)
- [Development](#development)
- [License](#license)

## Supported frameworks

| Framework | `--framework` value | Views | Gulp | Vite | Optional auth |
|---|---|---|:---:|:---:|:---:|
| PHP | `php` | `.php` | ✅ | ✅ | – |
| Laravel | `laravel` | `.blade.php` | – | ✅ | ✅ |
| Django | `django` | `.html` | ✅ | ✅ | ✅ |
| Flask | `flask` | `.html` | ✅ | – | ✅ |
| FastAPI | `fastapi` | `.html` | ✅ | – | – |
| AIOHTTP | `aiohttp` | `.html` | ✅ | – | – |
| ASP.NET Core (Razor Pages) | `core` | `.cshtml` | ✅ | ✅ | – |
| ASP.NET Core MVC | `mvc` | `.cshtml` | ✅ | ✅ | – |
| Blazor | `blazor` | `.razor` | ✅ | – | – |
| Ruby on Rails | `ror` | `.html.erb` | ✅ | ✅ | ✅ |
| Node (Express + EJS) | `node` | `.ejs` | ✅ | – | – |
| Spring Boot | `spring` | `.html` (Thymeleaf) | ✅ | ✅ | – |
| Symfony | `symfony` | `.html.twig` | ✅ | – | – |
| CakePHP | `cakephp` | `.php` | ✅ | – | – |
| CodeIgniter | `codeigniter` | `.php` | ✅ | – | – |
| Yii | `yii` | `.php` | ✅ | – | – |

Combinations not marked ✅ are not supported, and the CLI rejects them.

## Requirements

To run Transpilex:

- Python 3.10 or newer
- Git
- Internet access, because project starters are downloaded from [github.com/transpilex](https://github.com/transpilex)

To run a generated project, you also need Node.js and the toolchain of the target framework, such as PHP and Composer, the .NET SDK, Ruby or a JDK.

## Installation

Install from [PyPI](https://pypi.org/project/transpilex/):

```bash
pip install transpilex
```

Transpilex pins exact versions of its dependencies, so an isolated install with [pipx](https://pipx.pypa.io/) avoids conflicts with your other packages:

```bash
pipx install transpilex
```

Check that it works. Note that the command is `transpile`, not `transpilex`:

```bash
transpile --help
```

To upgrade, run `pip install --upgrade transpilex` or `pipx upgrade transpilex`.

## Quick start

With your template in `./html`, convert it to a Flask project:

```bash
transpile -n demo -f flask -u bootstrap -p gulp -s ./html -d .
```

The new project is created in `./flask/demo`.

## Preparing your HTML template

### Folder structure

Transpilex expects this layout by default:

```text
html/
├── package.json          # optional: dependencies are merged into the new project
├── plugins.config.js     # optional: third-party plugin list used by Gulp
├── package-lock.json     # optional: yarn.lock and bun.lock are also copied
└── src/
    ├── index.html
    ├── apps-blog-list.html
    ├── partials/
    │   ├── title-meta.html
    │   └── footer.html
    └── assets/
        ├── css/ or scss/
        ├── js/
        └── images/
```

Interactive mode lets you choose different locations for pages, assets and partials. Command-line mode always uses `src`, `src/assets` and `src/partials` inside the source folder.

### Includes and variables

Two include syntaxes are recognised:

| | gulp-file-include style | Handlebars style |
|---|---|---|
| Include | `@@include('./partials/footer.html')` | `{{> footer}}` |
| Include with parameters | `@@include('./partials/title-meta.html', {"title": "Dashboard"})` | `{{> title-meta title="Dashboard"}}` |
| Variable inside a partial | `@@title` | `{{title}}` |

For example, this line:

```html
@@include('./partials/title-meta.html', {"title": "Dashboard"})
```

becomes this in a PHP project:

```php
<?php $title = "Dashboard"; include('./partials/title-meta.php'); ?>
```

In several frameworks, the `title` passed to a partial named `title-meta` or `app-meta-title` is also used as the page title in the generated layout.

### Page names

For Laravel, ASP.NET Core, MVC, Blazor, Rails and Spring Boot, hyphenated file names are split into folders based on a list of known keywords such as `apps`, `auth`, `ecommerce` and `charts`. For example, `apps-blog-list.html` becomes `apps/blog/list`, with casing adjusted to suit the framework.

The keywords are defined in `FOLDERS` and `NO_NESTING_FOLDERS` in [`transpilex/config/base.py`](https://github.com/transpilex/transpilex/blob/main/transpilex/config/base.py).

## Usage

### Interactive mode

Run the command without arguments and answer the prompts:

```bash
transpile
```

| Prompt | Default |
|---|---|
| Project name | – |
| Framework | – |
| UI library | Bootstrap |
| Frontend pipeline (skipped if the framework supports only one) | Gulp |
| Source folder | `./html` |
| Source pages folder | `./html/src` |
| Source assets folder | `./html/src/assets` |
| Source partials folder (leave blank if you have none) | `./html/src/partials` |
| Destination folder | `./` |
| Include default authentication | No |
| Show advanced options | No |

Advanced options let you:

- **assets**: merge several asset folders into one destination
- **gulpfile**: change the plugins folder name (default `plugins`) in the `gulpfile.js` that Transpilex generates

### Command-line mode

Passing any option switches to non-interactive mode, where **all six options are required**:

| Option | Description |
|---|---|
| `-n`, `--project-name` | Project name, using lowercase letters only |
| `-f`, `--framework` | A value from the [framework table](#supported-frameworks) |
| `-u`, `--ui-library` | `bootstrap` or `tailwind` |
| `-p`, `--frontend-pipeline` | `gulp` or `vite` |
| `-s`, `--src-path` | Source folder, which must contain `src/` |
| `-d`, `--dest-path` | Folder in which to create the project |

Examples:

```bash
# Laravel, Tailwind, Vite
transpile -n shop -f laravel -u tailwind -p vite -s ./html -d ./output

# Django, Bootstrap, Gulp
transpile -n shop -f django -u bootstrap -p gulp -s ./html -d ./output
```

Authentication, custom source paths and advanced options are available only in interactive mode.

## Output

Projects are created at `<destination>/<framework>/<project-name>`. Vite projects use `<framework>-vite` instead:

```text
output/
├── django/shop
├── laravel-vite/shop
└── core/Shop          # core, mvc and blazor capitalise the project name
```

Your source template is never modified. Transpilex also won't overwrite an existing project, so remove or rename the old one before converting again.

<details>
<summary>Where views and assets are placed</summary>

Paths are relative to the generated project.

| Framework | Pages | Partials | Assets |
|---|---|---|---|
| PHP (Gulp) | `src` | `src/partials` | `src/assets` |
| PHP (Vite) | `pages` | `partials` | `src` |
| Laravel | `resources/views` | `resources/views/shared/partials` | `resources` |
| Django | `<name>/templates/pages` | `<name>/templates/partials` | `<name>/static` |
| Flask, FastAPI | `apps/templates/pages` | `apps/templates/partials` | `apps/static` |
| AIOHTTP | `app/templates` | `app/templates/partials` | `app/static` |
| ASP.NET Core | `Pages` | `Pages/Shared/Partials` | `wwwroot` (Vite: `Assets`) |
| MVC | `Views` | `Views/Shared/Partials` | `wwwroot` (Vite: `Assets`) |
| Blazor | `Components/Pages` | `Components/Layout/Partials` | `wwwroot` |
| Rails | `app/views` | `app/views/layouts/partials` | `public` (Vite: `frontend`) |
| Node | `views` | `views/partials` | `public` |
| Spring Boot | `src/main/resources/templates` | `src/main/resources/templates/shared/partials` | `src/main/resources/static` |
| Symfony | `templates` | `templates/partials` | `public` |
| CakePHP | `templates/Pages` | `templates/element` | `webroot` |
| CodeIgniter | `app/Views` | `app/Views/partials` | `public` |
| Yii | `src/Web/Pages/templates` | `src/Web/Pages/templates/partials` | `public` |

With some Vite projects, static folders such as `images`, `media` and `data` go into the project's public folder instead.

</details>

## Running the generated project

Transpilex creates the project but does not install its dependencies. From the project folder, install and build the frontend:

```bash
npm install
npm run dev      # build and watch
npm run build    # production build
```

Then start the backend in a second terminal. Typical commands are:

| Framework | Commands |
|---|---|
| Laravel | `composer install`, `cp .env.example .env`, `php artisan key:generate`, `php artisan migrate`, `php artisan serve` |
| FastAPI | `uv sync`, `uv run uvicorn apps.main:app --reload` |
| AIOHTTP | `uv sync`, `uv run python run.py` |
| Flask | `pip install -r requirements.txt`, `flask --app run.py run` |
| Django | `uv sync`, `uv run python manage.py migrate`, `uv run python manage.py runserver` |
| ASP.NET Core, MVC, Blazor | `dotnet run` |
| Rails | `bundle install`, `bin/rails db:prepare`, `bin/rails server` |
| Spring Boot | `./mvnw spring-boot:run` |
| CakePHP | `composer install`, `bin/cake server` |
| CodeIgniter | `composer install`, `php spark serve` |
| Symfony | `composer install`, `symfony server:start` |
| Yii | `composer install`, `./yii serve` |
| PHP (Gulp) | `php -S localhost:8000 -t src` |
| PHP (Vite) | `npm run composer install` before `npm run dev`; no separate backend command |
| Node | None: `npm run dev` also starts the server |

Some starters need extra setup, such as a database or environment variables. If the generated project has its own `README.md`, check it for details.

## Troubleshooting

**`Pipeline '...' is not supported for '...'`**
Not every framework supports both pipelines. Pick a combination marked ✅ in the [framework table](#supported-frameworks).

**`Unknown framework '...'`**
Use one of the values listed in the message, for example `ror` rather than `rails`.

**`<Framework> project creation failed`**
The starter could not be downloaded or generated. Check that Git is installed and that you can reach GitHub.

**`Project already exists at: ...`**
Remove or rename the existing project, or choose another name or destination.

**`Source not found and was skipped: ...`**
This is usually harmless. It means an optional file, such as `yarn.lock`, isn't in your template.

## Development

```bash
git clone https://github.com/transpilex/transpilex.git
cd transpilex
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -e .
transpile --help
```

### Project structure

```text
transpilex/
├── main.py          # entry point: parses arguments and selects a converter
├── cli/prompts.py   # interactive prompts and command-line configuration
├── config/          # framework settings, defaults and package metadata
├── frameworks/      # one converter per framework
├── patterns/        # regular expressions for includes and variables
├── templates/       # files copied into generated projects
└── utils/           # shared helpers for assets, links, package.json and more
```

### Adding a framework

1. Add its name, starter repository, file extension, paths and variable syntax to `config/base.py`.
2. Create a converter in `frameworks/`.
3. If it supports only one pipeline, add it to `VITE_ONLY` or `GULP_ONLY` in `config/base.py`.
4. Map the framework to its settings in **both** `ask_project_config` and `process_cli_config` in `cli/prompts.py`.
5. Register the converter in `main.py`.

### Reporting issues

Open an issue on [GitHub](https://github.com/transpilex/transpilex/issues) with the command you ran, its output and, if possible, a small HTML sample that reproduces the problem.

## License

[MIT](https://github.com/transpilex/transpilex/blob/main/LICENSE)
