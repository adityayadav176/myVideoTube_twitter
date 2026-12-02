
# LiveScale

<p align="center">
  <img src="https://img.shields.io/badge/LiveScale-Video%20Streaming-0DCAF0?style=for-the-badge&logo=youtube&logoColor=white" alt="LiveScale" />
  <img src="https://img.shields.io/badge/Node.js-Backend-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/AWS-Cloud%20Infrastructure-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS" />
  <img src="https://img.shields.io/badge/FFmpeg-Video%20Processing-007808?style=for-the-badge&logo=ffmpeg&logoColor=white" alt="FFmpeg" />
</p>

<p align="center">
  <b>A Video-on-Demand platform focused on large video uploads, asynchronous processing, and adaptive streaming.</b>
</p>

<p align="center">
  Exploring the engineering behind modern video platforms — from multipart uploads and FFmpeg transcoding to HLS delivery and cloud infrastructure.
</p>

<p align="center">
  <a href="https://github.com/adityayadav176">
    <img src="https://img.shields.io/badge/GitHub-Aditya%20Yadav-181717?style=flat&logo=github" alt="GitHub" />
  </a>
  <img src="https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?style=flat&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Video-HLS-blue?style=flat" alt="HLS" />
  <img src="https://img.shields.io/badge/Cloud-AWS-orange?style=flat&logo=amazonaws" alt="AWS" />
</p>

---

## Table of Contents

