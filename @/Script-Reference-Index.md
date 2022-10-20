
#### HELPFUL REFERENCES
* [Script Cookbook](@/Script-Cookbook)
* [Script Troubleshooting](@/Script-Troubleshooting)
* GENERAL TIP: Search **merge requests** for documentation of scripting in context and documentation of missing features.


---

#### Overview
* Script Edit Locking -- Note that there is no script editor locking at the moment, so anyone can open, edit, and submit a script at any point in time.  This can potentially lead to clobbering each other's scripts.  (A running simulation will not recompile a submitted script however.) -- Updated 4/29/2022.
* [Working with GemScript](Scripting/Working-With-GemScript)
* [Scoping](Scripting/Scoping)
* [Debugging](Scripting/Debugging)
* [Comments](Scripting/Comments)

---

#### Numbers
* [Number Methods](Scripting/Number-Methods) -- addRnd, subRnd
* [Stack Operations](Scripting/Stack-Operations)

---

#### Sprites
* [Sprite Art Assets](Scripting/Sprite-Art-Assets)

---

#### GEMSCRIPT Keywords
* \# -- PRAGMA
* [OnEvent](Scripting/OnEvent) -- 'Start', 'RoundInit', 'Costumes', 'RoundStop'

---

#### Project Definition
* [`*.gemprj Project Files Overview](Developer/Project-Files-Overview) -- info about the format
* [Project Settings](Scripting/Project-Settings) -- includes entity wrapping
* [Rounds](Scripting/Rounds) -- Defining simulation rounds
* [Defining Input Controls PTrack/Pozyx/CharControl Overview](Scripting/Input)
  * [Direct Control via `# TAG` Pragma](Scripting/Input-TAG-Pragma)
  * [Indirect Control via Cursor](Scripting/Cursor)

---

#### Agent Properties
* [Default Agent Script](Scripting/Default-Agent-Script)
* alpha -- see Costume
* color -- see Costume
* isInert
* visible
* [ZIndex](Scripting/ZIndex)

#### Cross-Feature Techniques
* [Camouflage](Scripting/Camouflage)
* [Histogram](Scripting/Histogram)

#### GFeatures

[GFeatures Overview](Scripting/Features) -- General Principles

* [Global](Scripting/Global) -- global props
* [Graphing (Formerly AgentWidgets)](Scripting/Graphing-(Formerly-AgentWidgets))- text, meters, graphs
* [Costume](Scripting/Costume) -- setColorize
* [Cursor](Scripting/Cursor)
* [Movement](Scripting/Movement)
* [Physics](Scripting/Properties-and-Physics)
* [Population](Scripting/Population) -- createAgent
* [Timer](Scripting/Timer)
* [Touches](Scripting/Touches)
* [Vision](Scripting/Vision)

#### Conditions
* [Every](Scripting/Every)
* [Conditions](Scripting/Conditions) -- `when`, `touches`