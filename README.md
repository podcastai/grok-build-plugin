# PodcastAI for Grok Build

**Turn one podcast episode into weeks of content.**

Connect PodcastAI to Grok Build (formerly Cursor) to prepare, publish and promote your podcast. Ask your assistant to find the strongest moments in an interview, create captioned vertical clips, write your show notes and plan your social calendar.

## See what's possible

> "Get my latest episode ready for Monday. Write the show notes, make Shorts from the best moments and plan two weeks of posts for YouTube and Instagram."

Your assistant walks you through the entire release. You decide what gets published and when.

## What you can do

### Create Shorts

Find compelling moments in your conversations, refine where each clip starts and ends, and create captioned vertical videos. Audio-only episodes get audiograms instead.

### Publish your podcast

Generate episode titles, descriptions, chapters and show notes from your transcript. Review the details, then publish immediately or schedule a release.

### Manage your social calendar

Write posts for each platform and schedule Shorts across YouTube, Instagram, LinkedIn and X. Review individual posts, or plan several weeks of content at once.

### Search your conversations

Find exact quotes, revisit something a guest said or locate a specific discussion in an episode's transcript.

### Understand your audience

Explore downloads, top episodes, listening apps and the countries your listeners are in. Discover which topics deserve a follow-up.

## Try asking

- "Find three moments from my latest interview that would make great Shorts."
- "Where did my latest guest explain how they landed their first customer? Give me the exact quote."
- "Write a stronger episode title and create timestamped chapters."
- "Schedule these Shorts across YouTube and Instagram over the next two weeks."
- "Which episodes performed best in the last 30 days, and what should I record next?"

## You're in control

- Choose which workspace your assistant can access and what it can do there. Your assistant can never do more than your own role allows.
- Review each episode or post before it goes live. Confirm multi-post schedules in PodcastAI.
- Revoke access at any time.

## Get started

1. Install the PodcastAI plugin in Grok Build.
2. Sign in to your PodcastAI account.
3. Select your workspace and permissions.
4. Ask your assistant to show you your latest episodes.

Requires a paid PodcastAI subscription. To post to social, connect your accounts in PodcastAI and choose **Read, Edit, Publish and Post** when you sign in.

### Try the plugin locally

With the Cursor CLI installed, open a terminal in this repository and run `cursor-agent --plugin-dir . --mode ask`. Open `/plugin list` and select this plugin. Choose the PodcastAI MCP connection and sign in. Select **View Shows and Analytics** for read-only access, then ask “Which shows do I have?”

## Which AI services process your requests?

When you ask PodcastAI to draft titles, descriptions, chapters or key points, PodcastAI sends relevant episode text to OpenAI. An AI model run by OpenAI writes the draft. For social posts, PodcastAI can send clip text to OpenAI and Anthropic, whose models write or review the posts.

When you ask Chloe, PodcastAI’s assistant, to recommend Shorts, PodcastAI sends your request and clip details, including titles and summaries, to Anthropic and OpenAI. An AI model run by Anthropic selects the Shorts and explains each choice. An OpenAI model checks those recommendations.

When PodcastAI transcribes an episode, it sends the audio to Deepgram, whose speech recognition model writes the transcript.

## Your data

- The plugin connects only to PodcastAI, at `https://app.podcastai.com`. It holds no password or key, and runs no code on your computer.
- PodcastAI receives what your assistant sends to do your work, such as a new title, a transcript search or the words of a post. Posts you approve go to the social accounts you connected.
- The rest of the plugin is six written guides for your assistant: Launch an Episode, Write Episode Details, Pick and Trim Shorts, Post Shorts, Publish an Episode and Review Podcast Performance.

## Help

- [Connect to PodcastAI](https://podcastai.com/docs/help/mcp/connect)
- [Grok Build (Cursor) setup](https://podcastai.com/docs/help/mcp/perplexity-cursor#cursor)
- [Help Center](https://podcastai.com/docs/help) or help@podcastai.com
- [Privacy Policy](https://podcastai.com/privacy) and [Terms of Service](https://podcastai.com/terms)

The files in this plugin are under the MIT License. The PodcastAI name and logo are not.
