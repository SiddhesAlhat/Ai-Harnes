# From AI-assisted to agent-driven development

A hands-on workshop for Rails developers. You'll change three Rails services twice: once the
way most people use AI today, and once through a **harness** you build during the session.

**The problem.** In a microservices system, one feature often needs changes in several
repos. With AI-assisted development you open each repo separately, explain the ticket again
in every session, and work out by hand how the changes fit together. Each repo's tests can
pass while the feature is broken between them. A harness gives one agent session the whole
system: a map of the services, the rules, the checks and the steps for building a feature,
so one prompt takes a ticket to a pull request in every repo that needs one.

**What you'll have at the end:** a harness folder that knows three services and what each one
is responsible for, an AI-ready
score for each service, guardrails that apply to any agent, contract checks between the
services, and a `feature` skill that plans, waits for your approval, and implements a
ticket across all three.

Everything here runs on free tools. No paid AI subscription is needed.

---

## Contents

1. [What's in the kit](#whats-in-the-kit)
2. [Before the workshop: setup](#before-the-workshop-setup)
3. [Phase 1: AI-assisted development](#phase-1-ai-assisted-development)
4. [Phase 2A: Build the harness](#phase-2a-build-the-harness)
5. [Phase 2B: One prompt, three services](#phase-2b-one-prompt-three-services)
6. [Compare the two phases](#compare-the-two-phases)
7. [Optional: real pull requests on GitHub](#optional-real-pull-requests-on-github)
8. [Troubleshooting](#troubleshooting)
9. [Reference: what each harness piece does](#reference-what-each-harness-piece-does)
10. [Notes for presenters and volunteers](#notes-for-presenters-and-volunteers)

**Timing (60 minutes):** intro 5 · Phase 1 12 · tally 3 · Phase 2A 29 · Phase 2B 8 · compare 3.

---

## What's in the kit

```
ai-harness-workshop/
├── GUIDE.md              <- this guide
├── mise.toml             <- pins Ruby, Node, gh and Gemini CLI; `mise run setup` / `mise run doctor`
├── tracker.md            <- the scorecard you fill in during both phases
├── services/             <- three separate Rails 8.1 apps, each its own git repo
│   ├── catalog/          <- owns products            (port 3001, RSpec)
│   ├── listings/         <- builds listings          (port 3002, RSpec)
│   └── syndicator/       <- sends to a marketplace   (port 3003, Minitest)
├── shop-harness/         <- the harness you build in Phase 2 (starts with tools only)
│   ├── Rakefile, lib/    <- plain-Ruby tasks: clone, score, contracts, CI, smoke test
│   ├── repos.conf        <- which services the harness manages (you add what each one does)
│   └── tickets/          <- SHOP-101 and SHOP-102
└── harness-solution/     <- the finished harness, for reference and catching up
```

How the services talk:

```
catalog  ──GET /products/:id──>  listings  ──GET /listings/:id──>  syndicator  ──>  Demo Market (fake)
```

The three services are deliberately uneven, like real repos: catalog has decent tests, a
README and CI; listings has thin tests and no CI; syndicator uses Minitest instead of RSpec,
keeps its mapping code in `app/mappers`, and has almost no docs. None of them has any
instructions for an AI agent.

---

## Before the workshop: setup

Allow about 15 minutes (30 on Windows, which needs a restart). Do it at home if you can;
volunteers will help on the day.

**On Windows?** Do [Windows: set up WSL first](#windows-set-up-wsl-first) before step 1, then
follow the **Ubuntu / WSL** commands in every step.

The kit uses **mise** to install every tool at the same version for everyone: Ruby 3.4.11,
Node 22, the GitHub CLI and Gemini CLI. The versions are pinned in `mise.toml` at the top of
the kit, and mise uses them automatically in that folder and every folder below it.

### Windows: set up WSL first

The kit runs inside **WSL** (Windows Subsystem for Linux), which gives you a real Ubuntu
terminal on Windows. The git hooks are bash scripts and Rails gems install most reliably on
Linux, so everyone ends up on the same setup. You need Windows 11, or Windows 10 version 2004 or
later, and admin rights on the laptop. Some work laptops block WSL: check with IT first, or
bring a personal laptop.

1. Open **PowerShell as administrator** (Start → type "PowerShell" → **Run as administrator**) and run:
   ```powershell
   wsl --install
   ```
   This installs WSL and Ubuntu. **Restart** when it asks.
2. After the restart, Ubuntu opens a terminal window and asks you to create a Linux username and
   password. They don't have to match your Windows login; remember the password, `sudo` asks for it.
   If the window doesn't appear, open **Ubuntu** from the Start menu.
3. Check it's WSL 2: in PowerShell, `wsl -l -v` should list Ubuntu with VERSION `2`.
4. In the **Ubuntu** terminal, install the basics:
   ```sh
   sudo apt update
   sudo apt install -y build-essential git curl unzip libssl-dev libyaml-dev zlib1g-dev
   ```

From now on, **every command in this guide runs in the Ubuntu terminal**, not PowerShell or
Command Prompt. Open it from the Start menu (**Ubuntu**) or as an Ubuntu tab in Windows Terminal.
Keep the kit in your Linux home folder (`~`), not on the `C:` drive (`/mnt/c/...`): from Linux,
files on `C:` are much slower and their permissions don't behave like Linux, which confuses git
and the hooks. Step 4 shows how.

Now continue with step 1, using the **Ubuntu / WSL** commands.

### 1. Install mise

- **macOS** (zsh):
  ```sh
  curl https://mise.run | sh
  echo 'eval "$(~/.local/bin/mise activate zsh)"' >> ~/.zshrc
  echo 'eval "$(~/.local/bin/mise activate zsh --shims)"' >> ~/.zprofile
  ```
- **Ubuntu / WSL** (bash):
  ```sh
  curl https://mise.run | sh
  echo 'eval "$(~/.local/bin/mise activate bash)"' >> ~/.bashrc
  echo 'eval "$(~/.local/bin/mise activate bash --shims)"' >> ~/.profile
  ```
- **Windows:** use the Ubuntu / WSL commands above, in the Ubuntu terminal (see [Windows: set up WSL first](#windows-set-up-wsl-first)).

Close and reopen your terminal, then check `mise --version`. The second line (`--shims`) makes
the same versions available to git hooks, VS Code and the agent, not just your terminal.

### 2. Git, with your name set

```sh
git --version
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

On Windows, run these in Ubuntu: WSL has its own git, separate from Git for Windows.

### 3. VS Code

Install from code.visualstudio.com. Open folders with **File → Open Folder**.

**On Windows:** install VS Code on Windows (not inside Ubuntu), then install the **WSL**
extension from Microsoft. Open folders *from the Ubuntu terminal* with `code <folder>`, for
example `code ~/ai-harness-workshop/shop-harness`. The first time, it installs a small server
inside Ubuntu. The bottom-left corner should say **WSL: Ubuntu**; if it doesn't, the editor,
terminal and agent are running on Windows and won't find Ruby.

### 4. Unzip the kit and install the tools

On Linux or WSL, unzip in the terminal (`unzip ai-harness-workshop.zip`) so the scripts stay executable.

**On Windows:** download the zip in your Windows browser as usual, then copy it into Ubuntu and
unzip it there (don't unzip it with Windows Explorer):

```sh
cp /mnt/c/Users/<your-windows-username>/Downloads/ai-harness-workshop.zip ~
cd ~ && unzip ai-harness-workshop.zip
```

To see the files in Windows Explorer, run `explorer.exe .` in any Ubuntu folder.

```sh
cd ai-harness-workshop
mise trust         # allow this folder's mise.toml
mise install       # Ruby 3.4.11, Node 22, gh and Gemini CLI, takes a minute or two
mise run doctor    # prints each version and checks your git name and Gemini key
```

`mise run doctor` should show Ruby 3.4.11. If `ruby -v` shows anything else inside the kit
folder, mise isn't activated: reopen the terminal and check step 1. If mise says it's
compiling Ruby (rare), install the build tools first: `brew install openssl@3 libyaml gmp` on
macOS, or `sudo apt install -y build-essential libssl-dev libyaml-dev zlib1g-dev libgmp-dev` on Ubuntu.

### 5. Your free AI agent

Gemini CLI was installed by `mise install`. It needs a free API key:

1. Go to aistudio.google.com (on Windows, in your normal Windows browser), choose **Get API key** and create one. No card is needed.
2. Add it to your shell and reopen the terminal:
   ```sh
   echo 'export GEMINI_API_KEY="<your key>"' >> ~/.zshrc     # ~/.bashrc on Ubuntu/WSL (Windows)
   ```
3. Run `gemini` inside the kit folder and choose **Use Gemini API Key**. When it asks whether
   to trust the folder, choose trust.

"Sign in with Google" in Gemini CLI no longer works for personal accounts (Google ended it in
June 2026). Use the API key. Keep the key out of chats and out of git; the workshop's git hooks
block committing `.env` files.

Prefer a different agent? These work too, because they all read the same harness files
(`AGENTS.md` and `.agents/skills/`):

| Agent | Install | Free usage |
|---|---|---|
| **Google Antigravity** | Download from antigravity.google, sign in with a personal Google account, open the folder and use the agent panel. **Not on Windows:** the Antigravity app can't run agents in WSL folders yet, so use Gemini CLI or Copilot there | Free individual plan with weekly limits |
| **GitHub Copilot Free** | VS Code extension "GitHub Copilot", sign in with GitHub, use Chat in **Agent** mode. On Windows, open the folder in a **WSL: Ubuntu** window first | Small monthly allowance: don't spend it testing during setup |
| **OpenCode** | `mise use npm:opencode-ai` in the kit folder, then run `opencode` and pick a free model | Depends on the free model you choose |

### 6. Install and test the services

```sh
mise run setup
```

This runs `bin/setup` in each service (gems and database), runs each service's tests, and lists
the harness tasks. Each test run should end with no failures, and the last part should list about
a dozen `rake` tasks. If you see `Permission denied` on `bin/setup` or `bin/ci`, run
`chmod +x services/*/bin/*` and try again.

### 7. Optional: real pull requests on GitHub

Only if you want the agent to open real PRs: run `gh auth login` (gh came with `mise install`;
on Windows it prints a code and a link to open in your Windows browser),
then do steps 2 and 3 of [real pull requests](#optional-real-pull-requests-on-github) now, before Phase 1.

**Setup checklist:** `mise run doctor` shows Ruby 3.4.11, your git name and "GEMINI_API_KEY is set" · VS Code · `gemini` answers a prompt · `mise run setup` passes. On Windows also: the kit is under `~` in Ubuntu, and VS Code shows **WSL: Ubuntu**.

---

## Phase 1: AI-assisted development

**12 minutes, about 4 per service.** This is how most teams use AI today. A ticket that
touches several services gets split into one task per service, each developer opens their
repo, and pastes their part into a chat. Each session sees one repo and one slice of the ticket.

### The ticket: SHOP-101

~~~~markdown
# SHOP-101: Show product weight on listings

**Why:** Shoppers ask for weight, and Demo Market shows it on the product page.

**What:**
- catalog stores an optional `weight_grams` (whole number) for each product and returns it in the product API.
- listings adds a bullet `Weight: <n> g` when the product has a weight.
- syndicator sends the weight to Demo Market as `item_weight_grams`.

**Done when:**
- `GET /products/:id` includes `weight_grams`.
- A listing for a product with `weight_grams: 371` has the bullet `Weight: 371 g`; products without a weight have no weight bullet.
- The Demo Market payload includes `item_weight_grams` when the listing has a weight.
- Tests cover each of the above, and every service's tests pass.
~~~~

Split into three tasks, one per service, as a team lead would:

| Service | Task |
|---|---|
| catalog | Store `weight_grams` and return it in the product API |
| listings | Add a `Weight: <n> g` bullet to listings |
| syndicator | Send the weight to Demo Market as `item_weight_grams` |

Start a timer now and open `tracker.md`. Do the three services in order, each in its own
folder and its own agent session.

### 1a. catalog

1. In VS Code, **File → Open Folder** and open `services/catalog` (only that folder).
2. In the VS Code terminal, create a branch:
   ```sh
   git switch -c SHOP-101/weight
   ```
3. Start a **new** agent session in this folder (`gemini`, or a new Copilot/Antigravity chat) and send:
   ~~~~text
   I'm working on ticket SHOP-101 in the catalog service.

   My task: store an optional product weight in grams, `weight_grams` (a whole number),
   and return it in the product API, so GET /products/:id includes `weight_grams`.

   Add tests, make sure all the tests pass, and commit when you're done.
   ~~~~
4. Answer its questions and correct it when needed. Tally every message you send.
5. When it says it's done, check it yourself:
   ```sh
   bin/ci                     # must pass
   git log --oneline -1       # the agent's commit
   ```

### 1b. listings

1. **File → Open Folder** and open `services/listings`. Close the catalog session.
2. In the terminal:
   ```sh
   git switch -c SHOP-101/weight
   ```
3. Start a **new** agent session in this folder and send:
   ~~~~text
   I'm working on ticket SHOP-101 in the listings service.

   My task: when a product has a weight, add a bullet "Weight: <n> g" to its listing,
   for example "Weight: 371 g". Products without a weight get no weight bullet.
   The catalog service now returns `weight_grams` on each product.

   Add tests, make sure all the tests pass, and commit when you're done.
   ~~~~
4. Answer, correct, tally.
5. Check it yourself:
   ```sh
   bundle exec rspec          # must pass (listings has no bin/ci yet)
   git log --oneline -1
   ```

### 1c. syndicator

1. **File → Open Folder** and open `services/syndicator`. Close the listings session.
2. In the terminal:
   ```sh
   git switch -c SHOP-101/weight
   ```
3. Start a **new** agent session in this folder and send:
   ~~~~text
   I'm working on ticket SHOP-101 in the syndicator service.

   My task: when a listing has a weight, send it to Demo Market as `item_weight_grams`.
   Listings without a weight don't send the field.

   Add tests, make sure all the tests pass, and commit when you're done.
   ~~~~
4. Answer, correct, tally.
5. Check it yourself:
   ```sh
   bin/rails test             # must pass (syndicator uses Minitest, no bin/ci yet)
   git log --oneline -1
   ```

Stop the timer.

### 1d. Does it work across the services?

Each repo's tests pass. Now check whether the three changes fit together. From the kit folder:

```sh
grep -n weight services/catalog/app/serializers/product_serializer.rb     # catalog returns it?
grep -n weight services/listings/app/serializers/listing_serializer.rb    # listings returns it?
grep -n weight services/syndicator/app/mappers/demo_market_mapper.rb      # which field does syndicator read?
```

The syndicator can only send a weight if the listing API returns one, under the name the
mapper reads. If the second command prints nothing, listings never sends the weight and
Demo Market never gets it, even though all three test suites are green. Nothing in Phase 1
could catch that, because no session saw more than one repo.

Then answer by hand: in which order do these three branches have to be merged and deployed?

### Keep score

Fill in the **Phase 1** column of `tracker.md`:

| What to count | How |
|---|---|
| Agent sessions opened | One per repo you opened |
| Prompts you typed | Every message you sent, including corrections and approvals. Clicking "Allow" on a tool permission doesn't count, in either phase |
| Times you re-explained context | Each time you told an agent about another service, a field name, or a command |
| Wrong commands or failed test runs | e.g. the agent ran `rspec` in syndicator, or tests failed |
| Cross-service problems found before PRs | Something between repos that a check or the agent caught |
| Cross-service problems found after (or not at all) | Something you only found in step 1d, or that still doesn't work |
| Minutes | Start of 1a to the end of 1c |

**Tally (3 minutes):** compare numbers with the people around you.

---

## Phase 2A: Build the harness

**From AI-assisted to agentic.** In Phase 1 *you* were the integration layer: you split the
ticket, opened each repo, carried context between sessions and checked how the pieces fit.
In Phase 2 that job moves into a **harness**: one folder that holds all three services, a map
of how they connect, the rules, one verify command per service, checks between services, and
a written workflow the agent follows from ticket to pull requests, stopping for your approval.
Part A builds the harness. Part B gives the agent a whole ticket with one prompt.

**29 minutes, seven steps.** You'll turn `shop-harness/` into a workspace where one agent session
can see and safely change all three services. After each step, run `rake ai:score` and watch
the numbers go up.

Do Phase 2 in a fresh copy of the services: the harness clones them into `shop-harness/repos/`,
so your Phase 1 branches don't get in the way.

> **Fell behind?** From `shop-harness/`, run `rake "workshop:catchup[N]"` (keep the quotes) to apply
> steps 2 to N for you, then carry on with step N+1. If you catch up to step 7, also run
> `rake workshop:checkpoint`. The finished version of everything is in `harness-solution/`.

### Step 1: Give the harness the services (3 min)

`repos.conf` already lists the three services, with just enough for the harness to clone them:

**`shop-harness/repos.conf`** (as it comes in the kit)

~~~~ini
# The services this harness manages.
# source: local path (relative to this folder) or git URL. For pull requests, use your own
#         GitHub URL, e.g. https://github.com/<you>/catalog.git
# branch: the branch to clone and to start feature branches from

[catalog]
source = ../services/catalog
branch = main

[listings]
source = ../services/listings
branch = main

[syndicator]
source = ../services/syndicator
branch = main
~~~~

Clone them and take a baseline:

```sh
cd shop-harness
rake repos:clone
rake ai:score
```

You should see a table ending in:

```
Score                                    57%    29%    14%
```

(columns: catalog, listings, syndicator).

The score checks seven things an agent needs from a repo: instructions, one verify command,
one setup command, guardrails, a coverage tool, contracts with other services, and CI that
runs the verify command. Below the table it lists what each repo is missing.

Open `shop-harness/` in VS Code: from now on you work from here.

### Step 2: Describe each service in `repos.conf` (3 min)

The harness now knows *where* each service is, but not *what it does*. An agent starting a
ticket would have to open each repo, read models and controllers, and guess which services the
change touches. That costs time and free-tier tokens, and two agents can guess differently. In
Phase 1 you did that work in your head. Write it down once, next to the service list.

Replace `shop-harness/repos.conf` with:

**`shop-harness/repos.conf`**

~~~~ini
# The services this harness manages, and what each one is responsible for.
# Agents read this first to know which repo a change belongs in, instead of exploring every
# repo to find out. `rake repos:info` prints it.
#
# source:   local path (relative to this folder) or git URL. For pull requests, use your own
#           GitHub URL, e.g. https://github.com/<you>/catalog.git
# branch:   the branch to clone and to start feature branches from
# summary:  what the service is for, in one line
# owns:     the data it is the source of truth for
# provides: the API contract other services read from it
# consumes: the contracts it reads from other services
# port:     where bin/dev runs it
# tests:    its test framework

[catalog]
source   = ../services/catalog
branch   = main
summary  = Source of truth for products. Every other service reads products from here.
owns     = products: sku, name, brand, price_cents, description
provides = product.v1 (GET /products/:id)
consumes = nothing
port     = 3001
tests    = RSpec

[listings]
source   = ../services/listings
branch   = main
summary  = Turns catalog products into marketplace listings: title, bullets and price.
owns     = listings: title, bullets, status, and a copy of the product fields it uses
provides = listing.v1 (GET /listings/:id)
consumes = catalog product.v1
port     = 3002
tests    = RSpec

[syndicator]
source   = ../services/syndicator
branch   = main
summary  = Sends listings to Demo Market (a fake marketplace) and records whether each was accepted.
owns     = submissions: the payload sent, the status, and any rejection reasons
provides = nothing (last service in the flow)
consumes = listings listing.v1
port     = 3003
tests    = Minitest (not RSpec)
~~~~

Check what the harness now knows:

```sh
rake repos:info
```

```
catalog
  summary   Source of truth for products. Every other service reads products from here.
  owns      products: sku, name, brand, price_cents, description
  provides  product.v1 (GET /products/:id)
  consumes  nothing
  ...
```

Each key answers a question the agent would otherwise have to work out by reading code:

| Key | The question it answers |
|---|---|
| `summary` | Is this service involved in the ticket at all? |
| `owns` | Which service does a new field belong in? |
| `provides` / `consumes` | Who depends on whom, so the change goes provider first |
| `port`, `tests` | How to run and test it (syndicator's Minitest is the Phase 1 trap) |

In the next step, `AGENTS.md` points here instead of repeating it, so there's one place to keep
up to date. `rake ai:ready` won't let the `feature` skill start until every service has a
`summary`, `owns`, `provides` and `consumes`. The AI-ready score doesn't change: this step
improves the harness, not the repos.

### Step 3: The rules and the map in `AGENTS.md` (3 min)

`AGENTS.md` is the file agents read first. Keep it an index (what exists, where, the rules),
not an encyclopedia: what each service does is already in `repos.conf`, so it points there.
Create `shop-harness/AGENTS.md`:

~~~~markdown
# Shop harness: agent instructions

This folder is a **harness**: it holds the instructions, skills and tools that let one agent
session work across all three shop services. It contains no application code. The services
are cloned into `repos/<name>/` by `rake repos:clone`, and each one has its own `AGENTS.md`.
`repos/` is in `.gitignore`, so some search tools skip it: open files by their path, or search
with `grep -rn <pattern> repos/<name>`.

## System map

```
catalog (3001)  ──product──>  listings (3002)  ──listing──>  syndicator (3003)  ──>  Demo Market (fake)
owns products                 builds listings                 maps + submits listings
```

**What each service is responsible for is in `repos.conf`**: summary, the data it owns, the
contract it provides, the contracts it consumes, its port and test framework. Read it before
deciding which services a change touches (`rake repos:info` prints it).

Contracts live in each repo: `contracts/provides/*.json` (sample response) and
`contracts/consumes/*.yml` (fields the consumer relies on).

## Commands

Run harness commands from this folder; run service commands inside `repos/<name>/`.

| Command | What it does |
|---|---|
| `rake repos:clone` / `rake repos:status` | Clone services / show branch and changes |
| `rake repos:info` | What each service owns, provides and consumes |
| `rake ai:score` | AI-ready score per service, with what is missing |
| `rake ai:ready` | Fails unless every service is ready for the `feature` skill |
| `rake contracts:check` | Every consumer field exists in the provider's contract |
| `rake ci:all` | Run `bin/ci` in every service |
| `rake system:smoke` | Start all services, push one product through the whole flow |
| `bin/setup --skip-server` (in a service) | Install gems, prepare the database |
| `bin/ci` (in a service) | The one command that says whether the service works |

## Rules

Always:
- Branch per ticket and per repo: `<TICKET-ID>/<short-slug>`, created from `main`.
- Change providers before consumers: catalog, then listings, then syndicator.
- Add fields; never rename or remove a field another service consumes in the same change.
- Update the contract files in the same commit as the code they describe.
- Run `bin/ci` in every repo you changed before committing, and `rake contracts:check` before opening PRs.
- Stop and ask the person before anything destructive (`db:drop`, `git reset --hard`, `rm -rf`, force push).

Never:
- Merge a pull request. People review and merge.
- Commit or push to `main`.
- Read, print or commit `.env` files, keys or credentials.
- Skip git hooks (`--no-verify`).

## Workflows: pick the skill yourself

The person won't name a skill. Match their request to this table, read that `SKILL.md` and
follow it, and say which skill you are using in your first reply.

| When the person asks to... | Follow |
|---|---|
| implement, build, work on or ship a ticket (`SHOP-102`, `tickets/SHOP-102.md`), or make any change that touches more than one service | `.agents/skills/feature/SKILL.md` |
| capture lessons, do a retro, or "reinforce", usually after a ticket's PRs are open | `.agents/skills/reinforce/SKILL.md` |

Tickets are in `tickets/<ID>.md`. If no skill fits, work from the rules above and ask when unsure.
~~~~

Point other agents' instruction files at it, so there's one source of truth:

- `shop-harness/CLAUDE.md` (Claude Code), containing one line:
  ~~~~text
  @AGENTS.md
  ~~~~
- `shop-harness/.gemini/settings.json` (Gemini CLI):
  ~~~~json
  {
    "context": {
      "fileName": ["AGENTS.md"],
      "fileFiltering": {
        "respectGitIgnore": false
      }
    }
  }
  ~~~~

Copilot and OpenCode read `AGENTS.md` directly.

### Step 4: The same entry points in every service (6 min)

Each service gets a short `AGENTS.md` with the facts an agent would otherwise have to guess,
and listings and syndicator get a `bin/ci`, the one command that says whether a repo works.
`bin/ci` uses the continuous-integration runner that ships with Rails 8.1; catalog already has one.

**`repos/catalog/AGENTS.md`**

~~~~markdown
# catalog

Owns product data. Every other service reads products from here.

## Commands
- Setup: `bin/setup --skip-server`
- Verify: `bin/ci` (setup + RSpec). Run it before every commit.
- Run: `bin/dev` (port 3001)

## Where things live
- Product JSON shape: `app/serializers/product_serializer.rb`
- API: `app/controllers/products_controller.rb` (`GET /products`, `GET /products/:id`, `POST /products`)
- Tests: RSpec in `spec/` (`spec/requests`, `spec/models`)

## Contract
- Provides `product.v1`: `contracts/provides/product.v1.json` must list exactly the keys the
  serializer returns. `spec/contracts/product_contract_spec.rb` fails if they drift apart.
- listings consumes this contract. Adding a field is safe; renaming or removing one breaks listings.

## Gotchas
- Prices are integer cents in `price_cents`, never decimals.
- New columns need a migration in `db/migrate/` and `bin/rails db:migrate` (updates `db/schema.rb`).
~~~~

**`repos/listings/AGENTS.md`**

~~~~markdown
# listings

Builds marketplace listings from catalog products.

## Commands
- Setup: `bin/setup --skip-server`
- Verify: `bin/ci` (setup + RSpec). Run it before every commit.
- Run: `bin/dev` (port 3002). Needs catalog on `CATALOG_URL` (default http://localhost:3001).

## Where things live
- Calls catalog: `app/clients/catalog_client.rb` (`fetch_product(id)` returns the product hash, string keys)
- Turns a product into listing fields: `app/services/listing_builder.rb` (title and bullets are built here)
- Listing JSON shape: `app/serializers/listing_serializer.rb`
- Listing columns: `db/schema.rb` (`listings` table). New fields need a migration.
- Tests: RSpec in `spec/`. Request specs replace the catalog with a fake via `CatalogClient.current = ...`.

## Contracts
- Consumes catalog `product.v1`: `contracts/consumes/catalog.product.v1.yml` lists the product fields we read.
- Provides `listing.v1`: `contracts/provides/listing.v1.json` must match `ListingSerializer`
  (`spec/contracts/listing_contract_spec.rb` checks it). syndicator consumes it.

## Gotchas
- Catalog field names are the source of truth: use them exactly (e.g. `price_cents`, not `price`).
- A new product field usually means: builder + migration + serializer + both contract files.
~~~~

**`repos/syndicator/AGENTS.md`**

~~~~markdown
# syndicator

Sends listings to Demo Market, a fake marketplace, and records whether they were accepted.

## Commands
- Setup: `bin/setup --skip-server`
- Verify: `bin/ci` (setup + Minitest). Run it before every commit.
- Run: `bin/dev` (port 3003). Needs listings on `LISTINGS_URL` (default http://localhost:3002).

## Where things live
- Calls listings: `app/clients/listings_client.rb` (`fetch_listing(id)` returns the listing hash, string keys)
- Listing -> Demo Market payload: `app/mappers/demo_market_mapper.rb`
- What Demo Market requires: `REQUIRED_FIELDS` in `app/services/fake_marketplace.rb`
- API: `app/controllers/submissions_controller.rb` (`POST /submissions`, `GET /submissions/:id`)

## Contracts
- Consumes listings `listing.v1`: `contracts/consumes/listings.listing.v1.yml` lists the listing fields the mapper reads.

## Gotchas
- Tests are **Minitest**, not RSpec: `bin/rails test`, files in `test/`. There is no `spec/` folder.
- Demo Market field names differ from ours (`item_sku`, `item_name`, `list_price`). Map them in the mapper only.
- `list_price` is a string with two decimals, built from `price_cents`.
~~~~

**`bin/ci`** in **both** `repos/listings/` and `repos/syndicator/` (same content in each):

~~~~ruby
#!/usr/bin/env ruby
require_relative "../config/boot"
require "active_support/continuous_integration"

CI = ActiveSupport::ContinuousIntegration
require_relative "../config/ci.rb"
~~~~

**`repos/listings/config/ci.rb`**

~~~~ruby
# Run using bin/ci

CI.run do
  step "Setup", "bin/setup --skip-server"
  step "Tests: RSpec", "bundle exec rspec"
end
~~~~

**`repos/syndicator/config/ci.rb`** (note: Minitest, not RSpec)

~~~~ruby
# Run using bin/ci

CI.run do
  step "Setup", "bin/setup --skip-server"
  step "Tests: Minitest", "bin/rails test"
end
~~~~

Make `bin/ci` executable and try it:

```sh
chmod +x repos/listings/bin/ci repos/syndicator/bin/ci
rake ci:all
rake ai:score            # catalog 71%, listings 57%, syndicator 43%
```

### Step 5: Guardrails that work with any agent (4 min)

Every agent has its own permission settings, and none of them carry over to the others. So put
the guardrails where every agent has to pass through: git. Two hooks per service:

- **pre-commit** blocks commits to `main` and blocks committing `.env` files and keys.
- **pre-push** runs `bin/ci`, so nothing leaves your machine broken.

Create both files in **each** of `repos/catalog/`, `repos/listings/` and `repos/syndicator/`.

**`.githooks/pre-commit`**

~~~~bash
#!/usr/bin/env bash
# Guardrail: runs before every commit, whether a person or an agent is committing.
set -euo pipefail

branch="$(git rev-parse --abbrev-ref HEAD)"
if [[ "$branch" == "main" || "$branch" == "master" ]]; then
  echo "pre-commit: do not commit to $branch. Create a branch: git switch -c <TICKET-ID>/<slug>" >&2
  exit 1
fi

blocked="$(git diff --cached --name-only | grep -E '(^|/)\.env|\.pem$|\.key$|master\.key$|credentials' || true)"
if [[ -n "$blocked" ]]; then
  echo "pre-commit: refusing to commit secrets or env files:" >&2
  echo "$blocked" >&2
  exit 1
fi
~~~~

**`.githooks/pre-push`**

~~~~bash
#!/usr/bin/env bash
# Guardrail: nothing leaves this machine unless bin/ci passes.
set -euo pipefail

if [[ -x bin/ci ]]; then
  echo "pre-push: running bin/ci"
  bin/ci
fi
~~~~

Turn them on and check one works:

```sh
rake guardrails:install
cd repos/catalog && git commit --allow-empty -m "test"   # blocked: you're on main
cd ../..
rake ai:score            # catalog 86%, listings 71%, syndicator 57%
```

The rules in `AGENTS.md` tell agents what not to do; the hooks make sure it can't happen
anyway. When a rule keeps getting broken, turn it into a check like this.

### Step 6: Contracts between services (6 min)

A contract is a small file that says what one service gives another. The provider publishes a
sample response; each consumer lists the fields it reads. `rake contracts:check` compares them
across the repos, which is only possible because the harness has all three side by side.

**`repos/catalog/contracts/provides/product.v1.json`**

~~~~json
{
  "id": 1,
  "sku": "NP-BTL-24",
  "name": "24 oz Insulated Bottle",
  "brand": "Northpeak",
  "price_cents": 2999,
  "description": "Double-wall vacuum bottle that keeps drinks cold for up to 24 hours."
}
~~~~

**`repos/catalog/spec/contracts/product_contract_spec.rb`** (fails if the file and the API drift apart)

~~~~ruby
require "rails_helper"

# Keeps contracts/provides/product.v1.json honest: it must list exactly what the API returns.
RSpec.describe "product.v1 contract" do
  it "matches the keys ProductSerializer returns" do
    contract = JSON.parse(Rails.root.join("contracts/provides/product.v1.json").read)
    actual = ProductSerializer.new(Product.new).as_json.keys.map(&:to_s)
    expect(actual).to match_array(contract.keys)
  end
end
~~~~

**`repos/listings/contracts/consumes/catalog.product.v1.yml`**

~~~~yaml
# Product fields listings reads from catalog. rake contracts:check fails if catalog stops providing one.
provider: catalog
contract: product.v1
fields: [id, sku, name, brand, price_cents, description]
~~~~

**`repos/listings/contracts/provides/listing.v1.json`**

~~~~json
{
  "id": 1,
  "product_id": 1,
  "sku": "NP-BTL-24",
  "brand": "Northpeak",
  "title": "Northpeak 24 oz Insulated Bottle",
  "bullets": ["Double-wall vacuum bottle that keeps drinks cold for up to 24 hours.", "SKU: NP-BTL-24"],
  "price_cents": 2999,
  "status": "ready"
}
~~~~

**`repos/listings/spec/contracts/listing_contract_spec.rb`**

~~~~ruby
require "rails_helper"

# Keeps contracts/provides/listing.v1.json honest: it must list exactly what the API returns.
RSpec.describe "listing.v1 contract" do
  it "matches the keys ListingSerializer returns" do
    contract = JSON.parse(Rails.root.join("contracts/provides/listing.v1.json").read)
    actual = ListingSerializer.new(Listing.new).as_json.keys.map(&:to_s)
    expect(actual).to match_array(contract.keys)
  end
end
~~~~

**`repos/syndicator/contracts/consumes/listings.listing.v1.yml`**

~~~~yaml
# Listing fields syndicator reads from listings. rake contracts:check fails if listings stops providing one.
provider: listings
contract: listing.v1
fields: [id, sku, title, brand, bullets, price_cents]
~~~~

Check them:

```sh
rake ci:all              # the two new contract specs run inside bin/ci
rake contracts:check     # pass listings -> catalog, pass syndicator -> listings
```

Now break one on purpose: delete the `"description"` line from
`repos/catalog/contracts/provides/product.v1.json` (and the comma before it), then run
`rake contracts:check` again. It fails and names the consumer and the field. Undo the change.
This is the check that was missing in Phase 1.

```sh
rake ai:score            # catalog 100%, listings 86%, syndicator 71%
```

### Step 7: Skills and CI (4 min)

A skill is a written workflow an agent loads when it's needed. The `feature` skill is the core
of the harness: it reads a ticket, writes a plan, **stops for your approval**, then changes
each service in the right order, runs the checks, and opens one pull request per service.
Agents find skills in `.agents/skills/<name>/SKILL.md`.

**You never have to name the skill.** Two things make the agent pick it on its own:

- The `description` at the top of each `SKILL.md`. Agents that support skills (Gemini CLI,
  Copilot, Claude Code) read every skill's name and description when a session starts, and load
  the one whose description matches what you asked. So the description lists the ways people ask:
  "implement", "build", "work on", "ship", a ticket ID like `SHOP-102`.
- The **Workflows** table in `AGENTS.md`, which maps requests to skills. Every agent reads
  `AGENTS.md`, so this works even for an agent that doesn't support skills, or when the
  description match misses.

**`shop-harness/.agents/skills/feature/SKILL.md`**

~~~~markdown
---
name: feature
description: Implement a ticket end to end across the shop services (catalog, listings, syndicator): plan, wait for approval, change each service in order, open one pull request per service. Use whenever the person asks to implement, build, do, work on, pick up or ship a ticket (an ID like SHOP-102, or a file in tickets/), even if they don't name this skill, and for any change that touches more than one service.
---

# Feature: from ticket to one pull request per service

Follow these steps in order. Do not skip the approval stop in step 3.
Read `AGENTS.md` and `repos.conf` in this folder first, and `repos/<name>/AGENTS.md` for every service you touch.

## 1. Read the ticket
- The ticket is `tickets/<ID>.md` (for example `tickets/SHOP-123.md`). If it is missing, ask the person for it.
- Run `rake ai:ready`. If it fails, **stop**: show the person its output and do not change any
  service. The harness isn't set up yet, and without `bin/ci` and contracts you can't check your work.
- Run `rake repos:status`. Every service must be on `main` with no changes. If not, stop and tell the person.

## 2. Write the plan
Work out which services change. Use `repos.conf` (what each service owns, provides and consumes)
and the system map in `AGENTS.md`: a new field starts at the service that owns it and flows to
every service that consumes it (catalog, then listings, then syndicator).

Write the plan to `.agents/handoffs/<ID>.json`:

```json
{
  "ticket": "SHOP-123",
  "summary": "one sentence",
  "repos": [
    {
      "name": "catalog",
      "branch": "SHOP-123/product-color",
      "changes": ["migration adding products.color", "ProductSerializer returns color"],
      "contracts": ["contracts/provides/product.v1.json adds color"],
      "tests": ["request spec: GET /products/:id includes color"]
    }
  ],
  "order": ["catalog", "listings", "syndicator"],
  "status": "awaiting_approval"
}
```

List every service that changes, in order. If a consumer will read a new field, the
service that provides it must add it to its API and its contract, even when the ticket
doesn't say so: check each consumer's `contracts/consumes/*.yml` against the provider.

## 3. Stop for approval
Show the person the plan in a short list (repos, changes, contract updates, tests).
Ask: "Approve this plan?" and **wait**. Do not edit any service until the person says yes.
If they ask for changes, update the plan file and ask again. When approved, set `"status": "approved"`.

## 4. Implement, one service at a time, in the planned order
For each service in `order`:
1. `cd repos/<name>` and create the branch from main: `git switch -c <branch>`.
2. Make the code changes. Follow that service's `AGENTS.md` (file locations, test framework).
3. Update its contract files in the same change:
   - provider: add the new key to `contracts/provides/<contract>.json`
   - consumer: add the field to `contracts/consumes/<file>.yml` only if this service now reads it
4. Add or update tests for the new behaviour.
5. Run `bin/ci`. If it fails, read the output, fix, and run it again. Do not continue until it passes.
6. `git add -A && git commit -m "<ID>: <what changed in this service>"`.
7. Go back to the harness folder.

## 5. Check across services
From the harness folder run `rake contracts:check` and `rake ci:all`. Both must pass.
If a contract check fails, the message names the consumer and the missing field: fix the provider, rerun.

## 6. Push and open pull requests
For each changed service, from `repos/<name>`:
- `git push -u origin <branch>` (the pre-push hook runs `bin/ci` again).
- If `gh` is installed and `origin` is on GitHub, open the PR:
  `gh pr create --title "<ID>: <summary>" --body "<body>" --base main`
- Otherwise write the PR description to `.agents/handoffs/<ID>-pr-<name>.md`.

The PR body says: what changed, which contract changed, the other PRs for this ticket,
and the merge order (providers first: catalog, then listings, then syndicator).

## 7. Report
Set `"status": "prs_open"` in the plan file and give the person a short summary:
one line per service with branch, PR link (or file), and `bin/ci` result.
Never merge the PRs.
~~~~

**`shop-harness/.agents/skills/reinforce/SKILL.md`** (run at the end of a session, so the harness learns from what went wrong)

~~~~markdown
---
name: reinforce
description: Turn what went wrong in this session into a small permanent fix to the harness. Use after a ticket's pull requests are open, or when the person asks to reinforce, capture lessons, do a retro, or asks what slowed you down.
---

# Reinforce: make the next session easier

1. List what slowed this session down. Look for: commands that failed, files you had to search
   for, questions you had to ask, contract or test failures, steps the person had to correct.
2. For each item, pick the **smallest** fix and where it belongs:
   - a fact about one service (file location, test command, field name) -> that service's `AGENTS.md`, under Gotchas
   - a rule for all services -> Rules in the harness `AGENTS.md`
   - a missing or unclear step in a workflow -> that skill's `SKILL.md`
   - something people keep getting wrong -> a check in `bin/ci`, a git hook or a rake task
3. Show the person the proposed edits as a short list with the exact text to add.
4. Apply only the edits they approve. Keep each `AGENTS.md` under 150 lines.
5. Run `rake ai:score` and report the result.
~~~~

If you use Claude Code or Cline, run `rake agents:link` so they find the same skills.

Last, give listings and syndicator the same CI as catalog. Create
**`.github/workflows/ci.yml`** in both `repos/listings/` and `repos/syndicator/`:

~~~~yaml
name: CI

on:
  pull_request:
  push:
    branches: [main]

jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: ruby/setup-ruby@v1
        with:
          ruby-version: "3.4"
          bundler-cache: true
      - run: bin/ci
~~~~

Save the setup to `main` in each service, then score:

```sh
rake workshop:checkpoint     # commits "Make repo agent-ready" in each service
rake ai:score                # catalog 100%, listings 100%, syndicator 86%
rake ai:ready                # must say "Harness ready"
```

`rake ai:ready` is the gate the `feature` skill checks first. If it lists anything, fix that
before Phase 2B: without the service descriptions, `bin/ci` and contracts, the agent can't
plan the change or check its own work.

Syndicator stays at 86% because it has no coverage tool. Adding one is a good exercise for later.

---

## Phase 2B: One prompt, three services

**8 minutes.** Same kind of change as SHOP-101, through the harness this time.

> **Fell behind in 2A?** `rake "workshop:catchup[7]" && rake workshop:checkpoint`, then `rake ai:ready`.

~~~~markdown
# SHOP-102: Send country of origin to Demo Market

**Why:** Demo Market now rejects products without a country of origin.

**What:**
- catalog stores an optional `country_of_origin` (two-letter code like `US`, `IN`, `DE`) for each product and returns it in the product API.
- listings copies `country_of_origin` onto the listing when the product has one.
- syndicator sends it to Demo Market as `country_of_origin`, and Demo Market rejects submissions without it.

**Done when:**
- `GET /products/:id` includes `country_of_origin`.
- A submission for a product with a country of origin is accepted; one without it is rejected with `missing country_of_origin`.
- Tests cover each of the above, and every service's tests pass.
~~~~

1. Run `rake ai:ready` and make sure it says "Harness ready". Start a timer. Open **one** agent session in `shop-harness/`:
   - Gemini CLI: run `gemini` in the `shop-harness` folder
   - Antigravity: open the `shop-harness` folder and use the agent panel
   - Copilot: open the `shop-harness` folder in VS Code, Chat → Agent mode
   - OpenCode: run `opencode` in the `shop-harness` folder
2. Send:
   ```
   Implement SHOP-102.
   ```
   That's all. You don't name the skill: the agent matches your request to the `feature` skill
   and says it's using it. Gemini CLI asks you to confirm the first time it activates a skill:
   allow it. If an agent ever ignores the skill, send
   `Follow .agents/skills/feature/SKILL.md for ticket SHOP-102.` instead.
3. It reads `repos.conf` to see which services own and consume what, writes a plan to
   `.agents/handoffs/SHOP-102.json`, shows it to you and **stops**. Read it.
   Check it changes catalog, then listings, then syndicator, and updates the contracts. Does it
   make listings return `country_of_origin` in its API? The ticket doesn't say so; the contracts
   are how the agent works that out. Then send:
   ```
   Approved, go ahead.
   ```
4. Let it work. It creates a branch in each service, runs `bin/ci`, commits, runs
   `rake contracts:check` and `rake ci:all`, pushes, and writes or opens one PR per service.
5. Check the result yourself:
   ```sh
   rake repos:status        # each service on SHOP-102/country-of-origin, clean
   rake contracts:check     # passes, now with country_of_origin
   rake ci:all              # all pass
   rake system:smoke        # starts all three services, pushes a product through, expects "accepted"
   ```
   PR descriptions are in `.agents/handoffs/SHOP-102-pr-*.md` (or on GitHub, if you set that up).
6. Fill in the **Phase 2** column of `tracker.md`.
7. Optional: send `What slowed us down? Capture the lessons.` The agent picks the `reinforce` skill and suggests fixes to the harness.

If the agent stops part-way (a free-tier limit, a closed terminal), start a new session and send:
```
I approve the plan in .agents/handoffs/SHOP-102.json. Continue implementing SHOP-102 with the feature skill: mark the plan approved, then carry on from step 4.
```
The plan file is what lets a new session pick up where the last one stopped.

---

## Compare the two phases

**3 minutes.** Put your two columns side by side:

| | Phase 1 (separate repos) | Phase 2 (harness) |
|---|---|---|
| Agent sessions opened | | |
| Prompts you typed | | |
| Times you re-explained context | | |
| Wrong commands or failed test runs | | |
| Cross-service problems found before PRs | | |
| Cross-service problems found after (or not at all) | | |
| Minutes | | |
| AI-ready score | 57 / 29 / 14 | 100 / 100 / 86 |

The difference isn't a smarter model. The harness told the agent what each service owns and who
depends on whom, gave it the rules, one verify
command per repo, checks between repos, and a written workflow with a human approval step.

**Where this goes next:**

- Connect a ticket tool through MCP so the agent reads tickets directly instead of `tickets/`.
- Run several agents at once in separate git worktrees.
- Run the `feature` skill from CI when a ticket is labelled.
- Keep using `reinforce` so every session leaves the harness a little better.

---

## Optional: real pull requests on GitHub

By default everything stays on your machine and PR descriptions are written to files. For real PRs:

1. Run `gh auth login` (`gh` was installed by `mise install`).
2. During setup, before Phase 1 (each service is still on `main`), push each service to your own GitHub:
   ```sh
   cd services/catalog    && gh repo create catalog    --private --source=. --push
   cd ../listings         && gh repo create listings   --private --source=. --push
   cd ../syndicator       && gh repo create syndicator --private --source=. --push
   ```
3. In Phase 2A step 1, change each `source =` line in `shop-harness/repos.conf` to your GitHub
   URL, e.g. `source = https://github.com/<you>/catalog.git`, then run `rake repos:clone`.
4. At the end of step 7, use `PUSH=1 rake workshop:checkpoint` so the setup reaches GitHub's `main`.
5. In Phase 2B, the `feature` skill opens the PRs with `gh pr create`. Review and merge
   them yourself, in the order the PRs give (catalog, then listings, then syndicator).

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `ruby`, `bundle` or `gemini`: command not found, or the wrong Ruby version | Run `mise run doctor` from the kit folder. If mise isn't active, add `eval "$(~/.local/bin/mise activate zsh)"` to `~/.zshrc` (or `bash` to `~/.bashrc`), open a new terminal, then `mise install` |
| `mise ERROR ... not trusted` | `mise trust` in the kit folder |
| The agent stops and says `repos.conf: [name] needs summary, owns, provides and consumes` | Phase 2 step 2 wasn't done: fill in `repos.conf`, or `rake "workshop:catchup[2]"` |
| Git hooks, VS Code or the agent use an old Ruby (e.g. macOS's 2.6) while your terminal is fine | Your version manager only activates in interactive shells. With mise, also add its shims to your login PATH: `echo 'eval "$(~/.local/bin/mise activate zsh --shims)"' >> ~/.zprofile`, then restart the terminal and VS Code |
| `sqlite3` fails to install | Use the Ruby from `mise install` (3.4, prebuilt gems). On Linux: `sudo apt install build-essential libsqlite3-dev`, then `bundle install` |
| `bin/ci: Permission denied` | `chmod +x bin/ci` |
| Commits on `main` aren't blocked | `rake guardrails:install` from `shop-harness/` |
| `rake contracts:check` fails | Read the message: it names the consumer and the field the provider doesn't list. Add it to the provider's `contracts/provides/*.json` (and its serializer) |
| Contract spec fails in `bin/ci` | The serializer and the contract file disagree. Make the JSON file list exactly the keys the serializer returns |
| `rake system:smoke` says a service didn't start | Something else is using port 3001, 3002 or 3003. Stop any `bin/dev` you left running |
| The agent stops at the start and lists missing pieces | `rake ai:ready` failed: a Phase 2 step wasn't done in one of the services. Do that step, or `rake "workshop:catchup[7]"` then `rake workshop:checkpoint` |
| The agent doesn't pick the `feature` skill (it starts exploring or coding without a plan) | Check it read `AGENTS.md` (ask "What are the rules in AGENTS.md?"). Then send the path explicitly: `Follow .agents/skills/feature/SKILL.md for ticket SHOP-102.` |
| The agent starts coding before you approve | Tell it to stop and re-read step 3 of the skill. That's the human gate |
| Free-tier limit reached (Gemini: `429` or "quota exceeded") | Wait a minute for per-minute limits, then start a new session with the "continue" prompt from Phase 2B |
| Gemini CLI: "This client is no longer supported for Gemini Code Assist for individuals" | You chose "Sign in with Google". Run `gemini` again and choose **Use Gemini API Key** (with `GEMINI_API_KEY` set), or use Antigravity |
| Start Phase 2 over | `rake workshop:reset && rake repos:clone && rake "workshop:catchup[7]" && rake workshop:checkpoint` (if you pushed to GitHub, also delete the old `SHOP-102/...` branches there) |

**Windows (WSL)**

| Problem | Fix |
|---|---|
| `wsl --install` fails, or mentions virtualization (e.g. error `0x80370102`) | Turn on virtualization in the laptop's BIOS/UEFI settings (Intel VT-x or AMD-V), restart, run it again. On a work laptop, IT may have to allow WSL |
| `/usr/bin/env: 'bash\r': No such file or directory`, or `bad interpreter` | The file has Windows line endings (it was created or saved from the Windows side). Fix it with `sed -i 's/\r$//' <file>`, and in VS Code click **CRLF** in the bottom bar and choose **LF**. Open folders with `code` from Ubuntu to avoid it |
| `code: command not found` in Ubuntu | Reinstall VS Code on Windows with **Add to PATH** ticked, then run `wsl --shutdown` in PowerShell and reopen Ubuntu |
| Everything is very slow, or `Permission denied` on `bin/ci` or the hooks | The kit is on the `C:` drive (`/mnt/c/...`). Unzip it again under `~` (step 4) |
| VS Code doesn't show **WSL: Ubuntu**, and the agent can't find `ruby` or `rake` | Close it, then open the folder from the Ubuntu terminal with `code <folder>` |
| `sudo` asks for a password you don't know | It's the Linux password you made when Ubuntu first started, not your Windows one. To reset it, run `wsl -u root` in PowerShell, then `passwd <your-linux-username>` |
| `rake system:smoke` can't start a service | Same as on other systems: something is using port 3001–3003. Close any `bin/dev` you left running in another Ubuntu tab |

---

## Reference: what each harness piece does

| Piece | File | What it gives the agent |
|---|---|---|
| Service list | `repos.conf`, `rake repos:clone` | Every service in one place, side by side |
| Service registry | `repos.conf` (summary, owns, provides, consumes), `rake repos:info` | What each service is responsible for, without exploring the code |
| Rules and commands | `AGENTS.md` (harness) | Where things are, how to check work, what never to do |
| Service facts | `repos/<name>/AGENTS.md` | Commands, file locations, gotchas: no guessing |
| One verify command | `bin/ci` in each service | A single yes/no on whether a repo works |
| Guardrails | `.githooks/pre-commit`, `pre-push` | Rules enforced for every agent and person |
| Contracts | `contracts/provides`, `contracts/consumes`, `rake contracts:check` | Breakage between services caught before PRs |
| Workflow | `.agents/skills/feature/SKILL.md` | Ticket to plan to approval to PRs, in the right order |
| Skill routing | `description` in each `SKILL.md`, Workflows table in `AGENTS.md` | Picks the right skill from a plain request like "Implement SHOP-102" |
| Plan file | `.agents/handoffs/<ID>.json` | The plan you approved; lets a new session resume |
| Learning loop | `.agents/skills/reinforce/SKILL.md` | Each session's problems become fixes in the harness |
| Score and gate | `rake ai:score`, `rake ai:ready` | What's still missing, per service; whether the `feature` skill may start |
| Toolchain | `mise.toml` | The same Ruby, Node, gh and agent CLI on every machine |

---

## Notes for presenters and volunteers

**Before the day**

- Run the whole guide on a clean machine using only the kit and `mise`, with the same free agent attendees will use.
- Rehearse both tickets at least twice and note which Phase 1 problems recur.
- Record a working Phase 2B run as a fallback.
- Rehearse Phase 2 on a free Gemini API key and watch for `429` rate-limit errors. If a run keeps
  hitting them, steer attendees to Antigravity instead.
- Check each agent picks up the harness rules: ask it "What are the rules in AGENTS.md?" in `shop-harness/`. For Gemini CLI that relies on `.gemini/settings.json`; for Copilot, check the `chat.useAgentsMdFile` setting is on.

**What happened in our rehearsal** (a small, fast model; your numbers will differ):

- Phase 1 (the three per-service prompts above): all three repos' tests passed, but listings
  didn't return `weight_grams` in its API, while the syndicator's new mapping reads
  `listing["weight_grams"]`. Step 1d shows it: the listings `grep` prints nothing. Models
  don't always miss it: if your run gets it right, the comparison still holds on
  sessions, prompts and checking.
- Phase 2: one session read `repos.conf`, planned, stopped for approval, then changed all three services, updated
  the contracts and passed every check, in about three minutes. Its plan made listings return
  `country_of_origin` even though the ticket doesn't ask for it, because the syndicator's
  contract needs it.

**Common fixes on the floor**

- Setup problems: `mise run doctor` in the kit folder shows what's missing.
- Anyone behind: `rake "workshop:catchup[N]"` from `shop-harness/`.
- Hooks: `rake guardrails:install`. Contract confusion: read the `FAIL` line aloud with them.
- A broken `repos/` folder: delete it and use the "start Phase 2 over" command.
