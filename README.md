# Traffic Alert

**Ask how the roads are in Dhaka and get an answer from people who are on them.**

[Try it](https://trafficalert-five.vercel.app) · [Open the chat](https://trafficalert-five.vercel.app/chat)

You type something like "I'm going from Gulshan to Dhanmondi, any issues on the way?" and it replies with the route, the areas you'll pass through, and what people have reported about them.

## Why it exists

Map apps often miss what is really happening on Dhaka's roads. A road can close for an event or a VIP movement with little warning, and that can make someone late for work or for the hospital.

People already solve this for each other. Hundreds of thousands of them share updates in Facebook traffic groups: which road is locked, which one has just reopened. But you have to scroll through posts and comments to find the one about your route, and it is soon out of date.

Traffic Alert puts that local knowledge behind a single question.

## What it does

- **Answers journey questions** using real driving routes from OpenStreetMap.
- **Matches reports to your route** by area name, because people write "Bijoy Sarani is stuck", not map coordinates.
- **Understands local names**, with about 80 Dhaka landmarks and their common Banglish spellings.
- **Labels how old each report is**, so old news isn't treated as current.
- **Takes new reports in the chat**, such as "heavy traffic on Mirpur Road".
- **Asks when it isn't sure** which place you mean, instead of guessing.

## Where it stands

This is an early prototype.

- **Reports are not live yet.** The stored reports are a snapshot taken by hand on 12 September 2026.
- **Reports sent through the live chat are not saved yet.** [#34](https://github.com/zayansalman/trafficalert/pull/34) adds a database for them.
- **Finding a steady source of fresh reports is the main open problem.** Meta closed its Groups API to outside apps in 2024, so posts can't be pulled from Facebook groups automatically.

Please don't rely on it for an emergency journey.

## How it works

```
your question
   ├─ places  → Dhaka landmark list, then OpenStreetMap search
   ├─ route   → OSRM driving directions → areas along the way
   └─ reports → recent posts and chat reports, each with its age
                     ↓
          the language model matches them and replies
```

The routing side is explained in [docs/routing.md](docs/routing.md).

## Run it yourself

You need Node.js and a [Gemini API key](https://aistudio.google.com/apikey). Routing and place search need no key.

```bash
git clone https://github.com/zayansalman/trafficalert.git
cd trafficalert
npm install
cp .env.example .env.local   # add your GEMINI_API_KEY
npm run dev
```

Then open http://localhost:3000.

## Contributing

Pick an [open issue](https://github.com/zayansalman/trafficalert/issues), branch off `main` and open a pull request. [AGENTS.md](AGENTS.md) has the workflow and the checks to run.

## Credits

Map data © OpenStreetMap contributors, available under the [Open Database License](https://www.openstreetmap.org/copyright). Routes come from [OSRM](https://project-osrm.org). Traffic Alert is not affiliated with Facebook or Meta.
