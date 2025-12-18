Python Fundamentals - Assignment 2
Aiwibi Medtech Learning Initiative 2025
Hello everyone,
This assignment will test your ability to work with Python's powerful data structures. The exercises below are based on practical scenarios you might encounter in a health or data management setting.
Please complete both exercises in a single Jupyter Notebook file.

Exercise 3: Managing a Clinic's Vaccine Inventory 
Scenario: You are helping to manage the vaccine inventory for a local health clinic. The current stock of vaccines is stored in a list.
Your Task: Perform the following inventory management tasks using a Python list. Please complete each step in order in your code cell(s).
Create a list called vaccine_inventory containing the following vaccines: ['BCG', 'Polio', 'Hepatitis B', 'Measles', 'Tetanus'].
A new shipment has arrived with the 'Yellow Fever' vaccine. Add it to the end of your inventory list.
You've been asked to perform a stock check. Print a message that says: There are currently [number] types of vaccines in inventory., using the len() function to get the number of items.
You notice a data entry error. The vaccine listed as 'Tetanus' should actually be 'Tetanus-Diphtheria'. Update the list to correct this.
A special vaccination campaign requires the 'HPV' vaccine. Add it to the list as the third item in the inventory (at index 2).
The 'Polio' vaccine has been fully used up. Remove it from the inventory list.
For the final inventory report, you need the list of vaccines sorted in reverse alphabetical order. Sort the list accordingly and print the final inventory.

Exercise 4: Patient Medical Record Dictionary 
Scenario: You are creating a digital record for a new patient using a Python dictionary. Dictionaries are perfect for this because they allow you to store different pieces of related information using key-value pairs.
Your Task: Follow these steps to build and manage the patient's record.
Create a dictionary named patient_record for a patient with the following information:
'patient_id': 'A-734-B'
'name': 'Kwame Mensah'
'year_of_birth': 1990
'has_allergies': False (This is a Boolean value!)
The patient just had their vitals taken. Add a new key called 'vitals' to the dictionary. The value should be a tuple containing their blood pressure and temperature: ('120/80', 37.1). (A tuple is a good choice here because these specific readings should not be changed).
The patient mentions they have an allergy to Penicillin. Update the value of the 'has_allergies' key to True.
You need to create a list of all the data points (the keys) you have recorded for this patient so far. Create a variable called record_keys and assign it the keys from your dictionary.
Print the patient_record dictionary to see the complete, updated record.
Print the record_keys variable to show your list of recorded data points.

Submission Instructions
Save your work in a Jupyter Notebook file named YourName_Assignment2.ipynb.
Upload the single .ipynb file to the assignment in Google Classroom and click "Turn in".