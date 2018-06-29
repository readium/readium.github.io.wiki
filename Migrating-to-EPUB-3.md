# Migrating to EPUB 3

### Abstract

### Introduction
EPUB has been around since 2007 when EPUB 2 became a recommendation of the IDPF.  While EPUB 2 was an excellent specification and provides support for some publishing needs, it was felt that it did not address digital publishing needs in several areas, including:

- Video and audio
- MathML
- JavaScript interactivity
- Improved accessability
- Richer navigation
- Fixed layout documents

So EPUB 3 was chartered in May of 2010 and became a reccomendation in 2011.  However, despite the spec becoming a recommendation 7 years ago, the vast majority of EPUB being produced these days (mid-2018) are still EPUB 2.  The intent of this white paper is to explore why this might be and to show why a migration to EPUB 3 makes sense in so many ways.

### Why Stay with EPUB 2?
So why do EPUB producers continue to use EPUB 3?  There are four primary reasons: momentum, sufficiency, compatibility and tools.  

- Momentum in that producers have a tooling and workflow for producing EPUB documents and do not see a compelling reason to change. 
- Sufficiency can be simply summarized by "if it ain't broke, why fix it"?  For many publishing workflows, EPUB 2 is sufficient - they don't **need** the additonal features and capabilities offered by EPUB 3. 
- Compatibility because not all EPUB readers fully support EPUB 3 so creating EPUBs that use the new features of EPUB 3 amy not even render in all readers.
- Tools that support creating EPUBs (e.g. InDesign, Sigil, BlueGriffon and others), but while most can export EPUB 3, it is not easy to create EPUBs that leverage the new features in EPUB 3. Further, EPUBCheck is used by essentially all publishers (as well as Amazon, Apple and B&N)to validate EPUBs.  But EPUBCheck is not yet compliant with the latest version of the EPUB specification.  However, the elements of the spec that are not yet being validated are relatively minor.

### Why Switch to EPUB 3?
So why should EPUB producers undertake the disruptive move to EPUB 3?  The short answer is to potentially offer a richer, more accessible book and to move beyond traditional long-format books and take advantage of the raft of features that were added to EPUB 3.x.  So what are those features that EPUB 3 enables?

#### Video and Audio Support
EPUB 3 is based on (X)HTML5 which has built-in support for audio and video via the <audio> and <video> elements. Most of the EPUB readers on the market support embedded audio and video.

#### JavaScript interactivity
EPUB 3 allows authors to embed JavaScript within an EPU which enables and almost endless variety of user interaction, graphics and other possibilities. 

#### Improved accessability
EPUB 3 (and its updated versions, 3.0.1, 3. and 3.2) has enabled a large number of enhancements (e.g. aria) to allow authors to produce far more accessible documents.  This allows access to many more potential consumers of an author's EPUB.

#### Richer navigation
EPUB 3 introduced an HTML-based table of contents (TOC).  This new TOC is required in EPUB 3 though an old-style NCX can also be included if desired (though discouraged).  Using HTML for the TOC allows authors to create beautiful, powerful TOCs.  This is not too critical in long-format novels, but is essential for any technical douments such text books.

#### Fixed layout documents
In EPUB 2, all content is laid out as reflowable content (just like a web page) which is then paginated (laid out on successive screens).  This is fine for long-format content, but there are many types of content that cannot be reflowed, such as children's picture books, cookbooks, forms, and other content where the position on the page is critical.

#### Richer Metadata
In addition to EPUB 2's support for the Dublin Core metadata, EPUB 3 adds extensible support for metadata.  The <meta> and <link> elements have been added, which provides a declarative term vocabulary association mechanism, as well as the ability to describe not only the Publication as a whole, but also individual resources and/or fragments within it.

## Appendicies

### Appendix A - EPUB 2 vs. EPUB 3 Features
The following table provides a summary of the key features added in EPUB 3. For more detailed information, please see the official IDPF document here as well as the links below.

