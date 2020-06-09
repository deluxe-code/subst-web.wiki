## Card Types
### TextAreaCard

Get descriptive text responses from the **user**

### **Configuration**
```js
content: {
  placeholder: "this is TextArea's placeholder!"
}
```

### SubstancePickerCard

Provide the **user** with an array of substances to pick from.

### Configuration
```js
content: {
  substances: ["Caffeine", "Kratom", "Nicotine"]
}
```

## OptionSelectorCard
for getting one user selection from a **CUSTOM** list of items
### Configuration
```js
content: {
  options: ["Strain #1", "Strain #2", "Strain #3"]
}
```

# Creating & Placing
## Instantiating
> Global Prerequisites
> Testing testing testing
When creating a new instance of a specific Card, the developer will pass through a configuration containing required information.

`let new_card = new TextAreaCard({
    id: "exampleDoseInput",
    label: "Dose Information",
    location: "default",
    content: {
        placeholder: "Yo yo this is a placeholder"
    }
});`