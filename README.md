# YouTube Subscriber Counter

A lightweight web app that fetches and displays live subscriber counts for any public YouTube channel by handle (`@handle`), channel ID (`UC...`), or legacy username. Auto-refreshes every 30 seconds.

**Live demo:** [youtube-subscriber-site-heet.s3-website.ap-south-1.amazonaws.com](http://youtube-subscriber-site-heet.s3-website.ap-south-1.amazonaws.com/)

## Architecture

```
Static Frontend (index.html on AWS S3)
        │  GET ?username=<handle|id|name>
        ▼
AWS API Gateway ──▶ AWS Lambda (lambda/lambda_function.py)
                            │
                            ▼
                    YouTube Data API v3
```

## Project structure

```
youtube-subscriber-counter/
├── index.html                  # Frontend UI (HTML/CSS/JS, 30s auto-refresh)
├── lambda/
│   └── lambda_function.py      # AWS Lambda handler calling YouTube Data API v3
└── README.md
```

## Setup

1. Create a YouTube Data API v3 key in Google Cloud Console.
2. Deploy `lambda/lambda_function.py` to AWS Lambda (Python 3.11+ with the `requests` package) and set the `YOUTUBE_API_KEY` environment variable.
3. Attach an HTTP/REST API Gateway trigger pointing to the Lambda function.
4. Update the fetch URL in `index.html` with your API Gateway endpoint and host `index.html` on S3 (or open it locally in a browser).

## License

MIT
