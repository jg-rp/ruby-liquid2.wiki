```ruby
require "yaml"
require "liquid2"

# Example front matter template loader that reads template text from files.
class FrontMatterLoader < Liquid2::FileSystemLoader

  # Load and return template source text along with data read from front matter.
  def get_source(_env, name, context: nil, **_kwargs)
    # See FileSystemLoader#resolve_path
    path = resolve_path(name)

    # For auto reload when source files are modified.
    # Set `up_to_date` to `nil` to disable automatic reloading of templates.
    mtime = path.mtime
    up_to_date = -> { path.mtime == mtime }

    data = {}
    text = path.read

    # Look for YAML formatted front matter surrounded by `---`.
    if text =~ /\A---\s*\n(.*?)\n---\s*\n(.*)/m
      # TODO: Validate, clean, and/or manipulate data.
      # In this example we simply add all data to Liquid2::TemplateSource.matter,
      # which gets merged with environment and template global data.
      data = YAML.safe_load(Regexp.last_match(1)) || {}
      text = Regexp.last_match(2)
    end

    Liquid2::TemplateSource.new(
      source: text, name: path.to_s, up_to_date: up_to_date, matter: data,
    )
  end
end

env = Liquid2::Environment.new(
  loader: FrontMatterLoader.new("templates/", default_extension: ".liquid"),
)

template = env.get_template("page")
puts template.render("you" => "World")
```

If a file named `page.liquid` exists in `./templates` containing the following text..

```plain
---
title: Sample Page
tags:
  - ruby
  - yaml
---

{{ title }}

Hello, {{ you }}!

This is the content of the page.
```

You'll see this output to the console.

```plain
Sample Page

Hello, World!

This is the content of the page.

```