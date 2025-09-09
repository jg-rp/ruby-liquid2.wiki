> [!iMPORTANT]
> The code on this page requires **Ruby Liquid2 version 0.4.0** or later.

## Introduction

This page demonstrates how to implement a layout system in Ruby Liquid2 by creating two custom tags, `{% content %}` and `{% yield %}`.

The goal is to approximate Rails' `<% content_for %>` and `<%= yield %>` helpers, which allow you to capture content in one place and render it elsewhere (often inside a layout).

Because of Liquid's syntax rules, we're going to expresses both defining and yielding content through **tags** (`{% ... %}`). In this example:

- `{% content name %}` - defines a named content block.
- `{% yield name %}` - renders that named block.
- `{% yield %}` without a name - renders the default **"body"** content.

> [!TIP]
> If you prefer Rails-style delimiters, you can configure Ruby Liquid2 to use `<% %>` and `<%= %>` instead of the default Liquid braces:
> ```ruby
> env = Liquid2::Environment.new(
>   markup_out_start: "<%=",
>   markup_out_end: "%>",
>   markup_tag_start: "<%",
>   markup_tag_end: "%>",
> )
> 
> source = <<~LIQUID
>   <% if true %>
>     Hello, <%= you %>!
>   <% endif %>
> LIQUID
> ```

## Tag Implementations

To make `{% content %}` and `{% yield %}` work, we'll define two custom tag classes. These classes encapsulate the logic for capturing and rendering content blocks within a Liquid2 environment.

Every custom tag in Ruby Liquid2 must implement two required methods defined by `Liquid2::Tag`:

- `Liquid2::Tag.parse` - a class method that constructs and returns a new tag instance.
- `#render` - an instance method that writes output to the buffer and/or updates the render context.

Below is the full Ruby implementation of the two custom tags. Together they provide the mechanism for defining and yielding named content blocks in Ruby Liquid2.

`ContentTag`

- A block tag with start and end markers (`{% content %} ... {% endcontent %}`).
- Captures its inner markup, renders it into a buffer, and stores it in the render context under a given name.
- Does not produce direct output - it only mutates the context for later use by `{% yield %}`.

`YieldTag`

- An inline tag with no corresponding end tag.
- Reads from the render context and writes stored content into the output buffer.
- If no name is given, defaults to the "body" content.

```ruby
# frozen_string_literal: true

require "liquid2"

class ContentTag < Liquid2::Tag
  attr_reader :for, :block

  END_BLOCK = Set["endcontent"]

  # @param token [[Symbol, String?, Integer]]
  # @param parser [Parser]
  # @return [ContentTag]
  def self.parse(token, parser)
    content_for = parser.parse_name # Quoted or unquoted identifier
    parser.carry_whitespace_control
    parser.eat(:token_tag_end)
    block = parser.parse_block(END_BLOCK)
    parser.eat_empty_tag("endcontent")
    new(token, content_for, block)
  end

  def initialize(token, content_for, block)
    super(token)
    @for = content_for
    @block = block
    @blank = false
  end

  def render(context, _buffer)
    # Render the block to an empty buffer.
    buf = +""
    @block.render(context, buf)

    # Store the rendered block on the active render context for later.
    content = context.tag_namespace[:content] ||= Hash.new { |hash, key| hash[key] = [] }
    content[@for].push(buf)
  end

  def children(_static_context, include_partials: true)
    [@block]
  end
end

class YieldTag < Liquid2::Tag
  attr_reader :content_name

  # @param token [[Symbol, String?, Integer]]
  # @param parser [Parser]
  # @return [YieldTag]
  def self.parse(token, parser)
    name = if %i[token_word
                 token_single_quote_string
                 token_double_quote_string].include?(parser.current_kind)
             parser.parse_name
           else
             ""
           end

    parser.carry_whitespace_control
    parser.eat(:token_tag_end)
    new(token, name)
  end

  def initialize(token, name)
    super(token)
    @content_name = name
    @blank = false
  end

  def render(context, buffer)
    buffer << if @content_name.empty?
                # Write "body" content to the output buffer.
                context.tag_namespace.dig(:content, "") || ""
              else
                # Concatenate content with @content_name and write it to the output buffer.
                (context.tag_namespace.dig(:content, @content_name) || []).join
              end
  end
end
```

## Example Usage

```ruby
# ... continued from above

loader = Liquid2::HashLoader.new({
  "layout" => <<~LIQUID,
    <html>
    <head>
    {% yield header %}
    </head>
    <body>
    <div id="main">
    {% yield %}
    </div>
    {% yield js %}
    <body>
    </body>
    </html>
  LIQUID

  "index" => <<~LIQUID,
    <p>some content</p>

    {% content header %}
    <title>A great page!</title>
    <link rel="prefetch" href="https://example1.com/">
    {% endcontent %}

    {% render 'some_partial' %}
  LIQUID

  "some_partial" => <<~LIQUID,
    <p>some more content</p>

    {% content header %}
    <link rel="prefetch" href="https://example2.com/">
    {% endcontent %}

    {% content js %}
    <script src="https://somejs.com/library.js"></script>
    {% endcontent %}
  LIQUID
})

env = Liquid2::Environment.new(loader: loader, auto_trim: "~")
env.register_tag("content", ContentTag)
env.register_tag("yield", YieldTag)

# This tells the `render` tag that we want to share the `:content` namespace with
# partial templates.
env.persistent_namespaces.push(:content)

template = env.get_template("index")

# `{% content %}` tags store their content on the render context. Normally, using
# `Template#render`, we don't get to see the render context instance. But we need
# it here later so that the layout can use said content.
#
# This and most of what follows would be unnecessary if `template` ("index" in our
# example) declared its intended layout with yet another custom tag, like
# `{% layout some_layout %}`.
context = Liquid2::RenderContext.new(template)

# An intermediate buffer to store "body" content.
buffer = +""
template.render_with_context(context, buffer)

# Store "body" content so `{% yield %}` (without a name) can render it.
context.tag_namespace[:content][""] = buffer

# Finally render the layout with content from `context`.
layout = env.get_template("layout")
output_buffer = +""
layout.render_with_context(context, output_buffer)

puts output_buffer
```

## Output

```html
<html>
<head>
<title>A great page!</title>
<link rel="prefetch" href="https://example1.com/">
<link rel="prefetch" href="https://example2.com/">
</head>
<body>
<div id="main">
<p>some content</p>

<p>some more content</p>

</div>
<script src="https://somejs.com/library.js"></script>
<body>
</body>
</html>
```
