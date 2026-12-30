# Cloud Result: v52-28

- status: **failed**
- finished: 2026-12-30T03:35:37+00:00
- duration: 0.05s
- files: 1

## Files
- `job.py` (10942 bytes)

## Log tail

```

[stderr]
Traceback (most recent call last):
  File "/home/runner/work/cloud-open-14/cloud-open-14/results/v52-28/job.py", line 199, in <module>
    SPEC = {"domain": "web_archive_cdx", "category": "text", "base": "https://web.archive.org/cdx/search/cdx?url={q}&output=json&limit=200&filter=statuscode:200&collapse=urlkey", "kind": "json_cdx", "path": "", "regex": "", "fields": {}, "queries": ["wikipedia.org/*", "nasa.gov/*", "arxiv.org/*", "github.com/*"], "pages": 1, "cloud": true, "bot": false, "prefix": "", "opts": {}, "note": ""}
                                                                                                                                                                                                                                                                                                                                                ^^^^
NameError: name 'true' is not defined. Did you mean: 'True'?

```