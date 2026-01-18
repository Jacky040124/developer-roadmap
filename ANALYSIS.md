# Issue Analysis: docs: add API configuration guidance for local development

Fixes #9512

Adds documentation to clarify that the frontend requires a backend API
and that the default .env.example configuration points to production
which has CORS restrictions preventing localhost access.

Developers need to either run a local backend or configure the API URL
appropriately to avoid CORS errors during local development.

## Summary

Local development environment attempts to fetch data from production API (api.roadmap.sh) which has CORS restrictions preventing localhost:3000 from accessing it. The frontend is hardcoded to use PUBLIC_API_URL which defaults to the production API, causing CORS errors and connection timeouts during local development.

## Root Cause Analysis

The issue occurs because:

1. The .env.example file sets PUBLIC_API_URL=https://api.roadmap.sh (production API)
2. When developers run 'pnpm dev' locally, the Astro application runs on localhost:3000
3. The frontend code (TopicDetail.tsx, EditorRoadmap.tsx, and other components) makes fetch requests to api.roadmap.sh using import.meta.env.PUBLIC_API_URL
4. The production API server (api.roadmap.sh) has CORS policies that don't include localhost:3000 in the allowed origins
5. Browser blocks these cross-origin requests with 'No Access-Control-Allow-Origin header' errors
6. Additionally, there are connection timeout errors suggesting network issues or the API rejecting the connections entirely

The project appears to be a frontend-only repository that depends on a separate backend API service. There is no local API server setup in this repository, and developers are expected to either:
- Run a separate backend API locally (not documented)
- Use the production API (which has CORS restrictions)
- Have a properly configured .env file with a local API URL

## Affected Files

- `.env.example`
- `src/lib/http.ts`
- `src/lib/query-http.ts`
- `src/components/TopicDetail/TopicDetail.tsx`
- `src/components/EditorRoadmap/EditorRoadmap.tsx`
- `src/pages/index.astro`
- `src/pages/[roadmapId]/index.astro`
- `src/queries/official-roadmap.ts`
- `readme.md`
- `contributing.md`

## Key Code Insights

### `.env.example`
**Lines:** 1

The environment configuration defaults to the production API URL. When developers follow the setup instructions and don't create a custom .env file, the application will attempt to connect to the production API which has CORS restrictions.

```
PUBLIC_API_URL=https://api.roadmap.sh
```

### `src/lib/query-http.ts`
**Lines:** 42-46

The httpCall function constructs API URLs using PUBLIC_API_URL environment variable. All API requests go through this function, making cross-origin requests to api.roadmap.sh from localhost:3000, which triggers CORS errors.

```
const fullUrl = url.startsWith('http')
    ? url
    : `${import.meta.env.PUBLIC_API_URL}${url}`;
...
const response = await fetch(fullUrl, {
  credentials: 'include',
```

### `src/components/TopicDetail/TopicDetail.tsx`
**Lines:** 83

This component fetches paid resources from the API. When running locally, this makes a cross-origin request that fails due to CORS policy. The error message in the issue shows this exact endpoint being blocked.

```
`${import.meta.env.PUBLIC_API_URL}/v1-list-roadmap-paid-resources/${roadmapId}`
```

### `src/components/EditorRoadmap/EditorRoadmap.tsx`
**Lines:** 46

This component loads roadmap data from the API. The console errors in the issue show this endpoint failing with CORS errors and connection timeouts.

```
`${import.meta.env.PUBLIC_API_URL}/v1-official-roadmap/${switchRoadmapId || resourceId}`
```

### `readme.md`
**Lines:** Development section

The development setup instructions don't mention creating a .env file or setting up a local API server. Developers following these instructions will encounter CORS errors because the application defaults to using the production API.

```
git clone git@github.com:kamranahmedse/developer-roadmap.git --depth 1
cd developer-roadmap
pnpm add @roadmapsh/editor@npm:@roadmapsh/dummy-editor -w
pnpm install
pnpm dev
```


## Suggested Fix

The issue can be resolved through multiple approaches:

1. **Documentation Update (Immediate)**: Update readme.md and contributing.md to explicitly instruct developers to:
   - Copy .env.example to .env
   - Either set up a local backend API or configure PUBLIC_API_URL appropriately
   - Document that some features requiring API access may not work without proper backend setup

2. **Environment Configuration (Short-term)**: 
   - Add a check in the development environment to warn developers if PUBLIC_API_URL points to production
   - Provide a mock/stub API server for local development
   - Add fallback behavior when API requests fail

3. **CORS Configuration (If backend access available)**:
   - If developers have access to the backend API repository, add localhost:3000 to the allowed CORS origins in development mode
   - Document how to run the backend API locally

4. **Development Mode Detection**:
   - Add logic to detect when running in development mode and either use mock data or provide clear error messages about API configuration

---

## References

- Issue: #N/A
- Generated by OpenQuest Agent
