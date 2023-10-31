
#### HELPFUL REFERENCES
* [Script Cookbook](Script-Cookbook)
* [Script Troubleshooting](Script-Troubleshooting)
* GENERAL TIP: Search **merge requests** for documentation of scripting in context and documentation of missing features.


---

#### Overview
* Script Edit Locking -- Note that there is no script editor locking at the moment, so anyone can open, edit, and submit a script at any point in time.  This can potentially lead to clobbering each other's scripts.  (A running simulation will not recompile a submitted script however.) -- Updated 4/29/2022.
* [Working with GemScript](Working-With-GemScript)
* [Scoping](Scoping)
* [Debugging](Debugging)
* [Comments](Comments)

---

#### Numbers
* [Number Methods](Number-Methods) -- addRnd, subRnd
* [Stack Operations](Stack-Operations)

---

#### Sprites
* [Sprite Art Assets](Sprite-Art-Assets)

---

#### Project Definition
* [`*.gemprj Project Files Overview](Project-Files-Overview) -- info about the format
* [Project Settings](Project-Settings) -- includes entity wrapping
* [Rounds](Rounds) -- Defining simulation rounds
* [Defining Input Controls PTrack/Pozyx/CharControl Overview](Input)
  * [Direct Control via `# TAG` Pragma](Input-TAG-Pragma)
  * [Indirect Control via Cursor](Cursor)

---

#### GEMSCRIPT Keywords
* \# -- PRAGMA
* [OnEvent](OnEvent) -- 'Start', 'RoundInit', 'Costumes', 'RoundStop'

---

#### Core Objects
* GVars -- string, number, boolean -- see [Numbers](#numbers) above.
* [GVar Options/Dictionaries](GVar-Dictionaries)


#### Agent Properties
* [`character` (aka `agent`)](Character)
* [Default Agent Script](Default-Agent-Script)
* alpha -- see Costume
* color -- see Costume
* isInert
* visible
* [ZIndex](ZIndex)

#### Cross-Feature Techniques
* [Camouflage](Camouflage)
* [Histogram](Histogram)

#### GFeatures

[GFeatures Overview](Features) -- General Principles

* [Global](Global) -- global props
* [Graphing (Formerly AgentWidgets)](Graphing-(Formerly-AgentWidgets))- text, meters, graphs
* [Costume](Costume) -- setColorize
* [Cursor](Cursor)
* [Movement](Movement)
* [Physics](Properties-and-Physics)
* [Population](Population) -- createAgent
* [Timer](Timer)
* [Touches](Touches)
* [Vision](Vision)

#### Conditions
* [Every](Every)
* [Conditions](Conditions) -- `when`, `touches`