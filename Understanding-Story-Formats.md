# Understanding Story Formats

A *story format* controls the presentation (what CSS is used and where) and the interpretation (Markdown, links, and other code) data in Twine.

When a story is published using the Twine, it combines the story format with the content from the editor.

## Story as Data

A published story contains HTML based on the content input from an author in Twine. This HTML starts with an element named `tw-storydata`. This holds the *story data* and is part of a set of elements beginning with `tw` for "Twine".

The `tw-storydata` element contains multiple attributes with data based on the story itself. These include the following:

* `name`: Name of story
* `startnode`: The `pid` of the passage for the start of the story
* `creator`: What program created the data
* `creator-version`: What version of the creator software)
* `ifid`: Unique identification of the interactive fiction work
* `zoom`: Zoom level from Twine
* `format`: Story format used
* `format-version`: Version of the story format

**Example:**

```html
<tw-storydata 
    name="Test"
    startnode="1"
    creator="Twine"
    creator-version="2.3.16"
    ifid="D2E68815-A8DE-4DF2-A052-912C40BD6140"
    zoom="1"
    format="Twine Space"
    format-version="1.0.0">
</tw-storydata>
```

Each passage is a child element of the parent `tw-storydata`.

## Passage as Data

Each passage is encoded using an element named `tw-pasagedata`. This holds the *passage data* and is part of the set of element beginning with `tw` for "Twine".

The `tw-passagedata` element uses multiple attributes:

* `pid`: The id of the passage
* `name`: Name of the passage
* `tags`: Any tags separated by spaces
* `position`: The position of the passage in the passage view from Twine
* `size`: The size of the passage in the passage view from Twine

The content of the element is *escaped*, a process through which special symbols are converted into their [HTML escaped form](https://en.wikipedia.org/wiki/Character_encodings_in_HTML#HTML_character_references). This prevents the web browser from accidentally attempting to run or otherwise parse the data before the passage is shown to the reader.

**Example:**

```html
<tw-passagedata 
    pid="1"
    name="Untitled Passage"
    tags=""
    position="412,186"
    size="100,100">[[Hyperlink]]</tw-passagedata>
```

## From Data to Narrative Experience

### Preparing **Story**

When the webpage is loaded by a browser, the story format creates an internal JavaScript object named **Story**.

This object looks for the `tw-passagedata` element and reads data from its attributes, recording this data internally as its own properties:

* *name*: `name`
* *startPassage*: `startnode` converted into a number
* *creator*: `creator`
* *creatorVersion*: `creator-version`
* *ifid*: `ifid`

(Story formats often ignore the `format` and `format-version` attributes, as this only has meaning within Twine itself.)

The created **Story** object then moves through any `tw-passagedata` elements it finds, creating a collection of **Passage** objects.

Each created passage object has the following properties:

* *id*: Value of `pid` converted into a number
* *name*: `name`
* *tags*: `tags`, converting the space-separated list into an array
* *source*: Content of the element

(Story formats ignore the `position` and `size` attributes, as this only has meaning within Twine itself.)

The **Story** object next creates an element to hold the story (`tw-story`) it is about to run and prepares an event listener for any `click` events happening within it in the future.

Finally, the **Story** object creates a new element (`tw-passage`) to hold each passage it will show to a reader.

It is ready to start.

### Using **Story.start()**

The story starts when following things happen in sequence:

1. The **Story** object uses the value of *startPassage* to look for a **Passage** object in its collection with a matching *id*.
2. The *source* property of the matching **Passage** is unescaped (converted back into HTML).
3. The converted content is then *rendered*, a process by which any Markdown is converted into HTML and any hyperlinks are created. Inside each hyperlink is the attribute `data-passage` containing the destination passage of the hyperlink.
4. Any existing content inside the `tw-passage` element is replaced by the converted and rendered passage *source*.

### Clicking links

When a reader clicks on a link, the event listener inside **Story**:

1. Looks for the destination passage from the `data-passage` value of the hyperlink.
2. Finds the passage (if it exists) inside its collection based on its *name*.
3. Unescapes the *source* of the passage.
4. Renders the *source* of the passage.
5. Replaces the current content of the `tw-passage` element with the unescaped and rendered *source* of the passage.
