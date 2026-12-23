# RG Streaming System Design Assignment

## RG Streaming Architecture Diagram

![RG Streaming Architecture Diagram](Images/rg-steaming-architecture-diagram.jpg)

## Accessing RG Streaming

When a user uploads a video onto RG Streaming, usually this would be at the highest resolution they can upload, for example, video resolution at 4K and MP4 format.

These videos need to be stored. I chose object storage due to its scalability and durability, this ensures that even if the data centre experiences an issue, the video uploaded remains the highest quality.

Object storage is also cost-effective as you only pay for the storage you use.

## Metadata

The next consideration is metadata, information such as video title, video description, video tags etc. You cannot store free-form data in object storage, so I needed to find a way to store this information.

I chose a NoSQL database to store the metadata, this is because many users could be uploading to RG Streaming at the same time, so I needed a database that scales horizontally.

## Video Processing

Once the users upload the video, RG Streaming will start processing the video. This process involves analysing whether the uploaded video is safe and converting the video into different resolutions (360p, 720p, 1080p). This ensures users get the best quality of video when watching on different devices.

## Video Analysis

This uses machine learning to do automated content analysis, this makes sure the video uploaded is not inappropriate. If it detects inappropriate content, the metadata is updated to prevent the uploaded video being shown to the public. This helps to ensure a safe viewing environment on RG Streaming.

## Optimised Storage

After the video has been processed and the content has been analysed, the video is then stored in another object storage, organised into different resolutions for streaming.

## Video Delivery

The final challenge was finding a way to serve the content of RG Streaming globally, with low latency. To achieve this, I implemented a CDN (Content Delivery Network).

A CDN caches the video content at edge locations nearest to the viewer, so when a user watches a video, the CDN ensures the video is delivered from the closest point. This lowers the load time and provides a seamless viewing experience.