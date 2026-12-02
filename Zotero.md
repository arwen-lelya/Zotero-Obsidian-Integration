---
cssclass: research-note
Tags: [{% for t in tags %}{{t.tag}}{% if not loop.last %}, {% endif %}{% endfor %}]
Typ: "{{itemType | replace('journalArticle', 'Zeitschriftenartikel') | replace('book', 'Buch') | replace('thesis', 'Dissertation') | replace('conferencePaper', 'Konferenzpapier')}}" {% for type, creators in creators | groupby("creatorType") %} 
{% if type == "author" %}Autor*innen: "{%- for creator in creators -%}
{%- if creator.name %}{{creator.name}}{%- else %}{{creator.lastName}}, {{creator.firstName}}{%- endif %}{% if not loop.last %}; {% endif %}{%- endfor %}"
{% else %}
{% endif %}
{%- endfor %} 
{% if title %}Titel: "{{title}}"{% endif %}
{% if date %}Jahr: {{date | format("YYYY")}}{% endif %}
{% if extra %}Extras: "{{extra}}"{% endif %}
Citekey: {{citekey}}
Status: false

---
[Zotero-Link]({{desktopURI}}) 
{%- for attachment in attachments | filterby("path", "endswith", ".pdf") %} [PDF-Link](file://{{attachment.path | replace(" ", "%20")}})
{%- endfor %}  

---
> [!info]- Bibliography
> {{bibliography}}

> [!example]- Related articles
> {% if relations %}Verwandt: {% for relation in relations | selectattr("citekey") %} [[{{relation.citekey}}]]{% if not loop.last %}, {% endif%} {% endfor %}{% endif %}

> [!abstract]-
> {{abstractNote}}

---
# Status
Imported: {{importDate | format("DD-MM-YYYY")}}
 
- [ ] Tags

# Notes in Obsidian
{% persist "custom-content" %}
<!-- START OF CUSTOM CONTENT -->
<!-- This section will not be overwritten -->
_empty_
<!-- END OF CUSTOM CONTENT -->
{% endpersist %}
# Reading notes Zotero
{% macro calloutHeader(color) -%}
{%- if color in ["#ff8b82", "#ff8c82", "#ff6666", "#ffdfce", "general.red"] -%}these
{%- elif color in ["#fff76a", "#ffd400", "#fdf9c1", "#fefbce", "general.yellow"] -%}zitat
{%- elif color in ["#96d35f", "#95d25f", "#5fb236", "general.green"] -%}forschungsliteratur
{%- elif color in ["#ffc677", "#ffc577", "general.orange", "#f19837"] -%}primärliteratur
{%- elif color in ["#2ea8e5"] -%}meine-notiz
{%- endif -%}
{%- endmacro -%}

{% persist "annotations" %}
{% set annotations = annotations | filterby("date", "dateafter", lastImportDate) -%}
{% if annotations.length > 0 %}
Import vom {{importDate | format("DD-MM-YYYY")}}

{%- for annotation in annotations %}

>[!quote{% if annotation.color %}|{{calloutHeader(annotation.color)}}{% endif %}] {{calloutHeader(annotation.color)}}
{% if annotation.annotatedText %}
>{{annotation.annotatedText}} [(S. {{annotation.pageLabel}})](zotero://open-pdf/library/items/{{annotation.attachment.itemKey}}?page={{annotation.pageLabel}}&annotation={{annotation.id}})
 
{% endif %}
{% if annotation.comment %} _Kommentar: {{annotation.comment}}_
{% endif %}
{%- endfor %}
{% endif %}
{% endpersist %}
