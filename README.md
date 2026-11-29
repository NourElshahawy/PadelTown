<div align="center">

# PadelTown

A padel court booking platform with player, owner and admin areas.

<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" /> <img src="https://img.shields.io/badge/React-20232a?style=flat-square&logo=react&logoColor=61dafb" /> <img src="https://img.shields.io/badge/GSAP-88ce02?style=flat-square&logo=greensock&logoColor=white" /> <img src="https://img.shields.io/badge/Supabase-3ecf8e?style=flat-square&logo=supabase&logoColor=white" /> <img src="https://img.shields.io/badge/Sass-cc6699?style=flat-square&logo=sass&logoColor=white" />

</div>

## Features

- Browse and filter courts, with a results toolbar and filter sidebar
- Court booking flow with a confirmation page
- Find a playing partner
- Tournaments and a news section
- Register, login, forgot and reset password, complete profile
- Owner dashboard and admin area
- Transactional email with Resend, sitemap and robots

## Tech stack

Next.js (App Router), React, GSAP, Swiper, AOS, Recharts, React Hook Form, Axios, Bootstrap, Sass, Supabase, Resend.

## Run locally

```bash
npm install
cp .env.example .env.local   # then fill in the values
npm run dev
```

Required variables: `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `NEXT_PUBLIC_SITE_URL`, `RESEND_API_KEY`, `RESEND_FROM_EMAIL`.

## Author

**Nour Elshahawy**, Frontend Developer · [Portfolio](https://portofolio-iota-beryl-15.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/nour-elshahawy-920a6b238/)
