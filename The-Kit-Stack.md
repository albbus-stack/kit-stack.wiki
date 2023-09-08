## 🛠️ Svelte-kit

 Svelte-Kit was chosen as the full-stack framework, eliminating the need for a state management dependency and providing a faster and more robust development experience compared to Next.js.

## 🎨 DaisyUI

 For the design system, the stack uses Tailwind CSS with DaisyUI and Heroicons. Additionally, the project includes Fontsource for font management.

## 🧹 Prisma + tRPC

 Prisma, the database ORM, is combined with tRPC for typesafe API calls. Future plans include adding tRPC CRUD operations for the user model.

## 🔐 Supabase Auth

 Supabase Auth handles authentication, covering sign up, sign in, sign out, forgot password, change password, change email, change username, and account deletion. To further optimize the application, consideration is given to adding JWT validation to the tRPC server, reducing the number of requests to the Supabase API.

## 📝 Felte

 Felte is integrated into the stack for form validation, ensuring a smooth and robust experience when dealing with form submissions and errors.

## 🤖 Vercel

 Vercel is used for seamless deployment with continuous integration, making it easy to deploy the application with automatic database migrations.