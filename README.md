# BMBJU SA — citation style

A [CSL 1.0](https://citationstyles.org/) citation style: **author–date citations in the text**, with an **alphabetically sorted, numbered bibliography**.

Written for M.Sc. dissertations in the Department of Biochemistry and Molecular Biology, Jahangirnagar University.

## What it produces

In text:

```
(Smith et al., 2015; Smith and Jones, 2015)
```

Bibliography — sorted alphabetically, then numbered, with `et al.` used only after six authors:

```
1.  Sondheimer, N., and Lindquist, S. (2000). Rnq1: an epigenetic modifier of
    protein function in yeast. Mol. Cell 5, 163-172.
```

Book chapters and whole books follow the same pattern:

```
King, S.M. (2003). Dynein motors: Structure, mechanochemistry and regulation.
In Molecular Motors, M. Schliwa, ed. (Weinheim, Germany: Wiley-VCH Verlag GmbH) pp.45-78.

Cowan, W.M., Jessell, T.M., and Zipursky, S.L. (1997). Molecular and Cellular
Approaches to Neural Development (New York: Oxford University Press).
```

## Install in Mendeley Cite

Mendeley Cite → **Citation Settings** → **Change citation style** → **Add a custom style**, then paste:

```
https://raw.githubusercontent.com/shadhin-ali002/bmbju-sa-citation-style/main/BMBJU_SA.csl
```

## Install in Zotero

Download `BMBJU_SA.csl`, then Settings → **Cite** → **+** and select the file.

## Bibliography paragraph formatting

A CSL style cannot set a word processor's paragraph indents — those belong to the
document. Apply these to the generated bibliography in Microsoft Word:

| Word dialog (Paragraph) | Value |
|---|---|
| Alignment | Justified |
| Indentation — Left | 0" |
| Indentation — Right | 0" |
| Special | Hanging, **By 0.3"** |
| Spacing — Before | 0 pt |
| Spacing — After | **3 pt** |
| Line spacing | Multiple, **1.15** |
| Font | Times New Roman, 12 pt |

The same settings through the Word object model, for scripting:

```
ParagraphFormat.Alignment        = 3        ' justified
ParagraphFormat.LeftIndent       = 21.6     ' 0.3"
ParagraphFormat.FirstLineIndent  = -21.6    ' hanging 0.3"
ParagraphFormat.RightIndent      = 0
ParagraphFormat.SpaceBefore      = 0
ParagraphFormat.SpaceAfter       = 3
ParagraphFormat.LineSpacingRule  = 5        ' wdLineSpaceMultiple
ParagraphFormat.LineSpacing      = 13.8     ' 1.15 x 12 pt
Font.Name = "Times New Roman" : Font.Size = 12
```

Note that Word's dialog shows a 0.3" hanging indent as **Left 0"** with **Special:
Hanging, By 0.3"**, while the object model stores it as `LeftIndent = 21.6` and
`FirstLineIndent = -21.6`. Both describe the same layout: the entry number sits at
the margin and every line of the entry text aligns 0.3" in.

```
1.  Abramson, J., Adler, J., Dunger, J., Evans, R., Green, T., Pritzel, A., et al.
    (2024). Accurate structure prediction of biomolecular interactions with
    AlphaFold 3. Nature 630, 493-500.
```

## Re-applying after a refresh

**Refreshing the bibliography resets all of the above.** Mendeley redraws the
bibliography whenever the style changes or "Update Bibliography" is used, and the
paragraph formatting reverts to its defaults. Apply the formatting **after** the
final refresh, and check it again before submitting.
