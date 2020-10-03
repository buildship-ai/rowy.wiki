| Icon | Name                | Description                                                                                                                                     | Data Type                   |
| :--: | :------------------ | :---------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------- |
|      | **Short Text**      | Small amount of text, such as names and taglines.                                                                                               | string                      |
|      | **Long Text**       | Large amount of text, such as sentences and paragraphs.                                                                                         | string                      |
|      | **Email**           | Email address. Firetable does not validate emails.                                                                                              | string                      |
|      | **Phone**           | Phone numbers stored as text. Firetable does not validate phone numbers.                                                                        |
|      |                     |                                                                                                                                                 |                             |
|      | **Checkbox**        | "Either checked or unchecked. Unchecked by default.                                                                                             | boolean                     |
|      | **Number**          | Numeric data.                                                                                                                                   | number                      |
|      | **Percentage**      | Percentage stored as a number between 0 and 1.                                                                                                  | number                      |
|      |                     |                                                                                                                                                 |                             |
|      | **Date**            | Date displayed and input as YYYY/MM/DD or input using a picker module.                                                                          | Firebase Timestamp          |
|      | **Time & Date**     | Time and Date can be written as YYYY/MM/DD hh:mm (am/pm) or input using a picker module.                                                        | Firebase Timestamp          |
|      | **Duration**        | Duration calculated from two timestamps.                                                                                                        |                             |
|      |                     |                                                                                                                                                 |                             |
|      | **URL**             | Web address. Firetable does not validate URLs.                                                                                                  | string                      |
|      | **Rating**          | Rating displayed as stars from 0 to configurable number of stars. Default: 5 stars.                                                             | number                      |
|      |                     |                                                                                                                                                 |                             |
|      | **Image**           | Image file uploaded to Firebase Storage. Supports JPEG, PNG, SVG, GIF, WebP.                                                                    | `{ downloadURL: string }[]` |
|      | **File**            | File uploaded to Firebase Storage. Supports any file type.                                                                                      | `{ downloadURL: string }[]` |
|      |                     |                                                                                                                                                 |                             |
|      | **Single Select**   | Dropdown selector with searchable options and radio button behaviour. Optionally allows users to input custom values. Max selection: 1 option.  | string or `null`            |
|      | **Multi Select**    | Dropdown selector with searchable options and check box behaviour. Optionally allows users to input custom values. Max selection: all options.  | string[]                    |
|      |                     |                                                                                                                                                 |                             |
|      | **Sub-Table**       | Creates a sub-table. Also displays number of rows inside the sub-table. Max sub-table levels: 100.                                              |                             |
|      | **Connect Table**   | Connects to an existing table to fetch a snapshot of values from a row. Requires Algolia integration.                                           |                             |
|      | **Connect Service** | Select a value from a list of external web service results.                                                                                     |                             |
|      |                     |                                                                                                                                                 |                             |
|      | **JSON**            | JSON object editable with a visual JSON editor.                                                                                                 | string                      |
|      | **Code**            | Raw code editable with Monaco Editor.                                                                                                           | string                      |
|      | **Rich Text**       | Rich text editor with predefined HTML text styles.                                                                                              | string                      |
|      |                     |                                                                                                                                                 |                             |
|      | **Action**          | A button with a pre-defined action. Triggers a Cloud Function. 3 different states: Disabled, Enabled, Active (Clicked). Supports Undo and Redo. |                             |
|      | **Derivative**      | Value derived from the rest of the row’s values. Displayed using any other field type. Requires Cloud Function setup.                           |                             |
|      | **Aggregate**       | Value aggregated from a specified sub-table of the row. Displayed using any other field type. Requires Cloud Function setup.                    |                             |
|      |                     |                                                                                                                                                 |                             |
|      | **Color**           | Visual color picker. Supports Hex, RGBA, HSLA.                                                                                                  | `{ hex: string }`           |
|      | **Slider**          | Slider with adjustable range. Returns a numeric value.                                                                                          | number                      |
|      | **User**            | Used to display \_ft_updatedBy field for editing history                                                                                        |                             |

---
