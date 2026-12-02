# Zotero-Obsidian-Integration
Description of how to create a zotero obsidian workflow


# Steps in Obsidian

Open Preferences > Community plugins, click "Browse".
Install Community Plugins: Zotero Integration, Templater.

## 1. Community Plugin: Zotero Integration

### Citation Format
![Stept 1](attachments/Bildschirmfoto 2024-11-04 um 09.26.52.png)

Give your citation format a name, choose "formatted citation" and link it to the citation style you want to use, for example "Geistes- und Kulturwissenschaften (Heilmann)".

Name: \[Define Name]
Output Format: Formatted Citation
Citation Style: Geistes- und Kulturwissenschaften (Heilmann)

### Create research note
![Step 2](attachments/Bildschirmfoto 2024-11-04 um 09.21.11.png)

Fill out the other text boxes for the individual research notes, e.g. the notes linked to the corresponding entries in your Zotero library.

Output Path: 01 Literature Notes/{{citekey}}.md
	%% where you want your reading notes to be stored in your vault %%
Image Output Path: meta/attachments/{{citekey}}/
Image Base: image
Template File: meta/Templates/Zotero.md
	%% where you want your templates to be stored in your vault %%
Bibliography Style: Geistes- und Kulturwissenschaften (Heilmann)


### Import Image Settings

![Step 3](attachments/Bildschirmfoto 2024-11-04 um 09.21.56.png)

## 2. Templater
![Step 4](attachments/Pasted image 20250128093059.png)
## 3. Templates
In your folder "Templates", create a new file and use this Zotero template for your literature notes: ![Template](Zotero.md).

### Coloured callouts
Open a text editor, define colour codes in a css file (example see below).
Save this file as 'callouts.cs' in ```/Users/[your user account]/[location of your obsidian vault]/.obsidian/snippets```.

My callouts have values for the light and the dark theme mode. I have different callout types that reflect my (analogue and digital) annotation practice:

| Colour | Type                                                                     |
| ------ | ------------------------------------------------------------------------ |
| red    | These                                                                    |
| yellow | Zitat                                                                    |
| green  | Forschungsliteratur                                                      |
| orange | Primärliteratur                                                          |
| blue   | Meine Notiz (I use this mainly for additional sticky notes in the PDFs.) |


```css
/* Light Mode */
.theme-light .callout[data-callout="these"],
.theme-light .callout[data-callout-metadata="these"] {
  --callout-color: rgb(255, 59, 48);
  --callout-icon: activity;
}

.theme-light .callout[data-callout="zitat"],
.theme-light .callout[data-callout-metadata="zitat"] {
  --callout-color: rgb(255, 204, 0);
  --callout-icon: quote;
}

.theme-light .callout[data-callout="forschungsliteratur"],
.theme-light .callout[data-callout-metadata="forschungsliteratur"] {
  --callout-color: rgb(40, 205, 65);
  --callout-icon: library;
}

.theme-light .callout[data-callout="primärliteratur"],
.theme-light .callout[data-callout-metadata="primärliteratur"] {
  --callout-color: rgb(255, 165, 0);
  --callout-icon: book;
}

.theme-light .callout[data-callout="meine-notiz"], 
.theme-light .callout[data-callout-metadata="meine-notiz"] {
  --callout-color: rgb(0, 122, 255);
  --callout-icon: message-square-text;
}



/* Dark Mode */
.theme-dark .callout[data-callout="these"],
.theme-dark .callout[data-callout-metadata="these"] {
  --callout-color: rgb(255, 99, 71);
  --callout-bg: rgb(255, 99, 71);
  --callout-icon: activity;
}

.theme-dark .callout[data-callout="zitat"],
.theme-dark .callout[data-callout-metadata="zitat"] {
  --callout-color: rgb(255, 220, 90);
  --callout-bg: rgb(255, 220, 90);
  --callout-icon: quote;
}

.theme-dark .callout[data-callout="forschungsliteratur"],
.theme-dark .callout[data-callout-metadata="forschungsliteratur"] {
  --callout-color: rgb(100, 220, 120);
  --callout-bg: rgb(100, 220, 120);
  --callout-icon: library;
}

.theme-dark .callout[data-callout="primärliteratur"],
.theme-dark .callout[data-callout-metadata="primärliteratur"] {
  --callout-color: rgb(255, 190, 100);
  --callout-icon: book;
}

.theme-dark .callout[data-callout="meine-notiz"],
.theme-dark .callout[data-callout-metadata="meine-notiz"] {
  --callout-color: rgb(90, 170, 255);
  --callout-bg: rgb(90, 170, 255);
  --callout-icon: message-square-text;
}
```


# Steps in Zotero

## 1. Better BibTeX

1. Install plugin ["Better BibTeX"](https://github.com/retorquere/zotero-better-bibtex).
2. Define "citationkey" in Preferences > Better BibTeX. Tip: I use this as "active citation key formula"
	`authEtAl2(creator = "*", initials = false, sep = "_").fold + "_" + year`


![Better BibTeX](attachments/Pasted image 20261202092915.png)

3. Tip: If it stops working, try clearing the cache.

![Cache](attachments/Pasted image 20261202093157.png)

## 2. MarkDB-Connect
1. Install plugin ["MarkDB-Connect"](https://github.com/daeh/zotero-markdb-connect).
2. "Markdown DataBase Connect": Connect the plugin to your obsidian vault folder. Choose "Custom File Filter" and set to `.+\.md$`
3. "Match Markdown Files to Zotero Items Using": "Citation key – taken from YAML metadata", set keyword as "Citekey" (beware: case sensitive!). This will connect your notes and entries to the citation key you defined in the "Better BibTeX" settings.
4. "Open Markdown Files using": set to "Obsidian". Optional: select your preferred Obsidian Vault if you're using several. (For me it works without defining it.)
5. Advanced Settings > "Specify a Custom Tag Name?": If you want your Zotero items with matching Markdown files to have a special tag, you can set it here. For example, I use the tag "Obsidian-note"; as soon as I have created a note in my Obsidian vault, the corresponding entry in Zotero will get this tag. Pro Tip: assign a colour to this tag in Zotero! This way, when I'm browsing my library, I will instantly see if I have already written an excerpt of this entry or not.


## 3. File Renaming in Zotero:
Optional: If you want Zotero to automatically rename your saved PDFs (handy for browsing in your file manager!), you can define the naming scheme.

1. Preferences > General > "File Renaming", click "Configure File Renaming..."

![File Renaming #1](.../attachments/Pasted image 20261202094048.png)

3. Toggle on "Automatically rename ..." and define format, e.g.:

![File Renaming #2](attachments/Pasted image 20261202094131.png)

Optional customisation:
**case:** Converts case of a variable, following values are accepted: `upper`, `lower`, `sentence`, `title`, `hyphen`, `snake`, `camel`. E.g., `{{ title case="snake" }}` will result in `title_written_like_this` in the file name.

For more customisation, check [Zotero's documentation.](https://www.zotero.org/support/file_renaming)


3. For renaming files that have been added before this settin: Right-clicking on the saved PDF in Zotero and choose "Reindex item":

![File Renaming #3](attachments/Pasted image 20261202094421.png)


# Author
Patrizia Ellis Huber
patrizia.huber (at) proton.me | ![Blsky](https://bsky.app/profile/arwen-lelya.bsky.social)
