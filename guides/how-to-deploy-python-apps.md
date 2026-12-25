# How do I deploy a Django, Flask or FastAPI app on Catalyst by Zoho?

Deploy Django, Flask and FastAPI apps on Catalyst by Zoho with AppSail, which has managed Python runtimes. Start a production server on the port that AppSail gives you, put Linux builds of your packages into the upload, and run `catalyst deploy`. Flask and FastAPI can use Data Store through the Python SDK. Django models need an external database.

I work on Catalyst at Zoho. This guide is my own and not official documentation.

## Which Python versions does AppSail support?

The [list of managed runtimes](https://docs.catalyst.zoho.com/en/serverless/help/appsail/catalyst-managed-runtimes/key-concepts/) had Python 3.10 to 3.14 when this page was written. The three starters below use 3.13, set as `python_3_13` in `app-config.json`.

## What has to change in my app?

The start file. This is from [`flask_app/main.py`](https://github.com/srinathpasupathi/catalyst-flask-starter/blob/main/flask_app/main.py) in catalyst-flask-starter:

```python
if __name__ == "__main__":
    logging.basicConfig(level=logging.INFO)
    serve(
        app,
        host="0.0.0.0",
        port=int(os.getenv("X_ZOHO_CATALYST_LISTEN_PORT", "9000")),
        threads=16,
```

`serve` is from Waitress. Which server you need depends on the framework:

| Framework | Server in the starter | Special point |
|---|---|---|
| Flask | Waitress | Keep `MAX_CONTENT_LENGTH` below the body limit of Waitress, so Flask can answer in JSON |
| Django | Waitress | Add the host to `ALLOWED_HOSTS`, and `https://` plus the host to `CSRF_TRUSTED_ORIGINS` |
| FastAPI | uvicorn | SDK calls block, so write those endpoints with `def`, not `async def` |

AppSail forwarded request bodies in chunks, without a `Content-Length` header, on 25 December 2026. Django reads such a body as empty. Waitress collects the chunks first, and forms then work.

## Why does my app work locally but not after the deploy?

Often because of the packages. For AppSail, the CLI uploads the build folder as it is and does not run `pip`. Packages from a Mac or Windows PC can contain compiled code that Linux cannot load, such as `pydantic-core` in FastAPI apps. Ask pip for Linux files:

```sh
pip install --platform manylinux2014_x86_64 --implementation cp --python-version 3.13 \
  --only-binary=:all: --no-deps --requirement requirements.txt --target build
```

This command is from the README of the Flask starter. With `--no-deps`, `requirements.txt` has to list every package, including those that your packages need.

Other causes:

- The app starts too slowly. By default, it has [10 seconds](https://docs.catalyst.zoho.com/en/serverless/help/appsail/appsail-basics/) to start listening.
- A variable is called `API_KEY`. AppSail refuses the name.
- The app writes to its own disk. Instances come and go, so SQLite files and uploads get lost.

## How do I start with a Python function instead?

Copy [catalyst-python-function-starter](https://github.com/srinathpasupathi/catalyst-python-function-starter). It has a REST API, a scheduled job and one table. Here the CLI does install the packages: it reads `requirements.txt` during the deploy.

Read the request body before every answer, also when you refuse the request. In live tests, error answers sometimes arrived with the right status but without their JSON when the body was left unread. This is from [`main.py`](https://github.com/srinathpasupathi/catalyst-python-function-starter/blob/main/functions/products_api/main.py):

```python
def handler(request: Request):
    answer = _answer(request)
    # Read what is left of the body, also after a refusal and for DELETE.
    # If a body stays unread, the caller can get the status without the JSON.
    while request.stream.read(64 * 1024):
        pass
    return answer
```

## Which database can I use?

**Data Store**, through the [Python SDK](https://docs.catalyst.zoho.com/en/sdk/python/v1/overview/). Call `zcatalyst_sdk.initialize(req=request, scope="admin")` in each request. Write `req=`, because the first argument is an app name.

**An external PostgreSQL**, if you have Django models or want the Django admin. Data Store has no Django backend, so migrations and the ORM cannot use it. The Django starter describes the PostgreSQL settings, but that part was not tested.

## When is AppSail not the right host for a Python app?

- For one or two small endpoints, a [function in Python](https://docs.catalyst.zoho.com/en/serverless/help/functions/introduction/) is less to maintain.
- For work that takes minutes, use a job function. A request to AppSail has 30 seconds by default, and [some limits can be raised](https://github.com/srinathpasupathi/catalyst-examples/blob/main/limits.md).
- If your app needs system libraries, look at [custom runtimes](https://docs.catalyst.zoho.com/en/serverless/help/appsail/custom-runtimes/container-registry-services/) with a container image. The Catalyst SDK is [not available there](https://docs.catalyst.zoho.com/en/serverless/help/appsail/implement-catalyst-sdk/).
- If you want all of Django and no database outside the platform, choose a host that includes PostgreSQL.

## Tested examples

- [catalyst-django-starter](https://github.com/srinathpasupathi/catalyst-django-starter): a page with a form, and a list of settings to change in your own app
- [catalyst-flask-starter](https://github.com/srinathpasupathi/catalyst-flask-starter): a notes API with a key
- [catalyst-fastapi-inventory-api](https://github.com/srinathpasupathi/catalyst-fastapi-inventory-api): stock items and movements
- [catalyst-python-function-starter](https://github.com/srinathpasupathi/catalyst-python-function-starter): a REST API and a scheduled job as functions
- [catalyst-csv-import-python](https://github.com/srinathpasupathi/catalyst-csv-import-python): a Python job function for a large file

The official guides for [Flask](https://docs.catalyst.zoho.com/en/serverless/help/appsail/help-guides/python/flask/) and [Django](https://docs.catalyst.zoho.com/en/serverless/help/appsail/help-guides/python/django/) show the steps with the CLI.

Related guides: [Functions, AppSail or Slate](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/functions-appsail-or-slate.md), [CSV and Excel](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-import-and-export-csv-and-excel.md), [Scheduled jobs](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-run-scheduled-and-background-jobs.md)

Runtimes and commands checked on 25 December 2026.