|  Feature  | Comment |
|-------------|------------|
| HTML5 support | EPUB 3 still requires the XML serialization |
| SVG documents in the spine | IN EPUB 2, SVG documents had to be embedded in an XHTML page. However, support for this feature is limited. |
| Support for MathML | XHTML Content Documents support embedded [MATHML](http://www.idpf.org/epub/30/spec/epub30-contentdocs.html#refMathML) but limit its usage to a restricted subset of the full MathML markup language.|
| Fixed Layout | |
|Navigation | TOC is now required in HTML.  A NCX is still permitted but a TOC is a requirement |
| Accessibility | Most notably the inclusion of ARIA attributes for making dynamic content accessible  |
| Linking | The IDPF has established a registry of linking schemes. [EPUBCFI](http://www.idpf.org/epub/30/spec/epub30-changes.html#refEPUBCFI) is the first scheme added to the registry, and can be used for linking into, between and within Publications. Reading System support for this scheme is required.|
| Scripting | EPUB 3 Reading Systems may optionally support scripting, which was explicitly discouraged in EPUB 2. Scripted content must be identified as such in the package manifest [Publications30] |
| Audio and video | Support for  audio and video embedded via the HTML5 audio and video elements is strongly encouraged. Reading Systems should support at least one of the MP4/H.264 and WebM/VP8 video codecs. For audio,  MP3 support is required, MP4 support is recommended|
| Media overlays | This specification, EPUB Media Overlays 3.0, defines a usage of [SMIL] (Synchronized Multimedia Integration Language), the Package Document, the EPUB® Style Sheet, and the EPUB Content Document for representation of audio synchronized with the EPUB Content Document.|
| Added modules from CSS3 | EPUB 3 defines a profile of CSS based on CSS 2.1 with added modules from CSS3, whereas EPUB 2 was based on a specific subset of CSS 2. Refer to [EPUB Style Sheets](http://www.idpf.org/epub/30/spec/epub30-contentdocs.html#sec-css) for more information.|
| WOFF | EPUB 3 now requires Reading Systems to support both the OpenType and WOFF font formats for embedded fonts in conjunction with the CSS @font-face rules.
| Semantic Inflection | Addition of the epub:type attribute to semantic inflection|
| Content switching | Support has been simplified by having its  processing model defined so that it does not require document preprocessingPublication Metadata and Identity
| Resource Metadata | SSML, PLS pronunciation lexicons and CSS3 Speech for enhanced text-to-speech playback|
| Text-to-speech | Multiple features to assist Text-to-Speech (TTS) engines have been added. These include Package-level Pronunciation Lexicons, SSML attributes in XHTML Content Documents, and support for the CSS3 Speech Module. [ContentDocs30] |
| Reading System Object | The epubReadingSystem object provides an interface through which a Scripted Content Document can query information about a user's Reading System. The object exposes properties of the Reading System (its name and version), and provides the hasFeature method which can be invoked to determine which features it supports. |


#### Features that have been removed or deprecated:

|  Feature  | Comment |
|-------------|------------|
| DTBook | Now deprecated in favor of HTML and CSS markup for audio accessibility |
| Out-of-Line XML Islands | A controversial and ultimately unused feature |
| Triggers | The trigger element  provided declarative control of audio and video content (cf. EPUB 3.0.1 trigger element). Authors are advised to use the native controls provided by the [HTML] audio and video elements. |
| Bindings | EPUB no longer supports the use of bindings in the Package Document to provide an alternative scripted fallback for foreign resources embedded in an object element. The [HTML] object element's intrinsic fallback mechanism (embedded content) can be used to provide a Core Media Type fallback.|
| Tours | The Package Document schema no longer includes the tours element (which was deprecated in OPF 2.0.1) and dropped entirely in EPUB 3.|
| Filesystem Container | OCF 3.0 [OCF3] only defines a single-file (ZIP-based) container, and no longer defines a "Filesystem Container" abstraction. This change, along with new restrictions in Publications 3.0 restricting references to remote resources means that the only instantiation of an EPUB Publication defined at this time is the EPUB ZIP Container, and that EPUB files must in general contain all constituent parts of the Publication, with certain well-defined exceptions. For more info, please see the discussion [here](http://www.idpf.org/epub/30/spec/epub30-changes.html#sec-removals-filesystem-container). |
| Guide | Use of the optional guide element in the Package Document has been deprecated in favor of the EPUB Navigation Document landmarks feature. Refer to EPUB Navigation Documents [ContentDocs30] for more information.|
| NCX | The NCX has been superseded in favor of HTML-based (TOC.html) EPUB Navigation Documents.|
| 2.0.1 meta element | The meta element defined in [OPF2] has been obsoleted and replaced by the new meta element, but may be included as an optional repeatable child of the metadata element for forwards compatibility purposes.  |

### Appendix B - EPUB 3 Basics