- [Overview](#overview)
- [Visual Preview](#visual-preview)
- [System Architecture](#system-architecture)
- [Core Features](#core-features)
- [Video Upload Architecture](#video-upload-architecture)
- [Video Processing Workflow](#video-processing-workflow)
- [Adaptive Streaming](#adaptive-streaming)
- [Video Preview Generation](#video-preview-generation)
- [Technology Stack](#technology-stack)
- [Infrastructure and Deployment](#infrastructure-and-deployment)
- [Project Structure](#project-structure)
- [Engineering Highlights](#engineering-highlights)
- [Future Improvements](#future-improvements)
- [Learning Outcomes](#learning-outcomes)
- [Author](#author)

---

## Overview

**LiveScale** is a backend-focused Video-on-Demand (VOD) platform designed around the complete video upload, processing, storage, and delivery pipeline.

The platform uses multipart uploads to transfer large video files, FFmpeg to process and transcode videos into multiple resolutions, and HTTP Live Streaming (HLS) to prepare content for adaptive playback.

It combines asynchronous background jobs, cloud object storage, caching, and CDN delivery to explore the backend infrastructure behind modern video streaming platforms.

The primary focus of LiveScale is to understand and implement the engineering challenges involved in building media-intensive backend systems.

## Visual Preview

<p align="center">
  <img src="https://images.unsplash.com/photo-1536240478700-b869070f9279?auto=format&fit=crop&w=1200&q=85" width="100%" alt="Video production and streaming" />
</p>

<p align="center">
  <i>Illustrative image representing the video streaming and processing domain.</i>
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=nodejs,express,mongodb,redis,docker,aws,nginx,linux&theme=dark" alt="LiveScale technology stack" />
</p>

---

## System Architecture

The following diagram illustrates the main components involved in the LiveScale video processing pipeline.

```mermaid
flowchart TB
    CLIENT["Client Application"]

    subgraph BACKEND["Backend Infrastructure"]
        API["Node.js / Express API"]
        AUTH["Authentication"]
        DB[("MongoDB")]
        REDIS[("Redis Cache")]
        QUEUE["BullMQ Job Queue"]
    end

    subgraph STORAGE["Video Storage"]
        S3UPLOAD["S3 Multipart Upload"]
        S3PROCESSED[("AWS S3 Processed Videos")]
    end

    subgraph PROCESSING["Background Processing"]
        WORKER["Background Worker"]
        FFMPEG["FFmpeg"]
        HLS["HLS Transcoding"]
        PREVIEW["Sprite and VTT Generation"]
    end

    subgraph DELIVERY["Content Delivery"]
        CDN["AWS CloudFront"]
        PLAYER["Video Playback"]
    end

    CLIENT --> API
    API --> AUTH
    API --> DB
    API --> REDIS
    API --> S3UPLOAD

    API --> QUEUE
    QUEUE --> WORKER
    WORKER --> FFMPEG

    FFMPEG --> HLS
    FFMPEG --> PREVIEW

    HLS --> S3PROCESSED
    PREVIEW --> S3PROCESSED

    S3PROCESSED --> CDN
    CDN --> PLAYER
    PLAYER --> CLIENT
```

### Architecture Components

| Component | Responsibility |
|---|---|
| Node.js | Backend runtime |
| Express.js | API and request handling |
| MongoDB | Persistent application data |
| Redis | Caching and job infrastructure |
| BullMQ | Background job scheduling |
| FFmpeg | Video processing and transcoding |
| AWS S3 | Video and media asset storage |
| AWS CloudFront | Content delivery |
| AWS EC2 | Application hosting |
| Nginx | Reverse proxy |
| PM2 | Node.js process management |

---

## Core Features

### 1. Multipart Video Uploads

LiveScale supports multipart uploads for handling large video files.

- Multipart upload workflow.
- Presigned AWS S3 URLs.
- Direct upload of video parts to object storage.
- Upload completion workflow.
- Reduced need to transfer large video payloads through the API server.

### 2. Video Transcoding with FFmpeg

FFmpeg is used to process uploaded videos and prepare them for streaming.

Supported output resolutions:

- 144p
- 240p
- 360p
- 480p
- 720p

The transcoding pipeline prepares multiple quality variants for adaptive playback.

### 3. Asynchronous Background Processing

Video transcoding is resource-intensive, so LiveScale uses background job processing.

- Redis-backed job infrastructure.
- BullMQ job queues.
- Background video processing.
- Separation of API requests and processing workloads.

### 4. HLS Adaptive Streaming

LiveScale generates HTTP Live Streaming assets.

- Master playlist generation.
- Resolution-specific playlists.
- Segmented video output.
- Multiple quality variants.

### 5. Video Preview Generation

The platform generates additional assets to support video preview experiences.

- Preview sprite generation.
- WebVTT (`.vtt`) thumbnail references.
- Timeline thumbnail support.

### 6. Data and Performance

- MongoDB for persistent application data.
- Redis integration for caching.
- Cursor-based pagination.
- Cache-version-based pagination consistency.

### 7. Cloud Infrastructure

- AWS S3 for media storage.
- AWS CloudFront for content delivery.
- EC2-based backend deployment.
- Nginx reverse proxy.
- PM2 process management.

---

## Video Upload Architecture

The multipart upload process separates large file transfer from the backend's application logic.

```mermaid
sequenceDiagram
    participant Client
    participant API as Express API
    participant S3 as AWS S3

    Client->>API: Initiate video upload
    API->>S3: Create multipart upload
    S3-->>API: Upload ID
    API-->>Client: Upload ID and presigned URLs

    loop Video Parts
        Client->>S3: Upload video part
        S3-->>Client: Part ETag
    end

    Client->>API: Complete upload with part details
    API->>S3: Complete multipart upload
    S3-->>API: Upload completed
    API-->>Client: Upload confirmation
```

### Why Multipart Uploads?

Multipart uploads make it possible to divide a large video into smaller parts and upload those parts independently.

This approach helps with:

- Handling large files.
- Uploading parts independently.
- Reducing the need to send the entire file through the application server.
- Building more flexible upload workflows.

---

## Video Processing Workflow

After the upload is completed, the video processing pipeline prepares the uploaded media for playback.

```mermaid
flowchart TD
    A["Video Upload"] --> B["Multipart Upload Completion"]
    B --> C["Create Processing Job"]
    C --> D["BullMQ Queue"]

    D --> E["Background Worker"]
    E --> F["FFmpeg Processing"]

    F --> G["Generate 144p"]
    F --> H["Generate 240p"]
    F --> I["Generate 360p"]
    F --> J["Generate 480p"]
    F --> K["Generate 720p"]

    F --> L["Generate Preview Sprite"]
    F --> M["Generate VTT File"]

    G --> N["Store Processed Assets"]
    H --> N
    I --> N
    J --> N
    K --> N
    L --> N
    M --> N

    N --> O["AWS S3"]
    O --> P["CloudFront CDN"]
    P --> Q["Video Playback"]
```

### Processing Steps

1. **Upload Initiation** — The client starts a multipart upload.
2. **Direct Upload** — Video parts are uploaded to AWS S3 using presigned URLs.
3. **Upload Completion** — The multipart upload is completed.
4. **Job Scheduling** — A background processing job is added to BullMQ.
5. **Video Processing** — FFmpeg processes the uploaded video.
6. **HLS Generation** — Multiple resolution variants are generated.
7. **Preview Generation** — Preview sprites and VTT files are generated.
8. **Cloud Storage** — Processed media assets are stored in AWS S3.
9. **Content Delivery** — CloudFront delivers media assets for playback.

---

## Adaptive Streaming

LiveScale uses HLS (HTTP Live Streaming) to prepare videos for adaptive playback.

Instead of delivering one large video file, HLS organizes media into playlists and smaller segments.

### Example HLS Output Structure

```text
video/
│
├── master.m3u8
│
├── 144p/
│   ├── playlist.m3u8
│   └── segments/
│       ├── segment_001.ts
│       ├── segment_002.ts
│       └── segment_003.ts
│
├── 240p/
│   ├── playlist.m3u8
│   └── segments/
│
├── 360p/
│   ├── playlist.m3u8
│   └── segments/
│
├── 480p/
│   ├── playlist.m3u8
│   └── segments/
│
├── 720p/
│   ├── playlist.m3u8
│   └── segments/
│
├── preview.jpg
└── preview.vtt
```

This is an illustrative example of an HLS output structure.

### HLS Playback Flow

```mermaid
flowchart LR
    A["Video Player"] --> B["Master Playlist"]
    B --> C["Select Quality Variant"]

    C --> D["144p"]
    C --> E["240p"]
    C --> F["360p"]
    C --> G["480p"]
    C --> H["720p"]

    D --> I["Video Segments"]
    E --> I
    F --> I
    G --> I
    H --> I

    I --> J["Playback"]
```

The master playlist provides references to the available quality variants. A compatible player can select an appropriate variant based on playback conditions.

---

## Video Preview Generation

LiveScale also generates preview assets for timeline-based video navigation.

### Preview Sprite

A sprite image can contain multiple video thumbnails arranged in a grid.

<p align="center">
  <img src="https://images.unsplash.com/photo-1485846234645-a62644f84728?auto=format&fit=crop&w=1000&q=85" width="85%" alt="Illustrative film and video thumbnail preview" />
</p>

### WebVTT Preview References

A WebVTT file can associate playback time ranges with thumbnail coordinates.

Example format:

```vtt
WEBVTT

00:00:00.000 --> 00:00:05.000
preview.jpg#xywh=0,0,160,90

00:00:05.000 --> 00:00:10.000
preview.jpg#xywh=160,0,160,90

00:00:10.000 --> 00:00:15.000
preview.jpg#xywh=320,0,160,90
```

This is an illustrative WebVTT example. Actual thumbnail dimensions and timestamps depend on the generated preview assets.

---

## Technology Stack

| Category | Technologies |
|---|---|
| Runtime | Node.js |
| Backend Framework | Express.js |
| Language | JavaScript |
| Database | MongoDB |
| Caching | Redis |
| Background Jobs | BullMQ |
| Video Processing | FFmpeg |
| Streaming Protocol | HLS |
| Object Storage | AWS S3 |
| Content Delivery | AWS CloudFront |
| Compute | AWS EC2 |
| Reverse Proxy | Nginx |
| Process Management | PM2 |
| Containers | Docker |

<p align="center">
  <img src="https://skillicons.dev/icons?i=nodejs,express,mongodb,redis,docker,aws,nginx,linux&theme=dark" alt="Technologies used in LiveScale" />
</p>

---

## Infrastructure and Deployment

LiveScale uses cloud infrastructure to host the backend and deliver processed media assets.

### Infrastructure Overview

```mermaid
flowchart TB
    USER["Client Request"]

    USER --> CDN["CloudFront CDN"]
    USER --> NGINX["Nginx Reverse Proxy"]

    NGINX --> EC2["AWS EC2 Instance"]

    subgraph SERVER["Application Server"]
        PM2["PM2"]
        API["Node.js / Express"]
        WORKER["Background Worker"]
    end

    EC2 --> PM2
    PM2 --> API
    PM2 --> WORKER

    API --> DB[("MongoDB")]
    API --> REDIS[("Redis")]
    WORKER --> REDIS
    WORKER --> S3[("AWS S3")]

    S3 --> CDN
```

### Deployment Components

- **AWS EC2:** Hosts the backend application.
- **Nginx:** Acts as a reverse proxy.
- **PM2:** Manages Node.js application processes.
- **Redis:** Supports caching and background job infrastructure.
- **AWS S3:** Stores uploaded and processed media.
- **CloudFront:** Delivers media content through a CDN.

---

## Project Structure

The following is a conceptual overview of the system's main responsibilities, not a verified listing of the repository's exact folders.

```text
LiveScale/
│
├── src/
│   ├── controllers/
│   ├── routes/
│   ├── models/
│   ├── services/
│   ├── middleware/
│   ├── workers/
│   ├── queues/
│   ├── config/
│   └── utils/
│
├── uploads/
├── package.json
├── package-lock.json
└── README.md
```

---

## Engineering Highlights

LiveScale explores several practical backend engineering concepts:

- Large-file upload workflows using multipart uploads.
- Direct-to-cloud uploads using presigned URLs.
- Asynchronous job processing with Redis and BullMQ.
- Resource-intensive media processing with FFmpeg.
- HLS-based adaptive streaming.
- Video preview generation using sprites and WebVTT.
- Cloud object storage and CDN delivery.
- Cursor-based pagination and cache-version consistency.
- Deployment using EC2, Nginx, and PM2.

---

## Future Improvements

- Improved upload recovery and retry mechanisms.
- Advanced observability and performance monitoring.
- More adaptive streaming optimizations.
- Automated infrastructure provisioning.
- Expanded video analytics and processing metrics.
- Improved background job monitoring.
- More comprehensive integration and load testing.

---

## Learning Outcomes

Building LiveScale has helped me explore:

- Backend architecture for media-intensive applications.
- Multipart uploads and presigned URLs.
- FFmpeg-based video processing.
- HLS streaming fundamentals.
- Redis and asynchronous job queues.
- AWS storage and content delivery.
- Linux server deployment and process management.
- API performance testing and optimization.
- Cloud infrastructure and backend system design.

---

## Author

<p align="center">
  <b>Aditya Yadav</b>
</p>

<p align="center">
  Backend-focused software developer interested in scalable systems, distributed infrastructure, and cloud engineering.
</p>

<p align="center">
  <a href="https://github.com/adityayadav176">
    <img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github" alt="GitHub" />
  </a>
  <a href="https://www.linkedin.com/in/aditya-yadav-431675370/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin" alt="LinkedIn" />
  </a>
</p>

<p align="center">
  <i>Building the infrastructure behind video experiences.</i>
</p>
