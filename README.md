# n8n-nodes-ferra

[Ferra](https://tryferra.co) schedules your social media posts. This n8n community node lets your workflows create posts, upload media, list your channels and more.

## Install

In n8n: **Settings → Community Nodes → Install**, then enter:

```
@tryferra/n8n-nodes-ferra
```

Self-hosted n8n without the UI:

```
npm install @tryferra/n8n-nodes-ferra
```

## Credentials

1. In Ferra, open **Settings → API & MCP** and copy your API key.
2. In n8n, create a **Ferra API** credential and paste the key.
3. Keep **Host** as `https://tryferra.co/api` (change it only for a self-hosted Ferra).

## Operations

- Schedule a post
- Get posts
- Delete a post
- Upload a file
- Get channels

Full API reference: [tryferra.co/docs/public-api](https://tryferra.co/docs/public-api/introduction)

## License

MIT. Based on the MIT-licensed Postiz n8n node.
