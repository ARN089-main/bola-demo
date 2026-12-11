# BOLA Demo

An interactive walk through Broken Object Level Authorization (OWASP API1:2023), in the spirit of
Anders Brownworth's blockchain demo. Change one number in a request and watch what the server does.

| Page | What it shows |
|---|---|
| Token | Logging in works: an edited token is refused |
| Request | Changing an order ID returns someone else's order |
| Compare | The same request against code with and without the owner check |
| Scan | A loop collects everyone's orders; random IDs don't stop it once they leak |
| Write | PUT and DELETE have the same problem |
| Fix | Six common fixes, tested against every caller and order |

It is one static file, `index.html`. The API is simulated in the browser, so there is no backend,
no build step and no real data. Open the file directly, or run `python3 -m http.server`.

## Host it for free

**GitHub Pages**: push this folder to a public repository, then Settings > Pages > Deploy from a
branch > `main` / `(root)`.

**Vercel**: import the repository and choose the "Other" preset with no build command, or run
`npx vercel --prod` in this folder.
