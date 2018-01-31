## Purpose

The primary interface for creating nodes in the interview. 

## Behaviors

### Creating Nodes
Nodes are created using the add new node button in the bottom right hand corner of the interface. This button triggers the new node form. By default, the form of the same name as the node type is used, although this can be overridden by the user.
### Deleting Nodes
Nodes are deleted from this interface by dragging them into the bin in the bottom left corner.

### Side Panels
Side panels are designed to let this interface display other nodes in containers that visually separate them from the main node list. These panels can get their node data from the existing interview, or from external data embedded into the protocol. Panel presets (see below) are provided for these scenarios.

Additionally, custom panel configurations can be created, that allow the interview designer to filter the nodes shown in the panel by attribute.  
#### Panel Presets

``` JavaScript
const panelPresets = {
  existing: {
    title: 'Already mentioned',
    dataSource: 'existing', // Keyword used to reference current interview network
    filter: network => network,
  },
  external: {
    title: 'From your previous visit',
    dataSource: 'previousData', // Key in the protocol data object
    filter: network => network,
  },
};
```

#### Custom Panels

``` JavaScript
const customPanel = {
  title: 'My Panel Title',
  dataSource: 'existing',
  filter: network => network, // An arbitrary function that is passed a network and must return an object containing nodes and edges keys.
};

const myNameGeneratorConfig = { ...defaultConfig, {
    panels: ['existing', customPanel],
  },  
}
```

### Prompts

``` JavaScript
const prompts = [
  {
    id: '6cl',
    text: 'Within the past 6 months, who have you felt particularly close to, or discussed important personal matters with?',
    additionalAttributes: {
      special_category: 46,
      close_friend: true,
    },
  },
  {
    id: '6su',
    text: "Within the past 6 months, who has been supportive?",
    additionalAttributes: {
      support_friend: true,
    },
  },
  {
    id: '2we',
    text: "Within the past 2 weeks, who has provided advice?",
    additionalAttributes: {
      advice_friend: true,
    },
  },
];
```

## General Interface API

See [[General Interface API|general-interface-API]].

## Interface Specific API
In addition to all properties specified in the general interface API, this interface has the following parameters:

| Property  | Possible Values  | Purpose 
:-----------|:-----------------|:-------|
| `subject` <br/><sub>*Required*</sub><br/><br/>**Default:** Network Canvas will attempt to use the first node type defined in the variable registry. | Any node type, as defined in the variable registry. | This object corresponds to a node type in the variable registry, and determines which type of node this interface should create. | 
| `form` <br/><sub>*Optional*</sub><br/><br/>**Default:** Network Canvas will try to locate a form with the same name as the node type specified in `creates`. If no form can be found, an error will occur. | Any named form from the forms key in the protocol. | This parameter tells Network Canvas which form should be used when creating a node on this interface. |
| `panels` <br/><sub>*Optional*</sub><br/><br/>**Default:** `['existing']` | Array consisting of *a maximum of two* items, with values of any combination of `existing` or `external`, or a custom configuration object (see section above).| This property changes the visibility and behavior of side panels on the Name Generator interface. <br/><br/>The 'existing' preset allows us to present nodes already created elsewhere in the interview that can potentially be assigned the custom variables associated with the current name generator and prompt. Currently this happens via tapping, but after [#246](http://github.com/codaco/Network-Canvas/issues/246) this will happen by dragging nodes from this panel into the main window. <br/><br/>The 'external' preset creates a panel that contains nodes from an external data source in the data object of the protocol.  |
| `prompts` <br/><sub>*Required*</sub><br/><br/>**Default:** none | An array of one or more prompt objects (see prompts section above for details) | This defines a list of questions (or tasks) for the respondent to complete on this interface. The user may wish to ask one question per interface (therefore providing only one prompt), or ask several questions on a similar theme. <br/><br/>Each prompt also specifies any variables that are to be added to any nodes that are created.  |
| `newNodeForm` <br/><sub>*Optional*</sub><br/><br/>**Default:** By default, Network Canvas will look for a form in the protocol's form object with the same name as the node type specified in the `creates` property. | Any form defined in the protocol's form object. | This property lets the researcher override the form that is shown when clicking the "add new node" button. |

### Example usage
``` JavaScript
const nameGenerator = {
  "id": "namegen1",
  "type": "NameGenerator",
  "label": "NG Closeness",
  "form": "myCustomForm",
  "subject": {
    "entity": "node",
    "type": "person"
  },
  "panels": [
    "existing",
    "external"
  ],
  "prompts": [
    {
      "id": "6cl",
      "text": "Within the past 6 months, who have you felt particularly close to, or discussed important personal matters with?",
      "additionalAttributes": {
        "special_category": 46,
        "close_friend": true
      }
    },
    {
      "id": "6su",
      "text": "Within the past 6 months, who has been supportive?",
      "additionalAttributes": {
        "support_friend": true
      }
    },
    {
      "id": "2we",
      "text": "Within the past 2 weeks, who has provided advice?",
      "additionalAttributes": {
        "advice_friend": true
      }
    }
  ]
},
```