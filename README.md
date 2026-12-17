# youtube-summarizer-n8n

Open a YouTube video and a summary of it lands in your inbox a minute later. Everything runs on
your own machine: n8n runs the workflow, Ollama (llama3.2) writes the summary, and Postgres
remembers which videos were already done.

How it goes:

1. A small Chrome extension notices you opened a `youtube.com/watch` page and POSTs the URL to an
   n8n webhook.
2. n8n pulls out the video id and checks Postgres. If it's been summarized before, you get a short
   "already summarized" email and that's it.
3. Otherwise it asks a tiny Flask server (`Transcript/`) for the transcript, which it gets with
   [youtube-transcript-api](https://github.com/jdepoix/youtube-transcript-api).
4. The transcript goes to llama3.2 through Ollama and the summary gets emailed to you.
5. The video id is saved so it won't get summarized twice.

Heads up: the extension fires on every video you open, not just ones you pick. Turn it off in
`chrome://extensions` when you don't want that.

## Setup

You need Docker. Steps below assume you're in the repo folder.

**1. Start n8n, Postgres and Ollama, and pull the model**

```bash
git clone https://github.com/tpan6/youtube-summarizer-n8n.git
cd youtube-summarizer-n8n
docker compose up -d
docker compose exec ollama ollama pull llama3.2
```

**2. Start the transcript server** (listens on port 8000)

```bash
docker build -t yt-transcript ./Transcript
docker run -d -p 8000:8000 yt-transcript
```

n8n reaches it at `host.docker.internal:8000`. That works out of the box on Docker Desktop (Windows
and Mac). On Linux, add `extra_hosts: ["host.docker.internal:host-gateway"]` to the `n8n` service
in `docker-compose.yml`.

**3. Make the table**

```bash
docker compose exec postgres psql -U root -d n8n -c "CREATE TABLE IF NOT EXISTS summarized_videos (video_id TEXT PRIMARY KEY, summarized_at TIMESTAMP);"
```

**4. Import the workflow**

Open http://localhost:5678, create your n8n account, then *Workflows → Import from File* and pick
`workflow/Video_Notes_Workflow.json`.

**5. Add credentials** (Settings → Credentials), then select them in the nodes that use them:

- **Postgres**: host `postgres`, port `5432`, database `n8n`, user `root`, password `password`
  (that's what `docker-compose.yml` sets, change it there if you want something else).
- **Ollama**: base URL `http://ollama:11434`.
- **SMTP** for sending mail. With Gmail: host `smtp.gmail.com`, port `465`, SSL on, your address as
  the user and an [app password](https://myaccount.google.com/apppasswords) as the password.

Then open both *Send Email* nodes, change the "To" address to yours, and activate the workflow.

**6. Load the extension**

`chrome://extensions` → turn on Developer mode → *Load unpacked* → pick `Chrome Extentsion Fetch/`.

`Chrome Extentsion Fetch Test/` is the same thing but it hits n8n's test URL
(`/webhook-test/youtube`), which is handy while you're editing the workflow and using "Listen for
test event". Only load one of them at a time or every video gets sent twice.

## Starting over

To make it forget which videos it has done:

```bash
docker compose exec postgres psql -U root -d n8n -c "TRUNCATE summarized_videos;"
```

## Files

| | |
|---|---|
| `workflow/Video_Notes_Workflow.json` | the n8n workflow |
| `Transcript/` | Flask server + Dockerfile that returns a video's transcript |
| `Chrome Extentsion Fetch/` | the extension that sends video URLs to n8n |
| `Chrome Extentsion Fetch Test/` | same, but pointed at the test webhook |
| `docker-compose.yml` | Postgres, n8n and Ollama |

Built with [n8n](https://n8n.io/), [Ollama](https://ollama.com/) and
[youtube-transcript-api](https://github.com/jdepoix/youtube-transcript-api).
