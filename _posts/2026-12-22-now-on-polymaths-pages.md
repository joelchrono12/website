---
title: Now hosted on Polymaths Pages
header: Now hosted on Polymaths Pages
description: My website went offline because of evil corporations and their grid, now I am back! Hosted by a cool independent project I like
tags: jekyll internet
permalink: /blog/now-hosted-on-polymaths-pages/
layout: post
date: 2026-12-22 09:30:00 -0600
host: fosstodon.org
username: joel
com_id: 117830741516596039
---

Last Saturday I got an email from Vercel warning me about exceeding my limit of CDN Requests on my free project---this very website. I wasn't sure of how that even happened, maybe someone decided to fetch all my assets a bunch of times or something, or maybe it's an all-time thing that I finally reached after my years of blogging. Whatever.

On Sunday, I got another email telling me my website was now offline. I was simply done with Vercel, I took a little while to move again to Netlify---where my website had been hosted for the longest time---and after fiddling around with DNS, it worked just fine. In fact, you were always able to visit `joelchrono.netlify.app`---I never bothered to disable the deployment there.

This event made me realize about the limits and dependencies I have using these services, even though they are free and pretty neat, once you start to breach or need anything else, they are asking for like 10 bucks a month just because they can. And of course, they are also heavily advertising AI-powered workflows, boasting about their integrations with Claude and the like. I had enough of it and I knew I already had a solution.

My friend Amin has been offering a simple hosting service called [Polymaths Pages](https://polymaths.page), which pretty much works as a tilde, which I can access via SSH and fill up with folders, html files and the like, publicly available for the world wide web.

When I mentioned my disgrace on a group chat, he quickly reminded me of it, and once I returned from work and he was awake, we worked on setting it up.

I already had SSH access, so I only needed to build my website locally and upload it with the all-powerful `rsync` command. Visiting `joel.polymaths.page` worked flawlessly, first try. Now I only needed my domain! Which Amin helped me set up on his side, using mysterious web admin wizardry.

Once again, my DNS records were modified, I removed my ALIAS records for Netlify and reverted my nameservers to the default. Things took a while to get updated on my end, but Amin confirmed the website was now online, and I could access it as well soon enoguh.

Of course, changing my host also meant that I had to modify some of my workflow. My site no longer automatically builds by Vercel/Netlify, I have to run Jekyll locally, and upload the output on the server myself. This was no issue at all on my computer. But if I wanted to upload posts from my phone, I would have to do some fiddling around, doing something along these lines (not a tutorial):

- Installed Termux on my phone.
- Updated the repos in Termux (with `pkg update` command)
- Installed ruby, openssh, rsync, and git (and maybe some other things)
- Cloned my repository to my phone
- Installed jekyll and bundle with ruby gem installer
- Ran `jekyll build` until it worked (tried `gem update`/`bundle update`/`bundle exec jekyll`, etc)
- Transferred my SSH keys from my computer to my phone (should probably create a new one)
- Ran `ssh joel@polymaths.page` until it worked
- Uploaded my local changes to the server via `rsync`

As a bonus, using the Material Files app, I can also add Termux's filesystem as external storage, and connect to Polymath Pages via SFTP! Easy access to both my local build directory, and the public web directory. I can now drag and drop things on there.

Uploading from my phone proved an issue, however, as the `rsync` command I was using messed up with the file permissions, and visiting my website gave me a 403 error. I had to do a slight modification to make it work well, I think? I don't know how it works.

This very post will be the first one I will have done and uploaded with this process! I hope things work out well. I am honestly quite happy about not needing to commit to git for every single file I upload, which I had to do when using GitHub on my phone. So long, evil companies!

This is day 93 of [#100DaysToOffload](https://100DaysToOffload.com)

