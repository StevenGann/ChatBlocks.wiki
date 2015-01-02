# XHTML Tags

	One very useful feature for any text-based communication platform is the ability to add modifiers and emphasis to words through such rich text elements as bold, italic,  hyperlinks, and emotes. While every chat client comes up with its own way of encoding this extra data, ChatBlocks is designed to be open and extensible. To that end, message formatting is encoded as XHTML tags which are added either manually or through shortcuts in an editor plug in, and expected to be rendered by every user's viewer plug in. 

	Because support of every XHTML tag would be difficult to implement and impractical for use, ChatBlocks maintains a standard list of tags supported by all the default plug-ins. These tags are a small subset of XHTML, with a handful of unique tags included in the interest of improving chat. 


### Officially supported markup tags:

Tag  | Usage | Description
------------- | ------------- | -------------
`<b>, <bold>` | No parameters | **Bolds** text for emphasis.
`<i>, <italic>` | No parameters | _Italicizes_ text for emphasis.
`<u>, <underline>` | No parameters | <u>Underlines</u> text for emphasis.
`<s>, <strike>` | No parameters | ~~Strikes through~~ text for emphasis.
`<c>, <color>` | `<c value="FFAACC">` | Colors texts according to a 6 digit hex color code.
`<sarcasm>` | No parameters | Identifies the contained text as being sarcasm. Exactly how this is rendered is the choice of the rendering plugin. No recommended style at this time.
`<j>, <joke>` | No paramters | Identifies the contained text as being a joke. Exactly how this is rendered is the choice of the rendering plugin. No recommended style at this time.
`<spoiler>` | No parameters | Censors out text that could be a spoiler of some kind. Should be censored until mouse hover or click.
`<nsfw>` | No parameters | Similar to <spoiler>, censors out content that might be offensive or compromising.
`<url>` | `<url target = "www.google.com">` | Renders a web address as a clickable hyperlink.
`<img>` | `<img source = "www.somesite.com/picture.png">` | Renders an inline thumbnail of the image that can be opened upon clicking.
`<vid>` | `<vid source = "www.youtube.com/sfEfd4">` | Renders a thumbnail of the video that can be opened upon clicking.
`<aud>` | `<aud source = "www.somesite.com/music.mp3">` | Renders a "play" button that starts and stops playback of the audio file.
`<q>, <quote>` | `<q source = "Jacen" timestamp = "1420179847">` | Specially formats the enclosed text with the name of the source and the time stamp converted to a human-readable format.
`<code>` | `<code language = "C#">` | Renders the enclosed text in a monospace font with color coding appropriate to the specified language.
`<imply>` | No parameters | Renders the enclosed text in 4Chan's infamous "greentext" style.
`<plugin>` | `<plugin name = "PluginName">` | Not meant to be rendered. This tag allows plugins to communicate between clients by encoding their data as strings and sending them surrounded in this tag. Plugins using this mechanism should check new incoming messages for blocks of text enclosed by these tags.