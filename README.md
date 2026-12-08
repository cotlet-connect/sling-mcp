# Sling API integration and MCP server: connect Sling to ChatGPT, Claude and any AI agent

**Sling API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Sling account.** Sling has no official MCP server and no ChatGPT or Claude app; it has an open API with Swagger docs and a token from your own login (checked 26 Nov 2026). Cotlet.dev connects your own signed-in Sling account to any AI agent, so you ask in plain words and the AI helps you copy and fill the schedule, clear time off in one pass, export payroll hours and catch double clock ins with Toast.

## What you can ask

> Copy last week's schedule to next week, then list shifts that conflict with approved time off and positions with no one assigned.

> Auto-assign next week's open shifts using availability, and show me the result before it is published.

> List all pending time off requests, which ones conflict with the schedule, and which I can approve safely.

> Find timesheet rows this pay period where a scheduled time and a clock in both exist for the same person and day, and list the likely duplicates.

> Export this pay period's timesheets as CSV for my payroll provider and list people with overtime.

## What owners and managers of small restaurants, cafes and shops ask their AI to do in Sling

From owners and managers of small restaurants, cafes and shops' posts on Reddit, forums, review sites and the Sling help center (checked 26 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Copy last week and fix the gaps | "Copy last week's schedule to next week, then list shifts that conflict with approved time off and positions with no one assigned." | When you ask |
| Auto-assign open shifts | "Auto-assign next week's open shifts using availability, and show me the result before it is published." | When you ask |
| Time off requests in one pass | "List all pending time off requests, which ones conflict with the schedule, and which I can approve safely." | Daily |
| Duplicate clock ins with Toast | "Find timesheet rows this pay period where a scheduled time and a clock in both exist for the same person and day, and list the likely duplicates." | Your own endpoint, called from a sheet or n8n |
| Payroll hours export | "Export this pay period's timesheets as CSV for my payroll provider and list people with overtime." | Your own endpoint, called from a sheet or n8n |
| Labor cost against forecast sales | "Compare scheduled labor cost with projected sales for next week and tell me which days are over my labor percent." | Weekly |
| Remote clock in problems | "Check the Toast integration status in Sling and list employees whose remote clock ins did not reach Toast timesheets this week." | When you ask |
| Daily tasks and checklists for the team | "Create tomorrow's opening checklist as tasks for the opener and show me who has not completed yesterday's tasks." | When you ask |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## Sling API

Sling has a public API with Swagger docs; any user gets a token by logging in through the API, and the token has the same access as that user (checked 26 Nov 2026). Docs: https://api.getsling.com/ . Cotlet.dev needs no API key: your AI agent works in your own signed-in Sling account.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its Sling tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"sling":{"command":"uvx","args":["sling-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t sling-mcp .
docker run -i --rm -e COTLET_API_KEY sling-mcp
```

Tools: `sling_guide`, `sling_status`, `sling_open`, `sling_read`, `sling_click`, `sling_type`, `sling_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install sling-mcp        # or run it once: uvx sling-mcp connect
sling-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 sling_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 sling_agent.py status    # is Sling ready in your Cotlet.dev account
python3 sling_agent.py guide     # Sling screens and sign-in link
python3 sling_agent.py read      # open Sling, read the page, close the browser
python3 sling_agent.py tools     # list Cotlet.dev tools
python3 sling_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Sling

These are real jobs Sling users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Sling account.

### Schedule and open shifts

#### Can AI copy last week's Sling schedule to next week and fix the gaps?

Partly. Sling copies shifts from one week to the next on its own. With Cotlet, your agent copies the week, then lists shifts that clash with approved time off and positions with no one assigned. Choosing who covers each gap is your call, so Cotlet only fills it once you name the person. Nothing is changed until you say yes.

Ask your agent: "Copy last week's Sling schedule to next week, then list shifts that conflict with approved time off and positions with no one assigned."

As an API endpoint: Yes. Save the gap check as an endpoint in Cotlet and call it every Thursday from n8n, Make or a script to see next week's holes early.

#### Can AI auto-assign next week's open shifts in Sling and show me the result before it is published?

Yes. Sling has an Auto-assign tool for open shifts. With Cotlet, your agent runs it for next week, shows who got which shift and keeps the schedule unpublished until you have looked. Nothing is assigned or published until you say yes. After that it does the whole run for you.

Ask your agent: "Auto-assign next week's open shifts in Sling using availability and show me the result before it is published."

### Time off and tasks

#### Can AI go through all pending Sling time off requests, show which clash with the schedule and which I can approve safely?

Yes. With Cotlet, ChatGPT or Claude reads the pending requests under Time off in Sling, checks each against the schedule and marks the ones that clash. Nothing changes until you say yes to the approvals.

