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

## Note on formatting

The style sets line spacing inside the CSL, but word processors apply their own
paragraph formatting to the generated bibliography. Set the font, line spacing and
paragraph spacing in your document **after** the final bibliography refresh —
refreshing the bibliography resets them.
