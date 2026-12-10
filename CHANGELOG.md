# Change Logs

## v0.0.4

 - add style presets ( `mod.styles` ): default, venn ( 經典文氏圖 ), solid ( 實心 ), outline ( 線框 ), share ( 顯示比例 ), people ( 人形點陣 )
 - sync `pkg.version` in the module with `package.json`


## v0.0.3

 - specify the `@makechart/base` version in `extend` ( `^0.2.2` ), instead of always loading the latest base ( main )


## v0.0.2

 - fix: page hangs when the chart is removed or hidden in dot style. the view box is 0, so the dot grid step became 0
   and the loop filling the grid never ended. skip layout when the view has no size, and bail out on a non-positive step
 - stop the idle dot animation on `destroy`


## v0.0.1

 - init release: venn / euler diagram
   - `layout`: `euler` ( circle areas and pairwise overlaps follow the values ) or `venn` ( equal circles, every overlap drawn )
   - 1 ~ 3 sets drawn directly; 4+ sets as a ring where only neighbours overlap. combinations the geometry can't show
     ( non-adjacent pairs, triples in a ring ... ) fall back to separate dashed bubbles
   - `value`: rows as `inclusive` ( A = everyone in A ) or `exclusive` ( A = only A ). without `size` bound each row counts 1
   - labels: set name + total, region amount ( optional percent ), region name; each can be turned off. legend hides sets
   - `style: dot`: circles made of dots ( circle / square / person / bug ), idle motion ( jiggle / wander ).
     dots keep their identity across data updates and frames, moving to the most related region
