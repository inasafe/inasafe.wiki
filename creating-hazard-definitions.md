# Creating a new Hazard Definition in InaSAFE

Hazard definitions are defined in ```safe/definitions/hazard.py```. There are three main steps to defining a hazard:

1. Add the hazard dictionary

The hazard dictionary is a simple python structure that describes all the relevant details of a hazard. Start by copying and pasting this template into hazard.py near the bottom of the file after the last existing definition:

```
# Alter the next line with a suitable definition name e.g. hazard_landslide.
# Probably you will want to match the name to the key name defined below.
hazard_ = {
    # A unique name (across all definitions) for this hazard e.g. hazard_landslide.
    'key': 'hazard_',
    # A human readable name for this hazard, does not need to be unique but probably
    # it should be.
    'name': tr(''),
    # A detailed description of the hazard.
    'description': tr(
        ''),
    # Hazard specific notes that you would like to include in the report.
    'notes': [
        {
            # A unique or existing category that you would like your notes to show in.
            'item_category': '_hazard_notes',
            # Text for the notes section header.
            'item_header': tr(''),
            # One or more hazard specific notes that should be shown in the report.
            # Each note should be wrapped in tr() to make it translatable.
            # e.g. [tr('Note 1'), tr('Note2')]
            'item_list': [
            ]
        }
    ],
    # Notes specific to continuous data. Wrap notes in tr() as above.
    'continuous_notes': [
    ],
    # Notes specific to classified data. Wrap notes in tr() as above.
    'classified_notes': [
    ],
    # Notes specific to single event data. Wrap notes in tr() as above.
    'single_event_notes': [
    ],
    # Notes specific to multi event data. Wrap notes in tr() as above.
    'multi_event_notes': [
    ],
    # These are additional generic actions. Wrap notes in tr() as above.
    'actions': [  

    ],
    # Optionally (though recommended) provide citations for this hazard
    # definition - even if it is a link to a discussion or Github ticket.
    # You can provide as many citations as needed.
    'citations': [
        # Start of the first citation...
        {
            # Text content (wrapped in tr()) for the citation. e.g.
            # Sutton, T, 2017. An example hazard for InaSAFE. Unpublished.
            'text': None,
            # A URL pointing to online content for this link (optional)
            'link': None
        }
        # You can add more citations here by inserting a comma after the }
        # above and then adding another {} group as defined above.
    ],
    # If your hazard is in continuous units, describe the units here
    # see safe/definitions/units.py for definitions (or to create a new one)
    # be sure that any units used are imported at the top of this file.
    'continuous_hazard_units': [],
    # Which geometries are allowed for this hazard? Provide as a list of
    # quoted strings separated by commas e.g. ['polygon', 'raster'].
    # Valid options are 'point', 'line', 'polygon', 'raster'.
    'allowed_geometries': [
        'polygon',
        'raster'
    ],
    # Provide a list of hazard classifications that can be used with this hazard.
    # Hazard classifications are defined in safe/definitions/hazard_classifications.py
    # and describe the different hazard classes (e.g. low, medium, high). You
    # can use generic_hazard_classes if you want to use simple low, medium, high classes.
    'classifications': [],
    # Which fields in the hazard attribute table are compulsory? This is optional and
    # maps to a definition in safe/definitions/fields.py.
    'compulsory_fields': [hazard_value_field],
    # A list of fields that can be provided in the hazard dataset for additional context.
    # By default hazard_fields contains only one item - the ID field for the 
    # hazard feature. Hazard fields will be preserved in the analysis output layer so 
    # that you can include them in rich reports or do a table join between the input
    # hazard and the impact layer.
    'fields': hazard_fields,
    # Additional fields e.g. the name of the hazard (hazard_name_field) can be 
    # defined here
    'extra_fields': [],
    # For advanced users, contact developers for more info
    'field_groups': [],
    # What layer modes are supported with available options:
    # layer_mode_classified, layer_mode_continuous. See also continuous_hazard_units
    # and classifications (both described above).
    'layer_modes': [layer_mode_classified],
    # Are there any exposures this hazard should not be used with? If so list them
    # here (using definitions from safe/definitions/exposures.py
    'disabled_exposures': []
}

```

2. Add your hazard to the 'hazard_all' list in hazard.py

```
hazard_all = [
    hazard_flood,
    hazard_tsunami,
    hazard_earthquake,
    hazard_volcano,
    hazard_volcanic_ash,
    hazard_cyclone,
    hazard_generic,
    # your new hazard goes here...complete the name based on your definition.
    hazard_
]
```

3. Optionally create a new hazard classification.

See ['creating a hazard classification in InaSAFE'](creating-hazard-classifications) for more info, and update your definition above to use the classification if needed.