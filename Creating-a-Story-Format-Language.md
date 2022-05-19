# Creating a Story Format Language

Authoring content in Twine means working with one of many different story formats. Each one has a different way of understanding the content of passages and what effects special code produces for a reader.

For example, when using Harlowe, an author might include ``**Show with emphasis**`` because they want the text to appear as the following: **Show with emphasis**.

In a more technical sense, the extra symbols used around the text is known as *Markdown*. This takes its name from a slight pun of the word *markup*, which is a common part of many acronyms like HTML (HyperText Markup Language). It is supposed to be easier to *down* than *up*.

Most story formats include ways to give text *emphasis*, **strong emphasis**, and produce headings of various kinds.

Nearly every story format supports a special type of Markdown used by Twine itself: creating links.

## Link Markdown

Including the following in a passage in Twine creates a new passage and creates an arrow from the originating passage to the destination: `[[link]]`.

While directly supported by Twine, **this functionality is supplied by the story format itself.** Every story format developer must, at some point, create code like the following to convert the link Markdown into hyperlinks a reader can click on to navigate the story from one passage to another:

```javascript
class Markdown {
    static parse (text) {
      const rules = [
        // [[rename|destination]]
        [/\[\[(.*?)\|(.*?)\]\]/g, '<a role="link" data-passage="$2">$1</a>'],
        // [[rename->dest]]
        [/\[\[(.*?)->(.*?)\]\]/g, '<a role="link" data-passage="$2">$1</a>'],
        // [[dest<-rename]]
        [/\[\[(.*?)<-(.*?)\]\]/g, '<a role="link" data-passage="$1">$2</a>'],
        // [[destination]]
        [/\[\[(.*?)\]\]/g, '<a role="link" data-passage="$1">$1</a>'],
        // Break Rule
        [/[\r\n\n]/g, '<br>']
      ];
  
      rules.forEach(([rule, template]) => {
        text = text.replace(rule, template);
      });
  
      return text;
    }
}
```

As shown in the above code, the replacement of the Markdown with HTML takes the form of applying different rules to produce various output. These forms consist of rules and templates where each rule is a *regular expression* and the template is what should happen based on the expression.

While somewhat technical in nature, a regular expression is a way of *expressing* a search filter in a *regular* form. The word "regular" in this sense means [a few different very specific things in formal language theory](https://en.wikipedia.org/wiki/Regular_expression#Formal_definition), but one of them is finite. We are searching for a particular pattern within some larger text that will not change while we are searching through it.

While the above usage of regular expressions (abbreviated as "RegEx") can seem very complex, the idea behind them is not: *when this pattern happens, replace it with something else.* They can appear in a complex form, but they can also appear in a more simplified way such as the following:

```javascript
// Look for (break:)
// If found, convert into '<br>'
text = result.replace('(break:)','<br>');
```

In the above code, any time the search pattern `(break:)` appears, it would be replaced with `<br>`.

In story formats like Harlowe, SugarCube, and Chapbook, Markdown extends beyond styling text into performing more complex actions associated with a *language*.

## From Markdown to Language

Any use of macros in Harlowe, taking the form of `(macro:)`, or in SugarCube, taking the form of `<<macro>>`, is an extended form of Markdown crossing over into its own *language*. This functionality allows an author to do advanced things like store values and perform complex actions. However, even as this functionality appears to the author as *code*, the result of the story format reading and replacing content is merely an advanced form of Markdown.

Ultimately, this means any advanced functionality found in a story format starts as a pattern the story format developer wants a potential author to use. When run, if the story format encounters the pattern, it will replace the content or produce some effect.
