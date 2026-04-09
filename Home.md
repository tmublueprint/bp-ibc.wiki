# Introduction
# Frontend
## ****Reusable Components****

### **Buttons**

refer to ``Button.tsx`` for more information

****PROPS:****
- `handleClick`: (REQUIRED) function to be called when button is clicked
- `children`: (REQUIRED) button text
- `icon`: (OPTIONAL) icon in your button to the left of text (e.g. icon={<PlusIcon />})
- `active`: (OPTIONAL) condition to change button styling when button is in an active state
- `disabled`: (OPTIONAL) condition to change button styling when button is in a disabled state
- `borderRadius`: (OPTIONAL) modify the border radius of a button
- `variance`: (REQUIRED, will default to 'primary' if not included)

****'primary'****

<img width="401" height="128" alt="image" src="https://github.com/user-attachments/assets/e65e8ab7-23e8-4a69-83de-982d6001499f" />

****'secondary'**** (not including icon)

<img width="339" height="91" alt="image" src="https://github.com/user-attachments/assets/04e77f42-58dd-471a-a792-f37af1135ddc" />

****'tertiary'****
- non-active (not including icon)
<img width="213" height="80" alt="image" src="https://github.com/user-attachments/assets/34628a0e-7c9f-4d86-8095-612da24265da" />

- active (not including icon)
<img width="355" height="132" alt="image" src="https://github.com/user-attachments/assets/078b9462-4490-4a5b-b7f0-dcf9f432c9cd" />

****'quaternary'****
- not active
<img width="202" height="84" alt="image" src="https://github.com/user-attachments/assets/9d5bb1a5-897d-47c8-8212-6d3cad058ae1" />

- active (not including icon)
<img width="226" height="76" alt="image" src="https://github.com/user-attachments/assets/7da0a65f-8020-422b-bfce-a4ce6227eae5" />


***

### **Icons**
> > This is currently only implemented on adminUI icons. Will eventually be done for all icons in the repo.

Best practices for icons on a frontend is to make them as reusable as possible. For every icon, there are props that can be passed through to modify it without having to add a new icon for the same icon but with different styling.

****PROPS:****
- `width`: width of the icon (check icon file for default width) (e.g. width={32})
- `height`: height of the icon (check icon file for default height) (e.g. height={32})
- `color`: desired colour of icon (e.g. color={'white'} or color={'#000000'})
- `strokeWidth`: modify the thickness of the icon strokes (e.g. strokeWidth={3})
> > `strokeWidth` prop only on some icons currently


### Text Editing State Diagram
### Text Editing Implementation
**Context**<br>
**Hooks**