<!-- ama:start -->
# Alexey Melnikov

**AI Product Engineer**

Gold Coast, Australia · open for remote roles

<p><a href="https://amaagent.app/u/alexey-melnikov"><img src="https://amaagent.app/api/public/alexey-melnikov/avatar/card.jpg?v=8e7b86c3" alt="Alexey Melnikov’s live AI avatar" title="Alexey Melnikov’s live AI avatar" width="320"></a></p>

### [Talk to my avatar →](https://amaagent.app/u/alexey-melnikov)

I build AI products and bring about 15 years of software engineering experience to this work. My projects include AI agents that help professionals present their work to recruiters, an assistant that hires helpers for email, calendar and errands, a Sui wallet that explains each transaction before the user signs, a house planner for homes built on the owner's own land, a crypto arbitrage monitoring desk, and a World Cup prediction game for friend groups.

[GitHub](https://github.com/alexey-ernest) · [alexey-melnikov@amaagent.app](mailto:alexey-melnikov@amaagent.app) · [\+61420118982](tel:+61420118982)

## What I have built

#### AMA

*Founder &amp; architect · Nov 2026 – present*

AMA is a personal AI agent that lets software builders and other professionals show their work to recruiters and clients, who can read a published résumé and ask questions about the owner's projects. It answers only from what the owner chooses to make public, so recruiters can see what a builder has actually made without relying on a text résumé alone.

<p><a href="https://amaagent.app/api/public/alexey-melnikov/videos/vid_4b1144154d06670c"><img src="https://amaagent.app/api/public/alexey-melnikov/videos/vid_4b1144154d06670c/play" alt="▶ Watch the video of AMA (0:50)" title="▶ Watch the video of AMA (0:50)" width="320"></a></p>

<p><a href="https://amaagent.app/api/public/alexey-melnikov/shots/sht_96f31c843a02ee7a"><img src="https://amaagent.app/api/public/alexey-melnikov/shots/sht_96f31c843a02ee7a" alt="Résumé" title="Résumé" width="200"></a> <a href="https://amaagent.app/api/public/alexey-melnikov/shots/sht_018f9056e8c5e282"><img src="https://amaagent.app/api/public/alexey-melnikov/shots/sht_018f9056e8c5e282" alt="Chat: owner tells AMA about work" title="Chat: owner tells AMA about work" width="200"></a> <a href="https://amaagent.app/api/public/alexey-melnikov/shots/sht_8b8b1ee98722626e"><img src="https://amaagent.app/api/public/alexey-melnikov/shots/sht_8b8b1ee98722626e" alt="Scan report" title="Scan report" width="200"></a> <a href="https://amaagent.app/api/public/alexey-melnikov/shots/sht_5bee44e90c14d062"><img src="https://amaagent.app/api/public/alexey-melnikov/shots/sht_5bee44e90c14d062" alt="Priya Raman" title="Priya Raman" width="200"></a></p>

<details>
<summary>How it works</summary>

AMA is a public résumé and personal agent that lets software builders and other professionals show their work rather than only describe it, and lets recruiters and clients look, ask and try for themselves. Its main features are a published résumé whose projects come from the owner's own GitHub repositories and are kept current as the code changes, and short videos of each project running on made-up data, which visitors see only after the owner approves them. Visitors can use Ask My Agent to put questions to an AI that answers in the first person, says it is an AI, and uses only what the owner has allowed that visitor to read, with citations to the underlying work. The owner decides, memory by memory, who may view, ask about, download or interact with each part, and access is denied by default. An owner can also ask for a tailored résumé and cover letter for a specific job, shared as a link, and can test the résumé against common recruiter questions before sending it out. The system is built from a web app on the owner's device, a server that holds all state in a Postgres database with semantic search, a background job runner that does the long reading and video work, and a native iPhone app that keeps the owner's own job-board sessions in use for profile sync and job search. Information flows from the owner's repositories and chat into a memory, the memory feeds the résumé and the agent, and every visitor answer passes through the access rules before it is shown.

</details>

`TypeScript` `Node.js` `React` `Tailwind CSS` `PostgreSQL` `pgvector` `Restate` `Anthropic Claude`

---

#### DeepMarket

*Subagents father · Oct 2026 – Nov 2026*

DeepMarket is a personal assistant for individuals and households who want help with their inbox, calendar, bookings, bills and errands without handing over their private accounts. Through a chat, it hires independent sub-agents and pays them in USDC through an escrow that releases payment only when the user accepts the result, and nothing is sent, booked or paid until the user approves it with a passkey.

<p><a href="https://amaagent.app/api/public/alexey-melnikov/videos/vid_f81d102773dc19b2"><img src="https://amaagent.app/api/public/alexey-melnikov/videos/vid_f81d102773dc19b2/play" alt="▶ Watch the video of DeepMarket (0:57)" title="▶ Watch the video of DeepMarket (0:57)" width="320"></a></p>

<details>
<summary>How it works</summary>

DeepMarket is an assistant for individuals and households that handles email, calendar, bookings, bills and errands while keeping the person's private accounts and data under their control. It turns actionable email into tasks and drafts suggested replies, which are sent only after the person approves them with a passkey and can be cancelled during a two-minute hold. People can hire travel, shopping and search agents from the chat and compare their results as cards with links, and they can watch a flight fare and receive an alert when it drops well below its usual price. The assistant also checks bills, compares energy plans, follows up an emailed claim until it is settled, and lets the person approve account changes such as cancellations or payments on their phone after seeing every term. Behind the chat sit the person's own app on their phone or computer, a private runtime that holds their mail, credentials and memories, a marketplace of independent sub-agents paid through an on-chain escrow in USDC, and a private browser that works on the person's logged-in sites. Messages and approvals pass between these parts, and nothing consequential happens until the person approves exactly what will occur.

</details>

`Rust` `Restate` `PostgreSQL` `pgvector` `Anthropic Messages API` `Voyage AI` `Solidity` `Foundry`

---

#### OpenSui

*Sole builder and architect · Aug 2026 – Nov 2026*

OpenSui is a Sui wallet for people who cannot read the transactions their wallet asks them to sign and for new users who hold no SUI yet. It shows each transaction in plain sentences with the amounts before signing, and lets people save any transaction as a template to repeat across one wallet or many.

<p><a href="https://amaagent.app/api/public/alexey-melnikov/videos/vid_62fc04e84d3bebf0"><img src="https://amaagent.app/api/public/alexey-melnikov/videos/vid_62fc04e84d3bebf0/play" alt="▶ Watch the video of OpenSui (0:52)" title="▶ Watch the video of OpenSui (0:52)" width="320"></a></p>

<details>
<summary>How it works</summary>

OpenSui is a non-custodial wallet for the Sui blockchain that shows people what they are signing before they sign it. Each transaction is simulated and explained in plain language, with the net change in coins shown beside it, so nobody has to approve a bare hash. Users can send coins to an address or a SuiNS name, pay network fees in other coins or receive sponsored gas, and trade, lend and borrow across several Sui protocols from one place. Any transaction can be saved as a reusable template and run again against live balances, including across a selection of wallets in a shuffled, paced sequence with a report for each run. The wallet also includes an end-to-end encrypted messenger that lets people send messages, payments and files to any Sui address without registering. The phone and browser parts of the wallet share the same core logic, and the signing happens only on the user's own device, where the keys are kept encrypted. A browser extension connects websites through the Sui Wallet Standard and opens an approval window for each request. Messages and attachments pass through a relay service, and files are stored on the Walrus network, while a separate gas station service pays network fees on the user's behalf.

</details>

`TypeScript` `React` `WXT` `Capacitor` `Sui TypeScript SDK` `Argon2id` `Noble curves` `Noble ciphers`

---

#### Varvarovka

*Experimentator · Nov 2026*

Varvarovka is a house planner for people who want to design a home on their own land without CAD skills. You describe the house in a chat and watch it appear on a 3D model of your lot, with each change checked against boundary and safety rules, and you can walk through the result at eye height.

<p><a href="https://amaagent.app/api/public/alexey-melnikov/videos/vid_9d1ff7b122fc21ef"><img src="https://amaagent.app/api/public/alexey-melnikov/videos/vid_9d1ff7b122fc21ef/play" alt="▶ Watch the video of Varvarovka (0:50)" title="▶ Watch the video of Varvarovka (0:50)" width="320"></a></p>

<details>
<summary>How it works</summary>

Varvarovka is a house design tool that lets someone plan a house on their own plot of land without CAD skills. A user can start from an empty lot or from an example villa, or simply describe the rooms they want, such as 3 bedrooms and 2 bathrooms, and receive a full single-storey plan in well under a second. Changes can be requested in plain words, such as moving the sofa 30 cm to the left, and the scene updates at once, with each saved change kept as a numbered version that can be returned to. A floor plan image or a scanned survey sheet can be imported, after which one lot is chosen and its ground is cut out as the site. Users can walk through the house and lot at eye height, opening doors and climbing small steps, and can request a photoreal render of the current view lit for a chosen date and time. The design is also checked for safety and use, flagging steep paths, pools a child could reach, and furniture that cannot be reached. The app runs in the browser as an installable web app, with its three-dimensional scene drawn by three.js and a chat assistant that edits the design only through typed tools on a server. Shared geometry rules are applied both in the browser and in a headless renderer, and the data is stored in Postgres.

</details>

`three.js` `delaunator` `React` `Vite` `ajv` `Postgres` `pgvector` `Anthropic Claude`

---

#### EdgeRunner

*Founder and trader · 2022–present*

EdgeRunner is a monitoring and trading desk for crypto traders and arbitrage operators who hold coins on several exchanges and on-chain venues. It ranks live arbitrage routes by dollars earned per hour of capital tied up, with a safety verdict on each, so they can act only on opportunities that are executable and able to settle.

<details>
<summary>How it works</summary>

EdgeRunner is a trading toolkit for crypto traders who hold coins on many exchanges and on-chain venues, and it judges price gaps at the size that can actually fill, net of fees, on order books that are in sync, with a transfer route that can settle. Users scan live arbitrage routes on a board ranked by dollars per hour of capital time, each marked recommended, caution or avoid by a safety score. They can walk a route leg by leg in the browser, placing limit orders and on-chain swaps while their keys stay in an encrypted vault on their own device. A transfer-time estimate shows how long a move between chains will take, and a top-up step funds the first leg of a route from the balances running low. Users can also check each venue's health by measuring how fresh its order books are, and review realized profit per asset. The app on the user's device talks to a Rust server that streams live order books from about two dozen exchanges, keeps each book accurate, and scores every possible route. Exchange calls that need signing pass through a relay server to fixed exchange hosts, while on-chain books are read directly from blockchain state, and a local database keeps the order history.

</details>

`Rust` `Tokio` `tokio-tungstenite` `crossbeam-channel` `axum` `tower-http` `SQLite` `crc32fast`

<details>
<summary>2 more projects</summary>

#### FIL 2026 — Football Is Life

*Sole builder, architect and player · Apr 2026 – Aug 2026*

FIL 2026 is a World Cup prediction game for groups of friends who want to play against each other for a shared USDC prize pool. Players join a private league with an invite code, answer live Yes/No pop-up questions during matches, and trade positions on match outcomes, so that a group can follow every game together without needing crypto experience.

<p><a href="https://amaagent.app/api/public/alexey-melnikov/videos/vid_5d497af5d8e2897b"><img src="https://amaagent.app/api/public/alexey-melnikov/videos/vid_5d497af5d8e2897b/play" alt="▶ Watch the video of FIL 2026 — Football Is Life (0:41)" title="▶ Watch the video of FIL 2026 — Football Is Life (0:41)" width="320"></a></p>

<p><a href="https://amaagent.app/api/public/alexey-melnikov/shots/sht_b3b093e1231146b2"><img src="https://amaagent.app/api/public/alexey-melnikov/shots/sht_b3b093e1231146b2" alt="Football Is Life 2026" title="Football Is Life 2026" width="200"></a> <a href="https://amaagent.app/api/public/alexey-melnikov/shots/sht_1536db381960c1b9"><img src="https://amaagent.app/api/public/alexey-melnikov/shots/sht_1536db381960c1b9" alt="Office World Cup Pool" title="Office World Cup Pool" width="200"></a> <a href="https://amaagent.app/api/public/alexey-melnikov/shots/sht_bfcaff2c9898a6f0"><img src="https://amaagent.app/api/public/alexey-melnikov/shots/sht_bfcaff2c9898a6f0" alt="Ranks" title="Ranks" width="200"></a> <a href="https://amaagent.app/api/public/alexey-melnikov/shots/sht_22a0d36c6c46f0b6"><img src="https://amaagent.app/api/public/alexey-melnikov/shots/sht_22a0d36c6c46f0b6" alt="Friday Night Futbol" title="Friday Night Futbol" width="200"></a> <a href="https://amaagent.app/api/public/alexey-melnikov/shots/sht_f4129a8042db5794"><img src="https://amaagent.app/api/public/alexey-melnikov/shots/sht_f4129a8042db5794" alt="Match 14 live chart with the pop-up question open, 30 s coun" title="Match 14 live chart with the pop-up question open, 30 s coun" width="200"></a> <a href="https://amaagent.app/api/public/alexey-melnikov/shots/sht_838fe05a94db1e2c"><img src="https://amaagent.app/api/public/alexey-melnikov/shots/sht_838fe05a94db1e2c" alt="Match 14 commentary" title="Match 14 commentary" width="200"></a></p>

<details>
<summary>How it works</summary>

FIL 2026 is a World Cup game for groups of football fans who want to play each other for a shared USDC prize pool. Friends join a league with an invite code and stake USDC into a pot the group shares, and the stakes are held in an on-chain escrow. During live matches, players answer Yes/No pop-up questions such as whether a particular player will score in the next ten minutes, and they can buy and sell Yes/No positions on match outcomes with points while following a live win-probability chart. Players also collect player cards from the picks they get right, trade them card for card with league-mates, and use them in lineup battles against each other. Players can sign in with Google, Facebook or Twitch without needing a crypto wallet. The app is a web app with a server that tracks live match data from a sports data provider, runs the game rules and settles points, and a Sui blockchain layer that holds the stake escrow and mints the cards as NFTs. An AI service writes the pop-up questions, narrates battles and produces card art, and push notifications tell players when a question opens or a card arrives.

</details>

`TypeScript` `Node.js` `Fastify` `SQLite` `Zod` `Sui Move` `Sui TypeScript SDK` `Mysten dapp-kit`

---

#### CyclePath

*Builder*

CyclePath is an AI agent library I built for incidents and self-recovery of live systems such as EdgeRunner. It reads telemetry and logs in real time and uses Ops APIs to stop, pause or resync venues, resync stuck order books, change live configuration and subscribe to newly found markets, asking an administrator to confirm some actions.

</details>

<br>

## Experience

#### Founder at AMA agent

*Nov 2026 - now*

I built AMA, a public résumé and personal agent that lets recruiters and clients read my published work and ask questions about it. Its projects come from my own GitHub repositories and stay current as the code changes, with short videos of each running on made-up data. Visitors' questions are answered only from what I choose to make public, and every answer cites its underlying work. I also designed the system end to end, from the web app and server to the background job runner, the database with semantic search, and a native iPhone app that keeps my job-board profiles in sync.

---

#### Lead Developer at FCFS

*2022 – present*

At FCFS I build my own products in crypto and AI, and all of my projects this year are under the company. I build AMA, a professional agent that learns my work from one chat and my GitHub repositories, then keeps a public résumé with screenshots, narrated videos and an AI avatar introduction, where visitors can ask questions while I control what each audience sees. I also build DeepMarket, a personal assistant that hires specialised sub-agents to handle errands from my own wallet, with nothing sent, booked or paid until I approve it with my passkey. Other products include OpenSui, a self-custody Sui wallet that explains each transaction in plain words before signing; Varvarovka, an AI-assisted house planner on a 3D model of a real lot; EdgeRunner, an arbitrage monitoring and trading desk across crypto exchanges and on-chain venues; and FIL 2026, a social World Cup prediction game with private leagues, staked USDC and collectible NFT player cards.

---

#### Geological data digitisation at Google X

*Senior Software Engineer · 2021 – Mar 2022*

Geological data digitisation work for petroleum-industry teams, turning drilling-well records and technical documents into structured data for digital geological mapping. The software reads colours, shapes and visual patterns in scanned records, and the work was carried out as a research and development engagement for Google X through EPAM Systems.

<p><a href="https://amaagent.app/api/public/alexey-melnikov/videos/vid_09ecc12f1d68e7be"><img src="https://amaagent.app/api/public/alexey-melnikov/videos/vid_09ecc12f1d68e7be/play" alt="▶ Watch the video of Geological data digitisation at Google X (0:43)" title="▶ Watch the video of Geological data digitisation at Google X (0:43)" width="320"></a></p>

<details>
<summary>How it works</summary>

This project turns geological and drilling-well records from petroleum-industry sources into structured digital data that can feed digital geological maps. The software reads scanned or digitised technical documents and locates the colours, shapes and visual patterns they contain, so that information which used to exist only as drawings and printed logs can be searched, compared and used in mapping. Image-recognition methods, built on machine-learning, computer-vision and image-processing libraries, do the detection, and the results are organised into records that geologists can work with directly. The work also covered processing of seismic-sensor and other technical data, with prototypes tested and reviewed before they were adopted in the wider pipeline. Everything runs as Python software on the team's own servers, where the records are read in, analysed and written out for mapping tools to pick up.

</details>

`Python`

---

#### Self-service systems UI at Walmart

*Senior Software Engineer · Jul 2020 – Jan 2021*

Self-service systems UI at Walmart is the customer-facing screens and reusable interface parts used at Walmart's self-service checkout and kiosk systems, helping shoppers move through their purchases on their own. The work covered building and testing features that connect those screens to internal services.

<details>
<summary>How it works</summary>

The project is the user interface for Walmart's self-service systems, the screens shoppers and staff use at self-checkout style terminals to complete tasks on their own. Its main feature is a set of reusable screens and interface pieces, so the same building blocks appear consistently across the different self-service flows. Each screen lets a user move through a task step by step, seeing the current state and the options available at that moment. The interface is built with React and TypeScript, with JavaScript in parts of the codebase. Behind the screens, the interface talks to Walmart's internal services through an API layer, sending requests for things like product and transaction information and showing the responses to the user. The work was delivered in short Agile cycles, with features checked by automated tests written in Jest and Enzyme and run in a continuous integration pipeline before release.

</details>

`JavaScript` `TypeScript` `React` `Jest` `Enzyme`

---

#### Verizon Smart City

*Senior Software Engineer · May 2019 – Jul 2020*

Verizon Smart City is a set of urban systems for cities that need to understand traffic and movement, letting city teams see how traffic flows and where emergency vehicles travel, so that they can manage roads and respond faster. Built and running in 2019 and 2020 as part of Verizon's smart city work.

<p><a href="https://amaagent.app/api/public/alexey-melnikov/videos/vid_d88ae8c7406c1885"><img src="https://amaagent.app/api/public/alexey-melnikov/videos/vid_d88ae8c7406c1885/play" alt="▶ Watch the video of Verizon Smart City (0:36)" title="▶ Watch the video of Verizon Smart City (0:36)" width="320"></a></p>

<details>
<summary>How it works</summary>

Verizon Smart City is a set of systems that gathers traffic and location data from traffic lights, emergency vehicles, telecommunications networks and other urban sources, then processes and analyses it so city operators can understand what is happening on their streets. Its main features are interactive traffic-analysis maps, which let users explore traffic patterns and location activity across a city on a geographic view, and geospatial visualisations that present the same data as layered images they can read at a glance. Behind these, a set of REST interfaces lets the front-end applications request processed data on demand. The system is built as a few connected parts: web applications in the browser show the maps and charts, backend services written in Scala and Node.js receive the incoming feeds, process them and answer requests, and a relational database hosted on AWS Aurora with MySQL stores the results. Data flows from the urban sources into the backend services, from there into the database, and out to the browser applications through the interfaces. Much of the effort went into keeping queries, interfaces and response times fast enough for large volumes of incoming data.

</details>

`Scala` `Node.js` `Express` `React` `Kepler.gl` `http4s` `Cats` `AWS Aurora/MySQL` `Docker` `DC/OS` `Jenkins`

<details>
<summary>1 more role</summary>

#### AI-powered trading platform at Watstock

*Lead Software Engineer · Nov 2016 – Sep 2017*

Watstock's AI-powered trading platform helps traders and investors anticipate market prices and trends, so they can make more informed buying and selling decisions. It serves both mobile and web users and draws on large volumes of market data.

<details>
<summary>How it works</summary>

The AI-powered trading platform aims to forecast market prices and trends so that its users can look ahead at likely movements before making trading decisions. Mobile and web apps let users reach the platform's predictions and related market data through a set of web interfaces. Behind those apps, large volumes of market data are gathered and processed continuously, both as streams arriving in real time and as batches that are prepared for analysis. Neural network models, including multilayer perceptron, recurrent and extreme learning machine designs, are trained on this data using GPU-equipped cloud computing, and the resulting predictions are passed back to the apps through the web interfaces. The data processing runs on Spark with AWS EMR providing the cluster capacity, while a Node.js service backed by MongoDB handles requests from the apps and stores results. Docker is used to package the services so they can be run consistently across environments.

</details>

`Spark` `Spark SQL` `Spark Streaming` `AWS EMR` `Node.js` `MongoDB` `Docker` `AWS` `Travis CI`

</details>

<br>

## Education

**Masters degree in Applied Mathematics and Informatics, Tomsk State University**

*2008*

Graduated with honours, specialising in software for computing systems and machines.

<br>

## Skills

`TypeScript` `JavaScript` `Rust` `C` `Python` `Distributed systems` `Cloud` `Fintech` `Low-latency, high-throughput coding` `Fullstack product delivery` `AI agents` `MCP` `AI-powered product design` `Real-time applications` `Machine learning` `Software architecture and system design`

---

[The whole résumé, and an agent that answers questions about it](https://amaagent.app/u/alexey-melnikov)

<sub>This section is kept current by AMA from the résumé: a change made here is written over.</sub>
<!-- ama:end -->
