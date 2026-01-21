# Short Response Questions

Answer the following questions in your own words. Each response should be 2-4 sentences.

## Question 1: Accessibility

What is accessibility and why does it matter? Name at least two ways that labels make our form inputs more accessible?

**Your Answer:**Accessibility means designing websites so that everyone, including people with disabilities, can use them effectively. It matters because it ensures equal access to information and functionality for users who rely on screen readers, keyboards, or other assistive technologies. Labels improve accessibility by clearly describing what each form input is for and by allowing screen readers to read the label when the input is focused. Labels also make it easier for users to click or tap the input by selecting the label text.

## Question 2: The `name` vs `id` Attribute

`for`, `name` and `id` are attributes we put on form labels and inputs, but they serve different purposes. Explain what each attribute is used for.

**Your Answer:**The id attribute uniquely identifies an element on a page and is often used to connect a label to an input using the for attribute. The for attribute on a label matches the input’s id so assistive technologies know they belong together. The name attribute is used when a form is submitted because it tells the server what each piece of data should be called. Without a name, the input’s value will not be sent to the server.

## Question 3: Input Types

Why do we use specific input types like `type="email"` or `type="number"` instead of just using `type="text"` for everything? What advantages do they provide?

**Your Answer:**We use specific input types like email or number to help ensure users enter data in the correct format. These input types provide built-in validation and can show helpful error messages if the format is incorrect. They also improve user experience by showing appropriate keyboards on mobile devices. This saves time and reduces the need for extra validation on the back end.

## Question 4: Form Submission

Form data is typically sent to a server (a computer that receives the data and does something with it). Provide an example of a real web application that uses a form and, to the best of your ability, explain what the application does with that form data.

**Your Answer:**A common example of a web application that uses a form is a login page. When a user submits their username and password, the data is sent to a server to be checked against stored account information. If the credentials match, the server grants access to the user’s account. If they do not match, the server sends back an error message.
