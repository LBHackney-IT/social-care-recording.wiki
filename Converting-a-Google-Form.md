Run a function like this in Google App Script:

```
function getListOfFields() {
  const form = FormApp.openById("ID OF GOOGLE FORM HERE")

  const types = form.getItems().map(item => ({
    label: item.getTitle(),
    hint: item.getHelpText(),
    type: item.getType().toString(),
    choices: item.getType() === FormApp.ItemType.MULTIPLE_CHOICE && item.asMultipleChoiceItem()
      .getChoices()
      .map(choice => choice.getValue())
  }))

  console.log(JSON.stringify(types))
}
```

Copy and paste the JSON that gets logged to the console into `/jobs/input.json`.

Then, run `npm run transform-google-form` and paste `/jobs/output.json` into the correct spot in `config/forms.ts`.

Easy peasy!