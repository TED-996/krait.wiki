# Routes

Routes are stored in JSON format in `.config/routes.json`. This is a JSON array, where each entry is a route. Krait goes through each entry in order and once one matches (see below), its target becomes the source file (from which Krait will build a response).

## First, an example:

```json
[
	{
		"verb": "GET",
		"url": "/index.html",
		"target": "index.py"
	},
	{
		"verb": "POST",
		"regex": "/message_to/.*",
		"target": "message_handler"
	},
	{
		"verb": "POST",
		"url": "/insert_user"
	},
	{
		"verb": "POST",
		"regex": "/(insert|add|create)_message",
		"target": "post_message"
	},
	{
		"verb": "GET"
	},
	{}
]
```

## Before a more detailed view, **a note on file extensions**:  
Krait can perform some modification to these target filenames (after routing, not before). This modifications are:
1. directory path to `index`: In HTTP servers, directories usually have a default page associated with them. This is especially useful with the main page (when no URL is present). The following transformations still apply, to add a file extension to the filename.
2. no extension > `.html`, `.htm`, `.pyml`, `.py` (only if these exist; in no meaningful order, so don't try to overlap these) - these can convert an URL without a filename to whatever type of source file you might have (HTML source, PYML source, or Python scripts)
3. `.html` > `.htm` and vice-versa, if one doesn't exist, but the other one does - since these extensions are equivalent, don't return a 404 just because the URL is very slightly different.  

The end result if that you should (usually) **not** specify an extension for your route targets, since Krait adds that for you (for `.htm`/`.html`, `.pyml` and `.py` files).

## Let's take all the routes in order

1. `{ "verb": "GET", "url": "/index.html", "target": "index.py" }`: this matches only the URL `/index.html` on a GET request, and nothing else. When it matches, the filename `index.py` (relative to the site root) will be used. This is useful, for example, if you want your pages to appear as `.html` to the users, even though you're building it from a Python script (using, for example, MVC)
2.  `{ "verb": "POST", "regex": "/message_to/.*", target": "message_handler" }`: very similar to the first one, but on POST, and uses a regex to match any URL under `/message_to`. As the target, use a separate `message_handler` file (with whatever extension you'd like)
3. `{ "verb": "POST", "url": "/insert_user" }`: A simpler version of a route. This will match only the url `/insert_user` on POST, but, since the target is missing, the destination will be `/insert_user` too. This is used very often, since POST requests 404 by default, even if the file exists - after all, these pages are designed with GET in mind.
4. `{ "verb": "POST", "regex": "/(insert|add|create)_message", target": "post_message" }`: a more complicated version of the regex one, this will match any of `insert_message`, `add_message` and `create_message`.
5. `{ "verb": "GET" }`: This is a **default** route. This matches all the URLs on GET - you want that, otherwise you'd have to specify every single page in your site in a route.
6. `{}`: a much simpler version of the default route above. This works because if the HTTP verb is not specified, it is assumed to be `GET`.

## Route specification

Each route is a JSON object with the following (optional) fields:

* `verb`: the HTTP verb on which to match the route. Optional, the default is `GET`. Valid values are `GET`, `POST`, `PUT`, `DELETE`, etc. and the wildcard `ANY` which matches, obviously, any verb.
* `url`: a string to match the route's URL. The URL has to be exactly equal to match. Optional, the default is an empty string. **Must have a leading slash**, as is the convention for HTTP URLs.
* `regex`: a regex to match the route's URL. Optional, the default is an empty string. Take note that URLs have a leading slash.
* `target`: the name of a file, relative to the site root, to be used be sent (or executed). This can be a directory, in which case `/index` is appended. Also, the extension can be missing, in which case `.html`, `.htm`, `.pyml` and `.py` are tried.  Optional, the default is the URL (without a leading slash). This **should not** have a leading slash, since it is a relative path.

If both `url` and `regex` are missing (or default), the route matches any request (as long as the verb matches).