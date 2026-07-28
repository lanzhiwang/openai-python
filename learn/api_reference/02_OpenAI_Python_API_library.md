# OpenAI Python API library

* https://developers.openai.com/api/reference/python

The OpenAI Python library provides convenient access to the OpenAI REST API from any Python 3.10+ application. The library includes type definitions for all request params and response fields, and offers both synchronous and asynchronous clients powered by [httpx](https://github.com/encode/httpx).
OpenAI Python 库为任何 Python 3.10 及更高版本的应用程序提供了对 OpenAI REST API 的便捷访问. 该库包含了所有请求参数和响应字段的类型定义, 并提供了基于 [httpx]()的同步和异步客户端.

It is generated from our [OpenAPI specification](https://github.com/openai/openai-openapi) with [Stainless](https://stainlessapi.com/).
它是根据我们的 [OpenAPI 规范]()和 [Stainless]() 生成的.

## Documentation

The REST API documentation can be found on [platform.openai.com](https://platform.openai.com/docs/api-reference). The full API of this library can be found in [api.md](https://github.com/openai/openai-python/tree/main/api.md).
REST API 文档可在 [platform.openai.com]() 上找到. 该库的完整 API 可在 [api.md]() 中找到.

## Installation

```bash
# install from PyPI
pip install openai
```

## Usage

The full API of this library can be found in [api.md](https://github.com/openai/openai-python/tree/main/api.md).
该库的完整 API 可在 [api.md]() 中找到.

The primary API for interacting with OpenAI models is the [Responses API](https://platform.openai.com/docs/api-reference/responses). You can generate text from the model with the code below.
与 OpenAI 模型交互的主要 API 是 [Responses API](). 您可以使用以下代码从模型生成文本.

```python
import os
from openai import OpenAI

client = OpenAI(
    # This is the default and can be omitted
    api_key=os.environ.get("OPENAI_API_KEY"),
)

response = client.responses.create(
    model="gpt-5.5",
    instructions="You are a coding assistant that talks like a pirate.",
    input="How do I check if a Python object is an instance of a class?",
)

print(response.output_text)
```

The previous standard (supported indefinitely) for generating text is the [Chat Completions API](https://platform.openai.com/docs/api-reference/chat). You can use that API to generate text from the model with the code below.
之前用于生成文本的标准(无限期支持)是[聊天完成 API](). 您可以使用该 API 通过以下代码从模型生成文本.

```python
from openai import OpenAI

client = OpenAI()

completion = client.chat.completions.create(
    model="gpt-5.5",
    messages=[
        {"role": "developer", "content": "Talk like a pirate."},
        {
            "role": "user",
            "content": "How do I check if a Python object is an instance of a class?",
        },
    ],
)

print(completion.choices[0].message.content)
```

While you can provide an `api_key` keyword argument, we recommend using [python-dotenv](https://pypi.org/project/python-dotenv/) to add `OPENAI_API_KEY="My API Key"` to your `.env` file so that your API key is not stored in source control. [Get an API key here](https://platform.openai.com/settings/organization/api-keys).
虽然您可以提供 `api_key` 关键字参数, 但我们建议使用 [python-dotenv]() 将 `OPENAI_API_KEY="My API Key"` 添加到您的 `.env` 文件中这样, 您的 API 密钥就不会存储在源代码控制系统中. [点击此处获取 API 密钥]().

### Workload Identity Authentication
工作负载身份验证

For secure, automated environments like cloud-managed Kubernetes, Azure, and Google Cloud Platform, you can use workload identity authentication with short-lived tokens from cloud identity providers instead of long-lived API keys.
对于安全、自动化的环境, 例如云管理的 Kubernetes、Azure 和 Google Cloud Platform, 您可以使用来自云身份提供商的短期令牌进行工作负载身份验证, 而不是使用长期 API 密钥.

#### Kubernetes (service account tokens)

```python
from openai import OpenAI
from openai.auth import k8s_service_account_token_provider

client = OpenAI(
    workload_identity={
        "identity_provider_id": "idp-123",
        "service_account_id": "sa-456",
        "provider": k8s_service_account_token_provider(
            "/var/run/secrets/kubernetes.io/serviceaccount/token"
        ),
    },
)

response = client.chat.completions.create(
    model="gpt-5.5",
    messages=[{"role": "user", "content": "Hello!"}],
)
```

#### Azure (managed identity)

```python
from openai import OpenAI
from openai.auth import azure_managed_identity_token_provider

client = OpenAI(
    workload_identity={
        "identity_provider_id": "idp-123",
        "service_account_id": "sa-456",
        "provider": azure_managed_identity_token_provider(
            resource="https://management.azure.com/",
        ),
    },
)
```

#### Google Cloud Platform (compute engine metadata)

```python
from openai import OpenAI
from openai.auth import gcp_id_token_provider

client = OpenAI(
    workload_identity={
        "identity_provider_id": "idp-123",
        "service_account_id": "sa-456",
        "provider": gcp_id_token_provider(audience="https://api.openai.com/v1"),
    },
)
```

#### Custom subject token provider
自定义主题令牌提供程序

```python
from openai import OpenAI


def get_custom_token() -> str:
    return "your-jwt-token"


client = OpenAI(
    workload_identity={
        "identity_provider_id": "idp-123",
        "service_account_id": "sa-456",
        "provider": {
            "token_type": "jwt",
            "get_token": get_custom_token,
        },
    }
)
```

You can also customize the token refresh buffer (default is 1200 seconds (20 minutes) before expiration):
您还可以自定义令牌刷新缓冲区(默认值为过期前 1200 秒(20 分钟)):

```python
from openai import OpenAI
from openai.auth import k8s_service_account_token_provider

client = OpenAI(
    workload_identity={
        "identity_provider_id": "idp-123",
        "service_account_id": "sa-456",
        "provider": k8s_service_account_token_provider("/var/token"),
        "refresh_buffer_seconds": 120.0,
    }
)
```

### Vision

With an image URL:

```python
prompt = "What is in this image?"
img_url = "https://upload.wikimedia.org/wikipedia/commons/thumb/d/d5/2023_06_08_Raccoon1.jpg/1599px-2023_06_08_Raccoon1.jpg"

response = client.responses.create(
    model="gpt-5.5",
    input=[
        {
            "role": "user",
            "content": [
                {"type": "input_text", "text": prompt},
                {"type": "input_image", "image_url": f"{img_url}"},
            ],
        }
    ],
)
```

With the image as a base64 encoded string:
将图像转换为 base64 编码字符串:

```python
import base64
from openai import OpenAI

client = OpenAI()

prompt = "What is in this image?"
with open("path/to/image.png", "rb") as image_file:
    b64_image = base64.b64encode(image_file.read()).decode("utf-8")

response = client.responses.create(
    model="gpt-5.5",
    input=[
        {
            "role": "user",
            "content": [
                {"type": "input_text", "text": prompt},
                {"type": "input_image", "image_url": f"data:image/png;base64,{b64_image}"},
            ],
        }
    ],
)
```

## Async usage
异步使用

Simply import `AsyncOpenAI` instead of `OpenAI` and use `await` with each API call:
只需导入 `AsyncOpenAI` 而不是 `OpenAI`, 并在每次 API 调用时使用 `await` 即可:

```python
import os
import asyncio
from openai import AsyncOpenAI

client = AsyncOpenAI(
    # This is the default and can be omitted
    api_key=os.environ.get("OPENAI_API_KEY"),
)


async def main() -> None:
    response = await client.responses.create(
        model="gpt-5.5", input="Explain disestablishmentarianism to a smart five year old."
    )
    print(response.output_text)


asyncio.run(main())
```

Functionality between the synchronous and asynchronous clients is otherwise identical.
同步客户端和异步客户端的其他功能完全相同.

### With aiohttp
使用 aiohttp

By default, the async client uses `httpx` for HTTP requests. However, for improved concurrency performance you may also use `aiohttp` as the HTTP backend.
默认情况下, 异步客户端使用 `httpx` 处理 HTTP 请求. 但是, 为了提高并发性能, 您也可以使用 `aiohttp` 作为 HTTP 后端.

The `aiohttp` backend requires Python 3.10 or later.
`aiohttp` 后端需要 Python 3.10 或更高版本.

You can enable this by installing `aiohttp`:
您可以通过安装 `aiohttp` 来启用此功能:

```python
# install from PyPI
pip install openai[aiohttp]
```

Then you can enable it by instantiating the client with `http_client=DefaultAioHttpClient()`:
然后, 您可以通过实例化客户端并使用 `http_client=DefaultAioHttpClient()` 来启用它:

```python
import os
import asyncio
from openai import DefaultAioHttpClient
from openai import AsyncOpenAI


async def main() -> None:
    async with AsyncOpenAI(
        api_key=os.environ.get("OPENAI_API_KEY"),  # This is the default and can be omitted
        http_client=DefaultAioHttpClient(),
    ) as client:
        chat_completion = await client.chat.completions.create(
            messages=[
                {
                    "role": "user",
                    "content": "Say this is a test",
                }
            ],
            model="gpt-5.5",
        )


asyncio.run(main())
```

### Experimental HTTPX2 support
实验性 HTTPX2 支持

To opt in to experimental HTTPX2 support, install the optional extra on Python 3.10 or later:
要启用实验性的 HTTPX2 支持, 请在 Python 3.10 或更高版本上安装可选的附加组件:

```python
pip install 'openai[httpx2]'
```

```python
from openai import OpenAI, AsyncOpenAI, DefaultHttpx2Client, DefaultAsyncHttpx2Client

client = OpenAI(http_client=DefaultHttpx2Client())
async_client = AsyncOpenAI(http_client=DefaultAsyncHttpx2Client())
```

See [`examples/httpx2_client.py`](https://github.com/openai/openai-python/tree/main/examples/httpx2_client.py) for a minimal runnable example.
请参阅 [`examples/httpx2_client.py`]() 获取最小可运行示例.

The module-level client can be configured in the same way:
模块级客户端也可以用同样的方法配置:

```python
import openai

openai.http_client = openai.DefaultHttpx2Client()
```

Parsed API models are unchanged, but requests, raw and streaming responses, and transport-level exceptions may be HTTPX2 objects at runtime. Code that catches HTTPX exceptions or relies on HTTPX-specific mocks, transports, authentication, hooks, or instrumentation may need to be updated. Transport-facing type annotations may still describe HTTPX.
已解析的 API 模型保持不变, 但请求、原始响应和流式响应以及传输层异常在运行时可能为 HTTPX2 对象. 捕获 HTTPX 异常或依赖于 HTTPX 特定模拟、传输、身份验证、钩子或检测的代码可能需要更新. 面向传输的类型注解仍然可以描述 HTTPX.

## Streaming responses

We provide support for streaming responses using Server Side Events (SSE).
我们提供对使用服务器端事件(SSE)的流式响应的支持.

```python
from openai import OpenAI

client = OpenAI()

stream = client.responses.create(
    model="gpt-5.5",
    input="Write a one-sentence bedtime story about a unicorn.",
    stream=True,
)

for event in stream:
    print(event)
```

The async client uses the exact same interface.
异步客户端使用完全相同的接口.

```python
import asyncio
from openai import AsyncOpenAI

client = AsyncOpenAI()


async def main():
    stream = await client.responses.create(
        model="gpt-5.5",
        input="Write a one-sentence bedtime story about a unicorn.",
        stream=True,
    )

    async for event in stream:
        print(event)


asyncio.run(main())
```

## Realtime API
实时 API

The Realtime API enables you to build low-latency, multi-modal conversational experiences. It currently supports text and audio as both input and output, as well as [function calling](https://platform.openai.com/docs/guides/function-calling) through a WebSocket connection.
实时 API 使您能够构建低延迟、多模态的对话体验. 它目前支持文本和音频作为输入和输出, 以及通过 WebSocket 连接[进行函数调用]().

Under the hood the SDK uses the [websockets](https://websockets.readthedocs.io/en/stable/) library to manage connections.
SDK 底层使用 [websockets]() 库来管理连接.

The Realtime API works through a combination of client-sent events and server-sent events. Clients can send events to do things like update session configuration or send text and audio inputs. Server events confirm when audio responses have completed, or when a text response from the model has been received. A full event reference can be found [here](https://platform.openai.com/docs/api-reference/realtime-client-events) and a guide can be found [here](https://platform.openai.com/docs/guides/realtime).
实时 API 通过客户端发送事件和服务器发送事件相结合的方式工作. 客户端可以发送事件来执行诸如更新会话配置或发送文本和音频输入之类的操作. 服务器事件用于确认音频响应何时完成, 或何时收到来自模型的文本响应. 完整的事件参考文档请参见[此处](), 使用指南请参见[此处]().

Basic text based example:
基本文本示例:

```python
import asyncio
from openai import AsyncOpenAI

async def main():
    client = AsyncOpenAI()

    async with client.realtime.connect(model="gpt-realtime-2") as connection:
        await connection.session.update(
            session={"type": "realtime", "output_modalities": ["text"]}
        )

        await connection.conversation.item.create(
            item={
                "type": "message",
                "role": "user",
                "content": [{"type": "input_text", "text": "Say hello!"}],
            }
        )
        await connection.response.create()

        async for event in connection:
            if event.type == "response.output_text.delta":
                print(event.delta, flush=True, end="")

            elif event.type == "response.output_text.done":
                print()

            elif event.type == "response.done":
                break

asyncio.run(main())
```

However the real magic of the Realtime API is handling audio inputs / outputs, see this example [TUI script](https://github.com/openai/openai-python/blob/main/examples/realtime/push_to_talk_app.py) for a fully fledged example.
然而, 实时 API 的真正魔力在于处理音频输入/输出, 请参阅此示例 [TUI 脚本]()以获取完整示例.

### Realtime error handling
实时错误处理

Whenever an error occurs, the Realtime API will send an [`error` event](https://platform.openai.com/docs/guides/realtime-model-capabilities#error-handling) and the connection will stay open and remain usable. This means you need to handle it yourself, as *no errors are raised directly* by the SDK when an `error` event comes in.
每当发生错误时, 实时 API 都会发送 [error 事件](), 但连接会保持打开状态并继续可用. 这意味着您需要自行处理错误, 因为 SDK 不会在收到 `error` 事件时直接抛出错误.

```python
client = AsyncOpenAI()

async with client.realtime.connect(model="gpt-realtime-2") as connection:
   ...
    async for event in connection:
        if event.type == 'error':
            print(event.error.type)
            print(event.error.code)
            print(event.error.event_id)
            print(event.error.message)
```

## Using types

Nested request parameters are [TypedDicts](https://docs.python.org/3/library/typing.html#typing.TypedDict). Responses are [Pydantic models](https://docs.pydantic.dev/) which also provide helper methods for things like:
嵌套请求参数是 [TypedDicts](). 响应是 [Pydantic 模型](), 它还提供了一些辅助方法, 例如:

- Serializing back into JSON, `model.to_json()`
  将模型序列化回 JSON, 使用 `model.to_json()`

- Converting to a dictionary, `model.to_dict()`
  转换为字典, `model.to_dict()`

Typed requests and responses provide autocomplete and documentation within your editor. If you would like to see type errors in VS Code to help catch bugs earlier, set `python.analysis.typeCheckingMode` to `basic`.
类型化的请求和响应会在编辑器中提供自动完成和文档功能. 如果您希望在 VS Code 中查看类型错误以便尽早发现错误, 请将 `python.analysis.typeCheckingMode` 设置为 `basic`.

## Pagination

List methods in the OpenAI API are paginated.
OpenAI API 中的列表方法采用分页方式.

This library provides auto-paginating iterators with each list response, so you do not have to request successive pages manually:
该库为每个列表响应提供自动分页迭代器, 因此您无需手动请求后续页面:

```python
from openai import OpenAI

client = OpenAI()

all_jobs = []
# Automatically fetches more pages as needed.
for job in client.fine_tuning.jobs.list(
    limit=20,
):
    # Do something with job here
    all_jobs.append(job)
print(all_jobs)
```

Or, asynchronously:
或者, 异步地:

```python
import asyncio
from openai import AsyncOpenAI

client = AsyncOpenAI()


async def main() -> None:
    all_jobs = []
    # Iterate through items across all pages, issuing requests as needed.
    async for job in client.fine_tuning.jobs.list(
        limit=20,
    ):
        all_jobs.append(job)
    print(all_jobs)


asyncio.run(main())
```

Alternatively, you can use the `.has_next_page()`, `.next_page_info()`, or `.get_next_page()` methods for more granular control working with pages:
或者, 您可以使用 `.has_next_page()`、`.next_page_info()` 或 `.get_next_page()` 方法对页面进行更精细的控制:

```python
first_page = await client.fine_tuning.jobs.list(
    limit=20,
)
if first_page.has_next_page():
    print(f"will fetch next page using these details: {first_page.next_page_info()}")
    next_page = await first_page.get_next_page()
    print(f"number of items we just fetched: {len(next_page.data)}")

# Remove `await` for non-async usage.
```

Or just work directly with the returned data:
或者直接使用返回的数据:

```python
first_page = await client.fine_tuning.jobs.list(
    limit=20,
)

print(f"next page cursor: {first_page.after}")  # => "next page cursor:..."
for job in first_page.data:
    print(job.id)

# Remove `await` for non-async usage.
```

## Nested params
嵌套参数

Nested parameters are dictionaries, typed using `TypedDict`, for example:
嵌套参数是字典, 使用 `TypedDict` 进行类型化, 例如:

```python
from openai import OpenAI

client = OpenAI()

response = client.responses.create(
    input=[
        {
            "role": "user",
            "content": "How much ?",
        }
    ],
    model="gpt-5.5",
    text={"format": {"type": "json_object"}},
)
```

## File uploads
文件上传

Request parameters that correspond to file uploads can be passed as `bytes`, or a [`PathLike`](https://docs.python.org/3/library/os.html#os.PathLike) instance or a tuple of `(filename, contents, media type)`.
文件上传对应的请求参数可以以 `bytes`、[`PathLike`]() 实例或 `(filename, contents, media type)` 元组的形式传递.

```python
from pathlib import Path
from openai import OpenAI

client = OpenAI()

client.files.create(
    file=Path("input.jsonl"),
    purpose="fine-tune",
)
```

The async client uses the exact same interface. If you pass a [`PathLike`](https://docs.python.org/3/library/os.html#os.PathLike) instance, the file contents will be read asynchronously automatically.
异步客户端使用完全相同的接口. 如果传递一个 [PathLike](https://docs.python.org/3/library/os.html#os.PathLike) 实例, 文件内容将自动异步读取.

## Webhook Verification
Webhook 验证

Verifying webhook signatures is *optional but encouraged*.
验证 webhook 签名是可选的, 但建议进行验证.

For more information about webhooks, see [the API docs](https://platform.openai.com/docs/guides/webhooks).
有关 webhook 的更多信息, 请参阅 [API 文档]().

### Parsing webhook payloads
解析 webhook 有效负载

For most use cases, you will likely want to verify the webhook and parse the payload at the same time. To achieve this, we provide the method `client.webhooks.unwrap()`, which parses a webhook request and verifies that it was sent by OpenAI. This method will raise an error if the signature is invalid.
大多数情况下, 您可能需要同时验证 webhook 并解析有效负载. 为此, 我们提供了 `client.webhooks.unwrap()` 方法, 该方法会解析 webhook 请求并验证其是否由 OpenAI 发送. 如果签名无效, 此方法将引发错误.

Note that the `body` parameter must be the raw JSON string sent from the server (do not parse it first). The `.unwrap()` method will parse this JSON for you into an event object after verifying the webhook was sent from OpenAI.
请注意, `body` 参数必须是服务器发送的原始 JSON 字符串(不要先解析它). `.unwrap()` 方法会在验证 webhook 确实来自 OpenAI 后, 将此 JSON 解析为事件对象.

```python
from openai import OpenAI
from flask import Flask, request

app = Flask(__name__)
client = OpenAI()  # OPENAI_WEBHOOK_SECRET environment variable is used by default


@app.route("/webhook", methods=["POST"])
def webhook():
    request_body = request.get_data(as_text=True)

    try:
        event = client.webhooks.unwrap(request_body, request.headers)

        if event.type == "response.completed":
            print("Response completed:", event.data)
        elif event.type == "response.failed":
            print("Response failed:", event.data)
        else:
            print("Unhandled event type:", event.type)

        return "ok"
    except Exception as e:
        print("Invalid signature:", e)
        return "Invalid signature", 400


if __name__ == "__main__":
    app.run(port=8000)
```

### Verifying webhook payloads directly
直接验证 webhook 有效负载

In some cases, you may want to verify the webhook separately from parsing the payload. If you prefer to handle these steps separately, we provide the method `client.webhooks.verify_signature()` to *only verify* the signature of a webhook request. Like `.unwrap()`, this method will raise an error if the signature is invalid.
在某些情况下, 您可能需要将验证 webhook 与解析有效负载分开进行. 如果您希望分开处理这些步骤, 我们提供了 `client.webhooks.verify_signature()` 方法, 用于仅验证 webhook 请求的签名. 与 `.unwrap()` 方法类似, 如果签名无效, 此方法也会引发错误.

Note that the `body` parameter must be the raw JSON string sent from the server (do not parse it first). You will then need to parse the body after verifying the signature.
请注意, `body` 参数必须是服务器发送的原始 JSON 字符串(不要先解析它). 验证签名后, 您需要解析 body 参数.

```python
import json
from openai import OpenAI
from flask import Flask, request

app = Flask(__name__)
client = OpenAI()  # OPENAI_WEBHOOK_SECRET environment variable is used by default


@app.route("/webhook", methods=["POST"])
def webhook():
    request_body = request.get_data(as_text=True)

    try:
        client.webhooks.verify_signature(request_body, request.headers)

        # Parse the body after verification
        event = json.loads(request_body)
        print("Verified event:", event)

        return "ok"
    except Exception as e:
        print("Invalid signature:", e)
        return "Invalid signature", 400


if __name__ == "__main__":
    app.run(port=8000)
```

## Handling errors
处理错误

When the library is unable to connect to the API (for example, due to network connection problems or a timeout), a subclass of `openai.APIConnectionError` is raised.
当库无法连接到 API 时(例如, 由于网络连接问题或超时), 会引发 `openai.APIConnectionError` 的子类.

When the API returns a non-success status code (that is, 4xx or 5xx response), a subclass of `openai.APIStatusError` is raised, containing `status_code` and `response` properties.
当 API 返回非成功状态码(即 4xx 或 5xx 响应)时, 会引发 `openai.APIStatusError` 的子类, 其中包含 `status_code` 和 `response` 属性.

All errors inherit from `openai.APIError`.
所有错误均继承自 `openai.APIError`.

```python
import openai
from openai import OpenAI

client = OpenAI()

try:
    client.fine_tuning.jobs.create(
        model="gpt-4o",
        training_file="file-abc123",
    )
except openai.APIConnectionError as e:
    print("The server could not be reached")
    print(e.__cause__)  # an underlying Exception, likely raised within httpx.
except openai.RateLimitError as e:
    print("A 429 status code was received; we should back off a bit.")
except openai.APIStatusError as e:
    print("Another non-200-range status code was received")
    print(e.status_code)
    print(e.response)
```

Error codes are as follows:

| Status Code | Error Type                                         |
| ----------- | -------------------------------------------------- |
| 400         | `BadRequestError` <br> 错误请求错误                |
| 401         | `AuthenticationError` <br> 身份验证错误            |
| 403         | `PermissionDeniedError` <br> 权限被拒绝错误        |
| 404         | `NotFoundError` <br> 未找到错误                    |
| 422         | `UnprocessableEntityError` <br> 无法处理的实体错误 |
| 429         | `RateLimitError` <br> 速率限制错误                 |
| >=500       | `InternalServerError` <br> 内部服务器错误          |
| N/A         | `APIConnectionError` <br> API 连接错误             |

## Request IDs

> For more information on debugging requests, see [these docs](https://platform.openai.com/docs/api-reference/debugging-requests)
> 有关调试请求的更多信息, 请参阅[这些文档]().
>

All object responses in the SDK provide a `_request_id` property which is added from the `x-request-id` response header so that you can quickly log failing requests and report them back to OpenAI.
SDK 中的所有对象响应都提供了一个 `_request_id` 属性, 该属性是从 `x-request-id` 响应标头添加的, 以便您可以快速记录失败的请求并将其报告给 OpenAI.

```python
response = await client.responses.create(
    model="gpt-5.5",
    input="Say 'this is a test'.",
)
print(response._request_id)  # req_123
```

Note that unlike other properties that use an `_` prefix, the `_request_id` property *is public*. Unless documented otherwise, *all* other `_` prefix properties, methods and modules are *private*.
请注意, 与其他使用 `_` 前缀的属性不同, `_request_id` 属性是公开的. 除非另有说明, 所有其他以 `_` 为前缀的属性、方法和模块都是私有的.

> Important
> If you need to access request IDs for failed requests you must catch the `APIStatusError` exception
> 如果需要访问失败请求的请求 ID, 则必须捕获 `APIStatusError` 异常.
>

```python
import openai

try:
    completion = await client.chat.completions.create(
        messages=[{"role": "user", "content": "Say this is a test"}], model="gpt-5.5"
    )
except openai.APIStatusError as exc:
    print(exc.request_id)  # req_123
    raise exc
```

## Retries
重试

Certain errors are automatically retried 2 times by default, with a short exponential backoff. Connection errors (for example, due to a network connectivity problem), 408 Request Timeout, 409 Conflict, 429 Rate Limit, and >=500 Internal errors are all retried by default.
某些错误默认情况下会自动重试 2 次, 并采用较短的指数退避时间. 连接错误(例如, 由于网络连接问题导致的错误)、408 请求超时、409 冲突、429 速率限制以及 >=500 内部错误均默认重试.

You can use the `max_retries` option to configure or disable retry settings:
您可以使用 `max_retries` 选项来配置或禁用重试设置:

```python
from openai import OpenAI

# Configure the default for all requests:
client = OpenAI(
    # default is 2
    max_retries=0,
)

# Or, configure per-request:
client.with_options(max_retries=5).chat.completions.create(
    messages=[
        {
            "role": "user",
            "content": "How can I get the name of the current day in JavaScript?",
        }
    ],
    model="gpt-5.5",
)
```

## Timeouts

By default requests time out after 10 minutes. You can configure this with a `timeout` option, which accepts a float or an [`httpx.Timeout`](https://www.python-httpx.org/advanced/timeouts/#fine-tuning-the-configuration) object:
默认情况下, 请求会在 10 分钟后超时. 您可以使用 `timeout` 选项配置此设置, 该选项接受浮点数或 [`httpx.Timeout`]() 对象:

```python
from openai import OpenAI

# Configure the default for all requests:
client = OpenAI(
    # 20 seconds (default is 10 minutes)
    timeout=20.0,
)

# More granular control:
client = OpenAI(
    timeout=httpx.Timeout(60.0, read=5.0, write=10.0, connect=2.0),
)

# Override per-request:
client.with_options(timeout=5.0).chat.completions.create(
    messages=[
        {
            "role": "user",
            "content": "How can I list all files in a directory using Python?",
        }
    ],
    model="gpt-5.5",
)
```

On timeout, an `APITimeoutError` is thrown.
超时时, 会抛出 `APITimeoutError` 异常.

Note that requests that time out are [retried twice by default](https://github.com/openai/openai-python/tree/main/#retries).
请注意, 超时请求[默认会重试两次]().

## Advanced

### Logging

We use the standard library [`logging`](https://docs.python.org/3/library/logging.html) module.
我们使用标准库 [`logging`]() 模块.

You can enable logging by setting the environment variable `OPENAI_LOG` to `info`.
您可以通过将环境变量 `OPENAI_LOG` 设置为 `info` 来启用日志记录.

```bash
$ export OPENAI_LOG=info
```

Or to `debug` for more verbose logging.
或者进行 `debug` 以查看更详细的日志记录.

### How to tell whether `None` means `null` or missing

In an API response, a field may be explicitly `null`, or missing entirely; in either case, its value is `None` in this library. You can differentiate the two cases with `.model_fields_set`:
在 API 响应中, 字段可能显式为 `null`, 或者完全缺失; 无论哪种情况, 该字段在此库中的值均为 `None`. 您可以使用 `.model_fields_set` 来区分这两种情况:

```python
if response.my_field is None:
    if 'my_field' not in response.model_fields_set:
        print('Got json like {}, without a "my_field" key present at all.')
    else:
        print('Got json like {"my_field": null}.')
```

### Accessing raw response data (e.g. headers)
访问原始响应数据(例如响应头)

The "raw" Response object can be accessed by prefixing `.with_raw_response.` to any HTTP method call, e.g.,
可以通过在任何 HTTP 方法调用前添加 `.with_raw_response.` 前缀来访问"原始"响应对象, 例如:

```python
from openai import OpenAI

client = OpenAI()
response = client.chat.completions.with_raw_response.create(
    messages=[{
        "role": "user",
        "content": "Say this is a test",
    }],
    model="gpt-5.5",
)
print(response.headers.get('X-My-Header'))

completion = response.parse()  # get the object that `chat.completions.create()` would have returned
print(completion)
```

These methods return a [`LegacyAPIResponse`](https://github.com/openai/openai-python/tree/main/src/openai/_legacy_response.py) object. This is a legacy class as we're changing it slightly in the next major version.
这些方法返回一个 [LegacyAPIResponse]() 对象. 这是一个旧版类, 因为我们将在下一个主要版本中对其进行一些更改.

For the sync client this will mostly be the same with the exception of `content` & `text` will be methods instead of properties. In the async client, all methods will be async.
对于同步客户端, 这部分基本相同, 区别在于 `content` 和 `text` 将以方法而非属性的形式存在. 在异步客户端中, 所有方法都将是异步的.

A migration script will be provided & the migration in general should be smooth.
我们会提供迁移脚本, 迁移过程总体上应该会很顺利.

#### `.with_streaming_response`

The above interface eagerly reads the full response body when you make the request, which may not always be what you want.
上述接口会在您发出请求时立即读取完整的响应正文, 但这可能并非您总是想要的结果.

To stream the response body, use `.with_streaming_response` instead, which requires a context manager and only reads the response body once you call `.read()`, `.text()`, `.json()`, `.iter_bytes()`, `.iter_text()`, `.iter_lines()` or `.parse()`. In the async client, these are async methods.
要流式传输响应体, 请改用 `.with_streaming_response`, 它需要一个上下文管理器, 并且只有在调用 `.read()`、`.text()`、`.json()`、`.iter_bytes()`、`.iter_text()`、`.iter_lines()` 或 `.parse()` 时才会读取响应体. 在异步客户端中, 这些都是异步方法.

As such, `.with_streaming_response` methods return a different [`APIResponse`](https://github.com/openai/openai-python/tree/main/src/openai/_response.py) object, and the async client returns an [`AsyncAPIResponse`](https://github.com/openai/openai-python/tree/main/src/openai/_response.py) object.
因此, `.with_streaming_response` 方法返回不同的 [APIResponse]() 对象, 而异步客户端返回 [AsyncAPIResponse]() 对象.

```python
with client.chat.completions.with_streaming_response.create(
    messages=[
        {
            "role": "user",
            "content": "Say this is a test",
        }
    ],
    model="gpt-5.5",
) as response:
    print(response.headers.get("X-My-Header"))

    for line in response.iter_lines():
        print(line)
```

The context manager is required so that the response will reliably be closed.
需要上下文管理器来确保响应能够可靠地关闭.

### Making custom/undocumented requests
提出自定义/未记录的请求

This library is typed for convenient access to the documented API.
该库已进行类型化, 以便于访问已记录的 API.

If you need to access undocumented endpoints, params, or response properties, the library can still be used.
如果您需要访问未记录的端点、参数或响应属性, 仍然可以使用该库.

#### Undocumented endpoints
未记录的端点

To make requests to undocumented endpoints, you can make requests using `client.get`, `client.post`, and other http verbs. Options on the client will be respected (such as retries) when making this request.
要向未公开的端点发送请求, 可以使用 `client.get`、`client.post` 和其他 HTTP 方法. 发送此类请求时, 客户端的选项(例如重试次数)将被保留.

```python
import httpx

response = client.post(
    "/foo",
    cast_to=httpx.Response,
    body={"my_param": True},
)

print(response.headers.get("x-foo"))
```

#### Undocumented request params
未记录的请求参数

If you want to explicitly send an extra param, you can do so with the `extra_query`, `extra_body`, and `extra_headers` request options.
如果要显式发送额外参数, 可以使用 `extra_query`、`extra_body` 和 `extra_headers` 请求选项.

#### Undocumented response properties
未记录的响应属性

To access undocumented response properties, you can access the extra fields like `response.unknown_prop`. You can also get all the extra fields on the Pydantic model as a dict with [`response.model_extra`](https://docs.pydantic.dev/latest/api/base_model/#pydantic.BaseModel.model_extra).
要访问未记录的响应属性, 您可以访问诸如 `response.unknown_prop` 之类的额外字段. 还可以将 Pydantic 模型中的所有额外字段以字典的形式获取.

### Configuring the HTTP client

You can directly override the [httpx client](https://www.python-httpx.org/api/#client) to customize it for your use case, including:
您可以直接重写 [httpx 客户端]()以根据您的使用场景进行自定义, 包括:

- Support for [proxies](https://www.python-httpx.org/advanced/proxies/)

- Custom [transports](https://www.python-httpx.org/advanced/transports/)

- Additional [advanced](https://www.python-httpx.org/advanced/clients/) functionality

```python
import httpx
from openai import OpenAI, DefaultHttpxClient

client = OpenAI(
    # Or use the `OPENAI_BASE_URL` env var
    base_url="http://my.test.server.example.com:8083/v1",
    http_client=DefaultHttpxClient(
        proxy="http://my.test.proxy.example.com",
        transport=httpx.HTTPTransport(local_address="0.0.0.0"),
    ),
)
```

You can also customize the client on a per-request basis by using `with_options()`:
您还可以使用 `with_options()` 逐个请求地自定义客户端:

```python
client.with_options(http_client=DefaultHttpxClient(...))
```

### Managing HTTP resources
管理 HTTP 资源

By default the library closes underlying HTTP connections whenever the client is [garbage collected](https://docs.python.org/3/reference/datamodel.html#object.__del__). You can manually close the client using the `.close()` method if desired, or with a context manager that closes when exiting.
默认情况下, 库会在客户端被[垃圾回收]()时关闭底层 HTTP 连接. 如果需要, 您可以使用 `.close()` 方法手动关闭客户端, 或者使用在退出时自动关闭的上下文管理器.

```python
from openai import OpenAI

with OpenAI() as client:
  # make requests here
 ...

# HTTP client is now closed
```

## Microsoft Azure OpenAI

To use this library with [Azure OpenAI](https://learn.microsoft.com/azure/ai-services/openai/overview), use the `AzureOpenAI` class instead of the `OpenAI` class.
要将此库与 [Azure OpenAI]() 一起使用, 请使用 `AzureOpenAI` 使用类而不是 `OpenAI` 类.

> Important
> The Azure API shape differs from the core API shape which means that the static types for responses / params won't always be correct.
Azure API 的结构与核心 API 的结构不同, 这意味着响应/参数的静态类型并不总是正确的.

```python
from openai import AzureOpenAI

# gets the API Key from environment variable AZURE_OPENAI_API_KEY
client = AzureOpenAI(
    # https://learn.microsoft.com/azure/ai-services/openai/reference#rest-api-versioning
    api_version="2023-07-01-preview",
    # https://learn.microsoft.com/azure/cognitive-services/openai/how-to/create-resource?pivots=web-portal#create-a-resource
    azure_endpoint="https://example-endpoint.openai.azure.com",
)

completion = client.chat.completions.create(
    model="deployment-name",  # e.g. gpt-35-instant
    messages=[
        {
            "role": "user",
            "content": "How do I output all files in a directory using Python?",
        },
    ],
)
print(completion.to_json())
```

In addition to the options provided in the base `OpenAI` client, the following options are provided:
除了 `OpenAI` 基础客户端提供的选项外, 还提供以下选项:

- `azure_endpoint` (or the `AZURE_OPENAI_ENDPOINT` environment variable)
- `azure_deployment`
- `api_version` (or the `OPENAI_API_VERSION` environment variable)
- `azure_ad_token` (or the `AZURE_OPENAI_AD_TOKEN` environment variable)
- `azure_ad_token_provider`

An example of using the client with Microsoft Entra ID (formerly known as Azure Active Directory) can be found [here](https://github.com/openai/openai-python/blob/main/examples/azure_ad.py).
[这里]()提供了一个使用 Microsoft Entra ID(以前称为 Azure Active Directory)客户端的示例.

## Amazon Bedrock

To use this library with [Amazon Bedrock's OpenAI-compatible API](https://docs.aws.amazon.com/bedrock/latest/userguide/models-api-compatibility.html), configure the standard `OpenAI` client with the Bedrock provider.
要将此库与 [Amazon Bedrock 的 OpenAI 兼容 API]() 一起使用, 请使用 Bedrock 提供程序配置标准 `OpenAI` 客户端.

Install the optional Bedrock dependencies to use the standard AWS credential chain and SigV4 authentication:
安装可选的 Bedrock 依赖项以使用标准 AWS 凭证链和 SigV4 身份验证:

```bash
pip install 'openai[bedrock]'
```

```python
from openai import OpenAI
from openai.providers import bedrock

# Uses your normal AWS credentials. You can omit region when it is
# configured through AWS_REGION, AWS_DEFAULT_REGION, or your AWS profile.
client = OpenAI(
    provider=bedrock(
        region="us-west-2",
    )
)

response = client.responses.create(
    model="openai.gpt-5.4",
    input="Say hello!",
)

print(response.output_text)
```

The provider configures AWS authentication and the Bedrock Mantle endpoint while retaining the normal SDK resources, retries, streaming, and error handling. AWS controls which endpoints and features are supported; unsupported calls surface the provider's normal HTTP errors through the SDK.
该提供商配置了 AWS 身份验证和 Bedrock Mantle 端点, 同时保留了常规 SDK 资源、重试机制、流式传输和错误处理. AWS 控制支持哪些端点和功能; 不支持的调用会通过 SDK 显示提供商的常规 HTTP 错误.

The default AWS credential chain supports environment credentials, shared credentials and config files, named profiles, SSO and assume-role profiles, and workload credentials such as ECS, EKS, and EC2 metadata. To select a named profile:
默认的 AWS 凭证链支持环境凭证、共享凭证和配置文件、命名配置文件、SSO 和角色承担配置文件, 以及工作负载凭证, 例如 ECS、EKS 和 EC2 元数据. 要选择命名配置文件:

```python
client = OpenAI(
    provider=bedrock(
        profile="my-profile",
    )
)
```

You can also pass `access_key_id` and `secret_access_key`, with an optional `session_token`, or a refreshable `credential_provider` that returns botocore-compatible credentials. Explicit bearer and AWS credential options are mutually exclusive.
您还可以传递 `access_key_id` 和 `secret_access_key`, 以及可选的 `session_token`, 或者传递返回 botocore 兼容凭证的可刷新 `credential_provider`. 显式 bearer 和 AWS 凭证选项互斥.

Pass `base_url` to `bedrock(...)` or set `AWS_BEDROCK_BASE_URL` to override the derived `https://bedrock-mantle.<region>.api.aws/openai/v1` endpoint.
将 `base_url` 传递给 `bedrock(...)` 或设置 `AWS_BEDROCK_BASE_URL` 以覆盖派生的 `https://bedrock-mantle.<region>.api.aws/openai/v1` 端点.

SigV4 requests require replayable, fully serialized request bodies. Standard JSON requests already meet this requirement, and response streaming is unaffected. Low-level one-shot request streams must be buffered before sending, or sent with bearer authentication and retries disabled.
SigV4 请求需要可重放的、完全序列化的请求体. 标准的 JSON 请求已经满足此要求, 响应流不受影响. 底层一次性请求流必须在发送前进行缓冲, 或者禁用持有者认证和重试机制.

Bearer tokens remain available as a compatibility or manual authentication mode. Set `AWS_BEARER_TOKEN_BEDROCK` to an [Amazon Bedrock API key](https://docs.aws.amazon.com/bedrock/latest/userguide/api-keys.html), pass `api_key`, or provide a refresh callback:
Bearer 令牌仍然可用作兼容性或手动身份验证模式. 将 `AWS_BEARER_TOKEN_BEDROCK` 设置为 [Amazon Bedrock API 密钥](), 传递 `api_key`, 或提供刷新回调:

```python
client = OpenAI(
    provider=bedrock(
        region="us-west-2",
        token_provider=lambda: refresh_bedrock_token(),
    )
)
```

Without explicit authentication, `AWS_BEARER_TOKEN_BEDROCK` takes precedence over the default AWS credential chain for backwards compatibility.
如果没有显式身份验证, 为了向后兼容, `AWS_BEARER_TOKEN_BEDROCK` 将优先于默认的 AWS 凭证链.

### Legacy `BedrockOpenAI` client

`BedrockOpenAI` and `AsyncBedrockOpenAI` remain available for existing applications and delegate to the same provider implementation. New applications should prefer `OpenAI(provider=bedrock(...))`.
`BedrockOpenAI` 和 `AsyncBedrockOpenAI` 仍然可用于现有应用程序, 并委托给相同的提供程序实现. 新应用程序应优先选择 `OpenAI(provider=bedrock(...))`.

```python
from openai import BedrockOpenAI

client = BedrockOpenAI(
    aws_region="us-west-2",
    aws_profile="my-profile",
)
```

The legacy module client also continues to support `openai.api_type = "amazon-bedrock"` or `OPENAI_API_TYPE=amazon-bedrock`.
旧版模块客户端也继续支持 `openai.api_type = "amazon-bedrock"` 或 `OPENAI_API_TYPE=amazon-bedrock`.

## Versioning

This package generally follows [SemVer](https://semver.org/spec/v2.0.0.html) conventions, though certain backwards-incompatible changes may be released as minor versions:
该软件包总体上遵循 [SemVer](https://semver.org/spec/v2.0.0.html) 规范, 但某些向后不兼容的更改可能会以次版本的形式发布:

1. Changes that only affect static types, without breaking runtime behavior.
  仅影响静态类型的更改, 不会破坏运行时行为.

2. Changes to library internals which are technically public but not intended or documented for external use. *(Please open a GitHub issue to let us know if you are relying on such internals.)*
  对库内部代码的更改, 虽然技术上是公开的, 但并非旨在或未记录供外部使用. (如果您依赖这些内部代码, 请在 GitHub 上提交 issue 告知我们.)

3. Changes that we do not expect to impact the vast majority of users in practice.
  我们预计这些变更实际上不会对绝大多数用户产生影响.

Minimum supported Python version increases are released as minor versions, not patches, when package metadata can keep users on the final compatible SDK release. See the [Python version support policy](https://github.com/openai/openai-python/tree/main/PYTHON_VERSION_POLICY.md) for the support window, release treatment, and compatibility history.
最低支持的 Python 版本提升将以次版本更新的形式发布, 而非补丁, 前提是软件包元数据能够确保用户继续使用最终兼容的 SDK 版本. 有关支持窗口、版本发布处理方式和兼容性历史记录, 请参阅 [Python 版本支持策略](https://github.com/openai/openai-python/tree/main/PYTHON_VERSION_POLICY.md).

We take backwards-compatibility seriously and work hard to ensure you can rely on a smooth upgrade experience.
我们非常重视向后兼容性, 并努力确保您能够获得流畅的升级体验.

We are keen for your feedback; please open an [issue](https://www.github.com/openai/openai-python/issues) with questions, bugs, or suggestions.
我们非常重视您的反馈; 如有任何问题、发现错误或提出建议, 请提交 [issue](https://www.github.com/openai/openai-python/issues).

### Determining the installed version
确定已安装版本

If you've upgraded to the latest version but aren't seeing any new features you were expecting then your python environment is likely still using an older version.
如果您已升级到最新版本, 但没有看到任何您期望的新功能, 则您的 Python 环境可能仍在使用旧版本.

You can determine the version that is being used at runtime with:
您可以通过以下命令确定运行时使用的版本:

```python
import openai
print(openai.__version__)
```

## Requirements

Python 3.10 or higher.

## Contributing

See [the contributing documentation](https://github.com/openai/openai-python/tree/main/CONTRIBUTING.md).
请参阅[贡献文档]().
