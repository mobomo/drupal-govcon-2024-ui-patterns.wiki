One module part of the UI Patterns ecosystem is [UI Styles](https://www.drupal.org/project/ui_styles)

Allows developers to define styles from modules and themes and site builders to use them from Drupal admin interface.

The styles are:

* collections of mutually exclusive, self-descriptive, single-purpose CSS classes. Examples: Typography, Borders, Background colors, Spacing....
* commonly used in design systems, and can also be called "helpers", "utilities", "fundamentals"...
* Drupal plugins, created and managed by the themer, inside a single YML file.

![ui_styles_2023](https://github.com/user-attachments/assets/02ee9933-1714-4a6e-8f27-96dad343db76)

The module contains several sub-modules for different integrations 

UI Styles Block - on block titles, block content and block wrappers

![ui_styles_block](https://github.com/user-attachments/assets/e2bc508d-74f4-4089-9938-b7b1a3502ee8)

UI Styles CKEditor 5 - as inline class and as block class

![ui_styles_ckeditor5](https://github.com/user-attachments/assets/e546a775-7e17-4f19-a71d-ee71a8a08dc6)

UI Styles Entity Status - on unpublished entities.

![ui_styles_entity_status](https://github.com/user-attachments/assets/fa941cfd-811d-4acb-8a81-2bf76ce2ccf5)

UI Styles Layout Builder - on block titles, block content, block wrappers, sections and sections' regions. It works also with layout builder overrides (custom layout for a content entity).

![ui_styles_layout_builder](https://github.com/user-attachments/assets/ec790b77-cbae-4e89-890d-3ae797c4da3b)

UI Styles Library

![Uploading Screenshot 2024-08-08 at 12.11.37 PM.png…]()

UI Styles Page - Themes regions. Note that if you have a region's Twig template not using the attributes variable it will not work.

![ui_styles_page](https://github.com/user-attachments/assets/0d707707-6259-4155-83f0-a9b56dac184c)

UI Styles View - on view wrappers ("view styles"), exposed forms and pagers.

![ui_styles_views](https://github.com/user-attachments/assets/a3c64b58-b0ad-4668-be69-e5d203b4f2c0)

**Notes**
* https://www.drupal.org/project/ui_styles_paragraphs for paragraph integration