Ask your agent: "List all pending Sling time off requests, which ones conflict with the schedule, and which I can approve safely. Approve nothing yet."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet that returns pending requests with their conflicts, and call it every morning from n8n, Make or a script.

#### Can AI create tomorrow's opening checklist as tasks in Sling and show who has not finished yesterday's tasks?

Yes. Sling has Tasks for checklists and your team. With Cotlet, your agent creates tomorrow's opening checklist as tasks for the opener and lists who has not completed yesterday's. Nothing is created until you say yes.

Ask your agent: "Create tomorrow's opening checklist as Sling tasks for the opener and show me who has not completed yesterday's tasks."

As an API endpoint: Yes. Save the check of unfinished tasks as an endpoint in Cotlet and call it every evening from n8n, Make or a script.

### Timesheets and Toast

#### How do I find duplicate clock ins between Sling and Toast this pay period?

Yes. With Cotlet, your agent reads this pay period's timesheets in Sling and lists the rows where a scheduled time and a clock in both exist for the same person and day, the likely duplicates when Toast is connected.

Ask your agent: "Find Sling timesheet rows this pay period where a scheduled time and a clock in both exist for the same person and day and list the likely duplicates."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet that returns likely duplicates per person and day, and call it before each payroll from n8n, Make or a script.

#### How do I check which remote clock ins in Sling did not reach Toast timesheets this week?

Yes. With Cotlet, your agent opens the Toast integration status in Sling and lists employees whose remote clock ins did not reach Toast timesheets this week. It only reads and changes nothing.

Ask your agent: "Check the Toast integration status in Sling and list employees whose remote clock ins did not reach Toast timesheets this week."

### Payroll and labor cost

#### How do I export this pay period's Sling timesheets as a CSV for my payroll provider and see who has overtime?

Yes. Sling can export timesheets for payroll from its Payroll export. With Cotlet, your agent runs the export for the pay period, gives you the CSV and lists the people with overtime.

Ask your agent: "Export this pay period's Sling timesheets as a CSV for my payroll provider and list the people with overtime."

As an API endpoint: Yes. Save the export as an endpoint in Cotlet that returns hours per person as JSON, and call it each pay period from n8n, Make or a script.

#### Can AI compare my scheduled labor cost in Sling with projected sales and show which days are over my labor percent?

Partly. Sling's projected sales forecasting works with the Toast integration. With Cotlet, your agent reads next week's scheduled labor cost and projected sales and lists the days over the labor percent you give it.

Ask your agent: "Compare next week's scheduled labor cost in Sling with projected sales and tell me which days are over 30 percent labor."

As an API endpoint: Yes. Save the comparison as an endpoint in Cotlet that returns labor cost against sales per day, and call it every week from n8n, Make or a script.

## Questions from Sling users

**Does Sling have an API?**

Yes. Sling has a public API with Swagger docs; any user gets a token by logging in through the API, and the token has the same access as that user; the developer docs are at https://api.getsling.com/ (checked 26 Nov 2026). Cotlet.dev needs no key: it works in your own signed-in Sling account.

**How do I connect Sling to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Sling once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Sling API key.

**Is there a way to use Claude with Sling?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Sling account.

**Is there a Sling MCP server?**

Sling has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own Sling account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Sling has a public API. Why use Cotlet.dev?**

The API gives you raw data with the same access as your user. Cotlet.dev works in your signed-in Sling account on the screens you use, so you ask in plain words and need no code. Anything that publishes waits for your OK.

**Does Sling have an official MCP server?**

No (checked 26 Nov 2026). The MCP Registry has no Sling entry for scheduling, and neither ChatGPT nor Claude lists a Sling connector. Cotlet.dev works in your own Sling account in a browser.

## Find it on

- [Sling on Cotlet.dev](https://cotlet.dev/integrations/mcp/sling?utm_source=github&utm_medium=readme&utm_campaign=sling&utm_content=find)
- [PyPI package sling-mcp](https://pypi.org/project/sling-mcp/)
- [Odel](https://odel.app/modules/cotlet/sling)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/sling/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [HotSchedules MCP](https://github.com/cotlet-connect/hotschedules-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Rotaready MCP](https://github.com/cotlet-connect/rotaready-mcp)
- [Clover MCP](https://github.com/cotlet-connect/clover-mcp)
- [Epos Now MCP](https://github.com/cotlet-connect/eposnow-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [Olo MCP](https://github.com/cotlet-connect/olo-mcp)
- [SevenRooms MCP](https://github.com/cotlet-connect/sevenrooms-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/sling?utm_source=github&utm_medium=readme&utm_campaign=sling

Start free: https://cotlet.dev/signup?app=sling&utm_source=github&utm_medium=readme&utm_campaign=sling
