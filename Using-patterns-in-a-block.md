A new feature of UI Patterns 2.x is the ability to utilize patterns/components directly with Drupal's block interface.

## Example

In this example we are going to create a block component creating a hero banner. See https://designsystem.digital.gov/templates/landing/ for example.

Starting on the [Block layout](https://drupal-govcon-2024-ui-patterns.ddev.site/admin/structure/block) page, select the region to place your block in. In this example we are going to place into the "hero" region.

<img width="1824" alt="Screenshot 2024-08-06 at 12 54 03 PM" src="https://github.com/user-attachments/assets/79632bd3-4acc-464a-a669-5afc75e71fc4">

1. Clicking "Place block" we can see that all site components are available as individual items.

<img width="873" alt="Screenshot 2024-08-06 at 12 55 25 PM" src="https://github.com/user-attachments/assets/9b93dcfb-13c5-4881-a877-16f89c43104d">

2. Select "Hero" component
3. The next form that loads will show all the slots and properties of the component. See https://git.drupalcode.org/project/ui_suite_uswds/-/blob/4.0.x/components/hero/hero.component.yml for reference. 

<img width="975" alt="Screenshot 2024-08-06 at 12 58 22 PM" src="https://github.com/user-attachments/assets/11088817-2b33-4db1-ab8c-9fbf6a0024c4">

4. For this example we will use static test, so in the "Title" and "Body" field select "Wysiwyg" option and add some text.

<img width="919" alt="Screenshot 2024-08-06 at 1 07 33 PM" src="https://github.com/user-attachments/assets/de56f04c-ee9a-4c26-b695-9289a9c5b0d1">

5. For hero banner image added https://federalist-3b6ba08e-0df4-44c9-ac73-6fc193b0e19c.sites.pages.cloud.gov/preview/uswds/uswds/develop/hero.jpg

6. In this example I configured the block to only appear on /hero-banner-example page, which has been pre-created. So go to https://drupal-govcon-2024-ui-patterns.ddev.site/hero-banner-example and see the hero banner.

<img width="948" alt="Screenshot 2024-08-06 at 1 11 14 PM" src="https://github.com/user-attachments/assets/5b8d68aa-b3dd-46db-84e6-751676198728">

## Assignment

1. Create a "Summary box" component block
2. Place in the "Content" region on the same page as the hero banner.

