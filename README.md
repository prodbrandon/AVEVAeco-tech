## Welcome to TerraMind!

Here is the first version of our application deployed to the web, with future changes on the way.
In the repository is the application itself, along with the dataset used.

The working notes for what to change next are in [docs/README.md](docs/README.md): a full index of this repo, the order to tackle the web app, the forecast, and a live model on Amazon Bedrock.

## Getting Started locally

The UI is Next.js. Analysis and Dashboard talk to the Flask-SocketIO server in `app.py` on port 5000. Start that process before the pages that open a socket. The server currently expects AWS credentials and the S3 object `SOIL DATA GR.csv`. The same file is at the repo root.

Then run the Next.js development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.
