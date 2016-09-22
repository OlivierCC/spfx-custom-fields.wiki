This sample shows how to include a Password custom field in your client side web part for SPFx:

![PropertyFieldCustomList](/OlivierCC/spfx-custom-fields/raw/master/assets/PropertyFieldCustomList.gif)

## How to use this custom field in your project

To use this custom field in your solution, follow these steps :

1) Include in your solution all the files in the `/controls` directory with the `*.ts` and `*.tsx` files

2) In you web part file (for example `MyWebPart.ts`), import the custom field:
```javascript
import { PropertyFieldCustomList } from './controls/PropertyFieldCustomList';
```

3) In your web part constructor, bind the onPropertyChange method:
```javascript
this.onPropertyChange = this.onPropertyChange.bind(this);
```

4) Create a new property for your web part normally as a string.
For this example, the property is called 'color':
```javascript
export interface ICustomFieldsWebPartWebPartProps {
  customList: string;
}
```

5) Add a PropertyFieldPassword in your Web Part properties to map on this property:
```javascript
protected get propertyPaneSettings(): IPropertyPaneSettings {
    return {
      pages: [
        {
          header: {
            description: strings.PropertyPaneDescription
          },
          groups: [
            {
              groupName: strings.BasicGroupName,
              groupFields: [
                PropertyFieldCustomList('customList', {
                  label: strings.CustomListFieldLabel,
                  value: this.properties.customList,
                  headerText: "Manage News",
                  fields: [
                    { title: 'News Title', required: true, type: CustomListFieldType.string },
                    { title: 'Sub title', required: true, type: CustomListFieldType.string },
                    { title: 'Link', required: false, type: CustomListFieldType.string, hidden: true },
                    { title: 'Order', required: true, type: CustomListFieldType.number },
                    { title: 'Active', required: false, type: CustomListFieldType.boolean },
                    { title: 'Start Date', required: false, type: CustomListFieldType.date, hidden: true },
                    { title: 'End Date', required: false, type: CustomListFieldType.date, hidden: true },
                    { title: 'Picture', required: false, type: CustomListFieldType.picture, hidden: true }
                    /* Examples of additional field types
                    { title: 'Font', required: false, type: CustomListFieldType.font, hidden: true },
                    { title: 'Font size', required: false, type: CustomListFieldType.fontSize, hidden: true },
                    { title: 'Icon', required: false, type: CustomListFieldType.icon, hidden: true },
                    { title: 'Password', required: false, type: CustomListFieldType.password, hidden: true },
                    { title: 'Users', required: false, type: CustomListFieldType.users, hidden: true },
                    { title: 'Color', required: false, type: CustomListFieldType.color, hidden: true },
                    { title: 'List', required: false, type: CustomListFieldType.list, hidden: true },
                    { title: 'Picture', required: false, type: CustomListFieldType.picture, hidden: true },
                    { title: 'Document', required: false, type: CustomListFieldType.document, hidden: true },
                    { title: 'Folder', required: false, type: CustomListFieldType.folder, hidden: true }
                    */
                  ],
                  onPropertyChange: this.onPropertyChange,
                  context: this.context
                })
              ]
            }
          ]
        }
      ]
    };
```

### About the PropertyFieldCustomList properties

With the PropertyFieldCustomList you can define the following properties:
* **label** (mandatory): Defines the label displayed on top of the Password control
* **initialValue** (optional): Defines the selected password by default
* **onPropertyChange** (mandatory): Sets the function of the WP to raise when the property's value changed. You must map with the onPropertyChange method of your web part object

### Known limitations

This custom field has the following limitations :
* In Non-Reactive mode, the 'Apply' button of the web part properties is not automatically enabled when you're selecting a new value
