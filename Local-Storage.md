## Local storage checken
<img width="1535" alt="Scherm­afbeelding 2025-03-12 om 12 45 04" src="https://github.com/user-attachments/assets/247ba5c4-f706-4730-a3ab-855361b830aa" />

Ik heb een if/else statement toegevoegd die checkt of het de localstorage ondersteund.

Uit eindelijk had ik een code gevonden die local storage zou ondersteunen! De code is van Rosemulaza, ze had samen met Jeremy Keith.
Jammer genoeg werkte de code niet, ben het aan chat.gpt gaan vragen en hulp gevraagd aan Vasiliss & Chris Donker. Uiteindelijk was het mij wel gelukt om de data op te slaan in de console.log, maar de key in de local storage werd niet aangemaakt.

<img width="1248" alt="Scherm­afbeelding 2025-03-13 om 10 08 41" src="https://github.com/user-attachments/assets/21bc852b-6b7e-4bed-bc5e-18b49a2ca068" />

Op 13 maart ben ik samen met Chris Donker & Quinten gaan kijken naar de code en uiteindelijk is het gelukt om de localstorage werkende te maken. Ik had per ongeluk mijn code 2 keer gekopieërd in het form waardoor het crashte. 

<img width="600" alt="Scherm­afbeelding 2025-03-13 om 10 04 53" src="https://github.com/user-attachments/assets/f6158d61-7618-4c5a-9a43-2e816d84470a" />

***


Local storage code van Chris Donker

//opslaan form
// Function to save form data to localStorage
//Bron voor local storage : Chris Donker
function saveFormData() {
    console.log('test')
    // Get all input elements from the acquirer-1 fieldset
    const inputs = document.querySelectorAll('form fieldset label input');

    // Create an object to store the form data
    const formData = {};

    // Loop through each input and save its value
    inputs.forEach(input => {
        // For radio buttons, only save if checked
        if (input.type === 'radio') {
            if (input.checked) {
                formData[input.name] = input.id;
            }
        } else {
            // For text inputs, save the value
            formData[input.name] = input.value;
            console.log(formData);

        }
    });

    // Save the form data to localStorage
    localStorage.setItem('formData', JSON.stringify(formData));
}

// Function to load form data from localStorage
function loadFormData() {
    // Get the saved form data from localStorage
    const savedData = localStorage.getItem('formData');

    // If there's no saved data, exit the function
    if (!savedData) return;

    // Parse the saved data
    const formData = JSON.parse(savedData);

    // Get all input elements from the acquirer-1 fieldset
    const inputs = document.querySelectorAll('form fieldset label input');

    // Loop through each input and set its value from the saved data
    inputs.forEach(input => {
        if (input.type === 'radio') {
            // For radio buttons, check if the ID matches the saved value
            if (formData[input.name] === input.id) {
                input.checked = true;
            }
        } else if (input.name in formData) {
            // For text inputs, set the value
            input.value = formData[input.name];
        }
    });
}

// Function to attach event listeners to all form inputs
function setupFormPersistence() {
    // Get all input elements from the acquirer-1 fieldset
    const inputs = document.querySelectorAll('form fieldset label input');

    // Add change event listener to each input
    inputs.forEach(input => {
        input.addEventListener('input', saveFormData);
        // For radio buttons, also listen for the change event
        if (input.type === 'radio') {
            input.addEventListener('change', saveFormData);
        }
    });

    // Load saved form data when the page loads
    loadFormData();
}

// Initialize form persistence when the DOM is fully loaded
document.addEventListener('DOMContentLoaded', setupFormPersistence);
