Language: [en](Home(en)) | ja | [zh](Home(zh))

# LuaTeX-ja プロジェクト wiki

Lua(La)TeX を用いて pTeX 同様の日本語処理を行うマクロの作成を目的としたプロジェクトです．ライセンスは modified BSD です．
 * 発端は [TeX forum: 「LuaTeX で日本語」](http://oku.edu.mie-u.ac.jp/tex/mod/forum/discuss.php?d=627) です．
 * 元々は https://osdn.net/projects/luatex-ja でホストしていましたが，OSDN へのアクセスが不安定なので，GitHub に移行作業をしています．**まだこの Wiki は構築中です**
 
## ダウンロード

現在のところ，開発版のみが存在します．そのため，仕様はまだ固まっていないことにご留意下さい．
 * [master ブランチのスナップショット (zip)](https://github.com/luatexja/luatexja/archive/refs/heads/master.zip)．開発は通常別ブランチを切って行っておりますので，「最新版」ではないことに注意して下さい．開発が一段落するごとに更新されます．
 * 以下のアーカイブ，およびディストリビューションにも収録されています．これらは上の master ブランチのスナップショットと合わせて更新されていく予定です．
   * [CTAN](https://www.ctan.org/tex-archive/macros/luatex/generic/luatexja)
   * [MiKTeX](https://miktex.org/packages/luatexja)
   * [TeX Live](https://www.tug.org/svn/texlive/trunk/Master/texmf-dist/tex/luatex/luatexja/)

## 使い方

[LuaTeX-ja の使い方](LuaTeX-jaの使い方) に基本的な事項が書いてあります．さらに詳しい使い方はマニュアルをご覧下さい（ソースアーカイブ同梱，もしくは [Documentation](Documentation) から）．

## 文書類

[Documentation](Documentation) をご覧下さい．

## サポート

バグ報告や要望は [issue](https://github.com/luatexja/luatexja/issues) の登録をお願いします．

## リンク
 * [ASCII Nihongo TeX (Publishing TeX)](https://asciidwango.github.io/ptex/)
 * [LuaTeX home page](https://www.luatex.org/),
   [その Git リポジトリ](https://gitlab.lisn.upsaclay.fr/texlive/luatex)
 * [LuaTeX wiki](https://wiki.luatex.org/)
 * [LuaTeX](https://texwiki.texjp.org/LuaTeX)（TeX Wiki 内のページ）
 * [luajalayout パッケージ](https://kmaeda.net/kmaeda/tex/luajalayout/), [luafontcomp パッケージ](https://kmaeda.net/kmaeda/tex/luafontcomp/)（前田一貴さん）
 * [思わず Lua で LaTeX してみた](http://zrbabbler.sp.land.to/lualatexlua.html)（ZRさんによる解説）
 * [luaums.sty](https://okumuralab.org/tex/mod/forum/discuss.php?d=378)（北川による実験マクロ，旧式）
 * [TeX Forum での議論（koTeXは日本語LuaTeXへの先導役になるか？）](https://okumuralab.org/tex/mod/forum/discuss.php?d=485)
 * [luaotfload パッケージ](https://github.com/latex3/luaotfload)
   LuaTeX で OpenType フォントを扱うための基本パッケージです．LuaTeX-ja, fontspec などは内部で luaotfload を読み込んでいます．