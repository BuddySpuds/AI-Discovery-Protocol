# Roadmap

Ideas for future versions of the AI Discovery Protocol. Nothing here is
committed, scheduled or part of the specification. Each entry says what
prompted it and what would have to be true before it is worth building.

**Updated:** 30 November 2026

---

## Where 3.2 leaves a gap

Version 3.2 describes what an agent-ready site provides. It does not provide
it. A site on a platform that ships these features switches them on; a site
anywhere else gets a document and has to build the rest. Two findings from 30
November 2026 make the gap concrete.

- **The reference site does not fully follow its own advice.** An audit of
  pressonify.ai found 9 of 12 sampled pages with a linked markdown copy. The
  home page, the pricing page and the free tools have none, and a content
  page points an agent to its own copy but to nothing else the site offers.
- **A site off Cloudflare has no switch.** The protocol names the search
  endpoint and the markdown-on-request behaviour that Cloudflare provides,
  and offers no way to have either elsewhere.

The ideas below are grouped by which of those they answer.

---

## 1. Make the page say what else is on offer

**Idea.** A small, visible block on each content page, in the body, that tells
an agent what the site offers beyond this page: the page's markdown copy, an
index of copies, and any tool endpoint such as an MCP server.

**Prompted by.** Crawlers are observed following body links and rarely
fetching root files ([RESULTS.md](RESULTS.md)). Cloudflare's Search for
Agents makes the same choice: it advertises its endpoint on every page. Today
the protocol requires one body link, to the page's own copy.

**Open questions.** What the block should contain so that it is useful to an
agent and not noise to a reader. Whether crawlers follow a second and third
link as readily as the first.

**Worth doing when.** A site that adds the block can show, from its logs,
requests for the things it points to.

## 2. Cover every page a visitor can land on

**Idea.** Guidance, and audit checks, for pages that are not articles: a home
page, a pricing page, an interactive tool, a hub or list page. Say which of
them count as content pages and what a useful copy of each looks like.

**Prompted by.** The three pages that failed the reference site's audit were
two tools and a list page. The specification leaves "content page" to the
site, which is right in principle and unhelpful in practice.

**Worth doing when.** The reference site has copies for its own home page,
pricing page and tools, so the guidance is written from something that works.

## 3. Reference implementations

**Idea.** Code that does the required level for common setups, so that a site
off any particular platform has something close to a switch: a plugin for a
widely used content system, a build step for static sites, a small piece of
middleware for an application server. Each generates the markdown copy from
the same source as the page and adds the body link.

**Prompted by.** The gap described above. A description is not adoption.

**Open questions.** Which setups to start with. Who maintains them.

**Worth doing when.** There is a maintainer for each, and the audit tool can
confirm their output conforms.

## 4. A search endpoint that is not tied to one platform

**Idea.** A reference implementation of `/.well-known/search` that any site
can run over its own markdown copies, returning passages with their source
URLs, compatible with the convention in section 4.10 of the specification.

**Prompted by.** The convention exists on one platform only.

**Worth doing when.** Logs show agents requesting the path. On the reference
site it was requested 0 times in the 17 days to 30 November 2026. Building
this before then would be building for no observed reader.

## 5. A way to try the protocol without building anything

**Idea.** A free tool that takes a page address and returns the markdown copy
of that page and the link to add, so a site owner can see the required level
for one page before deciding to do it for all of them.

**Prompted by.** The distance between reading the specification and seeing
its result on your own page.

## 6. More than one site's evidence

**Idea.** A simple, documented way for other sites to publish the same
grouped counts the reference site publishes, and a page that collects them.

**Prompted by.** Every figure behind this protocol comes from one site. That
is its largest weakness, and the results file says so.

**Worth doing when.** At any time. This one needs contributors more than
design.

---

## Decisions already taken, for context

- **The required level stays a linked copy at its own address** (30 November
  2026). A platform feature that serves markdown at the page's own address
  does not by itself meet it. Revisit if logs show the large crawlers asking
  for markdown that way.
- **The reference site serves neither optional 3.2 feature yet.** Its weekly
  crawler report counts requests for both, and the counts are due to be read
  again at the end of December 2026.

---

## How an idea leaves this page

Following the first design principle of the specification: an idea moves into
a version when there is measured behaviour to support it, and the release
states that evidence and its limits. To propose one, or to offer logs from
another site, open an issue.
