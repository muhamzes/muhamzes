# Muhammad Bin Zeeshan
 
Computer Science student at the New York Institute of Technology (Class of 2029). I build and deploy things, then write down why they work.
 
## Projects
 
### [Pilcrow](https://github.com/muhamzes/pilcrow) — multi-provider AI chat platform
`TypeScript` · `Next.js` · `Supabase (Postgres + RLS)` · `Railway`
 
Streams responses from five LLM providers behind a single adapter interface, so the chat route imports no vendor SDK — adding a provider costs one file and one map entry. Provider API keys are encrypted at rest with AES-256-GCM using a versioned ciphertext format. 13-table Postgres schema with 22 row-level security policies, enforcing account suspension in the database rather than the application layer.
 
**[→ Live (invite-only)](https://myaichat-production.up.railway.app)**
 
### [Tracking Scanner](https://github.com/muhamzes/tracking-scanner) — storefront conversion-tracking checker
`JavaScript (Node)` · `PostgreSQL` · `Vercel Serverless`
 
Hardened against SSRF with a hand-rolled IPv6 parser that unwraps IPv4-mapped, NAT64, and IPv4-compatible forms before applying CIDR rules — covering bypasses present in real CVEs. Distributed token-bucket rate limiting in a single atomic SQL statement, so concurrent serverless instances can't race. 738-assertion verification harness with no test framework.
 
**[→ Live demo](https://tracking-scanner-eight.vercel.app)**
 
### [Internship Radar](https://github.com/muhamzes/internship-radar) — automated posting triage
`Python` · `Groq API` · `Google Docs API` · `GitHub Actions`
 
Scheduled pipeline that scores new internship postings against a written profile via a hosted LLM and delivers above-threshold matches through a Telegram bot. Uses a write-then-acknowledge invariant so a posting is only marked seen after a confirmed write — fixing a failure that had permanently dropped 45 listings. Batched Google Docs writes are ordered descending by index to prevent index invalidation, validated against a mock service that simulates index shifts.
 
## Currently learning
 
Java, object-oriented programming, and data structures through coursework — Programming II, Digital Logic, and Calculus II this term. Working toward the AWS Certified AI Practitioner exam.
 
## How I work
 
I care more about being able to defend a decision than about shipping fast. The repos above document their tradeoffs, their known gaps, and the bugs that changed the design — including the ones that were embarrassing to find.
 
📍 Long Island / NYC · [LinkedIn](https://www.linkedin.com/in/mbinzeeshan/)
