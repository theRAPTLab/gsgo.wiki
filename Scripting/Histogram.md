See !118

---

[[_TOC_]]

---


[DOCUMENTATION INCOMPLETE -- Still need to document AgentWidgets use and relationship to GlobalAgent -- see notes in feat-agentwidgets line 258]

Histograms are a crude hack of the existing line graph system, taking advantage of agent support for line graphs to implement a line graph histogram.  A proper system would require a whole new set of data and display objects, a fairly involved process.  But this at least establishes the basic data you would need.

Histograms can be used to plot a dictionary of values, e.g.:
```
    countByProp = [
       ['0', 11],
       ['1', 53],
       ['2', 22],
     ]
```
The dictionary `keys` are the bar labels and dictionary `values` are the bar values.


## Constructing Histogram Data

There are two basic histogram calls:

1. countAgentsByPropType -- counts the number of agents for each value of a prop, e.g. the number of Moths at 
2. countExistingAgentsByFeatPropType -- counts the number of agents that match a particular featProp value, e.g. the number of Moths at each value of featProp Costume colorScaleIndex.

Both calls generate a Population private map object `_countsByProp`.  This is used to send data to the histogram.

In order to plot bars with no values, you need to first initialize the histogram data with keys for all bars using `setAgentsByFeatPropTypeKeys`, e.g.

* to set keys for a colorScale index:
`featCall Population setAgentsByFeatPropTypeKeys 0 1 2 3 4 5 6 7 8 9 10 11`

* to set keys for a dictionary with string keys:
`featCall Population setAgentsByFeatPropTypeKeys "algae" "frogs" "fish"`


### `countAgentsByPropType` Population method

#### Syntax

`featCall Population countAgentsbyPropType <blueprint> <prop> <clear>`

Where 
* `<blueprint>` is the name of a blueprint, e.g. "Moth"
* `<prop>` is the name of a prop, typically an enumerated type, e.g. "flowerType" where the values might be "daisy", "rose", and "violet".


### `countExistingAgentsByFeatPropType` Population method


`featCall Population countExistingAgentsByFeatPropType <blueprint> <feature> <featProp> <clear>`

Where 
* `<blueprint>` is the name of a blueprint, e.g. "Moth"
* `<feature>` is the name of the feature that contains the featProp, e.g. `Costume`
* `<featProp>` is the name of a feature prop, typically an enumerated type, e.g. "ColorScaleIndex" where the values might be "0", "1", "2", etc.


## Drawing the Histogram

To actually draw the histogram, create an agent that uses the AgentWidgets feature and bind the graph to the data using `bindHistogramToFeatProp`.


# AgentWidgets

## `bindHistogramToFeatProp` method

Use this to plot a dictionary featProp as a line graph histogram.

#### Syntax

`featCall AgentWidgets bindHistogramToFeatProp <feature> <featureProperty>`

Where `<feature>` is the name of a feature, e.g. "Population", and `<featureProperty>` is a dictionary property in that feature, e.g. "_countsByProp"


#### Example

1. Create a histogram blueprint
```
    {
      id: 'Histogram', // used by Histogram
      label: 'Histogram',
      script: `# BLUEPRINT Histogram
# PROGRAM DEFINE
useFeature Population
useFeature Global
useFeature AgentWidgets
featProp AgentWidgets isLargeGraphic setTo true
`
    },
```

2. Create a histogram instance and bind the feature property
```
    {
      id: 1400,
      name: 'Histogram',
      blueprint: 'Histogram',
      initScript: `prop x setTo 460
prop y setTo -300
featCall AgentWidgets bindHistogramToFeatProp Population _countsByProp`
    },
```

See Histogram description for full example.