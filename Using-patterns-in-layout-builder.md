
**Perquisites**
* Layout builder

## Example

For this example we are going to use fields to render an "Alert" component.

Before getting started we created a new content type "Layout Builder". Added 2 fields to it "Header" and "Content".

1. While in layout builder, click "Add section". This will show all components are available layouts.

<img width="150" alt="Screenshot 2024-08-06 at 2 42 29 PM" src="https://github.com/user-attachments/assets/8c718261-2653-486c-bc6b-79ae8e754297">

2. Selecting "Alert" will show available props and variant options, in this example I show "Informative"

<img width="299" alt="Screenshot 2024-08-06 at 2 42 57 PM" src="https://github.com/user-attachments/assets/a3131e6e-8624-4621-87ff-62cb05225c80">

3. After saving the layout you'll see 2 "Add block" sections that correspond to the 2 slots of the component, see https://git.drupalcode.org/project/ui_suite_uswds/-/blob/4.0.x/components/alert/alert.component.yml

<img width="965" alt="Screenshot 2024-08-06 at 2 43 37 PM" src="https://github.com/user-attachments/assets/98fcd2b3-c669-4e14-a772-10069edd797a">

4. Adding "Header" to the first slot and "Content" to the 2nd.

5. Go to https://drupal-govcon-2024-ui-patterns.ddev.site/node/14 to see an example page using the component.

<img width="990" alt="Screenshot 2024-08-06 at 2 52 16 PM" src="https://github.com/user-attachments/assets/e53d9571-e370-486d-afee-73bb03d9891c">

## Assignment

Using the same content type

1. Add a new section, using Summary box.
2. Add "Header" field to first slot.
3. Add "Content" field to second slot.
