## Posting

The `post.rb` script can be used for any format -> any backend and HTML generation.  To view all the available options for the script, run:

```bash
post -h
```

Make sure you run `post` at the root of the collection directory (i.e. `/var/local/www/collections/stories_humanity`), not from any of its subfolders (i.e. `/var/local/www/collections/stories_humanity/source/tei`), otherwise it will not be able to locate the proper files.


### Basic Example

Generally, the script is expecting a collection (the directory name) to be passed in, with options following if desired:

```bash
post [options]
```

The above does the following:

- transforms the source files for Elasticsearch
- posts resulting transformations to Elasticsearch
- assumes an environment of "development" since no environment specified

It may be necessary to add `bundle exec` if you get an error like "can't find gem datura (>= 0.a) with executable post". See [Troubleshooting](#troubleshooting) below.

```bash
bundle exec post [options]
```

### Options

```bash
-h, --help
```

Displays usage and list of options

```bash
-c, --csv-rows [input]
```

Transforms / posts only csv lines whose identifier (id/identifier column) matches a specific regular expression.

Examples: `post -c cat_001 (exact), cat_ (prefix), 'cat_00[1-3]' (range), 'cat_\d' (use digit character)`

```bash
-e, --environment [input]
```

*Default setting: "development"*

Specifies the environment's settings that should be used.  Typically the environments are "development" and "production" but environments of nearly any name can be added to a collection to override default settings.

```bash
-f, --format [input]
```

*Default setting: all formats*

Format options include:

- csv
- html
- tei
- vra
- webs

If you do not select any, all the formats found will be executed.

```bash
-j, --json-output
```

*Default setting: false*

Omeka specific, this writes Omeka S item payloads to `output/<environment>/omeka/` instead of posting to the API. This is useful for debugging and inspection purposes.

```bash
-m, --no-media
```

Omeka specific, this will skip the step of deleting and regenerating media if both HTML and cover image are present in Omeka S. 


```bash
-n, --no-commit
```

*Default setting: commit*

Solr specific, this will post documents but will not "commit" them to the index.

```bash
-o, --output
```

*Default setting: false*

Outputs transformed files to a collection's `output/[environment]/[type]`. This is useful for debugging and inspection purposes.

```bash
-p, --proceed [input]
```

Proceed with posting from (and including) the file matching this regex. Files are sorted alphabetically before the proceed point is located. The regex must match exactly one file or the script will exit with an error. Can be combined with `-r` to proceed within a filtered set.

Example: `post -p let0050` (post all files from `let0050` onward)

Example: `post -r let -p let0050` (post all `let` files from `let0050` onward)

**Checkpoint file**: After each batch of files is posted (not in `--transform-only` mode), Datura writes the last posted filename to `logs/proceed_{environment}` in your collection directory. 

**Interactive resume**: When `-p` is given with no value (`post -p`), Datura reads the checkpoint file and prompts:

```
Continue from <filename>? (y/n):
```

Enter `y` to resume posting from that file, or `n` to exit. If no checkpoint file exists yet, the script exits with an error directing you to run `post` at least once first.

```bash
-r, --regex [input]
```

Transforms / posts only files matching a specific regular expression.  DO NOT include the file extension.

Example: `post -r let0001`

```bash
-s, --skip
```

Omeka specific, this skips the JSON or HTML generation step and only posts to Omeka S (it can be used with both `post_omeka` and `post_omeka_html`). Note however in the case of `post_omeka` that it should only be used with a filtered subset of files (otherwise nothing will be posted, because JSON files are deleted as part of unfiltered posts).

```bash
-t, --transform-only
```

*Default setting: false*

Transform the documents but do not post them to Solr or Elasticsearch.  This is often useful in combination with the `-o` flag for output.

```bash
-u, --update [YYYY-MM-DDTHH:MM]
```

Post only the documents that have been updated since a given time.  Follow the format above, hours and minutes optional.

```bash
-v, --verbose
```

*Default setting: false*

Outputs more information about the script running.  Can be useful for debugging.

```bash
-x, --type [input]
```

*Default setting: es*

Specifies the search index or format you are posting to (the html format will create local files)

- es
- solr
- html

You may chain these together with a comma:

```bash
post -x es,html
```

Note that when updating local files with the `-t -o` options or the `-x html` option, it may be necessary to delete files before posting again, in order for changes to take effect.

### Troubleshooting

If `post` does not work, try running `bundle install` and if you get `can't find gem datura (>= 0.a) with executable post` try prefixing the command with `bundle exec`, i.e. `bundle exec post`.
If you get an error when you run `bundle install`, try running the suggested commands, or contact a server adminstrator, especially for permission errors.

For server admins: Common reasons are permission problems with the gemset (such as files not having the `rvm` group set or group write on), or users not being in the `rvm` group. See documentation on server permissions.


### Posting to Omeka

For posting to Omeka, see [post_omeka.md](post_omeka.md) and [post_omeka_html.md](post_omeka_html.md)
