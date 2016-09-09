This sample shows how to include a SharePoint List Picker custom field in your client side web part for SPFx:

![PropertyFieldSPListPicker](./assets/PropertyFieldSPListPicker.gif)

## How to use this custom field in your project

To use this custom field in your solution, follow these steps :

1) Include in your solution the `/controls` directory with the `PropertyFieldSPListPicker.ts` and `PropertyFieldSPListPickerHost.tsx` files

2) In you web part file (for example `MyWebPart.ts`), import the custom field:
```javascript
import { PropertyFieldSPListPicker } from './controls/PropertyFieldSPListPicker';
```

3) In your web part constructor, bind the onPropertyChange method:
```javascript
this.onPropertyChange = this.onPropertyChange.bind(this);
```

4) Create a new property for your web part normally as a collection of IPropertyFieldPeople.
For this example, the property is called 'people':
```javascript
export interface ICustomFieldsWebPartWebPartProps {
  list: string;
}
```

5) Add a PropertyFieldDatePicker in your Web Part properties to map on this property:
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
                PropertyFieldSPListPicker('list', {
                  label: strings.SPListFieldLabel,
                  selectedList: this.properties.list,
                  includeHidden: false,
                  //baseTemplate: 109,
                  orderBy: PropertyFieldSPListPickerOrderBy.Title,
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

### About the PropertyFieldSPListPicker properties

With the PropertyFieldSPListPicker you can define the following properties:
* **label** (mandatory): Defines the label displayed on top of the SPListPicker control
* **context** (mandatory): Defines the webpart context, you should use this.context
* **onPropertyChange** (mandatory): Sets the function of the WP to raise when the property's value changed. You must map with the onPropertyChange method of your web part object

### Known limitations

This custom field has the following limitations :
* In Non-Reactive mode, the 'Apply' button of the web part properties is not automatically enabled when you're selecting a new value
