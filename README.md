**Tera API**

This repository contains a small Spring Boot REST controller that exposes endpoints to generate and return file descriptors derived from a provided URL.

**Overview**
- **Base URL:** `/api`
- **Content-Type:** `application/json` (unless noted otherwise)

**Files of interest**
- `WebContoller.java`: REST controller that implements the endpoints described below.

**Endpoints**
Entrypoint is : `https://tera.pyann.me/`


- **`GET /api/tera` :** Returns a JSON list of generated files.
	- **Query parameter:** `url` (string, required) — the URL to process.
	- **Success:** `200 OK` with body `List<ResponseFiles>` where each item describes a generated file (fields depend on `ResponseFiles` DTO).
	- **Errors:** `400 Bad Request` if `url` is blank; `5xx` for server errors.
	- **Example (curl):**
		`curl -s -G "https://tera.pyann.me/api/tera" --data-urlencode "url=https://example.com/article" -H "Accept: application/json"`
	- **Example (PowerShell):**
		`Invoke-RestMethod -Method Get -Uri "https://tera.pyann.me/api/tera?url=https://example.com/article"`

- **`GET /api/terabox` :** Returns a plain-text representation (string) of the generated files.
	- **Query parameter:** `url` (string, required).
	- **Success:** `200 OK` with a newline-separated string built from the `ResponseFiles#toString()` representation.
	- **Example (curl):**
		`curl -G "http://localhost:8080/api/terabox" --data-urlencode "url=https://example.com/article"`
	- **Example (PowerShell):**
		`Invoke-WebRequest -Uri "http://localhost:8080/api/terabox?url=https://example.com/article" -UseBasicParsing` 

- **`GET /docs` and `GET /` :** Returns human-readable documentation (the same documentation string returned by the controller).

**Sample JSON response**
Note: `ResponseFiles` is a DTO defined in the project. A typical response might look like:

```
[
	{
		"title": "example-article-1.txt",
		"url": "https://your-domain.com/files/example-article-1.txt"
	},
	{
		"title": "example-article-2.txt",
		"url": "https://your-domain.com/files/example-article-2.txt"
	}
]
```

**Notes & expectations**
- The controller returns `400 Bad Request` when the `url` query parameter is blank.
- The precise fields returned depend on the `ResponseFiles` DTO in the codebase.
- The `GET /api/terabox` endpoint is useful for quick human-readable output; `GET /api/tera` is suitable for programmatic consumption.
