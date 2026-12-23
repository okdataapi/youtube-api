# YouTube API: video search, details, comments, transcripts and channels

**YouTube data API · YouTube video search · YouTube comments · YouTube transcripts with timestamps · YouTube channel videos and posts.**

Examples for the [okdata](https://okdata.online/?src=gh-youtube-api) YouTube API: 19 live endpoints behind one API key, pay per call from $0.0025. No YouTube login, no cookies and no browser, so there is no account to get blocked.

[Sign up free ($0.20 of trial credit)](https://okdata.online/signup/?src=gh-youtube-api) · [All YouTube endpoints](https://okdata.online/apis/youtube/?src=gh-youtube-api) · [Use it from Claude, Cursor or any MCP client](https://okdata.online/mcp/?src=gh-youtube-api)

## Endpoints

| Endpoint | What it returns | Price | Path |
|---|---|---|---|
| [YouTube video search](https://okdata.online/apis/youtube/videos/search/?src=gh-youtube-api) | Videos matching keywords with views, length and channel. Publish times are approximate (YouTube search says "1 year ago"); call youtube.videos.get for the exact time. most_viewed uses YouTube's popular filter: pages are shorter (often 5) and sorted by views within each page; latest falls back to relevance. | $0.005 a call | `GET /v1/youtube/search/videos` |
| [YouTube video detail](https://okdata.online/apis/youtube/videos/get/?src=gh-youtube-api) | One video by ID or link: title, description, views, likes, comments, publish time and channel, as exact numbers. A count YouTube does not show (comments turned off) or a part we could not read this time comes back null and is named in meta.unavailable. | $0.0025 a call | `GET /v1/youtube/get/video` |
| [YouTube video comments](https://okdata.online/apis/youtube/videos/comments/list/?src=gh-youtube-api) | Comments on a video, top or newest first. | $0.0025 a call | `GET /v1/youtube/list/video_comments` |
| [YouTube video transcript](https://okdata.online/apis/youtube/videos/transcript/get/?src=gh-youtube-api) | The transcript of a video with timestamps, in the original or a chosen language. | $0.005 a call | `GET /v1/youtube/get/video_transcript` |
| [YouTube comment replies](https://okdata.online/apis/youtube/comments/replies/list/?src=gh-youtube-api) | The replies under a comment, by the comment's replies token, about 10 at a time: text, replier (handle, avatar, verification), likes, and roughly when it was posted (YouTube says "6 years ago"). post_id and parent_id are read from the token. | $0.0025 a call | `GET /v1/youtube/list/comment_replies` |
| [YouTube channel posts](https://okdata.online/apis/youtube/channels/posts/list/?src=gh-youtube-api) | The posts on a channel's Posts tab (once Community), newest first, about 10 a page, by channel ID or handle: text, pictures, likes, the video a post shares (ext.video_id, its cover in images), and roughly when it was posted (YouTube says "4 days ago"). A channel ID nobody has reads like a channel without posts: an empty page. | $0.005 a call | `GET /v1/youtube/list/channel_posts` |
| [YouTube post detail](https://okdata.online/apis/youtube/posts/get/?src=gh-youtube-api) | One channel post (once a Community post) by ID or link: text, channel, pictures, likes, the video it shares (ext.video_id, its cover in images), and roughly when it was posted. | $0.0025 a call | `GET /v1/youtube/get/post` |
| [YouTube channel profile](https://okdata.online/apis/youtube/channels/get/?src=gh-youtube-api) | A channel by ID or handle: name, handle, description, avatar, verification, subscribers and video count, and under ext its total views, the day it joined, the links in its About section, country and banner. Subscribers are rounded as YouTube shows them (15.1M comes back as 15100000), and so is the video count now and then (6.2K); ext.followers_text and ext.posts_text keep the text as shown. | $0.005 a call | `GET /v1/youtube/get/channel` |
| [YouTube channel search](https://okdata.online/apis/youtube/channels/search/?src=gh-youtube-api) | Find channels by keywords, 20 a page in YouTube's order: channel ID, name, the start of the description, avatar and subscribers (rounded as YouTube shows them). No handle or badge here; youtube.channels.get gives the badge. | $0.005 a call | `GET /v1/youtube/search/channels` |
| [YouTube channel videos](https://okdata.online/apis/youtube/channels/videos/list/?src=gh-youtube-api) | A channel's videos or its Shorts, newest first, about 30 a page, by channel ID or handle: title, views, cover and, for videos, length and roughly when it was published. These are the channel list as YouTube shows it: views are rounded ("75K views" comes back as 75000, the text in ext.views_text) and times approximate (YouTube says "3 weeks ago"). For a video's exact views, likes and publish time, call youtube.videos.get. A channel ID nobody has reads like a channel without such videos: an empty page. | $0.0025 a call | `GET /v1/youtube/list/channel_videos` |
| [YouTube Shorts search](https://okdata.online/apis/youtube/shorts/search/?src=gh-youtube-api) | YouTube Shorts matching a keyword, about 50 a page: title, cover and views (rounded as YouTube shows them). No channel or publish time in this list; use youtube.videos.get for those. | $0.0025 a call | `GET /v1/youtube/shorts/search` |
| [YouTube channel playlists](https://okdata.online/apis/youtube/channels/playlists/list/?src=gh-youtube-api) | A channel's public playlists, about 30 a page: title, cover and video count. Use the id with youtube.playlists.videos.list. | $0.0025 a call | `GET /v1/youtube/channels/playlists/list` |
| [YouTube playlist videos](https://okdata.online/apis/youtube/playlists/videos/list/?src=gh-youtube-api) | The videos in a public playlist, in playlist order: title, channel, cover, length, views (rounded) and roughly when each was published ("3 months ago"). | $0.0025 a call | `GET /v1/youtube/playlists/videos/list` |
| [YouTube related videos](https://okdata.online/apis/youtube/videos/related/list/?src=gh-youtube-api) | The videos YouTube recommends next to one video, about 20 a page: title, channel, cover, length, views (rounded) and roughly when each was published. | $0.0025 a call | `GET /v1/youtube/videos/related/list` |
| [YouTube search suggestions](https://okdata.online/apis/youtube/suggestions/list/?src=gh-youtube-api) | What YouTube's search box suggests for a keyword, about 14 in its order, for keyword and title ideas. No heat number is shown. | $0.0025 a call | `GET /v1/youtube/suggestions/list` |
| [YouTube channel live streams](https://okdata.online/apis/youtube/channels/lives/list/?src=gh-youtube-api) | A channel's live streams, those on air now and past ones, by channel ID or handle, newest, most viewed or oldest first: title, views, cover and roughly when it streamed (YouTube says "Streamed 2 days ago"). A stream on air (ext.live_now) shows no time or views yet. | $0.0025 a call | `GET /v1/youtube/list/channel_lives` |
| [YouTube channel post comments](https://okdata.online/apis/youtube/posts/comments/list/?src=gh-youtube-api) | The comments on a channel post (once a Community post), by post ID or link, about 20 a page: text, commenter (handle, avatar), likes, reply count and roughly when it was posted (YouTube says "4 days ago", kept in ext.published_text). | $0.0025 a call | `GET /v1/youtube/list/post_comments` |
| [YouTube channel post comment replies](https://okdata.online/apis/youtube/posts/comments/replies/list/?src=gh-youtube-api) | The replies under one comment on a channel post, about 10 a page, by the post and comment IDs (post_id and id, as the post's comment list gives them) or the comment link: text, who replied (handle, avatar), likes and roughly when (YouTube says "4 days ago", kept in ext.published_text). | $0.0025 a call | `GET /v1/youtube/list/post_comment_replies` |
| [YouTube recommended Shorts](https://okdata.online/apis/youtube/shorts/recommended/list/?src=gh-youtube-api) | The Shorts YouTube recommends to a visitor who is not signed in, a page at a time (the first page is often short): title, channel, length and cover. The feed shows no posting time. | $0.0025 a call | `GET /v1/youtube/list/recommended_shorts` |

## Quick start

1. Sign up at the [okdata console](https://okdata.online/signup/?src=gh-youtube-api) with your email and copy the key that starts with `okd_`.
2. Make a call:

```bash
export OKDATA_API_KEY=okd_...
curl -G "https://api.okdata.online/v1/youtube/search/videos" \
  -H "Authorization: Bearer $OKDATA_API_KEY" \
  --data-urlencode 'query=claude code tutorial'
```

The Python version is [examples/quickstart.py](examples/quickstart.py) (standard library only, and it fetches a second page too): `python3 examples/quickstart.py`.

Every endpoint answers in the same shape: the list is in `data.items`, `page.next_cursor` goes back as `cursor` for the next page, what the call cost is in `meta.billing.amount`, and a field the platform does not provide is null with the reason in `meta.unavailable`.

## Use it from AI (MCP)

Claude Code:

```bash
claude mcp add --transport http --scope user okdata https://api.okdata.online/mcp --header "Authorization: Bearer $OKDATA_API_KEY"
```

Cursor, Windsurf, VS Code and other clients with remote MCP:

```json
{
  "mcpServers": {
    "okdata": {
      "url": "https://api.okdata.online/mcp",
      "headers": {
        "Authorization": "Bearer okd_..."
      }
    }
  }
}
```

Then ask in plain words, for example "YouTube video search: claude code tutorial". The agent uses the free `find` and `describe` tools to pick the endpoint and see its price, then `call` to fetch the data.

## FAQ

**Do I need a YouTube account?** No. The data is public content, fetched on the server; your own account is never involved.

**How is it billed?** Each endpoint has its own price, listed above for one call; endpoints billed per item count what comes back. New keys come with $0.20 of trial credit; after that you pay per call, and there is no subscription. Pricing: https://okdata.online/pricing/?src=gh-youtube-api · Billing details: https://okdata.online/docs/billing/?src=gh-youtube-api

**Why not the YouTube Data API?** It runs on a daily quota (a search uses 100 of the default 10,000 units) and does not return captions for videos you do not own. Here a search is one call at a fixed price, and transcripts work for any public video that has captions.

**Can I page through results?** Each page of a list is one call: pass `page.next_cursor` back as `cursor` for the next one. A cursor stays valid for 24 hours.

**What happens when a call fails?** Every error has a fixed `code`, a `message`, and says whether you were charged (`charged`) and whether to retry (`retry`). All error codes: https://okdata.online/docs/errors/?src=gh-youtube-api

## 中文说明

**YouTube 数据 API · YouTube 视频搜索 · YouTube 评论采集 · YouTube 字幕 · YouTube 频道视频。**

okdata 的YouTube接口示例：19 个接口在线可用，一个 API Key 调用，按次计费（$0.0025 起），不用登录平台账号、不用 Cookie。中文文档：https://okdata.online/zh/apis/youtube/?src=gh-youtube-api · 注册：https://okdata.online/zh/signup/?src=gh-youtube-api · 接入 AI（MCP）：https://okdata.online/zh/mcp/?src=gh-youtube-api

## License

MIT. The data comes from the okdata API; its terms apply to API use.
