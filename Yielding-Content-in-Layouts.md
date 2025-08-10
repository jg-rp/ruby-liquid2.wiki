This example shows a reasonable approximation of layouts, `<% content_for %>` and `<%= yield %>`, similar to that found in Ruby on Rails.

Due to fundamental limitations of Liquid syntax, we use _tags_ (`{% tag_name ... %}`) both for defining **and** yielding content, so our tags are `{% content name %}` and `{% yield name %}`. `{% yield %}` without a name renders "body" content.

Changing markup delimiters to `<%`, `<%=` and `%>` will not work until https://github.com/jg-rp/ruby-liquid2/issues/23 is resolved. 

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

We're using `{% include %}` in this example. `{% render %}` wont work until https://github.com/jg-rp/ruby-liquid2/issues/24 is resolved.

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

    {% include 'some_partial' %}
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

env = Liquid2::Environment.new(loader: loader)
env.register_tag("content", ContentTag)
env.register_tag("yield", YieldTag)

template = env.get_template("index")

# `{% content %}` tags store their content on the render context. Normally, using
# `Template#render`, we don't get to see the render context instance. But we need
# it here later so that the layout can use said content.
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

Notice that Liquid preserves whitespace around tags by default. Track the automatic trimming feature at https://github.com/jg-rp/ruby-liquid2/issues/25.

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
