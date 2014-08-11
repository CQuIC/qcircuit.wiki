**Page Purpose**

This page serves as a way to document ideas for development

### 11 August 2014 ###
*Initial Milestones*

(Will be put on issues page)

* From `xy-pic`, we already know some issues (see `qtutorial.tex`). Those issues should be addressed first.

* Migration from `xy-pic` to `TikZ`

*The Engine*

Travis: `LaTeX` -> translation into TikZ-comprehensible representation -> call TikZ
(Ensures little change in user interface)

Jonathan: Move away from a table; user simply inputs text and we parse it into a file. Key point: *labels* define relations between things

To deal with some difficulties, this [TeX example](http://www.texample.net/tikz/examples/quantum-circuit/) page.