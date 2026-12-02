---
title: Omasiv
status: building
stack:
  - Go
  - TypeScript
  - React
  - Astro
  - Git
  - wails
  - Tamagui
yearStarted: 2026
featured: true
source: https://github.com/Omasiv/app
website: https://omasiv.com
detailsPage: true
summary: A local-first publishing hub for the independent web. Write, manage and publish your Markdown websites, cross-post to the open social web, and organise your reading and research — without giving up ownership of your content.
tags:
  - Digital garden
  - indie web
  - cms
  - Local-first
updatedAt: 2026-12-02
seo:
  description: Omasiv is an open-source, local-first Markdown CMS and publishing hub for managing personal websites, reading, writing and sharing across the independent web.
  title: Omasiv — Local-first Markdown CMS & Personal Publishing Hub
atproto:
  uri: at://did:plc:vw2gdoqzbvjkqfy6ulpn4cb3/site.standard.document/3n3obma7vldsv
shots:
  - alt: App home screen listing five sites in the sidebar and main list (demo-hugo, demo-zola, demo-jekyll, demo-astro, demo-eleventy), each with its address, draft count, conflict count, health and last activity, with an activity feed on the right.
    caption: Every site you add shows up on Home, with its drafts, conflicts and health at a glance
    src: /images/05-home-sites.webp
  - alt: The Posts list for a Hugo site named demo-hugo, showing two entries, "Second post" and "First post", with their file names and dates, under a toolbar of filters and sort options.
    caption: A site's posts, sorted by date, with the file name shown under each title.
    src: /images/06-hugo-posts-edited.webp
  - alt: The Markdown editor open on an entry called "First post", showing formatted text with a link and a bulleted list, a formatting toolbar, a word count and buttons for Focus, Fields and Preview.
    caption: Write an entry in Markdown, with a formatting toolbar, and switch between Focus, Fields and Preview.
    src: /images/07-entry-editor-edited.webp
---
Omasiv takes its name from the Finnish *oma sivu*, meaning "one's own page". It's an **open-source, local-first publishing application** built around the idea that your personal website should be the centre of your presence on the web.

It  started as a Git-backed Markdown CMS for static websites gradually evolved into a space to write, read, collect, connect ideas and publish.

At its core, Omasiv lets you manage existing websites without having to work directly with Markdown files, frontmatter or Git branches. It provides structured editing, offline drafts, media management and publishing, alongside integrations with Bluesky, Standard.site, the Fediverse and other publishing platforms.

Beyond publishing, Omasiv includes a feed reader, a personal library, a scratchpad for capturing thoughts, and mind maps for exploring connections between your content and ideas.

Everything is built around **ownership and portability**. There is no central backend, no mandatory account and no proprietary content format. Git handles synchronisation, and your content remains accessible independently of the application.

Built on a shared Go core with Wails and React, Omasiv is currently in beta across macOS, Linux and Windows, with mobile applications planned.

The broader ambition is to make participating in the **independent web** as convenient as participating in centralised platforms, without making the same compromises on ownership.

*Write it down, keep it yours.*