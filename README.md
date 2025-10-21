## Project Overview
This project was built to test the accessibility of the Hugging Face API using a simple, clean, and interactive HTML UI. The Hugging Face API is a powerful resource for a variety of machine learning applications, and it is crucial to ensure that it can be reached reliably for consistent performance. This application provides a simple button that, once clicked, sends a request to the Hugging Face API and displays whether the API is reachable or not. This is a great tool for developers who are building applications with the Hugging Face API and need to quickly verify its accessibility. 

## Requirements
The application needs to satisfy the following evaluation criteria:
- The Hugging Face API must be reachable. This is tested by sending a GET request to the API and checking the response status. If the status is 200, the API is reachable. If the status is anything other than 200, or if there is an error in sending the request, the API is not reachable. 

## Installation & Setup
To use this application, follow these step-by-step instructions:
1. Download the HTML file from the repository.
2. Open it in your preferred browser.
3. Click on the "Test API" button to send a request to the Hugging Face API.
4. View the response below the button. It will show whether the API is reachable or not.

## Usage Instructions
Using this application is quite straightforward. It is built with a minimalist design to make it user-friendly. Once you've opened the HTML file in your browser, you will see a button labeled "Test API". Clicking this button will send a GET request to the Hugging Face API. The API's accessibility status will then be displayed below the button. You can click the button as many times as you want to repeatedly test the API's accessibility.

## Technical Details
This application is built entirely with HTML, CSS, and JavaScript. It uses the XMLHttpRequest object to send HTTP requests to the Hugging Face API. The CSS is written inside a style tag in the head of the HTML document, and the JavaScript is written in a script tag at the end of the body. The JavaScript code listens for a click event on the "Test API" button, sends a GET request to the API when the button is clicked, and updates the page with the result.

## Troubleshooting
If the application is not working as expected, here are a few things you can try:
1. Check your internet connection. Since this application sends requests to the Hugging Face API, it needs a stable internet connection to work.
2. Make sure JavaScript is enabled in your browser's settings.
3. Check the browser's console for any errors. If there are any, they might provide clues about what's going wrong.
4. If all else fails, try opening the HTML file in a different browser.

## License
This application is licensed under the MIT License. This means that you are free to copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions: The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.