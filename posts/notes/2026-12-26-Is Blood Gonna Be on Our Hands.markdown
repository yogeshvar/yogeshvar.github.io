---
layout: post
title: "Is Blood Gonna Be on Our Hands?"
date: 2026-12-26
categories: blood languages tools
---

I opened a folder in this blog and the files ended in `.blood`.

That is a terrible name if you are trying to stay calm.

Blood on your hands usually means you did something you cannot wash off. A young language can feel like that. You pick it up, you write a little program, and later the syntax moves, the packages change, and the mess is yours.

So the question I actually wanted answered was not the tidy one. It was this.

Is Blood gonna be on our hands?

The tidy question showed up a minute later, because of course it did. Is this just Rust with a different name? Fair. If you already know Rust, a lot of Blood will feel familiar. If you don't, stay with me anyway. This post is the explanation I wanted when I first saw the code.

## This blog is still a pile of HTML

Open [the homepage](../index.html) and you get words. A list of posts. A short note about why I write. No animations. No page transitions. The manifesto already said that, and I still mean it.

GitHub Pages serves those files as they are. A visitor never runs a compiler. Whatever builds the site happens earlier, on my machine, and the browser receives ordinary HTML.

That is the useful part. Blood is showing up here as a small program that reads files and writes the pages you are looking at. If the language leaves a stain, it should stay on my machine. The published site still has to look like a blog.

## So what is Blood?

