# oddball-code-challenge-repo-1756214453701-bergman-full-stack

# Coding Challenge

## Problem Description

Hi Josh! As a Full Stack Engineer at Wilcore, you will be responsible for building reusable React components and developing secure APIs to manage form-related services on VA.gov. In this coding challenge, you will create a simple form builder application that allows users to dynamically generate forms based on JSON schema input. The application should be able to validate the form data against the provided schema and display appropriate error messages.

Your task is to build the front-end using React, and back-end using Ruby on Rails. You will create a RESTful API to handle form submissions and schema retrieval.

## Requirements

1. **Front-end**:
   - Build a React application that:
     - Takes a JSON schema definition as input.
     - Dynamically generates a form based on that schema.
     - Validates user input against the schema.
     - Displays error messages for invalid inputs.
     - Submits valid form data to the back-end API.

2. **Back-end**:
   - Create a Ruby on Rails API that:
     - Accepts the JSON schema and stores it.
     - Handles form submissions and validates the data against the stored schema.
     - Returns appropriate responses based on validation results.

3. **Accessibility**:
   - Ensure that the application meets basic accessibility standards (e.g., using semantic HTML, ARIA attributes where necessary).

4. **Testing**:
   - Write basic unit tests for both the front-end and back-end components.

## Technical Specifications

- **Front-end**:
  - Use React for building the UI.
  - Make use of functional components and hooks.
  - Utilize a library like `react-jsonschema-form` for handling form generation (simulated).
  
- **Back-end**:
  - Use Ruby on Rails to create a RESTful API.
  - Implement basic authentication.
  
- **Database**:
  - Use SQLite for simplicity.

## Evaluation Criteria

Your submission will be evaluated based on the following criteria:

1. **Functionality**: Does the application meet the requirements specified?
2. **Code Quality**: Is the code well-organized, readable, and maintainable?
3. **Accessibility**: Does the application adhere to basic accessibility standards?
4. **Error Handling**: Are appropriate error messages displayed for invalid inputs?
5. **Testing**: Are there unit tests for both the front-end and back-end?

## Submission Instructions

1. Fork this repository.
2. Create a new branch titled `form-builder-challenge`.
3. Implement the form builder application as specified.
4. Include clear instructions on how to run your application in a `README.md` file.
5. Push your changes and submit a pull request.

### Starter Code Files

To help you get started, here are some starter code files with intentional bugs for you to identify and fix:

**1. `front-end/src/App.js`**
```javascript
import React, { useState } from 'react';
import Form from './Form';

function App() {
    const [schema, setSchema] = useState('');
    const [formData, setFormData] = useState({});

    const handleSchemaChange = (event) => {
        setSchema(event.target.value);
    };

    const handleSubmit = () => {
        // Submit form data to backend
        fetch('/api/submit', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
            },
            body: JSON.stringify(formData),
        }).then(response => {
            if (!response.ok) {
                // Handle error here
                alert('Submission failed');
            } else {
                alert('Form submitted successfully');
            }
        });
    };

    return (
        <div>
            <textarea value={schema} onChange={handleSchemaChange} placeholder="Enter JSON schema here..." />
            <Form schema={schema} formData={formData} setFormData={setFormData} />
            <button onClick={handleSubmit}>Submit</button>
        </div>
    );
}

export default App;
```

**2. `front-end/src/Form.js`**
```javascript
import React from 'react';

const Form = ({ schema, formData, setFormData }) => {
    const generateFormFields = () => {
        // Simulating JSON schema parsing
        const fields = JSON.parse(schema).properties;
        return Object.keys(fields).map(key => (
            <div key={key}>
                <label>{fields[key].title}</label>
                <input type="text" onChange={(e) => setFormData({...formData, [key]: e.target.value})} />
            </div>
        ));
    };

    return (
        <form>
            {generateFormFields()}
        </form>
    );
};

export default Form;
```

**3. `backend/app/controllers/forms_controller.rb`**
```ruby
class FormsController < ApplicationController
    def submit
        schema = FormSchema.find(params[:schema_id])
        # Validate form data against schema
        if !valid_data?(schema, params[:data])
            render json: { error: "Validation failed" }, status: 422
        else
            # Save data to database (not implemented)
            render json: { message: "Data saved successfully!" }, status: :created
        end
    end

    private

    def valid_data?(schema, data)
        # Pseudo validation logic
        schema.valid?(data)
    end
end
```

**4. `backend/config/routes.rb`**
```ruby
Rails.application.routes.draw do
    post '/api/submit', to: 'forms#submit'
end
```

**Note**: The above starter files contain bugs that you will need to identify and fix as part of the challenge. Good luck, Josh!