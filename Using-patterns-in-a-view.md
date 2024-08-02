## Example

In this example we are going to use views to create a USWDS accordion group. See https://designsystem.digital.gov/components/accordion/ for options available.

Starting with a default view page, preconfigured to filter by "Articles"

<img width="1000" alt="Screenshot 2024-08-02 at 9 55 23 AM" src="https://github.com/user-attachments/assets/7693864b-d416-4451-b0fd-dd9ceb77fabe">

1. For this example we want to use fields vs content display. So change the "Show" setting under Format from "Content" to "Fields"
2. Add "Title" and "body" fields

![Screenshot 2024-08-02 at 9 58 48 AM](https://github.com/user-attachments/assets/17ed90ac-0bbe-40ae-9130-3b045966e434)

3. Change the format from "Unformatted List" to "Component (UI Patterns)" 

![Screenshot 2024-08-02 at 9 57 01 AM](https://github.com/user-attachments/assets/29d95cfe-c7dc-4d31-9728-5850800e5c51)

4. Here we need to select "Accordion". Since this determines what the wrapper around the rows are we need the accordion and rows will be "Accordion item". Should see the follow page.

![Screenshot 2024-08-02 at 10 00 25 AM](https://github.com/user-attachments/assets/9910f431-4006-4930-b057-708224fff15a)

5. "Content" is the slot available to the "Accordion" pattern, see [accordion.component.yml](https://git.drupalcode.org/project/ui_suite_uswds/-/blob/4.0.x/components/accordion/accordion.component.yml?ref_type=heads). For this example add "Content: View rows" under the Content slot.

![Screenshot 2024-08-02 at 10 02 53 AM](https://github.com/user-attachments/assets/18930fa5-313a-4741-b639-9c6b90fd561a)

6. Now we need to pass the rows into the "Accordion item" pattern. Under Format change "Show" from "Fields" to "Component (UI Patterns)".

![Screenshot 2024-08-02 at 10 04 04 AM](https://github.com/user-attachments/assets/c664e661-e9ce-43ee-a16d-2110da6804e8)

7. Select "(Accordion item)". Now there will be 2 slots for this pattern "Title" and "Content". Under each slot select "View field" and select title/body for the respective slot. See

![Screenshot 2024-08-02 at 10 06 00 AM](https://github.com/user-attachments/assets/74c54841-37ec-4a3a-91f7-5771ef1c8012)

8. Save everything!
9. Preview is still a work in progress so go to the page URL https://drupal-govcon-2024-ui-patterns.ddev.site/ui-pattern-view-example

![Screenshot 2024-08-02 at 10 07 13 AM](https://github.com/user-attachments/assets/5b5d322f-374e-46d8-bc56-c32a3efb171b)

**Congratulations!** Just made an accordion without having to write any code!.

## Assignment

In the same view
1. Create a new page
2. Instead of accordions make a USWDS Process List 
