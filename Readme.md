# LiveScale

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/LiveScale-Video%20Streaming-0DCAF0?style=for-the-badge&logo=youtube&logoColor=white](https://img.shields.io/badge/LiveScale-Video%20Streaming-0DCAF0?style=for-the-badge\&logo=youtube\&logoColor=white)" alt="LiveScale" />
&#x20; \<img src="[https://img.shields.io/badge/Backend-Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white](https://img.shields.io/badge/Backend-Node.js-339933?style=for-the-badge\&logo=nodedotjs\&logoColor=white)" alt="Node.js" />
&#x20; \<img src="[https://img.shields.io/badge/Cloud-AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white](https://img.shields.io/badge/Cloud-AWS-FF9900?style=for-the-badge\&logo=amazonaws\&logoColor=white)" alt="AWS" />
\</p>

\<p align="center">
&#x20; \<b>A Video-on-Demand backend built for large video uploads, asynchronous processing, and adaptive streaming.\</b>
\</p>

\<p align="center">
&#x20; Exploring the engineering behind modern video platforms — from multipart uploads and FFmpeg transcoding to HLS delivery and cloud infrastructure.
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Node.js-Backend-339933?logo=node.js&logoColor=white](https://img.shields.io/badge/Node.js-Backend-339933?logo=node.js\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/AWS-Cloud%20Infrastructure-FF9900?logo=amazonaws&logoColor=white](https://img.shields.io/badge/AWS-Cloud%20Infrastructure-FF9900?logo=amazonaws\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/FFmpeg-Video%20Processing-007808?logo=ffmpeg&logoColor=white](https://img.shields.io/badge/FFmpeg-Video%20Processing-007808?logo=ffmpeg\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/HLS-Adaptive%20Streaming-blue](https://img.shields.io/badge/HLS-Adaptive%20Streaming-blue)" />
\</p>

---

## Overview

**LiveScale** is a backend-focused Video-on-Demand (VOD) platform designed around the video upload, processing, storage, and delivery pipeline.

The system uses multipart uploads to transfer large video files, FFmpeg to transcode videos into multiple resolutions, and HTTP Live Streaming (HLS) to prepare content for adaptive playback.

It combines asynchronous background jobs, cloud object storage, caching, and CDN delivery to explore the backend infrastructure behind modern video streaming platforms.

## Visual Preview

\<p align="center">
&#x20; \<img src="[https://images.unsplash.com/photo-1536240478700-b869070f9279?auto=format&fit=crop&w=1200&q=85](https://images.unsplash.com/photo-1536240478700-b869070f9279?auto=format\&fit=crop\&w=1200\&q=85)" width="100%" alt="Video production and streaming illustration" />
\</p>

\<p align="center">
&#x20; \<i>Illustrative visual representing the video processing and streaming domain.\</i>
\</p>

## Architecture

The following diagram represents the main processing pipeline.

```mermaid
flowchart TD
    A["Client"] --> B["Node.js / Express API"]

    B --> C[("MongoDB")]
    B --> D[("Redis")]
    B --> E["AWS S3 Multipart Upload"]

    D --> F["BullMQ Job Queue"]
    F --> G["FFmpeg Processing"]

    G --> H["HLS Generation"]
    G --> I["Preview Sprite / VTT"]

    H --> J[("AWS S3 Storage")]
    I --> J

    J --> K["CloudFront CDN"]
    K --> L["Video Playback"]
```

## Key Features

### 1. Video Upload Infrastructure

- Multipart video upload support.
- Presigned AWS S3 URLs for direct uploads.
- Supports large video file uploads.
- Separates file transfer from backend processing.

### 2. Video Processing and Transcoding

- FFmpeg-powered video processing.
- HLS generation for adaptive streaming.
- Multiple output resolutions:
  - 144p
  - 240p
  - 360p
  - 480p
  - 720p

### 3. Background Job Processing

- Redis-backed job processing with BullMQ.
- Asynchronous video processing workflows.
- Separates resource-intensive processing from API request handling.

### 4. Video Preview Generation

- Preview sprite generation.
- WebVTT (`.vtt`) files for timeline thumbnails.
- Supports timeline-based video preview experiences.

### 5. Data and Performance

- MongoDB for application data.
- Redis integration for caching.
- Cursor-based pagination.
- Cache-version-based pagination consistency.

### 6. Cloud Infrastructure

- AWS S3 for video storage.
- AWS CloudFront for content delivery.
- EC2-based application deployment.
- Nginx as a reverse proxy.
- PM2 for Node.js process management.

---

## Video Processing Workflow

```mermaid
flowchart TD
    A["Start Video Upload"] --> B["Create Multipart Upload"]
    B --> C["Generate Presigned URLs"]
    C --> D["Upload Video Parts to S3"]
    D --> E["Complete Multipart Upload"]
    E --> F["Schedule BullMQ Job"]
    F --> G["FFmpeg Processing"]

    G --> H["Generate HLS Resolutions"]
    G --> I["Generate Preview Sprite"]
    G --> J["Generate VTT File"]

    H --> K["Store Processed Assets in S3"]
    I --> K
    J --> K

    K --> L["Deliver Through CloudFront"]
    L --> M["Video Playback"]
```

### Workflow Explanation

1. **Upload Initiation** — The client initiates a multipart upload.
2. **Direct Upload** — Video chunks are uploaded to AWS S3 using presigned URLs.
3. **Upload Completion** — The multipart upload is completed.
4. **Job Scheduling** — A background processing job is queued using BullMQ.
5. **Video Transcoding** — FFmpeg generates multiple HLS resolutions.
6. **Preview Generation** — Preview sprites and VTT files are generated.
7. **Cloud Storage** — Processed assets are stored in AWS S3.
8. **Content Delivery** — CloudFront delivers video assets for playback.

---

## Technology Stack

| Category           | Technologies   |
| ------------------ | -------------- |
| Runtime            | Node.js        |
| Backend            | Express.js     |
| Database           | MongoDB        |
| Caching            | Redis          |
| Background Jobs    | BullMQ         |
| Video Processing   | FFmpeg         |
| Streaming          | HLS            |
| Object Storage     | AWS S3         |
| CDN                | AWS CloudFront |
| Compute            | AWS EC2        |
| Web Server         | Nginx          |
| Process Management | PM2            |

\<p align="center">
&#x20; \<img src="[https://skillicons.dev/icons?i=nodejs,express,mongodb,redis,docker,aws,nginx,linux&theme=dark](https://skillicons.dev/icons?i=nodejs,express,mongodb,redis,docker,aws,nginx,linux\&theme=dark)" alt="LiveScale technology stack" />
\</p>

---

## Example: Adaptive Streaming Structure

A processed video can be organized into different quality variants for HLS playback.

```text
video/
├── master.m3u8
├── 144p/
│   ├── playlist.m3u8
│   └── segments/
├── 240p/
│   ├── playlist.m3u8
│   └── segments/
├── 360p/
│   ├── playlist.m3u8
│   └── segments/
├── 480p/
│   ├── playlist.m3u8
│   └── segments/
├── 720p/
│   ├── playlist.m3u8
│   └── segments/
├── preview.jpg
└── preview.vtt
```

This is an illustrative example of an HLS output structure, not a verified copy of the repository's actual generated files.

## Project Goals

LiveScale explores practical backend and infrastructure engineering challenges:

- Handling large media uploads.
- Designing asynchronous processing pipelines.
- Managing resource-intensive video transcoding.
- Building adaptive streaming workflows.
- Integrating cloud storage and CDN delivery.
- Improving API performance through caching and pagination.
- Understanding deployment and production infrastructure.

## Future Improvements

- Advanced observability and performance monitoring.
- Improved upload recovery and retry mechanisms.
- More adaptive streaming optimizations.
- Automated infrastructure provisioning.
- Expanded video analytics and processing metrics.

## What I Learned

Working on LiveScale has helped me explore:

- Backend architecture for media-intensive applications.
- Multipart uploads and presigned URLs.
- FFmpeg-based video processing.
- HLS streaming fundamentals.
- Redis and asynchronous job queues.
- AWS storage and content delivery.
- Linux server deployment and process management.
- API performance testing and optimization.

---

## Author

**Aditya Yadav**

Backend-focused software developer interested in scalable systems, distributed infrastructure, and cloud engineering.

\<p align="center">   \<a href="[https://github.com/adityayadav176](https://github.com/adityayadav176)">     \<img src="[https://img.shields.io/badge/GitHub-Aditya%20Yadav-181717?style=for-the-badge&logo=github](https://img.shields.io/badge/GitHub-Aditya%20Yadav-181717?style=for-the-badge\&logo=github)" alt="GitHub" />   \</a>   \<a href="[https://www.linkedin.com/in/aditya-yadav-431675370/](https://www.linkedin.com/in/aditya-yadav-431675370/)">     \<img src="[https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge\&logo=linkedin)" alt="LinkedIn" />   \</a> \</p>

\<p align="center">   \<i>Building the infrastructure behind video experiences.\</i> \</p>
