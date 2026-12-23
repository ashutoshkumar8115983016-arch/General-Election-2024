# 🗳️ India General Election Results 2024 — Power BI Analytics Dashboard

An interactive multi-page Power BI dashboard analyzing the **2024 Indian General Election (Lok Sabha) results** across constituencies, states, and political alliances — built with complex DAX for candidate ranking, vote-share analysis, and geographic mapping.

> **Note:** This is a practice/learning project created by following a tutorial. Data is used for educational and portfolio demonstration purposes only.

---

## Project Objective

To build a comprehensive election analytics dashboard that answers:

- What is the overall **seat distribution** across NDA, I.N.D.I.A., and Other alliances?
- Which party won how many seats, and what is the **alliance-wise seat share**?
- How did a specific **state** perform — which alliance dominates, and which parties won seats there?
- In a given **constituency**, who is the **winner, runner-up, and 2nd runner-up**, and what are their vote counts and vote shares?
- What does the **geographic spread** of winning candidates and alliances look like across India?

---

## Dashboard Pages & Previews

The dashboard has **5 report pages**:

### 1. Overview Analysis
![Overview Analysis](Screenshots/Overview%20Analysis.png)
- High-level alliance cards: **NDA (292 seats, 54%)**, **I.N.D.I.A. (234 seats, 43%)**, **Other (17 seats, 3%)**
- Party-wise seat breakdown for both alliances (14 NDA parties, 20 I.N.D.I.A. parties)
- 543-seat semi-circular parliament visual

### 2. Constituency Analysis
![Constituency Analysis](Screenshots/Constituency%20Analysis.png)
- State & Constituency slicers (e.g., Uttar Pradesh → Muzaffarnagar)
- Top KPI cards: **Total Votes (10,78,669)**, **EVM Votes (10,75,007)**, **Postal Votes (3,662)**, **Total Candidates (12)**
- Winner / Runner-up / 2nd Runner-up cards with candidate name, party, total votes, and vote share
- Example: *Harendra Singh Malik (SP) won with 4,70,721 votes — 43.64% share*

### 3. Political Landscape by State
![Political Landscape by State](Screenshots/Political%20Landscape%20Analysis.png)
- State-level alliance seat summary (e.g., Uttar Pradesh: I.N.D.I.A. 43, NDA 36, Other 1)
- **Constituency map** of the selected state
- **Party-wise results table** (Party, Alliance, Seats)
- **Party-wise seat share donut chart**

### 4. State Demographics Analysis
![State Demographics Analysis](Screenshots/State%20Demographic%20Analysis.png)
- **Filled map** showing total seats / majority alliance by state
- **Bubble map** showing winning candidates and parties by constituency across India

### 5. Details Grid
![Details Grid](Screenshots/Details%20Grid.png)
- Full constituency-wise tabular view: Constituency Name, Winning Candidate, Runner-up Candidate, Party, Alliance, EVM Votes, Postal Votes, Total Votes, Margin
- Interactive sorting and conditional formatting on vote margins

---

## Data Model

**Tables used:**
- `constituencywise_results` — winner details per constituency
- `constituencywise_details` — candidate-level votes (all candidates per constituency)
- `partywise_results` — party-wise won seats and alliance mapping
- `states` — state master table
- `constituency` — constituency master (for map visuals)

**Relationships:**
- `states` → `constituencywise_results` (State)
- `partywise_results` → `constituencywise_results` (Party)
- `constituencywise_details` filtered by `Constituency ID` for candidate-level calculations

---

## DAX Highlights (22 Key Measures)

Full DAX reference is in the `Dashboard & PowerBI` folder (`Dax_s.xlsx`).

| Pattern | Measure | Technique |
|---|---|---|
| **Dynamic KPI text** | `Total vote KPI`, `vote Share KPI` | String concatenation with `MAX()` |
| **Alliance seat count** | `NDA Seats count`, `INDIA Seats count`, `Other Seats count` | `CALCULATE(COUNT(...), partywise_results[Party Alliance] = "...")` |
| **Winning alliance logic** | `Winning Alliance` | Compares NDA vs I.N.D.I.A. seat counts with `IF()` |
| **Runner-up candidate** | `Runnerup candidates` | Finds max votes, then `MAXX(FILTER(votes < max))` to get 2nd highest, then `CALCULATE(MAX(Candidate))` |
| **2nd Runner-up candidate** | `scnd_Runnerup candidates` | Nested `MAXX` filtering to find the 3rd highest vote count |
| **Runner-up party & vote share** | `Runnerup party`, `Runnerup % Margin` | Same ranking pattern applied to Party and % columns |
| **Seat share %** | `% of NDA seat`, `% of INDA seat`, `% of Other seat` | `DIVIDE([Alliance seat], [Total_seats], 0)` |
| **Dynamic state KPI** | `State Secondary KPI` | `SELECTEDVALUE(states[State])` filtered via max Constituency ID |

**Key takeaway:** The ranking logic (winner → runner-up → 2nd runner-up) is done purely in DAX using nested `MAXX` + `FILTER`, without any pre-calculated rank columns.

---

## Visuals Used

- **KPI Cards** — Total Votes, EVM Votes, Postal Votes, Total Candidates, Alliance seat counts
- **Semi-circular Parliament Chart** — 543 seats visual
- **Maps** — Filled map (state-level) + Bubble map (constituency-level winning candidates)
- **Bar/Column charts** — Party-wise seats within alliances
- **Donut chart** — Party-wise seat share
- **Table/Matrix** — Party-wise results and full details grid with conditional formatting
- **Slicers** — State, Constituency Name, Party Alliance filters

---

## Tools Used

- **Power BI Desktop** — data modeling, DAX, report design
- **Power Query** — data cleaning, table shaping, state/constituency mapping
- **DAX** — 22 custom measures including ranking, filtering, and dynamic KPI text

---

## Repository Contents

