# Parent Teacher Conference Form

A clean and responsive HTML/CSS project for collecting information to schedule parent-teacher conferences. This form includes student details, parent/guardian information, preferred contact method, and additional notes.

## 📸 Preview

A modern form with:

* Midnight blue background
* Glassmorphism-style container
* Custom radio buttons
* Responsive layout
* Interactive submit button

## ✨ Features

* 📝 Student information section
* 👨‍👩‍👧 Parent/Guardian information section
* 📧 Preferred contact method selection
* 🗒️ Additional notes textarea
* 🎨 Custom styled radio buttons
* 📱 Responsive design
* 🌙 Dark-themed interface

## 🛠️ Technologies Used

* HTML5
* CSS3

## 📂 Project Structure

```text
parent-teacher-conference-form/
├── index.html
├── styles.css
└── README.md
```

## 📋 Form Sections

### Student Information

* Full Name
* Student Grade

### Parent/Guardian Information

* Parent/Guardian Name

### Preferred Contact Method

* Email
* Phone

### Additional Notes

* Concerns or topics to discuss during the conference

## 🎨 CSS Highlights

### Glassmorphism Container

The main form container uses a semi-transparent white background with rounded corners and shadow effects.

### Custom Radio Buttons

Radio buttons are styled using:

* `appearance: none`
* `::before` pseudo-element
* Smooth scaling transition

### Interactive Submit Button

The submit button changes color on hover for a better user experience.

## 🚀 How to Use

1. Download or clone the project.
2. Open `index.html` in your browser.
3. Fill out the form.
4. Click **Submit Form**.

## 💻 Run Locally

```bash
git clone https://github.com/yourusername/parent-teacher-conference-form.git
cd parent-teacher-conference-form
open index.html
```

## 📚 Concepts Practiced

* Semantic HTML elements
* Forms and input validation
* Fieldsets and legends
* CSS selectors
* Pseudo-elements (`::before`, `::placeholder`)
* Pseudo-classes (`:hover`, `:checked`)
* Responsive design
* Custom form controls

## 📌 Example Code

```html
<h1 class="title center">Parent Teacher Conference Form</h1>
```

```css
input::placeholder {
  color: whitesmoke;
}
```

## 🌟 Future Improvements

* Add email and phone input fields
* Connect to a backend for form submission
* Display success messages
* Improve accessibility with ARIA labels

## 👩‍💻 Author

Created by Noor as part of HTML and CSS practice.

## 📄 License

This project is open source and free to use for learning purposes.
