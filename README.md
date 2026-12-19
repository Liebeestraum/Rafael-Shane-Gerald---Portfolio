# Rafael-Shane-Gerald---Portfolio
# My portfolio website

This is my personal portfolio. I'm an Information Systems student at Universitas Tarumanagara, and I'm looking for systems analyst and business analyst roles, internships included. I made it so I have one link to put on my CV and in applications.

Live site: [paste your Vercel link here]

It's just HTML and CSS. No framework, no JavaScript, nothing to install.

## What's in this repo

- `index.html` is the page itself
- `index.css` is all the styling
- `Portrait.jpg` is my photo at the top

## What's on the page

My projects (FlashPedition, Xing Fu Academy, SeatSmart, my thesis consultation app, and a few small Python exercises), my skills, my education and certificates, and my contact links. The project info comes from my GitHub repos and my CV, so when something changes there I have to update this page by hand.

The colors switch to dark mode automatically if your device is set to dark. It should also work on phones.

## Running it on your computer

Download the repo and open `index.html` in a browser. Keep the three files in the same folder, otherwise the styles and photo won't show up.

## Hosting

It's hosted on Vercel and connected to this repo. I left the build settings empty since it's only static files. When I push a change to GitHub, Vercel redeploys it by itself.

## Stuff that went wrong

- At first none of my CSS loaded. I had typed `ref` instead of `rel` in the `<link>` tag, and I also had two `href`s in one tag. Using two separate `<link>` tags fixed it.
- Note to self: file names are case sensitive on Vercel, so `Portrait.jpg` has to match exactly.

## To do

- Replace the small Python exercises with a bigger data project
- Write a bit more about what I actually did in each project
- Test it on more phones
- Maybe add a light/dark toggle (right now it just follows the device setting)

## Credits

- Fonts are Bricolage Grotesque and Newsreader from Google Fonts.
- The first draft of the layout was made with help from Claude (an AI assistant). I've changed a lot since then, like moving the CSS into its own file, redoing the header and photo, and adding my links.
- The photo is me, so please don't reuse it. You can look through the code if you're curious.
