# CV Application

A résumé builder made with React. Fill in your general information, education and work experience, then switch to view mode to see your CV.

**Try it:** https://cv-aplication-ecru.vercel.app

## Features

- **General information:** name, email, phone and address
- **Education:** school, title, city, country, start and end dates
- **Experience:** company, role, responsibilities, start and end dates
- One button switches every section between **edit** mode (forms) and **view** mode (the finished CV)
- **Load Template** fills in sample data, and **Reset Info** clears everything

## What I practiced

This was my first React project with real state. I used it to practice:

- `useState` and controlled inputs
- Splitting the UI into components (`GeneralInformation`, `EducationInfo`, `ExperienciesInfo`, `PreviewCv`)
- Passing state and handlers through props
- One CSS file per component

## Run it locally

```bash
git clone https://github.com/Jhazeel-mmh/CV-Aplication.git
cd CV-Aplication
npm install
npm run dev
```

Built with React and Vite. A project from [The Odin Project](https://www.theodinproject.com/lessons/node-path-react-new-cv-application).
