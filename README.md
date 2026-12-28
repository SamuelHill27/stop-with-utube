# Stop With UTube

A small web page that sits between you and YouTube. It asks "Could you be doing something better with this time?" and shows five short, editable reminders of what you could do instead. The YouTube logo links through if you still want to go.

Built in 2023 with plain HTML, CSS and JavaScript, plus PHP and MySQL to store the reminders.

## How it works

- `index.html` and `style.css` make up the page.
- `script.js` loads the five reminders when the page opens and saves each one as you type.
- `update.php` reads and writes the reminders in the database, using prepared statements.

## Running it

You need a web server with PHP and a MySQL database of your own.

1. Create a table called `motivationsAl` with an integer `id` column and a `text` column.
2. Add five rows with the ids 1 to 5, each with some starting text.
3. Connect the page to your own database.
4. Open the page through the web server and set it as your YouTube bookmark.

## Status

A small personal project that is no longer maintained.
