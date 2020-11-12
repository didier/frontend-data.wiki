# Setting up the Svelte project
This project uses [Svelte](https://svelte.dev/), a modern front-end web framework. What makes Svelte different than other frameworks is that Svelte is in fact a compiler — this means it can statically analyse your code and only bundle components, functions and styles you actually use in your application. This makes it much faster than others. It also works directly with the DOM, instead of using a virtual DOM.

## The Stack
I'll be using the [Svite](https://github.com/dominikg/svite) builder, which the Svelte equivalent of Vue's [Vite bundler](https://github.com/vitejs/vite#readme).
For more details on the tech used, refer to [Technical Details]('./Technical-Details')

```bash
npx svite create -pm yarn -t postcss-tailwind -sc frontend-data

# Use npx to create a new Svite app, using yarn as a package manager, and use the template for PostCSS and TailwindCSS
```