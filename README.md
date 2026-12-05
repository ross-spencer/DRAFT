---
progress:
  - first draft up to `### Standard signature files`
todo:
  - eight: add gzip (and to ffdev.info)
credits:
  - tnafrancesca <45238841+tnafrancesca@users.noreply.github.com>
  - David Clipsham <dclipsham@gmail.com>
  - Tyler Thorsted <t.thorsted@gmail.com>
---

# PRONOM signature development guide

# Table of contents

- [Introduction](#introduction)
- [Background](#background)
- [Syntax](#syntax)
- [Semantics](#semantics)
- [PRONOM syntax](#pronom-syntax)
- [PRONOM positions](#pronom-positions)
  - [Position examples](#position-examples)
- [PRONOM semantics](#pronom-semantics)
- [PRONOM signature files](#pronom-signature-files)
  - [XML](#xml)
  - [Standard signature files](#standard-signature-files)
  - [Container signature files](#container-signature-files)
- [Templates for DROID](#templates-for-droid)
  - [Standard signature files](#standard-signature-files)
  - [Container signature files](#container-signature-files)
- [Worked examples](#worked-examples)
  - [Standard signature example](#standard-signature-example)
  - [Container signature examples](#container-signature-examples)
  - [Container example two](#container-example-two)
- [Identification workflow](#identification-workflow)
- [Use in DROID](#use-in-droid)
- [Use in ROY](#use-in-roy)
- [Signature development utility](#signature-development-utility)
- [Cheatsheet](#cheatsheet)
  - [PRONOM terms, basic syntax and data model](#pronom-terms-basic-syntax-and-data-model)
- [What next?](#what-next)
- [Searching for a signature](#searching-for-a-signature)
- [Contributing to this guide](#contributing-to-this-guide)
- [Glossary](#glossary)
- [Credits](#credits)
- [Informative references](#informative-references)

<!-- via: https://luciopaiva.com/markdown-toc/ -->

## Introduction

Research into how to research and determine PRONOM style file format
signatures, for specific file formats, is an entire topic best covered by
other resources such as the [PRONOM Starter Pack][starter-1] and the recent
Carpentries Workshop ["Searching for a Signature"][searching-1].

Signatures, however, all need to be structured using the same rules, and
once created, they are stored in PRONOM, but then serialized to disk, for
use by tools such as DROID, Siegfried, and FIDO, into "signature files"; of
which there are two types, standard (or binary), and container.

_But what are the fundamental details about how to construct a signature
and a signature file? What does a signature, or either of the
signature files, look like?_

This document provides a low-level guide cribbed from various other resources;
see [informative references](#informative-references), that should help
you understand how to build both types of DROID signature files,
i.e., standard and container.

Once you know the fundamentals of a signature and how to create a
signature file, you can begin to think about creating your own tooling
to generate and store file format signatures for your own purposes.

[starter-1]: https://github.com/digital-preservation/PRONOM_Research/blob/main/Resources/Starter_Pack.md
[searching-1]: https://ffdev-info.github.io/searching-for-a-signature/

## Background

PRONOM has two types of file format signature, and file format signature
file:

* Standard (or binary) signatures.
* Container signatures.

Standard signatures can be used on all file types, be that text, binary,
"container," or everything in between; basically, anything a computer
looks at as a file. They are used to identify consistent patterns of
byte sequences in those files and then match them against metadata
records describing specific file formats.

Container signatures are more specialized, and if something is a
container file type, such as ZIP, OLE2, or GZIP, they can describe
a set of rules for interrogating the files and directories within those
containers and optionally matching them against a standard signature,
and then a metadata record describing a specific file format.

We will look at both types of signatures below and describe how to
construct them. Before that, we must talk about something called syntax.

## Syntax

Syntax is described in the written language as the set of rules that describe
how words and phrases are arranged to make well-formed sentences. Syntax is
one of the foundations of language and one of the keys to being able to express
oneself well.

In programming, syntax describes the way words and symbols are structured and
arranged to create functioning software. Similar to the written language,
programming syntax enables developers to express themselves in code and create
increasingly complex and nuanced pieces of software.

PRONOM uses a language which has a syntax. This syntax describes "file format
sequences" and the syntax is limited to a strict definition. The syntax is a
form of regular expression (regex) which is a method for identifying patterns.

> **NB.** _A useful spoken shortcut is to refer to PRONOM signatures as using
> PRONOM regular expression syntax, or PRONOM regex._

## Semantics

When _syntax_ is combined in written language, code, or in PRONOM, the result
is a structured set of words and symbols that take on _semantic_ meaning,
that is, you can read the combination of symbols and determine what they
describe or what they mean. In language the result might be a poem.
In PRONOM, the result is a set of instructions for identifying runs of
bytes at calculable positions in a file that must or must not exist.
If everything matches, we can say...

| *"* | *This file conforms to what is described in this signature's syntax. As such, this file is of the type described by this signature.* |
| ----: | :---- |

We refer to PRONOM's syntax and PRONOM's semantics as a file format signature,
and this is interchangeable with the term PRONOM regular expression, or
PRONOM regex.

## PRONOM syntax

PRONOM has the following syntax.

| Syntax element | Intended use | Example |
| ----- | ----- | ----- |
| Literal sequence | Just a plain signature sequence that appears as-is | A1B2C3D4 |
| Infinite wildcard: * | The following sequence will appear at any point further in the file | A1B2C3D4*E5F6A7B8 |
| Precise wildcard: {n} | The following sequence will appear after exactly the number of bytes specified | A1B2C3D4{4}E5F6A7B8 |
| Wildcard range: {m-n} | The following sequence will appear at some point between the number of bytes specified | A1B2C3D4{4-8}E5F6A7B8 |
| Either/Or: (a\|b) | The following sequence will be any of the sequences specified. Any number of sequences can be specified | A1B2C3D4(0D|0A|0D0A)E5 |
| Byte range \[a:b\] | The next byte will be within the range specified | A1B2C3D4\[A4:B0\]E5 |
| NOT sequence: \[\!a\] | The following byte value is not this byte | A1B2C3D4\[\!E5\]F6 |
| Wildcard with infinite range: {m-*} | The following sequence will appear minimally after the first value specified, but otherwise anywhere else in the file | A1B2C3D4{4-*}E5F6A7B8 |
| Single wildcard: ?? | The following byte may have any value. This is functionally equivalent to {1} | A1B2C3D4??E5F6A7B8 |
| NOT Byte range \[\!a:b\] | The next byte will not be within the range specified | A1B2C3D4\[\!A4:B0\]E5 |

## PRONOM positions

PRONOM signatures work from an offset at one of three positions:

* BOF: Beginning Of File - the signature sequence starts at, or near the
beginning of the file
* EOF: End Of File - the signature sequence starts at, or near the end
of the file
* VAR: Variable - the signature sequence may be found anywhere within the file
* Offset - the position, relative to the BOF, or EOF, where the sequence
begins. 0 is default, meaning no offset. Since an offset of 0 means
‘starting from the first byte’, an offset of 4 means ‘starting from the
5th byte’, or ‘after the 4th byte’
* Maximum Offset \- A further offset, relative to the initial Offset value
described above. The default is 0, meaning no further possible offset.

In PRONOM/DROID XML (below) BOF, EOF, and VAR are encoded in the "reference"
attribute as:

* `BOFoffset`
* `EOFoffset`
* `Variable` or left blank. i.e. without a `reference` attribute.

### Position examples

As an illustration, different positions and offsets can be read as follows:

* BOF, Offset 0, Maximum offset 0: The signature sequence starts at the very
beginning of the file
* BOF, Offset 4, Maximum offset 0: The signature sequence starts at exactly
position 0x04, the 5th byte
* BOF, Offset 0, Maximum offset 4: The signature sequence may start anywhere
within the first 5 bytes
* BOF, Offset 4, Maximum Offset 4: The signature sequence may start anywhere
from byte 5 through to byte 9
* EOF, Offset 4, Maximum Offset 0: The signature sequence ends exactly 4 bytes
from the end of the file
* EOF, Offset 4, Maximum Offset 4: The signature sequence may end anywhere
from 4 bytes to 8 bytes from the end of the file

> Syntax can also be used to describe offsets, e.g. using a precise
wildcard `{n}` or wildcard range: `{n-m}`:

| Syntax element | Intended use | Example |
| ----- | ----- | ----- |
| Wildcards at a beginning of a BOF sequence, or end of an EOF sequence | This is functionally equivalent to specifying Offset/Maximum Offset, however this is not recommended | {4}A1B2C3D4 or: {0-4}A1B2C3D4 |

## PRONOM semantics

As previously mentioned, PRONOM syntax is combined to create meaning.
That meaning is a set of instructions for identifying patterns of bytes that
must or must not exist in a file. If those patterns match, and they
are mapped correctly to a metadata record describing those patterns, we
can say those patterns belong to the thing described by the record, i.e.
a file format.

PRONOM signatures can be combined any way whatsoever. Usually they
will contain a literal sequence that always exists in a file, e.g. file (a)
might always begin with the text "DESKTOP PUBLISHING". Variable
sequences, or runs of unknown bytes are encoded in a PRONOM signature
using _wildcards_, e.g. file (a) might also contain a date, followed by more
known data "DESKTOP PUBLISHING <DATE WILDCARD> BY ACME".

PRONOM signatures can become highly expressive and are capable of
describing the structure of file formats with considerable precision.

Once PRONOM signatures are combined, we can begin to interpret their
semantics. A few basic examples are provided below:

| Bytestream | Sequence | Plain-language description |
| :---- | :---- | :---- |
| 00FFFE000001020000FFFF | `00(FFFE\|FFFF)0000{2}0000FFFF` | Look for 00 at the beginning of the sequence; then find either FFFE or FFFF; look for 0000 followed by two bytes of any value; the sequence then ends with 0000FFFF |
| 007f454c46020101000000 | `00{6}[01:09]000000` | Look for 00 at the beginning of the sequence; then six bytes of any value; look for a byte value within the lexical/numerical range 01 and 09 inclusive; the sequence then ends with 000000 |
| 000003000000474e550017 | `0000??000000{2-6}0017` | Look for 0000 at the beginning of the sequence followed by a single byte of any value; look for 000000 followed by two to six bytes of any value; the sequence ends with 0017 |

## PRONOM signature files

PRONOM signature files are currently described in
[Extensible Markup Language (XML)][xml-1]. While you might not write
XML yourself, or even look at it very often, knowing how the file
is structured helps you to debug issues and helps developers with the
process of creating software that implements these as standards.

[xml-1]: https://en.wikipedia.org/wiki/XML

### XML

[w3schools][w3schools-xml-1] provides a simple and effective introduction
to XML.

In the text below we will keep it simple, but refer to some aspects:

* Elements, surrounded by angle `<, >` brackets. are the primary structural
components of an XML file. There is always a single top-level element, a
_container_, and within that container are more pairs of elements
which can be nested, or not nested, depending on what is being described.
All elements have a label and come in pairs that open and close them.
Closing is done with a forward slash, so to open and close an element
with the label "tag", we would write: `<tag>content</tag>`.
* Attributes, are properties of elements, and appear in opening elements
only, e.g. `<tag attribute="i am an attribute">`.
* Values, are the contents of elements. Elements can contain other elements,
these are called leaves or children. Elements can also contain
alphanumeric characters depending on what is being modeled, e.g.
`<tag>these alphanumeric characters mean something</tag>`.

[w3schools-xml-1]: https://www.w3schools.com/xml/

### Standard signature files

A signature file's container element is `<FFSignatureFile>`. Two further
elements are used within a `<FFSignatureFile>` as containers that split
the file into two different sections:

* file format signatures, and
* metadata about those file format signatures

I.e. a mapping of metadata to the file format signature which enables a
one-to-many (1..*) mapping between metadata and file format signature, e.g.
in a case where multiple patterns are required to describe complex variants
of any particular file format.

An example in PRONOM might be Acrobat PDF/A - Portable Document Format
[(fmt/95))[https://pronom.nationalarchives.gov.uk/fmt/95]. Two
"InternalSignature" containers are used to describe two complex sets of
byte sequences as PRONOM regex. See: [fmt/95 on GitHub][fmt-95].

[fmt-95]: https://github.com/nationalarchives/pronom/blob/fc9cb4b2620cb2624eacac382bae602f69156b4a/signatures/fmt/95.json#L32-L80

The following table describes the primary elements of the XML file in more
detail.

| Type    | Name                          | Relations                              | Cardinality                                                                                                                                                                                       |                        |
|---------|-------------------------------|----------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------|
| Element | `InternalSignatureCollection` | Child of **`FFSignatureFile`**         | A collection of standard signatures as described in PRONOM                                                                                                                                        | Cardinality: 1         |
| Element | `InternalSignature`           | Child of `InternalSignatureCollection` | Describes sets of sequences specific to a PRONOM record and describes an internal ID to enable a mapping between `InternalSignature` and `FileFormat`                                             | Cardinality: 1 to many |
| Element | `FileFormatCollection`        | Child of **`FFSignatureFile`**         | A collection of descriptive metadata blocks, for each PUID described in PRONOM that also has a file format extension or a standard signature                                                      | Cardinality: 1         |
| Element | `FileFormat`                  | Child of `FileFormatCollection`        | Describes format name, PUID, extension. Child elements map this format record to an `InternalSignature`; optionally lists priorities over or under another identifier to prevent false-positives. | Cardinality: 1 to many |

Additional elements in the `<FileFormat>` section help tools link metadata
back to signatures, and provide mechanisms for resolving conflicts which
are commonly known as false-positives, e.g. a less-precise identification,
e.g. identifying XML over, or _as well as_ Scalable Vector Graphics (SVG)
which is written in XML.

| Type    | Name                                          | Relations                                                                                                                                              | Cardinality                                                                                                                                                                                       |                        |
|---------|-----------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------|
| Element | `InternalSignatureID` | Child of `FileFormat` | Connects file format metadata to internal signatures                                                                                                  | Cardinality: repeatable |
| Element | `Extension` | Child of `FileFormat`           | Provides extension metadata about a file format for "extension-only" identification                                                                    | Cardinality: repeatable |
| Element | `HasPriorityOverFileFormatID`                 | Child of `FileFormat` | Instructs tools to return this identification over another where it has to make a choice, uses `FileFormat ID` to resolve this | Cardinality: repeatable |

In XML this looks as follows:

> **NB.** _XML comments are used to provide further description._

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- Signature file namespace and metadata is important but none so more as
 the version here which helps DROID to list signature files in its
 graphical user interface.
-->
<FFSignatureFile xmlns="http://www.nationalarchives.gov.uk/pronom/SignatureFile" Version="1788527087" DateCreated="2026-09-03T12:22:45">
 <!-- Section 1: InternalSignatureCollection contains 1..* internal signatures
  associated with a file format.
 -->
 <InternalSignatureCollection>
  <InternalSignature ID="1">
   <ByteSequence Reference="BOFoffset" Sequence="" MinOffset="" MaxOffset=""/>
   <ByteSequence Reference="BOFoffset" Sequence="" MinOffset="" MaxOffset=""/>
  </InternalSignature>
  <InternalSignature ID="2">
   <ByteSequence Reference="BOFoffset" Sequence="" MinOffset="" MaxOffset=""/>
   <ByteSequence Reference="BOFoffset" Sequence="" MinOffset="" MaxOffset=""/>
  </InternalSignature>
  <InternalSignature ID="3">
   <ByteSequence Reference="BOFoffset" Sequence="" MinOffset="" MaxOffset=""/>
  </InternalSignature>
 </InternalSignatureCollection>
 <!-- Section 2: FileFormatCollection contains 1..* file format metadata
  sections and mappings to internal signatures with priorities, and
  file format extensions.
 -->
 <FileFormatCollection>
  <FileFormat ID="1" Name="FILE FORMAT NAME" PUID="CUSTOM/PUID" Version="V0" MIMEType="application/octet-stream">
   <InternalSignatureID>1</InternalSignatureID>
   <InternalSignatureID>2</InternalSignatureID>
   <Extension>ext</Extension>
  </FileFormat>
  <FileFormat ID="3" Name="FILE FORMAT NAME" PUID="CUSTOM/PUID" Version="V1" MIMEType="application/octet-stream">
   <InternalSignatureID>3</InternalSignatureID>
   <Extension>ext</Extension>
   <!-- A priority means that this record is selected by DROID if a file
    is also matched to one it has a priority over.
   -->
   <HasPriorityOverFileFormatID>1</HasPriorityOverFileFormatID>
  </FileFormat>
 </FileFormatCollection>
</FFSignatureFile>
```

### Container signature files

A container signature file's container element is `<ContainerSignatureMapping>`.
The `<ContainerSignatureMapping>` section contains three additional sections
which describe:

* A description of container signatures themselves, i.e. folders, files, and
byte sequences that make up a signature.
* Metadata about those signatures.
* And a special section used by tools like DROID to determine what container
files to try and match files against.

The primary elements of a container signature file are described in the
following table:

| Type    | Name                  | Relations                                | Cardinality                                                                                                                                                                              |                         |
|---------|-----------------------|------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------|
| Element | `ContainerSignatures` | Child of **`ContainerSignatureMapping`** | Describes a format, and consists of sets of files expected to be consistently found within that container type. Provides an Internal ID to link it to a PUID under File Format Mappings. | Cardinality 1 to many   |
| Element | `Description`         | Child of `ContainerSignatures`           | Short description of the container file format                                                                                                                                           | -Cardinality: 1         |
| Element | `File`                | Child of `ContainerSignatures`           | A list of file paths, and optional byte patterns specific to the file format being described.                                                                                            | Cardinality 1 to many   |
| Element | `FileFormatMappings`  | Child of **`ContainerSignatureMapping`** | A list of mappings between the ContainerSignature ID and PUID as it is found in PRONOM's signature file                                                                                  | Cardinality 1 to many   |
| Element | `FileFormatMapping`   | Child of `FileFormatMappings`            | Describes a one-to-one mapping between container signature ID and a PRONOM unique identifier                                                                                             | Cardinality one to many |
| Element | `TriggerPuids`        | Child of **`ContainerSignatureMapping`** | A list of PUIDs that will trigger an attempted container identification in DROID                                                                                                         | Cardinality 1 to many   |
| Element | `TriggerPUID`         | Child of `TriggerPuids`                  | Lists the PUIDs that will trigger container identification from DROID                                                                                                                    | Cardinality one to many |

In XML this looks as follows:

> **NB.** _XML comments are used to provide further description._

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ContainerSignatureMapping SchemaVersion="1.0" SignatureVersion="1">
 <!-- Section 1: ContainerSignatures contains all the information needed
  to navigate container file structures and identify files and folders.
 -->
 <ContainerSignatures>
  <ContainerSignature Id="1" ContainerType="OLE2">
   <Description>Container description</Description>
   <Files>
    <File>
     <!-- Path can be a file, or a directory (directories must be terminated
      with a forward slash `/`
     -->
     <Path>path/to/file</Path>
     <!-- Each file can be matched using DROID's primary standard signature
      mechanism. We do this here.
     -->
     <BinarySignatures>
      <InternalSignatureCollection>
       <InternalSignature ID="1">
        <ByteSequence Reference="BOFoffset" Sequence="" MinOffset="" MaxOffset="" />
       </InternalSignature>
      </InternalSignatureCollection>
     </BinarySignatures>
    </File>
   </Files>
  </ContainerSignature>
 </ContainerSignatures>
 <!-- Section 2: FileFormatMapping maps signatures above to a PRONOM
  unique identifier (PUID).
 -->
 <FileFormatMappings>
  <FileFormatMapping signatureId="1" Puid="dev/1"></FileFormatMapping>
 </FileFormatMappings>
 <!-- Section 3: Describes PUIDs that are matched by DROID to trigger
  container level identification.
 -->
 <TriggerPuids>
  <TriggerPuid ContainerType="OLE2" Puid="fmt/111"></TriggerPuid>
  <TriggerPuid ContainerType="ZIP" Puid="fmt/189"></TriggerPuid>
  <TriggerPuid ContainerType="ZIP" Puid="x-fmt/263"></TriggerPuid>
 </TriggerPuids>
</ContainerSignatureMapping>
```

> **NB.** _DROID and Siegfried always treat the standard signature file as
> the primary source of match metadata, i.e. Format Name and Version.
> The container signature file completes the link to that information
> so that it can be returned._

## Templates for DROID

The signature development utility hosted at [ffdev.info][ffdev-1] will help
you to construct file format signatures, but you might also want to try
making them by hand, especially if you want to make quite complex examples.
The following templates are provided to get you started.

[ffdev-1]: https://ffdev.info

### Standard signature files

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- Remember to increment the version number, e.g. use a UNIX Timestamp -->
<FFSignatureFile xmlns="http://www.nationalarchives.gov.uk/pronom/SignatureFile" Version="1788527087" DateCreated="2026-09-03T12:22:45">
 <InternalSignatureCollection>
  <!-- YOUR SIGNATURE BYTE SEQUENCES GO HERE IN AN INTERNAL SIGNATURE BLOCK -->
  <!-- YOUR SIGNATURE BYTE SEQUENCES GO HERE IN AN INTERNAL SIGNATURE BLOCK -->
  <!-- YOUR SIGNATURE BYTE SEQUENCES GO HERE IN AN INTERNAL SIGNATURE BLOCK -->
  <!--
  <InternalSignature ID="1" Specificity="Specific">
   <ByteSequence Reference="" Sequence="" MinOffset="" MaxOffset="" />
   <!- OPTIONAL: Additional sequences -!>
   <ByteSequence Reference="" Sequence="" MinOffset="" MaxOffset="" />
  </InternalSignature>
  -->
 </InternalSignatureCollection>
 <FileFormatCollection>
  <!-- YOUR SIGNATURE'S METADATA GOES HERE IN A FILE FORMAT BLOCK -->
  <!-- YOUR SIGNATURE'S METADATA GOES HERE IN A FILE FORMAT BLOCK -->
  <!-- YOUR SIGNATURE'S METADATA GOES HERE IN A FILE FORMAT BLOCK -->
  <!--
  <FileFormat ID="1" Name="" PUID="dev/1" Version="" MIMEType="">
   <InternalSignatureID>1</InternalSignatureID>
   <Extension>ext</Extension>
  </FileFormat>
  -->
 </FileFormatCollection>
</FFSignatureFile>
```

### Container signature files

Container signatures require both a container signature file, and a baseline
standard signature file.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ContainerSignatureMapping SchemaVersion="1.0" SignatureVersion="1">
 <ContainerSignatures>
  <ContainerSignature Id="1" ContainerType="OLE2">
   <Description>Container description</Description>
   <Files>
    <!-- YOUR IDENTIFICATION DATA GOES IN A FILE BLOCK WITH OPTIONAL BYTE SEQUENCES -->
    <!-- YOUR IDENTIFICATION DATA GOES IN A FILE BLOCK WITH OPTIONAL BYTE SEQUENCES -->
    <!-- YOUR IDENTIFICATION DATA GOES IN A FILE BLOCK WITH OPTIONAL BYTE SEQUENCES -->
    <!--
    <File>
     <Path>path/to/file</Path>
     <BinarySignatures>
      <InternalSignatureCollection>
       <InternalSignature ID="1">
        <ByteSequence Reference="" Sequence="" MinOffset="" MaxOffset="" />
       </InternalSignature>
      </InternalSignatureCollection>
     </BinarySignatures>
    </File>
    -->
   </Files>
  </ContainerSignature>
 </ContainerSignatures>
 <FileFormatMappings>
  <!-- YOUR SIGNATURE'S MAPPING GOES IN A FILE FORMAT MAPPING BLOCK WITH PUID MATCHING THE STANDARD SIGNATURE FILE -->
  <!-- YOUR SIGNATURE'S MAPPING GOES IN A FILE FORMAT MAPPING BLOCK WITH PUID MATCHING THE STANDARD SIGNATURE FILE -->
  <!-- YOUR SIGNATURE'S MAPPING GOES IN A FILE FORMAT MAPPING BLOCK WITH PUID MATCHING THE STANDARD SIGNATURE FILE -->
  <!--
  <FileFormatMapping signatureId="1" Puid="dev/1"></FileFormatMapping>
  -->
 </FileFormatMappings>
 <TriggerPuids>
  <!-- THERE IS NO NEED TO MODIFY THE TRIGGER PUIDS -->
  <!-- THERE IS NO NEED TO MODIFY THE TRIGGER PUIDS -->
  <!-- THERE IS NO NEED TO MODIFY THE TRIGGER PUIDS -->
  <TriggerPuid ContainerType="OLE2" Puid="fmt/111"></TriggerPuid>
  <TriggerPuid ContainerType="ZIP" Puid="fmt/189"></TriggerPuid>
  <TriggerPuid ContainerType="ZIP" Puid="x-fmt/263"></TriggerPuid>
 </TriggerPuids>
</ContainerSignatureMapping>
```

#### Standard signature file for container identification

```xml
<?xml version="1.0" encoding="UTF-8"?>
<FFSignatureFile xmlns="http://www.nationalarchives.gov.uk/pronom/SignatureFile" Version="1788527087" DateCreated="2026-09-03T12:22:45">
 <InternalSignatureCollection>
  <!-- ZIP Format (x-fmt/263) byte sequences -->
  <InternalSignature ID="2" Specificity="Specific">
   <ByteSequence Reference="BOFoffset" Sequence="504B0304" MinOffset="0" MaxOffset="4" />
   <ByteSequence Reference="EOFoffset" Sequence="504B01" MinOffset="61" MaxOffset="65565" />
   <ByteSequence Reference="EOFoffset" Sequence="504B0506" MinOffset="0" MaxOffset="65535" />
  </InternalSignature>
  <!-- Microsoft 00XML (fmt/189) byte sequences -->
  <InternalSignature ID="3" Specificity="Specific">
   <ByteSequence Reference="BOFoffset" Sequence="504B0304" MinOffset="0" MaxOffset="0" />
   <ByteSequence Reference="BOFoffset" Sequence="5B436F6E74656E745F54797065735D2E786D6C20A2" MinOffset="4" MaxOffset="30" />
   <ByteSequence Reference="EOFoffset" Sequence="504B0102" MinOffset="0" MaxOffset="65535" />
   <ByteSequence Reference="EOFoffset" Sequence="504B0506" MinOffset="0" MaxOffset="65535" />
  </InternalSignature>
  <!-- OLE2 (fmt/111) byte sequences -->
  <InternalSignature ID="4" Specificity="Specific">
   <ByteSequence Reference="BOFoffset" Sequence="D0CF11E0A1B11AE1" MinOffset="0" MaxOffset="0" />
   <ByteSequence Reference="BOFoffset" Sequence="FEFF" MinOffset="0" MaxOffset="20" />
  </InternalSignature>
  <!-- GZIP (x-fmt/266) byte sequence -->
  <InternalSignature ID="5" Specificity="Specific">
   <ByteSequence Reference="BOF" Sequence="1F8B08" MinOffset="0" MaxOffset="0"></ByteSequence>
  </InternalSignature>
 </InternalSignatureCollection>
 <FileFormatCollection>
  <!-- YOUR SIGNATURE'S METADATA GOES HERE IN A FILE FORMAT BLOCK PUID MATCHING THAT OF THE CONTAINER FILE -->
  <!-- YOUR SIGNATURE'S METADATA GOES HERE IN A FILE FORMAT BLOCK PUID MATCHING THAT OF THE CONTAINER FILE -->
  <!-- YOUR SIGNATURE'S METADATA GOES HERE IN A FILE FORMAT BLOCK PUID MATCHING THAT OF THE CONTAINER FILE -->
  <!--
   <FileFormat ID="1" Name="Development Signature" PUID="dev/1" Version="1.0" MIMEType="application/octet-stream">
   <Extension>ext</Extension>
   </FileFormat>
  -->
  <FileFormat ID="2" Name="ZIP Format" PUID="x-fmt/263" Version="" MIMEType="application/zip">
   <InternalSignatureID>2</InternalSignatureID>
   <Extension>zip</Extension>
  </FileFormat>
  <FileFormat ID="3" Name="Microsoft Office Open XML" PUID="fmt/189" Version="" MIMEType="application/octet-stream">
   <InternalSignatureID>3</InternalSignatureID>
  </FileFormat>
  <FileFormat ID="4" Name="OLE2 Compound Document Format" PUID="fmt/111" Version="" MIMEType="application/octet-stream">
   <InternalSignatureID>4</InternalSignatureID>
  </FileFormat>
  <FileFormat ID="5" Name="GZIP" PUID="x-fmt/266" Version="" MIMEType="application/gzip">
   <InternalSignatureID>5</InternalSignatureID>
  </FileFormat>
 </FileFormatCollection>
</FFSignatureFile>
```

## Worked examples

### Standard signature example

Here is a real-world signature example taken from PRONOM, described without
a signature file's structure:

|             |                                                      |
|-------------|------------------------------------------------------|
|  name       | [JPEG 1.00][fmt/42 - JPEG 1.00]                      |
|  position   | Absolute from BOF                                    |
|  offset     | 0                                                    |
|  value      | `FFD8FFE0{2}4A464946000100(00\|01\|02)`              |
|  position   | Absolute from EOF                                    |
|  offset     | 0                                                    |
|  max offset | 65536                                                |
|  value      | `FFD9`                                               |
|  priority over | [Raw JPEG Stream (fmt/41)][fmt/41 - Raw JPEG Stream] |

[fmt/42 - JPEG 1.00]: https://pronom.nationalarchives.gov.uk/fmt/42
[fmt/41 - Raw JPEG Stream]: https://pronom.nationalarchives.gov.uk/fmt/41


And described as a signature file:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<FFSignatureFile xmlns="http://www.nationalarchives.gov.uk/pronom/SignatureFile" Version="1796111285" DateCreated="2026-09-03T12:22:45">
 <InternalSignatureCollection>
  <InternalSignature ID="66" Specificity="Specific">
   <ByteSequence Reference="BOFoffset" Sequence="FFD8FFE0????4A464946000100[00:02]"/>
   <ByteSequence Reference="EOFoffset" Sequence="FFD9{0-65536}"/>
  </InternalSignature>
 </InternalSignatureCollection>
 <FileFormatCollection>
  <FileFormat ID="667" MIMEType="image/jpeg" Name="JPEG File Interchange Format" PUID="fmt/42" Version="1.00">
   <InternalSignatureID>66</InternalSignatureID>
   <Extension>jfi</Extension>
   <Extension>jfif</Extension>
   <Extension>jif</Extension>
   <Extension>jpe</Extension>
   <Extension>jpeg</Extension>
   <Extension>jpg</Extension>
   <HasPriorityOverFileFormatID>670</HasPriorityOverFileFormatID>
  </FileFormat>
 </FileFormatCollection>
</FFSignatureFile>
```

### Container signature examples

ZIP and OLE2 are included below but the mechanism is the same for either. For
GZIP, just ensure that there is an `<InternalSignature>` and corresponding
`<ByteSequence>` and remove the `<Path></Path>` elements within
the `<File>` description.

#### Container example one

|                 |                                   |
|-----------------|-----------------------------------|
|  name           | [SIARD 2.2][fmt/1777 - SIARD 2.2] |
|  container type | zip                               |
|  path           | `header/siardversion/2.2/`        |

[fmt/1777 - SIARD 2.2]: https://pronom.nationalarchives.gov.uk/fmt/1777

Standard signature file with trigger metadata and identification
metadata for SIARD:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<FFSignatureFile xmlns="http://www.nationalarchives.gov.uk/pronom/SignatureFile" Version="1796111285" DateCreated="2026-09-03T12:22:45">
 <InternalSignatureCollection></InternalSignatureCollection>
 <FileFormatCollection>
  <FileFormat ID="2627" Name="SIARD (Software-Independent Archiving of Relational Databases)" PUID="fmt/1777" Version="2.2">
   <Extension>siard</Extension>
  </FileFormat>
 </FileFormatCollection>
</FFSignatureFile>
```

Container signature file for SIARD:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ContainerSignatureMapping SchemaVersion="1.0" SignatureVersion="1">
 <ContainerSignatures>
  <ContainerSignature ContainerType="ZIP" Id="31030">
   <Description>SIARD 2.2</Description>
   <Files>
    <File>
     <Path>header/siardversion/2.2/</Path>
    </File>
   </Files>
  </ContainerSignature>
 </ContainerSignatures>
 <FileFormatMappings>
  <!--  SIARD - Software-Independent Archiving of Relational Databases v2.2(ZIP)-->
  <FileFormatMapping Puid="fmt/1777" signatureId="31030"/>
 </FileFormatMappings>
 <TriggerPuids>
  <TriggerPuid ContainerType="OLE2" Puid="fmt/111"></TriggerPuid>
  <TriggerPuid ContainerType="ZIP" Puid="fmt/189"></TriggerPuid>
  <TriggerPuid ContainerType="ZIP" Puid="x-fmt/263"></TriggerPuid>
 </TriggerPuids>
</ContainerSignatureMapping>
```

### Container example two

|                 |                                       |
|-----------------|-----------------------------------    |
|  name           | [Excel 5.0/95][fmt/59 - Excel 5.0/95] |
|  container type | ole2                                  |
|  path           | `Book`                                |
|  byte sequences | yes                                   |
|  position       | Absolute from BOF                     |
|  offset         | 0                                     |
|  value          | `0908*00050500`                       |
|  priority over  | [OLE2][fmt/111 - OLE2]                |

[fmt/59 - Excel 5.0/95]: https://pronom.nationalarchives.gov.uk/fmt/59
[fmt/111 - OLE2]: https://pronom.nationalarchives.gov.uk/fmt/111

Standard signature file with trigger metadata and identification
metadata for Microsoft Excel 5.0/95:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<FFSignatureFile xmlns="http://www.nationalarchives.gov.uk/pronom/SignatureFile" Version="1796111285" DateCreated="2026-09-03T12:22:45">
 <InternalSignatureCollection></InternalSignatureCollection>
 <FileFormatCollection>
  <FileFormat ID="682" MIMEType="application/vnd.ms-excel" Name="Microsoft Excel 5.0/95 Workbook (xls)" PUID="fmt/59" Version="5/95">
   <Extension>xls</Extension>
   <Extension>xlw</Extension>
   <HasPriorityOverFileFormatID>767</HasPriorityOverFileFormatID>
  </FileFormat>
 </FileFormatCollection>
</FFSignatureFile>

```

Container signature file for Microsoft Excel 5.0/85:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ContainerSignatureMapping SchemaVersion="1.0" SignatureVersion="1">
 <ContainerSignatures>
  <ContainerSignature ContainerType="OLE2" Id="2000">
   <Description>Microsoft Excel 5.0/95 OLE2</Description>
   <Files>
    <File>
     <Path>Book</Path>
     <BinarySignatures>
      <InternalSignatureCollection>
       <InternalSignature ID="2000">
        <ByteSequence Reference="BOFoffset" Sequence="0908*00050500"/>
       </InternalSignature>
      </InternalSignatureCollection>
     </BinarySignatures>
    </File>
   </Files>
  </ContainerSignature>
 </ContainerSignatures>
 <FileFormatMappings>
  <!-- Microsoft Excel 5.0/95 (OLE2)-->
  <FileFormatMapping Puid="fmt/59" signatureId="2000"/>
 </FileFormatMappings>
 <TriggerPuids>
  <TriggerPuid ContainerType="OLE2" Puid="fmt/111"></TriggerPuid>
  <TriggerPuid ContainerType="ZIP" Puid="fmt/189"></TriggerPuid>
  <TriggerPuid ContainerType="ZIP" Puid="x-fmt/263"></TriggerPuid>
 </TriggerPuids>
</ContainerSignatureMapping>
```

## Identification workflow

Trigger PUIDs in the container signature file allow tools to fork its
identification workflow between either standard identification and container
identification. Diagrammatically, this looks as follows.

```mermaid
flowchart TD
    input["Input file"] --> identify["Identify Container Object"]
    identify --> ole2{"OLE2 File (fmt/111)"}
    ole2 -->|Yes| matchContainer["Match against container signatures"]
    ole2 -->|No| zip{"ZIP File (x-fmt/263)"}
    zip -->|Yes| matchContainer
    zip -->|No| ooxml{"OOXML (fmt/198)"}
    ooxml -->|Yes| matchContainer
    ooxml -->|No| matchStandard["Match standard signatures"]
    matchContainer --> matchC["Match paths (OLE2/ZIP), and/or bytesequences (OLE2/ZIP/GZIP)"]
    matchStandard --> matchS["Match bytesequences (all other files)"]
    matchC --> return["Return identification"]
    matchS --> return
```

## Use in DROID

DROID has two directories for signature files under the following location:

* `USER\_HOME/.droid6/`

The directories are:

* `signature\_files` for standard signature files.
* `container\_sigs` for container signature files.

Standard signature files must be placed in `signature\_files` and container
signature files must be placed in `container\_sigs`.

They can be configured for use from the graphical user interface.

> **NB.** _DROID can also be controlled from the command line but it is
> better to use the DROID documentation about how to do this.
> The command line can use relative and absolute import paths
> using the `-Ns` and `-Nc` flags for standard, and container
> signature files, respectively._

## Use in ROY

Roy is Siegfried's companion tool and allows you to customize the
signature files you are using. A simple command to add a standard
and container signature file to the existing defaults is:

```bash
./roy build \
 -noreports \
 -extend /path/to/your/signature/file.xml \
 -extend /path/to/your/container/signature/file.xml
```

More information is available in the [Siegfried/Roy wiki][roy-wiki-1].

[roy-wiki-1]: https://github.com/richardlehane/siegfried/wiki/Building-a-signature-file-with-ROY#pronom-signature-development

## Signature development utility

The signature development utility makes it easier to create signature
files by abstracting away the need to write XML. You can find the utility
online at [ffdev.info](https://ffdev.info/).

The utility also incorporates an entirely client side build (WASM) of Roy
and Siegfried so that you can try signatures out in a singular signature
development environment.

## Cheatsheet

### PRONOM terms, basic syntax and data model

#### Offset markers

**BOF** \= Beginning of File.

**EOF** \= End of File. Var \= Variable (anywhere in the file)

**Offset/Max Offset** \= Exact or positional range in which a signature starts

#### Wildcards

**??** \= single wildcard byte, e.g. `AB??C3`

**\\*** \= 0-many wildcard bytes, e.g `BC*D4`

**{n}** \= specific number of wildcard bytes, e.g. `A2{5}F3`

**{n-n}** \= range of wildcard bytes, e.g. `4D{0-12}E4`

#### Byte range

**\[hh:hh\]** \= single byte value between range, e.g `[00:FA]`

#### Either/or

**(hhhh|hhhh|hh)** \= either/any or these byte values,
e.g. `(0D|0A|0D0A)`

#### Not

**\[\!hh\]** \= anything except this byte value, e.g. `ABCD[!01]E1`

## What next?

This reference document will hopefully help all its readers and consumers
to write their own signature files. Hopefully you will find it useful.

Beyond creating single-purpose signature files, you can write tooling
that implements PRONOM signature file structures which can then be
reused in tools like DROID/Siegfried/FIDO.

The signature development utility is one example, but there are also
worked examples writing signature files from resources
[such as Wikidata][wddroidy-1].

The point of raising these as ideas is that between PRONOM which has
provided the model and syntax to follow, and tools like DROID and
Siegfried, the Digital Preservation community has a distributed
and decentralized resource that can enable the federation of
registry information and format identification.

Beyond that, PRONOM has opted to model signatures based on
identifying the broad concept of file format; it does so by identifying
unique byte patterns in a bytestream -- you can take this idea further --
if any unique set of patterns can be identified in a bytestream they
can be identified using PRONOM syntax and actuated in tools like DROID.
The easiest rendition of this is to think about identifying file format
"features", e.g. patterns that describe codec, compression, encryption,
password protection, and so on. If a feature is encoded consistently
across all examples of a file format it can be identified. This
can be a powerful application of PRONOM-like signatures.

So, beyond working on making PRONOM even better, what's next?

Think about:

* creating new identifications for different aspects of a file format, e.g
file format characteristics.
* writing your own signature files from different resources and
federating them.
* automatically generating signature files from your own tools.

And have a think about what else you might be able to do with this
technology.

[wddroidy-1]: https://github.com/ffdev-info/wddroidy

## Searching for a signature

For a deeper understanding of the signature development process
take a look at the iPRES workshop
[Searching for a Signature: a File Format Identification Workshop][search-1].
And the workshop's [additional resources][add-1].

[search-1]: https://ffdev-info.github.io/searching-for-a-signature/
[add-1]: https://ffdev-info.github.io/searching-for-a-signature/additional.html

## Contributing to this guide

All contributions to this low-level guide on PRONOM's syntax and DROID's
signature files are welcome. If something needs adding, expanding on,
or clarifying, please do not hesitate to ask, create an issue,
or create a pull request providing the information
that can be added to this guide.

## Glossary

Binary
: Counting system with all numbers represented using two numbers (Base2)
i.e. a zero or one. Binary provides a simple mechanism by which all
information on a computer can be encoded and transmitted.

Bytes
: 8 binary digits (8-bits) are called a byte. A byte became a unit we
have understood computers by early on in the standardisation of computing. A
byte represents 256 values and a single Latin character, or
number can be represented as a byte.

Bytestream
: A bytestream is any given length of contiguous bytes. A file, end-to-end
could be considered a bytestream.

False-positive / synonym collision
: A false-positive is an incorrect identification for something, e.g.
a an email containing a logo created using Scalable Vector Graphics being
identified as Scalable Vector Graphics and an email format, where it
should only resolve to the latter, i.e. an email. **Synonym:** collision.

File format identification tool, e.g. DROID Siegfried, FIDO
: A file format identification tool has the ability to read digital files
and understand their structure to determine a file format identification.
DROID, Siegfried, and FIDO all make use of PRONOM signatures where other
tools like Linux's File utility have their own structure and syntax.

File format signature
: A file format signature is a PRONOM regular expression that describes
the anticipated byte sequences and variations that describe a specific
file format, e.g. OLE2 begins with the signature `D0CF11E0`.
**Synonym:** magic number,

Gzip
: A compression scheme/file format for singular bytestreams. Other files
might be distributed as a GZIP file to save space, and to speed-up
transmission times.

Literal
:  A fixed constant that appears in an otherwise variable bytestream.

Priority
: A determination that one thing takes precedence over another, e.g. if
a file identifies as Scalable Vector Graphics (SVG), AND XML, SVG takes
priority over XML because it is the more specific file format identification.

PUID
: "PRONOM unique identifier" (PUID) is an identifier given to objects
identified by PRONOM to make it easier to link to this decentralized
source of information.

Ole2
: "Object Link Embedding 2" (OLE2) is a file format designed by Microsoft
that has features similar to a fully-functional file system. Microsoft
and some other vendors made it a foundation for their own file formats in
the 90s, e.g. famously the formats written by the Microsoft Office
productivity suite.

PRONOM regex
: A declarative programming language that provides syntax and semantics
instructing tools like DROID how to match regex instructions within
a file format's bytestream.

Regex
: Regular Expressions (regex) are a form of declarative programming
language that describes how its own structures should match against
alphanumeric streams of bytes. The language describes sets of characters
and provides users with the ability to declare variable sequences as
optional, variable, or even assert that something should not be there.
 **Related:** PRONOM regular expression, PRONOM regex.

Semantics
: Describes the meaning of a given set of instructions.

Syntax
: Defines the set of symbols and rules for combining instructions within
a programming language to achieve a desired outcome.

Wildcard
: A symbol or sequence of symbols used to represent an unknown value
that should appear in a specific position, or an entire set of unknown
or variable values occupying an unspecified set of positions.

Zip
: A compression format for a single, or set of files. A zip file is a
container or "aggregate" that can store information about files and
directories that can be retrieved and stored on a file system as-was
compressed originally.

## Credits

The opportunity to develop this guide came from having worked through
a lot of the different challenges of signature development in different
contexts from the PRONOM catch-up calls to developing resources for
different workshops with the team.

A lot of this content is cribbed from some of my own resources, but a lot
of other's resources as well, so credits go to the PRONOM team and
honorary team across the years of David, Francesca, and Tyler.

With acknowledgement to everyone else who has contributed to
PRONOM and its increasing knowledge base over the years.

## Informative references

| Title                                                       | Reference  |
|-------------------------------------------------------------|------------|
| DROID website                                               | [https://github.com/digital-preservation/droid][ref-droid] |
| Siegfried website                                           | [https://github.com/richardlehane/siegfried][ref-siegfried] |
| Siegfried wiki                                              | [https://github.com/richardlehane/siegfried/wiki][ref-siegfried-wiki] |
| Creating DROID compatible signatures form Wikidata          | [https://github.com/ffdev-info/wddroidy][ref-wddroidy] |
| Building PRONOM signatures from JSONID                      | [https://exponentialdecay.co.uk/blog/declarative-all-the-way-down-building-pronom-signatures-with-jsonid/][ref-jsonid] |
| Simplifying DROID syntax                                    | [https://exponentialdecay.co.uk/blog/simpledroid-completing-the-circle/][ref-simpledroid] |
| What is a container signature?                              | [https://openpreservation.org/blogs/droid-container-signature-files-what-they-are-and-how-to-create-them-a-template-and-an-example-or-few/][ref-container-signature] |
| Searching for a signature: a format identification workshop | [https://ffdev-info.github.io/searching-for-a-signature/][ref-searching-signature] |
| Searching for a signature: PRONOM syntax                    | [https://ffdev-info.github.io/searching-for-a-signature/005-pronom-syntax.html][ref-pronom-syntax] |
| Original DROID signature file technical document            | [https://www.nationalarchives.gov.uk/aboutapps/fileformat/pdf/automatic_format_identification.pdf][ref-droid-technical] |
| Unix timestamp generator                                    | [https://www.unixtimestamp.com/][ref-unix-timestamp] |

[ref-droid]: https://github.com/digital-preservation/droid
[ref-siegfried]: https://github.com/richardlehane/siegfried
[ref-siegfried-wiki]: https://github.com/richardlehane/siegfried/wiki
[ref-wddroidy]: https://github.com/ffdev-info/wddroidy
[ref-jsonid]: https://exponentialdecay.co.uk/blog/declarative-all-the-way-down-building-pronom-signatures-with-jsonid/
[ref-simpledroid]: https://exponentialdecay.co.uk/blog/simpledroid-completing-the-circle/
[ref-container-signature]: https://openpreservation.org/blogs/droid-container-signature-files-what-they-are-and-how-to-create-them-a-template-and-an-example-or-few/
[ref-searching-signature]: https://ffdev-info.github.io/searching-for-a-signature/
[ref-pronom-syntax]: https://ffdev-info.github.io/searching-for-a-signature/005-pronom-syntax.html
[ref-droid-technical]: https://www.nationalarchives.gov.uk/aboutapps/fileformat/pdf/automatic_format_identification.pdf
[ref-unix-timestamp]: https://www.unixtimestamp.com/
