# 🏯 Honmaru Pattern

[日本語](README.md) | English

The Honmaru Pattern is a design pattern for creating a shared workspace where humans and multiple AIs can work together independently of any particular AI service.

In a Japanese castle, the *honmaru* is the main enclosure. We use it as a metaphor for the shared workspace. The banner represents the goals and direction of the work, and the code of conduct represents the shared rules.

The Honmaru encompasses the entire workspace. It can consist of a single repository or folder, or span several locations, depending on the work.

Let the Honmaru remember, so each AI doesn’t have to.

## The Problem

When you work with multiple AIs, shared instructions, reference materials, work products, and the history of discussions can end up scattered across chats and AI memories. Every time you switch AIs or start a new session, you may have to explain the same background all over again.

## The Solution

Set up a shared workspace outside the AIs themselves. This is your Honmaru.

Keep the authoritative sources of the context you need for collaboration in the Honmaru. This includes your goals and direction, shared rules, reference materials, work products, and records of discussions and decisions. Each AI consults the Honmaru as needed and makes updates within its permissions.

Share the sources of context across sessions. The sessions themselves can stay separate.

## Three Principles

**1. Build your Honmaru independently of any particular AI.**

Keep the workspace independent of any one AI service.

**2. Keep the authoritative sources of context in the Honmaru.**

For each piece of information needed for collaboration, designate a single source of truth and make its location clear. Each AI consults the latest version of the sources it needs.

**3. Humans manage the Honmaru and share it with AIs.**

Humans manage information and access permissions and make the final decisions. Each AI reads and updates information within its permissions. AIs with read-only access can also participate.

With these three principles in place, an AI joining or taking over the work can consult the same sources to establish the context for its task, provided it has the tools and permissions to access the Honmaru.

## Example Implementations

The Honmaru Pattern offers a way to think about designing a shared workspace. How you put it into practice is up to you.

```mermaid
flowchart TD
    A["Design pattern<br/>🏯<br/>Honmaru Pattern<br/>A shared workspace<br/>independent of any<br/>particular AI service"]
    A --> B["Implementation<br/>GitHub Honmaru"]
    A --> C["Implementation<br/>Google Drive<br/>Honmaru"]
    B --> D["In practice<br/>Personal projects<br/>Technical writing<br/>Idea management<br/>Research notes"]
    C --> E["In practice<br/>Making music<br/>Writing fiction<br/>Producing videos"]
```

In a GitHub Honmaru, you might describe your goals and direction in a README, put shared rules in AGENTS.md, and use issues and Markdown files to keep track of discussions and reference materials. Separate repositories for individual products are part of the same workspace.

In a Google Drive Honmaru, you might use a folder as your home base for creative work, keeping your guidelines, master copies of your work, and production materials there.

The diagram shows just two possible pairings. You can choose any implementation that suits your work.

One pattern. Multiple implementations. Countless ways to put it into practice.

The Honmaru Pattern does not prescribe a product, file format, connection method, or workflow. Features, behavior, and security vary with the AIs, apps, operating systems, plans, settings, and permissions you use. There is no guarantee that these examples will work the same way or be secure in your environment. Choose a Honmaru that suits your work, check what is public and what stays private, and assess the permissions required and the risks of sharing information.

Feel free to choose metaphors that fit your work in place of the Honmaru, the banner, or the code of conduct.

## Relationship to the Tonosama Model

The [Tonosama Model](https://github.com/thirota/tonosama-model/blob/main/README.en.md) describes how humans can lead collaboration with multiple AIs. The Honmaru Pattern describes the shared workspace that supports that collaboration. You can use the Honmaru Pattern without adopting the Tonosama Model.

## License

[MIT License](LICENSE)
