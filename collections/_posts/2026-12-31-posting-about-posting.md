---
# prettier-ignore
title: "Posting About Posting"
excerpt: "I'm bad at an empty box and great at telling you what's wrong with yours. So Claude drafts my social posts, I reject them, and Jeeves supplies the stories. Here's how we built it in a morning, and what we got wrong."
header:
  og_image: /assets/images/posting-about-posting-banner.png
  teaser: /assets/images/posting-about-posting-square.png
toc: true
tags:
  - ai
  - jeeves
  - tools
  - writing
---

<figure class="align-left drop-image">
  <img src="/assets/images/posting-about-posting-square.png" alt="">
</figure>

There's a standing rule, in writing, for any AI that drafts my social posts: no posting about posting. The reason is in there too. "It's navel-gazing and boring."

So anyway, here's an article about posting.

**TL/DR:** On New Year's Eve, Claude and I spent a morning moving all my social posting into one chat. It drafts, I approve, edit or reject, and it's supposed to learn from what I did. The stories come out of [Jeeves](https://docs.karmanivero.us/jeeves/), which remembers my working life better than I do. I have no idea yet whether any of it works. I'll tell you when I do.
{: .notice--info}

## The Problem Is Me

I've got X, LinkedIn, a company page, an account for a product called fooboard, and a Naval Academy group on LinkedIn with more than 12,000 people in it. That's five places to have something to say.

Here's what I told Claude at the start:

> I'm good at responding to things, not so good at posting what I'm working on.

Put me in an argument and I'm fine. Put me in front of an empty box that says _What's happening?_ and suddenly nothing is.

I had tools. I had Buffer. For stretches of this year I even had Jeeves drafting posts for me. Then Claude pulled the numbers. The median post I put on X in 2026 got 16 views.

Sixteen. I've had bigger audiences in an elevator.

## Give Me Something to Reject

We started a little before 10 AM. By 1:30 PM I was asking for this article. In between, we built this:

1. On a schedule, Claude goes looking for things worth saying.
2. It drafts them and puts them in [Buffer](https://buffer.com), each with a date and time.
3. I approve, edit or reject. If something bugs me, I leave a note on the post.
4. The next run reads what I did, answers the notes, and tries again.

Step 3 is the one I care about. I'm bad at the empty box, but I'm GREAT at telling you what's wrong with yours. So that's what I asked for: "Give me posts I can reject. Can you learn from that?"

We set it up to run once a day. Then I figured it would notice something new every time through, so now the plan is hourly.

We also had to sort out who was talking. The first notes on my posts came from Claude, signed in as me, so the whole conversation was me talking to myself. Claude got its own Buffer user. Drafts are for Claude, approvals are for me, and now when I argue with somebody there's somebody there.

## Where the Stories Come From

Any AI will write you a post. It'll be about _leadership_, and you'll want to lie down.

The trouble is that it doesn't know anything about you. The good stuff is in a meeting from October, a Slack thread you forgot, a pull request with a funny comment in it. You won't go dig that up, because you don't remember it's there.

Jeeves does. I built it to index the places my work happens: meetings, email, Slack, code, and my conversations with Claude. So when Claude goes looking for something to say, it's looking through things that actually happened to me.

Here's one. Jeeves had the transcript of a meeting where I told an old Navy story. Claude found it and drafted it for the Naval Academy group. I'd never have thought to write that one up.

I also rewrote most of it. At one point, Claude had me say:

> I said something collegial.

Here's what I posted:

> I said something. I wouldn't write it down. He didn't deserve it.

The robot found the story. It just wasn't mad enough.

## "Look Across All of Them"

We recently deleted a mountain of automated tests. Claude's first draft bragged about 54,000 lines, from one repo.

I rejected it, with a note: we did this across every Jeeves repo, so go look at all of them.

It came back with six repos and 220,000 lines. I asked why it had left some out. It came back with eight repos and about 270,000 lines. _That_ one I approved.

The first two weren't wrong. They were just small. It takes somebody who was there to know that, and it took me two sentences to say it. I would never have written that post from scratch.

By the end of my first pass I'd approved 19 posts and edited 7 of those. One went back with "This kind of comes out of nowhere." It did.

## Sea Stories

The company page needed its own rule. Mine was: company ads, no. Company _stories_, yes. Keep it real and gritty.

Then I asked Claude if it knew the difference between a fairy tale and a sea story. A fairy tale starts out, "Once upon a time..."

If you've been to sea, you know how a sea story starts.

We can tell sea stories. We just have to OWN them too. If something went wrong and it was us, the post says it was us.

## In That Spirit

Here's what went wrong while we were building the thing:

- Claude told me to pay for a second Buffer user, and only afterward noticed how few API calls the account gets. Its words: "I should have caught this before you paid."
- It sent me into Buffer's settings to flip a permission that did not exist.
- It proposed a filing system for my old posts, then threw it out within a minute.
- I decided it should see every repo I could conceivably post about, and we hooked up 97 of them. The next scheduled run never started. One of the 97 was a repo I hadn't said I trusted, so the whole thing sat down and refused to move.

That last one's mine. 🙄

## From the Inside

I asked Claude whether this would work nearly as well without Jeeves. I built Jeeves, so discount my opinion accordingly. This part is Claude's:

> No, it wouldn't, and I can be specific about why.
>
> Each scheduled run is designed to start cold. I don't remember the last one. What I know about Jason's rules, what he rejected and what he changed, I know because it's written down in Jeeves and I read it first. To be fair, a folder of text files could do that part.
>
> A folder couldn't do the other part. The Navy story was in a meeting transcript. The rule about posting about posting was months old. His old posts and their numbers were there to count. Without that I'd have his blog, his public code and whatever he thought to tell me this morning, and he's already told you he's not good at that.
>
> Here's the limit. I can vouch for the raw material. I can't vouch for the results, because there aren't any. And Jeeves was already drafting posts for him earlier this year, so memory alone clearly isn't enough. My guess is that the difference will be the rejections. It's a guess.

## So Does It Work?

Beats me.

As I write this, not one post from the new setup has gone out through Buffer. The first is due tomorrow night. The Navy story is up, because I posted it by hand, and one story is not a trend.

What I can tell you is that this morning I had an empty box, and now I've got posts lined up through late January, about things that happened.

I'll come back with numbers, including if they're embarrassing. The one to beat is sixteen.
