Language: en |  [ja](Home) | [zh](Home(zh))

# LuaTeX-ja wiki

LuaTeX-ja is a macro package to typeset Japanese texts using [Lua(La)TeX](https://www.luatex.org/).
A goal of this project is to provide an equal or superior typesetting system to [ASCII pTeX](https://asciidwango.github.io/ptex), which is a traditional standard Japanese TeX engine.

## Download

At this moment, there is no stable version.
You can download the latest versions from the [Git repository](https://github.com/luatexja/luatexja).

LuaTeX-ja is also available from the following archive and distributions:
   * [CTAN](https://www.ctan.org/tex-archive/macros/luatex/generic/luatexja)
   * [MiKTeX](https://miktex.org/packages/luatexja)
   * [TeX Live](https://www.tug.org/svn/texlive/trunk/Master/texmf-dist/tex/luatex/luatexja/)

Recent version of LuaTeX-ja requires the followings:
 * LuaTeX beta-1.10.0 or later
 * [luaotfload](https://github.com/latex3/luaotfload) package
 * luatexbase package
 * etoolbox, ltxcmds, pdftexcmds packages
The development is done in latest TeX Live (TeX Live 2023).

Also, three CMap files UniJIS2004-UTF32-{H,V} and Adobe-Japan1-UCS2 must be found by Kpathsea.
You can check this by `kpsewhich` command:
```
$ kpsewhich -format=cmap  UniJIS2004-UTF32-H
/opt/texlive/2023/texmf-dist/fonts/cmap/adobemapping/Adobe-Japan1-7/CMap/UniJIS2004-UTF32-H
$ kpsewhich -format=cmap  Adobe-Japan1-UCS2
/opt/texlive/2023/texmf-dist/fonts/cmap/adobemapping/mapping-resources-pdf/pdf2unicode/Adobe-Japan1-UCS2
```
   
## Documentation and talks

See [Documentation](Documentation) page.

## Support

**From LuaTeX-ja 20190926.0, Unicode block "General Punctuation" (U+2000--U+206F) are divided into character classes 4 and 9. Hence, if your old document contains a line**
```
\ltjsetparameter{jacharrange={-3,...}}
```
**this should be changed to**
```
\ltjsetparameter{jacharrange={-3,-9,...}}
```

If you have questions or recognize bugs/have feature requests,
we would like you to create an [issue](https://github.com/luatexja/luatexja/issues).