---
id: ADR-001
title: Use Playwright for fallback scraping of HOSE/HNX websites
type: adr
status: accepted
date: 2026-04-27
deciders: [tech-lead, "@huy"]
service: crawler
tags: [scraping, fallback]
---

# ADR-001 (crawler): Playwright for fallback scraping

## Context

VNDirect API là primary source, nhưng đã có 2 incident trong 6 tháng qua API down > 1 giờ. Ta cần fallback crawl trực tiếp từ website HOSE và HNX. Các website này:

- Render bằng JavaScript (dynamic).
- Có anti-bot thỉnh thoảng (captcha sau nhiều request).
- Layout thay đổi vài lần / năm.

## Decision

Dùng **Playwright** (headless Chromium) cho fallback scraping, không dùng HTTP scraping thuần (cheerio/axios).

- Chỉ chạy khi VNDirect fail 3 lần liên tiếp (circuit breaker state).
- Rate limit 1 request / 2s để tránh bị block.
- Screenshot + HTML dump vào S3 khi fail (để debug khi layout đổi).

## Alternatives considered

### Axios + Cheerio

- Pros: nhẹ, nhanh.
- Cons: site là SPA, không render HTML server-side → không có data trong raw HTML.

### Puppeteer

- Pros: tương đương Playwright.
- Cons: Playwright có API đa browser, fixture tốt hơn, team đã dùng cho test e2e.

### Thuê dịch vụ proxy scraping (Bright Data, ScrapingBee)

- Pros: không phải maintain.
- Cons: cost ($ per request), latency, compliance concern.

## Consequences

### Positive

- Đủ robust với JS-rendered site.
- Ecosystem screenshot debug tốt.

### Negative

- Image Docker lớn hơn (~300MB thêm cho Chromium).
- Chạy lâu hơn HTTP scraping (~5× slower).
- Tốn RAM khi chạy parallel.

## Mitigation

- Fallback chỉ dùng khi primary fail → ít dùng thường xuyên.
- Giới hạn concurrency 2 browser instance.
- Preload Chromium trong Docker image build step.