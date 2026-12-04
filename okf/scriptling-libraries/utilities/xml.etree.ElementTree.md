---
description: Parse, navigate, build and serialize XML as element trees, compatible with Python's xml.etree.ElementTree.
generated:
    by: scriptling-website/okf.py
resource: https://scriptling.dev/reference/libraries/utilities/xml.etree.ElementTree/
sources:
    - resource: https://scriptling.dev/reference/libraries/utilities/xml.etree.ElementTree/
status: stable
tags:
    - libraries
    - utilities
    - data-formats
title: xml.etree.ElementTree
type: API Reference
---
# xml.etree.ElementTree

The `xml.etree.ElementTree` library is Python's element tree API for XML: parse a document into a tree of `Element` objects, find elements with ElementPath expressions, change or build trees, and serialize them back to text. Import it the usual way:

```python
import xml.etree.ElementTree as ET

root = ET.fromstring('<inventory><item sku="A1" qty="3">Bolt</item><item sku="B2" qty="0">Nut</item></inventory>')
for item in root.findall("item"):
    print(item.get("sku"), item.text, int(item.get("qty")))
# A1 Bolt 3
# B2 Nut 0
```

`from xml.etree import ElementTree` and `from xml.etree.ElementTree import Element, tostring` work too, and the dict-based [scriptling.xml](https://scriptling.dev/okf/scriptling-libraries/utilities/xml.md) library (`import xml`) keeps working alongside it.

The library has **no file access**. `parse()` and `ElementTree.write()` take file-like objects (`io.StringIO`, or any object with `read()` / `write()` methods), never paths: passing a path raises `TypeError`. To parse a file, read it with [os.read_file()](https://scriptling.dev/okf/scriptling-libraries/filesystem/os.md) where the host allows file access and pass the text to `fromstring()`.

Parsing never fetches anything. DTD declarations are skipped, and entities declared in them are never expanded: a reference to one is a `ParseError`, so "billion laughs" and external entity attacks cannot work. Only the predefined XML entities (`&amp;`, `&lt;`, ...) and character references are expanded.

Available in all environments.

## Available Functions

| Function | Description |
|----------|-------------|
| `Element(tag, attrib={}, **extra)` | Create an element. |
| `SubElement(parent, tag, attrib={}, **extra)` | Create an element and append it to `parent`. |
| `fromstring(text)` / `XML(text)` | Parse a document from `str` or `bytes`; return the root element. |
| `fromstringlist(sequence)` | Parse a document given in pieces. |
| `tostring(element, encoding="us-ascii", method="xml", ...)` | Serialize an element to `bytes`, or `str` with `encoding="unicode"`. |
| `tostringlist(element, ...)` | `tostring()` as a one-item list. |
| `ElementTree(element=None, file=None)` | Wrap a root element as a document. |
| `parse(source)` | Parse a file-like object into an `ElementTree`. |
| `indent(tree, space="  ", level=0)` | Indent a tree in place for pretty output. |
| `iselement(value)` | Whether `value` is an `Element`. |
| `ParseError` | Raised for malformed XML; a subclass of `SyntaxError`. |

## Functions

### `Element(tag, attrib={}, **extra)`

Creates an element. Namespaced tags are written `"{uri}name"`.

**Parameters:**
- `tag` (`str`): The element name.
- `attrib` (`dict`, optional): Attributes; copied, not shared.
- `**extra`: More attributes as keyword arguments.

**Returns:** `Element`, with these attributes and methods:

| Member | Description |
|--------|-------------|
| `tag` | The element name (assignable). |
| `attrib` | The attribute dict (assignable). |
| `text` | Text before the first child, or `None`. |
| `tail` | Text after this element's end tag, or `None`. |
| `get(key, default=None)` | An attribute's value. |
| `set(key, value)` | Set an attribute. |
| `keys()` / `items()` | Attribute names / `(name, value)` pairs, in document order. |
| `append(e)`, `extend(elems)`, `insert(i, e)`, `remove(e)` | Change the children. |
| `clear()` | Remove children and attributes, and set `text` and `tail` to `None`. |
| `find(path, namespaces=None)` | The first matching element, or `None`. |
| `findall(path, namespaces=None)` | A list of matching elements. |
| `iterfind(path, namespaces=None)` | An iterator over matching elements. |
| `findtext(path, default=None, namespaces=None)` | The text of the first match (`""` if it has none), or `default`. |
| `iter(tag=None)` | This element and its descendants, in document order, optionally filtered by tag. |
| `itertext()` | The text and tails inside the element, in document order. |
| `makeelement(tag, attrib)` | A new element (not attached). |
| `len(e)`, `e[i]`, `e[i:j]`, `e[i] = x`, `del e[i]`, `for child in e` | The children as a sequence. |

`Element` can be subclassed.

```python
import xml.etree.ElementTree as ET

book = ET.Element("book", {"id": "bk1"}, lang="en")
title = ET.SubElement(book, "title")
title.text = "Dune"
book.append(ET.Element("isbn"))
book.insert(0, ET.Element("cover"))
print([child.tag for child in book], len(book))   # ['cover', 'title', 'isbn'] 3
print(book.attrib, book.get("lang"))              # {'id': 'bk1', 'lang': 'en'} en
print(ET.tostring(book, encoding="unicode"))
# <book id="bk1" lang="en"><cover /><title>Dune</title><isbn /></book>
```

### `SubElement(parent, tag, attrib={}, **extra)`

Creates an element, appends it to `parent` and returns it.

**Parameters:** `parent` (`Element`), then as for `Element`.

**Returns:** the new `Element`.

```python
import xml.etree.ElementTree as ET

feed = ET.Element("feed")
for n in range(2):
    entry = ET.SubElement(feed, "entry", id=str(n))
    entry.text = "post " + str(n)
print(ET.tostring(feed, encoding="unicode"))
# <feed><entry id="0">post 0</entry><entry id="1">post 1</entry></feed>
```

### `fromstring(text)` / `XML(text)`

Parses a whole document and returns its root element. Comments and processing instructions are dropped, as with Python's default parser.

**Parameters:**
- `text` (`str` or `bytes`): The document. Bytes are UTF-8, or ISO-8859-1 / US-ASCII when the XML declaration says so.

**Returns:** the root `Element`.

**Raises:**
- `ParseError` (a `SyntaxError`): the text is not well-formed XML, uses an undeclared namespace prefix or an entity declared in a DTD, repeats an attribute, or nests elements more than 1,000 levels deep. The message gives the line and column.
- `MemoryError`: the tree would exceed the interpreter's memory limit.

```python
import xml.etree.ElementTree as ET

root = ET.fromstring('<feed xmlns="http://www.w3.org/2005/Atom"><title>News</title></feed>')
print(root.tag)                                             # {http://www.w3.org/2005/Atom}feed
print(root.findtext("{http://www.w3.org/2005/Atom}title"))  # News

try:
    ET.fromstring("<a><b></a>")
except ET.ParseError as e:
    print("bad XML:", e)   # bad XML: mismatched tag: line 1, column 11
```

### `fromstringlist(sequence)`

Parses a document given as a sequence of `str` or `bytes` pieces, joined.

**Returns:** the root `Element`.

### `tostring(element, encoding="us-ascii", method="xml", *, xml_declaration=None, short_empty_elements=True)`

Serializes an element and its subtree, including its `tail`.

**Parameters:**
- `element` (`Element`): What to serialize.
- `encoding` (`str`, optional): `"unicode"` returns a `str`. Otherwise the result is `bytes` in that encoding: `"us-ascii"` (the default), `"utf-8"` or `"iso-8859-1"`; characters the encoding lacks become character references such as `&#233;`.
- `method` (`str`, optional): `"xml"` (default), `"html"` (no self-closing tags, void elements such as `br` without end tags, `script` and `style` text unescaped) or `"text"` (the text content only).
- `xml_declaration` (`bool` or `None`, optional): `True` starts the output with `<?xml version='1.0' encoding='...'?>`; `None` writes it only for encodings other than UTF-8, US-ASCII and `"unicode"`.
- `short_empty_elements` (`bool`, optional): Write empty elements as `<tag />`. Default: `True`.

Namespaced tags and attributes get prefixes declared on the serialized element: the usual prefix for well-known namespaces (`xs`, `xsi`, `html`, `rdf`, `wsdl`, `dc`, `xml`), and `ns0`, `ns1`, ... otherwise.

**Returns:** `bytes`, or `str` for `encoding="unicode"`.

**Raises:** `TypeError` if a tag, attribute or text is not a string; `LookupError` for an unknown encoding; `MemoryError` if the output would exceed the value limit.

```python
import xml.etree.ElementTree as ET

e = ET.Element("note", to="Ana")
e.text = "Café < 5€"
print(ET.tostring(e))                      # b'<note to="Ana">Caf&#233; &lt; 5&#8364;</note>'
print(ET.tostring(e, encoding="unicode"))  # <note to="Ana">Café &lt; 5€</note>
print(ET.tostring(e, encoding="unicode", method="text"))   # Café < 5€

ns = ET.Element("{http://example.com/inv}item")
print(ET.tostring(ns, encoding="unicode"))   # <ns0:item xmlns:ns0="http://example.com/inv" />
```

### `ElementTree(element=None, file=None)`

Wraps a root element as a whole document.

**Parameters:**
- `element` (`Element`, optional): The root.
- `file` (file-like, optional): A file-like object to parse instead, as `parse()` does.

**Returns:** an `ElementTree` with:
- `getroot()`: the root element (`None` if there is none).
- `find`, `findall`, `iterfind`, `findtext`, `iter`: as on the root element. A path starting with `/` is taken relative to the root.
- `write(file, encoding="us-ascii", xml_declaration=None, method="xml", *, short_empty_elements=True)`: serialize the document, as `tostring()` does, and pass the result to `file.write()`. `file` must be a file-like object; with `encoding="unicode"` it is given a `str`, otherwise `bytes`.

**Raises:** `TypeError` if `write()` is given a path.

```python
import io
import xml.etree.ElementTree as ET

tree = ET.ElementTree(ET.fromstring("<config><port>8080</port></config>"))
print(tree.findtext("port"))   # 8080

out = io.StringIO()
tree.write(out, encoding="unicode", xml_declaration=True)
print(out.getvalue())
# <?xml version='1.0' encoding='utf-8'?>
# <config><port>8080</port></config>
```

### `parse(source)`

Parses a document from a file-like object.

**Parameters:**
- `source`: An object with a `read()` method returning `str` or `bytes`, such as `io.StringIO`.

**Returns:** `ElementTree`.

**Raises:** `TypeError` if `source` is a path (`str` or `bytes`) or has no `read()`; `ParseError` for malformed XML.

```python
import io
import xml.etree.ElementTree as ET

tree = ET.parse(io.StringIO("<users><user name='ann'/><user name='bob'/></users>"))
print([u.get("name") for u in tree.getroot()])   # ['ann', 'bob']

# A path is refused: ElementTree has no file access
try:
    ET.parse("users.xml")
except TypeError as e:
    print("TypeError")
```

To parse a file, read it first (where the host gives the script file access):

```python
import os
import xml.etree.ElementTree as ET

path = "/tmp/scriptling-example.xml"
os.write_file(path, "<users><user name='ann'/></users>")
root = ET.fromstring(os.read_file(path))
print(root[0].get("name"))   # ann
os.remove(path)
```

### `indent(tree, space="  ", level=0)`

Indents a tree in place, by setting whitespace `text` and `tail`, so `tostring()` puts each element on its own line.

**Parameters:**
- `tree` (`Element` or `ElementTree`): What to indent.
- `space` (`str`, optional): The indentation per level. Default: two spaces.
- `level` (`int`, optional): The starting level. Default: `0`.

**Raises:** `ValueError` if `level` is negative.

```python
import xml.etree.ElementTree as ET

root = ET.fromstring("<menu><item>Tea</item><group><item>Cake</item></group></menu>")
ET.indent(root)
print(ET.tostring(root, encoding="unicode"))
# <menu>
#   <item>Tea</item>
#   <group>
#     <item>Cake</item>
#   </group>
# </menu>
```

### `iselement(value)`

Returns whether `value` is an `Element`.

### `ParseError`

The exception raised for malformed XML. It is a subclass of `SyntaxError`; catch it as `ET.ParseError`.

## ElementPath

`find`, `findall`, `iterfind` and `findtext` take a path in the ElementPath subset of XPath that Python supports:

| Syntax | Selects |
|--------|---------|
| `tag` | Child elements with this tag (`{uri}tag` for a namespace, `prefix:tag` with a `namespaces` map) |
| `*` | All child elements |
| `.` | The current element |
| `..` | The parent element |
| `//` | All descendants, as in `.//tag` |
| `a/b` | Children `b` of children `a` |
| `{*}tag`, `{}*`, `{uri}*` | Namespace wildcards: any namespace, no namespace, any tag in a namespace |
| `[@attr]` | Elements with the attribute |
| `[@attr='value']`, `[@attr!='value']` | Elements whose attribute has (or does not have) the value |
| `[tag]` | Elements with a child `tag` |
| `[tag='text']`, `[tag!='text']` | Elements with a child `tag` whose full text is (or is not) `text` |
| `[.='text']`, `[.!='text']` | Elements whose full text is (or is not) `text` |
| `[n]`, `[last()]`, `[last()-n]` | The element at a position among its siblings with the same tag (from 1) |

A path cannot start with `/` on an element (`SyntaxError`); on an `ElementTree` such a path is taken relative to the root.

```python
import xml.etree.ElementTree as ET

root = ET.fromstring("""
<library xmlns:x="http://example.com/x">
  <shelf name="sf">
    <book year="1965"><title>Dune</title></book>
    <book year="1969"><title>Ubik</title><x:note>reread</x:note></book>
  </shelf>
  <shelf name="crime">
    <book year="1934"><title>Murder on the Orient Express</title></book>
  </shelf>
</library>""")

print([b.findtext("title") for b in root.iter("book")])
print([b.findtext("title") for b in root.findall(".//book[@year='1969']")])   # ['Ubik']
print([s.get("name") for s in root.findall("shelf[book]")])                    # ['sf', 'crime']
print(root.find("shelf/book[2]/title").text)                                   # Ubik
print(root.find("shelf[last()]").get("name"))                                  # crime
print(root.find(".//title[.='Ubik']/..").get("year"))                          # 1969
print(root.findtext(".//x:note", namespaces={"x": "http://example.com/x"}))    # reread
print(root.findtext(".//{*}note"))                                             # reread
```

## Limits

- Nesting is capped at 1,000 levels, as in [scriptling.xml](https://scriptling.dev/okf/scriptling-libraries/utilities/xml.md): a deeper document raises `ParseError`, and a tree a script builds deeper than that (or one that contains itself) raises `RuntimeError` when it is serialized, searched or iterated.
- The tree `fromstring()` builds is charged to the interpreter's memory limit as it grows, and serialized output is checked against the value limit, so a large document raises `MemoryError` rather than exhausting memory.
- Long operations stop when the script is cancelled or times out.

## Python Compatibility

Supported:

- `Element`, `SubElement`, `ElementTree`, `fromstring`, `XML`, `fromstringlist`, `tostring`, `tostringlist`, `parse` (file-like objects), `indent`, `iselement` and `ParseError`.
- The `Element` API listed above, including slicing and subclassing, and the ElementPath subset in the table.
- Namespaces in `{uri}tag` form, with `ns0:`-style prefixes on output.
- `method="xml"`, `"html"` and `"text"`; encodings `"unicode"`, `"us-ascii"`, `"utf-8"` and `"iso-8859-1"`.

Not supported or different:

- No file access: `parse()`, `ElementTree(file=...)` and `write()` take file-like objects only, never paths.
- `iterparse`, `XMLParser`, `XMLPullParser`, `TreeBuilder`, `Comment`, `ProcessingInstruction`, `QName`, `dump`, `register_namespace`, `canonicalize` and the `default_namespace` and `parser` arguments are not provided.
- Comments and processing instructions are always dropped when parsing.
- Entities declared in a DTD are never expanded: a reference to one raises `ParseError`, where Python expands internal entities.
- `ParseError` messages come from Go's XML decoder and differ from expat's; the exception has no `code` or `position` attributes.
- Iterating with `iter()`, `iterfind()` or `itertext()` works on a snapshot taken when it starts, not live as Python's generators do.
- `repr()` of an element shows its address in Go form.

## See Also

- [scriptling.xml](https://scriptling.dev/okf/scriptling-libraries/utilities/xml.md): Dict-based XML `loads`/`dumps`
- [html.parser](https://scriptling.dev/okf/scriptling-libraries/text-processing/html.parser.md): Event-driven HTML parsing
- [io](https://scriptling.dev/okf/scriptling-libraries/text-processing/io.md): `StringIO` for `parse()` and `write()`
- [os](https://scriptling.dev/okf/scriptling-libraries/filesystem/os.md): Reading files, where the host allows it