[Blood](https://blood-lang.org/) is a general-purpose language. It compiles to native code and WebAssembly. The project describes itself as a stupidly fast language for building anything, which is a bold sentence for something still in early pre-alpha.

The parts that matter for this blog are simpler than the slogan.

Blood checks ownership at compile time. A value has one owner. You can lend it, mutate it, or move it. There is no garbage collector walking around later to clean up. If you have used Rust, that sentence already feels like home.

A function that touches the outside world has to say so. Reading a file is a side effect. Writing a file is a side effect. Blood wants those listed on the function, so a test can swap the real disk for something quieter.

It is also early. The current release I have been looking at is v0.0.24. The language can still change before 1.0. I would not put its crypto or TLS in production, and the project says the same thing. That is the first honest answer to the title. Yes, there is some risk. The trick is keeping that risk off the pages people actually read.

## The generator is about 80 lines

The program lives in `generator/main.blood`. It does one job. Read a catalog, build the homepage list, and write post pages into `dist/`.

The catalog is `entries.json`. Each object has a URL, a title, a date, tags, and an optional Markdown source. Array order is homepage order. That is the whole publishing list.

```blood
@derive(std.Json)
priv struct Entry {
    url: str
    title: str
    date: str
    tags: str
    source: str
}
```

`@derive(std.Json)` asks Blood to generate the JSON conversion. After that, decoding the catalog looks like this:

```blood
let catalog = std.sys.Fs.read_text("generator/entries.json")?
let entries: Vec<Entry> = std.json.decode(catalog)?
```

The `?` is doing real work. If the file is missing, or the JSON is bad, the failure leaves `generate` and the build stops. I would rather have a broken build than a homepage with half a list.

Then the loop walks every entry, turns it into a list item, and decides how to write the page.

```blood
for entry in entries {
    items.push(listing(entry))
    items.push("\n")
    if !entry.source.is_empty() {
        let note = std.sys.Fs.read_text(entry.source)?
        std.sys.write_text("dist/${entry.url}", post(template, entry, note))?
    } else if entry.url.starts_with("posts/") {
        let original = std.sys.Fs.read_text(entry.url)?
        std.sys.write_text("dist/${entry.url}", original)?
    }
}
```

If `source` is empty, the generator keeps the published HTML. That is where most posts are right now. Some Markdown files are still missing pieces the live pages already have. The Pullshelf post is the example I keep coming back to: the Markdown omits videos.

If `source` points at a note, Blood strips the opening metadata block, converts the rest with its Markdown package, and drops the result into a template.

```blood
page.replace("{{body}}", md.to_html_with(article(note), md.Options.commonmark()))
```

The body goes in last on purpose. If an article happens to contain `{{title}}`, that text stays in the article. The template markers have already been filled.

## The little Blood ideas hiding in that file

A homepage title can contain an ampersand. `MiniForge & MiniConda on M1` is sitting on the current list. If you paste that into HTML without escaping it, the browser sees a broken entity.

Blood's HTML interpolator handles that:

```blood
let item = html"""
    <li>
      <a href="${entry.url}">${entry.title}</a>
      <span class="post-meta">${entry.date} <span class="post-tags">— ${entry.tags}</span></span>
    </li>
    """
```

`${entry.title}` becomes escaped text. `A & B` shows up as `A &amp; B`. There is a test for that, which I like. A blog generator that cannot print an ampersand is a pretty embarrassing blog generator.

The Markdown notes start with a metadata block:

```markdown
---
layout: post
title: "Git Emojis are fun 🎳"
date: 2020-06-22
categories: git tools
---
```

`article` removes that opening block and leaves the rest alone. A later `---` in the body is a horizontal rule, and it stays. Only the first closing delimiter counts. The displayed title still comes from the catalog, so changing the Markdown title does not rename the post. That is a little surprising the first time. It is also written down, which helps.

The other idea is the one that made Blood feel like its own language.

```blood
priv fn generate() needs { std.sys.Fs } fails { std.sys.IoError, std.Malformed, std.json.Bad } {
    ...
}

pub fn main() fails { std.sys.IoError, std.Malformed, std.json.Bad } {
    provide { std.sys.Host } {
        generate()?
    }
}
```

`needs { std.sys.Fs }` means this function reads and writes files. `provide { std.sys.Host }` gives it the real machine. In a test, you can provide an in-memory filesystem instead. The function signature already told you what it depends on.

`fails { ... }` is the other half. Callers can see which errors may escape. `main` lists the same ones, because `generate()?` passes them up.

## Where Rust comes in

Yes, Blood and Rust live in the same neighborhood.

Both care about ownership. Both skip the garbage collector. Both can compile to native code and WebAssembly. In this generator you can see the family resemblance in small places: a function borrows an `Entry`, `text.clone()` makes a second owned string, and a slice of a string is tied to the original text.

Blood also makes its own choices.

Rust asks you to write lifetime annotations when a function returns a borrowed string. Blood still checks that a borrowed view cannot outlive its owner, and you do not write those annotations. Side effects sit on the function with `needs`. Errors sit on the function with `fails`. A `let` binding can be mutated until something borrows it, which is why the generator can write `let items = ""` and then `items.push(...)`.

Blood also ships a lot of batteries: Markdown, HTML, tests, and a pile of packages for other jobs. Rust can do those jobs too. You usually assemble more of the kit yourself.

So the honest answer to the clone question is this. Same neighborhood. Different language. If you know Rust, you will recognize the ownership story quickly. You will still have to learn Blood's spelling.

## Why bother, for a blog made of HTML?

Because the published site and the way I edit it can be different things.

I like writing in Markdown. I like the live site staying boring HTML. A generator is the bridge. Blood happens to be a language where that bridge is a small native program with tests, a filesystem permission on the function, and an HTML interpolator that escapes titles.

There is a check after the build, too. A Python script compares the generated pages with the published ones: words, headings, links, assets. During a migration, that is the right kind of paranoia. If the generator quietly drops a video or rewrites a sentence, the build should fail.

This is still a first milestone. The homepage can be generated. One old post, Git Emojis, can be rendered from Markdown. The rest of the site is copied. Nothing about Blood changes what a reader downloads. They still get HTML.

## So, is it on our hands?

A little. Blood is early. This generator is early. If I tie the live site to a language that can still change before 1.0, I own that choice.

The part I care about more is the wash. Readers still get HTML. The manifesto still works. A bad build can fail before it replaces a page. That is how I want a young language anywhere near this blog: useful on my machine, quiet on yours.

I came in looking for a Rust clone and found a language with Rust's memory story and its own opinions about effects, errors, and spelling. I also found a useful reminder. A personal blog does not need a clever runtime. It needs an honest build, pages that still work if JavaScript is having a day, and a way to notice when the build lies.

If you want to poke at the language yourself, start at [blood-lang.org](https://blood-lang.org/). If you just came here for the posts, you can ignore all of this and keep reading. The HTML will still be here. 😄
