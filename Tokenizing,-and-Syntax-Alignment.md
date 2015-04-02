Once we have an XML version of an edition, we need to do two things; these are separate activities:

1. Tokenize the edition for syntax.
1. Align, via an ORCA collection, those syntax-tokens with the tokens in a syntactic analysis.

This is the case because the Perseus Treebank will, for example, split `οὔτε` into two tokens, `οὔ` and `τε`.

urn:cite:fu:syntax123

We want the following fields for the syntax-tokenization:

| field | value |
|-------|-------|
| sequence | 6941 |
| CITE URN | urn:cite:fuClassics:synTok_tlg0085_tlg003_fu.6941 |
| CTS URN | urn:cts:greekLit:tlg0085.tlg003.fu:1071@ἁγὼ[1] | 
| Surface Form | ἁγὼ |

For alignment, we want:

| field | value |
|-------|-------|
| sequence| 6941 |
| CITE URN | urn:cite:fuClassics:synTok_tlg0085_tlg003_fu.6941 |
| ORCA URN | urn:cite:fuClassics:syntaxOrca.2344 |

From a merge of these two, we get the file necessary for generating an Analytical Exemplar.

The sequence needs to be:

1. Generate syntax-tokens from XML.
1. Interleave additional analysis based on the syntax file.
1. Generate ORCA URNs with a new sequence.
