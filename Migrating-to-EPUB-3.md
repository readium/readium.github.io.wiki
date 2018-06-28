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

### EPUB 2 vs. EPUB 3 Features
The following table provides a summary of the key features supported by EPUB 2 and 3. For more detailed information, please see the official IDPF document here.

|  EPUB 2  | EPUB 3 | Comment |
|:-------------:|:-------------:|:------------:|
| epubsecrets  | [http://epubsecrets.com/](http://epubsecrets.com/) | English |
|   |  |  |
|   |  |  |
|   |  |  |
|   |  |  |

## Appendicies

### Appendix A - EPUB 3 Basics
