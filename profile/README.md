# AIgent

A travel company in Busan, Korea, with a core team of three and an in-house crew of AI agents, running two businesses.

## What we run

**PacknFly** — [packnfly.kr](https://packnfly.kr)
Luggage delivery and storage for travelers in Busan. Hand us your bags at Gimhae Airport, your hotel, or a partner store, and we deliver them across the city while you travel hands-free.

**TripRental**
Travel gadget rental (action cameras and travel electronics) with pickup and return at Gimhae International Airport.

## How we build

Most of our desk work (customer chat drafts, scheduling, paperwork, monitoring) runs through **JARVIS**, an AI operations layer we built on top of coding agents.

- 16 specialized agents: customer support drafts, review replies, sales and ranking monitoring, QA, marketing copy, legal and accounting checks, grant and paperwork research
- 26 hooks and gates, including one that forces a written goal before any agent starts, and a separate reviewer agent that scores documents before they go out
- Internal tools for delivery route planning, the admin dashboard, booking sync, chat-room linking and photo collection: about 70 small scripts plus web apps
- A shared knowledge vault that every agent reads from, synced across four machines

Stack: Claude Code, Python, Google Apps Script, Vercel

Agents stop and ask a human before spending beyond a small limit, sending anything outside, or doing anything that cannot be undone.

## Contact

[packnfly.kr](https://packnfly.kr) · packnflykorea@gmail.com
