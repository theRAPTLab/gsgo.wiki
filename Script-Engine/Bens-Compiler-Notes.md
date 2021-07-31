Misc Compiler Notes

# JSX / Compile sources

Scripts are rendered into JSX in three places:

1. Rounds Editor: `PanelRound > PanelRoundEditor > SubpanelScript.jsx`
2. Instance Editor: `InstanceEditor.jsx`
3. Script Editor: `ScriptEditor > PanelScript > mod-panel-script.js`

This means that when testing keywords, they need to be tested in all three contexts, as they all use slightly different compile/render steps.