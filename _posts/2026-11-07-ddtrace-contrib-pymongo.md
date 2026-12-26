---
title: "dd-trace-py가 PyMongo Integration 때문에 망가졌어요!"
date: 2026-11-07
categories: [Open Source, Python]
tags:
  - Datadog
  - dd-trace-py
  - PyMongo
image: "/assets/datadog-logo.png"
---

> 이 글에서는 Datadog의 오픈소스인 [dd-trace-py](https://github.com/Datadog/dd-trace-py)의 PyMongo Integration에서 발생한 에러와 해결 과정에 대해 다룹니다.
>
> Issue: [pymongo integration breaks on pymongo 4.18 ... and the patch fails hard instead of skipping](https://github.com/DataDog/dd-trace-py/issues/20119)
>
> PR: [feat(pymongo): support for pymongo 4.18](https://github.com/DataDog/dd-trace-py/pull/20316)
{: .prompt-info}

## 1. Overview

Datadog에서 제공하는 핵심 제품 중 하나인 APM(Application Performance Monitoring)은 애플리케이션이 요청을 처리할 때 어떤 함수들을 거쳐 처리되는지, 각 함수마다 Resource를 얼마나 사용했는지를 측정할 수 있는 제품입니다.
각 함수들은 하나의 Span으로 표시되며, 하나의 요청에 대한 모든 Span이 부모-자식 관계로 합쳐진 것을 Trace라고 부릅니다.
이를 통해 사용자는 애플리케이션의 어떤 부분에서 병목이 발생하고 있는지를 알 수 있으며, 쉽게 성능 최적화를 할 수 있습니다.

하지만 APM을 사용하고 싶다고 해서 바로 사용할 수 있는 것은 아닙니다.
각 함수마다 Span을 생성하고 Trace로 구성하기 위해서는 애플리케이션 내부에서 각 함수마다 Span을 생성하고 전송하는 무언가가 필요합니다.
각 함수를 하나의 Span으로 구성하고 어떤 다른 함수를 호출했는지 추적하는 것을 계측(Instrumentation)이라고 하며, 이 계측을 하는 라이브러리를 Instrumentation Library라고 부릅니다.
Datadog은 `ddtrace`라는 Instrumentation Library를 제공하고 있습니다.

그런데 계측해야 하는 함수를 어떻게 지정해야 할까요? 필요한 함수를 선별하고 계측 코드를 추가하는 것은 많은 시간이 소모될 것입니다.
그래서 `ddtrace`는 **외부 라이브러리의 중요한 함수를 미리 기억해두고 있다가 자동으로 계측을 추가**해줍니다.
이를 **Auto Instrumentation**이라고 하며, 사용자는 직접 필요한 함수들에 대해 수동으로 계측을 추가할 필요가 없어지게 됩니다.

Auto Instrumentation은 사용자가 직접 계측 코드를 작성할 필요가 없다는 편리함을 제공해주지만, 그만큼 유지보수에도 많은 노력이 필요하며, 망가지기도 쉽습니다.
중요한 함수를 미리 기억해두고 있다가 계측을 추가하는 과정에서 계측 대상 라이브러리가 업그레이드되어 함수 이름이 바뀌거나 로직이 얼마든지 변경될 수 있기 때문입니다.

제가 이번에 기여한 부분은 PyMongo 4.18 버전이 릴리즈되면서 PyMongo Auto Instrumentation이 계측에 실패하고 특정한 경우에서는 Hard Failing 하는 문제였으며, 어떤 문제였는지 그리고 어떻게 해결했는지에 대해 기록해보려고 합니다.

## 2. How Auto Instrumentation works?

우선 `ddtrace`가 어떻게 Auto Instrumentation을 하는지에 대해 먼저 살펴보겠습니다.

`ddtrace`는 계측할 함수에 Wrapper를 연결해 원본 함수의 실행 전후에 계측 코드가 동작하도록 만드는 [**Monkey Patching**](https://en.wikipedia.org/wiki/Monkey_patch) 방식을 사용합니다.

Wrapper의 동작은 크게 다음과 같습니다.

1. 함수의 인자에서 계측에 필요한 정보를 추출합니다.
2. Span을 생성하고 현재 실행 중인 Trace에 연결합니다.
3. 원본 함수를 호출합니다.
4. 실행 결과나 오류 정보를 기록하고 Span을 종료합니다.

즉, 애플리케이션은 평소처럼 라이브러리 함수를 호출하지만, 그 실행 과정에 계측 코드가 함께 동작하는 것입니다.

이때 라이브러리마다 계측할 함수와 정보를 수집하는 방법을 정의한 코드가 **Integration**입니다.
PyMongo Integration은 모든 함수를 감싸는 대신, MongoDB 명령 실행이나 연결 획득 같은 주요 작업의 경계에 계측을 추가합니다.

계측 대상은 다음과 같이 PyMongo 버전에 따라 달라집니다. 버전에 따라 계측하고자 하는 함수의 이름이 변경될 수 있기 때문입니다.
예를 들어 아래는 ddtrace에서 PyMongo Cursor 작업의 계측 추가 코드 일부입니다. PyMongo 버전별로 계측하는 함수가 달라지는 것을 알 수 있습니다.

```python
def patch_pymongo_sync_modules():
    """Patch synchronous pymongo modules."""
    if VERSION >= (3, 12):
        _w(Server.run_operation, _trace_server_run_operation_and_with_response)
    elif VERSION >= (3, 9):
        _w(Server.run_operation_with_response, _trace_server_run_operation_and_with_response)
    else:
        _w(Server.send_message_with_response, _trace_server_send_message_with_response)
```

여기서 _w는 [`ddtrace.internal.wrapping.wrap`](https://github.com/DataDog/dd-trace-py/blob/v4.16.0/ddtrace/internal/wrapping/__init__.py#L346-L412)의 별칭입니다.
첫 번째 인자인 원본 함수에 두 번째 인자인 Wrapper를 연결합니다.

그렇다면 Wrapper인 [`_trace_server_run_operation_and_with_response()`](https://github.com/DataDog/dd-trace-py/blob/v4.16.0/ddtrace/contrib/internal/pymongo/client.py#L134-L144)는 어떤 정보를 수집할까요?
PyMongo 커서 작업에서는 다음과 같은 정보가 필요합니다.

- 어떤 명령을 실행했는지: find, getMore 등
- 어떤 데이터베이스와 컬렉션을 대상으로 했는지
- 어떤 쿼리를 실행했는지

ddtrace는 함수에 전달된 인자에서 이러한 정보를 추출해 Span을 생성합니다.
이후 `with span:` 블록 안에서 원본 함수를 실행해 실행 시간을 측정하고, 예외가 발생하면 오류 정보를 기록합니다.
블록을 빠져나오면 Span을 종료하며, 예외는 호출자에게 전달됩니다.

```python
def _trace_server_run_operation_and_with_response(func, args, kwargs):
    # 원본 함수 인자 추출
    server_instance = get_argument_value(args, kwargs, 0, "self")
    operation = get_argument_value(args, kwargs, 2, "operation")

    # 작업 정보를 해석해 Span 생성
    span = datadog_trace_operation(operation, server_instance)
    if span is None:
        return func(*args, **kwargs)
    with span:
        span, args, kwargs = dbm_dispatch(span, args, kwargs)
        result = func(*args, **kwargs) # 원본 함수 실행
        return process_server_operation_result(span, operation, result)
```

이 구조를 보면 PyMongo Integration은 계측 대상 라이브러리의 내부 함수에 의존한다는 것을 알 수 있습니다.
이는 해당 함수가 사라지거나 위치가 바뀌면 Wrapper를 연결하는 단계부터 실패할 수 있음을 의미합니다.

## 3. PyMongo Integration is broken on PyMongo 4.18

앞서 살펴봤던 것처럼, ddtrace는 특정 함수를 Monkey Patching 하는 방식으로 계측하고 있으며, 해당 함수가 사라지거나 위치가 바뀌면 Wrapper를 연결하는 단계에서 실패할 수 있음을 알게 되었습니다.
**PyMongo 4.18 버전에서도 우리가 계측하는 함수의 위치가 변경되어 계측이 실패**하는 문제가 발생했습니다.

간단하게 ddtrace 4.16 + pymongo 4.18 을 사용하여 테스트해보면, `ddtrace.patch(pymongo=True)`를 사용하는 경우 Hard Failing이 발생하고, `ddtrace.patch_all()`, `ddtrace-run` 을 사용하면 Silent Failing이 발생하여 PyMongo가 계측되지 않은 문제를 확인할 수 있습니다.
아래 오류 메시지를 보면, 우리가 계측하려고 하는 `Server.run_operation()` 함수가 PyMongo 4.18 부터 존재하지 않아 실패한 것을 알 수 있습니다.

```
failed to enable ddtrace support for pymongo: type object 'Server' has no attribute 'run_operation'
Traceback (most recent call last):
  File "/Users/junwoo.park/Documents/test/pymongo-ddtracepy/.venv/lib/python3.10/site-packages/ddtrace/_monkey.py", line 285, in on_import
    imported_module.patch()
  File "/Users/junwoo.park/Documents/test/pymongo-ddtracepy/.venv/lib/python3.10/site-packages/ddtrace/contrib/internal/pymongo/patch.py", line 41, in patch
    patch_pymongo_sync_modules()
  File "/Users/junwoo.park/Documents/test/pymongo-ddtracepy/.venv/lib/python3.10/site-packages/ddtrace/contrib/internal/pymongo/client.py", line 67, in patch_pymongo_sync_modules
    _w(Server.run_operation, _trace_server_run_operation_and_with_response)
AttributeError: type object 'Server' has no attribute 'run_operation'
```

## 4. Fix the Issue

이제 이 문제를 해결하기 위한 핵심 개념을 알았으니 본격적으로 해결 과정에 대해 설명해보겠습니다.

우선 ddtrace의 PyMongo Integration이 어떤 함수를 계측하고 있는지를 파악해야 합니다.
ddtrace 4.16.0 버전을 기준으로 보면, 아래와 같이 4가지의 동작을 계측하고 있음을 알 수 있습니다.

- Cursor Operations
- Connection Checkout
- General Commands
- Bulk Writes

이제 각 동작마다 PyMongo 4.17의 호출 구조와 4.18의 호출 구조를 비교하고, 계측 대상을 어떻게 변경했는지 차례대로 설명해보겠습니다.

### 4-1. Cursor Operation

PyMongo 4.17에서 커서 작업의 호출 구조는 다음과 같습니다.

```
Cursor._send_message
└─ MongoClient._run_operation
   └─ Server.run_operation # 계측
      └─ Send the query and process its response
```

`ddtrace`가 계측하던 [`Server.run_operation()`](https://github.com/mongodb/mongo-python-driver/blob/4.17.0/pymongo/synchronous/server.py#L138-L348) 은 이미 확보한 연결로 커서 작업을 실행하고, 처리한 응답을 반환합니다.
전달받은 Operation을 MongoDB 명령과 메시지로 변환하고, 메시지 전송과 응답 처리를 거쳐 Response를 반환합니다.
코드에서 핵심 흐름을 보면 다음과 같습니다.

```python
def run_operation(self, conn, operation, ...) -> Response:
    # ...
    cmd, dbn = self.operation_to_command(operation, conn, use_cmd)
    # ...
    message = operation.get_message(read_preference, conn, use_cmd)
    request_id, data, max_doc_size = self._split_message(message)
    # ... 메시지 전송, 응답 수신·해석 ...
    return response
```

ddtrace는 이 함수의 실행 전후를 감싸 작업 정보와 실행 시간, 응답 정보를 수집하고 있었습니다.
PyMongo 4.18에서는 이 함수가 사라지고, 호출 구조가 다음과 같이 변경된 것을 확인할 수 있었습니다.

```
Cursor._send_message
└─ MongoClient._run_operation
   └─ _CursorBase._run_with_conn
      └─ run_cursor_command
```

상위 함수부터 어떤 역할을 하는지 살펴보겠습니다.

- `Cursor._send_message()`: 실행할 Operation과 커서 _run_with_conn 메서드를 MongoClient._run_operation()에 전달합니다.
- `MongoClient._run_operation()`: 서버 선택과 연결 확보, 재시도 흐름을 관리하고, 준비된 연결로 _run_with_conn()을 호출합니다.
- `_CursorBase._run_with_conn()`: Operation을 명령과 전송 메시지로 변환하고, run_cursor_command()의 실행 결과를 Response 또는 PinnedResponse로 구성합니다.
- `run_cursor_command()`: 메시지 전송과 응답 처리를 수행하고, 해석한 문서와 응답, 소요 시간을 반환합니다.

이 흐름을 보면 기존 `Server.run_operation()`의 실행 역할은 [`_CursorBase._run_with_conn()`](https://github.com/mongodb/mongo-python-driver/blob/4.18.0/pymongo/synchronous/cursor_base.py#L99-L166)과 `run_cursor_command()`로 나뉘었다고 볼 수 있습니다.
두 함수 모두 연결을 확보한 뒤 실제 명령 실행을 감쌀 수 있으므로 두 함수 모두 계측이 가능할 것으로 보였습니다.

이 두 함수 중 어떤 함수를 Wrapping해야 하는지 고민하면서 `ddtrace` 코드를 다시 읽어보는 중, Span 생성뿐 아니라 DBM 연동도 고려해야 한다는 점을 깨달았습니다.
앞서 보았던 `_trace_server_run_operation_and_with_response` 함수를 다시 보면, 원본 함수를 실행하기 전에 `dbm_dispatch()`를 호출해 DBM 연동용 코멘트를 Operation에 주입하고 있는 것을 알 수 있습니다.

```python
def _trace_server_run_operation_and_with_response(func, args, kwargs):
    # ...
    with span:
        # DBM 연동용 Comment를 Operation에 주입
        span, args, kwargs = dbm_dispatch(span, args, kwargs)
        result = func(*args, **kwargs) # 원본 함수 실행
        return process_server_operation_result(span, operation, result)
```

이 코멘트가 실제 요청에 포함되려면 Operation이 전송 메시지로 변환되기 전에 주입되어야 합니다.
그럼 메시지를 생성하거나 수정할 수 있는 함수에 계측 하는 것이 옳은 방향이라고 생각했고, 다시 두 함수를 살펴보았습니다.
4.18의 `_run_with_conn()` 내부를 보면, `run_cursor_command()`를 호출하기 전에 이미 메시지를 생성하는 것을 알 수 있었습니다.

```python
@_handle_reauth
    def _run_with_conn(
        self,
        conn: Connection,
        operation: Union[_Query, _GetMore],
        read_preference: _ServerMode,
    ) -> Response:
        # ...
        # Command 생성!
        cmd, dbn = _operation_to_command(operation, conn, use_cmd)

        message = operation.get_message(read_preference, conn)
        request_id, data, max_doc_size = _split_message(message)

        docs, reply, duration = run_cursor_command(
            conn,
            cmd,
            dbn,
            request_id,
            data,
            ...
        )
        
        # Response 반환
```

`run_cursor_command()`를 호출하는 시점에는 메시지가 이미 만들어진 상태입니다.
물론 이 함수에서 DBM 연동을 위한 코멘트를 추가하는 로직을 추가할 수도 있지만, 이 `run_cursor_command()` 는 이미 생성된 메시지를 그대로 실행하는 역할에 가깝다고 생각했고, 여기서 메시지가 수정되는 것은 부자연스러워보였습니다.
게다가 `_CursorBase._run_with_conn()`을 감싸면 기존처럼 메시지 생성 전에 Operation을 수정할 수 있고, 기존 Wrapper 계측 함수를 수정할 필요도 없었습니다.
따라서 _run_with_conn()을 새로운 계측 대상으로 선택했습니다.

수정은 PyMongo 버전에 따른 분기를 추가하는 방식으로 진행했습니다.

```python
if VERSION >= (4, 18):
    _w(_CursorBase._run_with_conn, _trace_server_run_operation_and_with_response)
elif VERSION >= (3, 12):
    _w(Server.run_operation, _trace_server_run_operation_and_with_response)
```

마지막으로 기존 Wrapper를 그대로 사용해도 필요한 정보를 수집할 수 있는지 확인했습니다.
다행히 두 함수 모두 `self`, `conn`, `operation` 순서로 인자를 받는 것이 동일했고, 기존처럼 세 번째 인자에서 Operation을 추출해 명령 종류와 데이터베이스, 컬렉션, 쿼리 정보를 얻을 수 있었습니다.
반환값 역시 기존 응답 처리에 필요한 address와 docs를 제공하므로 서버 주소와 반환된 문서 수도 기록할 수 있습니다.

결과적으로 기존 Span 구성과 DBM 처리 흐름을 유지하면서 동기 Wrapper의 계측 대상만 변경할 수 있었습니다. 비동기 구현도 같은 기준으로 [`_AsyncCursorBase._run_with_conn()`](https://github.com/mongodb/mongo-python-driver/blob/4.18.0/pymongo/asynchronous/cursor_base.py#L99-L166)을 계측하도록 수정했습니다.
진한 파란색으로 표시된 것이 ddtrace가 계측하는 대상입니다.

![](../assets/2026-11-07-ddtrace-contrib-pymongo/cursor-operation-result.png)

### 4-2. Connection Checkout

다음은 Connection Checkout입니다. PyMongo는 명령을 실행할 때마다 새로운 연결을 만드는 대신, Connection Pool에서 연결을 빌려 사용합니다.
이 연결을 확보하는 과정을 Checkout이라고 합니다.

PyMongo 4.17에서 Checkout의 호출 구조는 다음과 같습니다.

```
MongoClient._checkout
└─ Server.checkout # 계측
   └─ Pool.checkout
      └─ pymongo.checkout span
```

기존 계측 대상인 [`Server.checkout()`](https://github.com/mongodb/mongo-python-driver/blob/4.17.0/pymongo/synchronous/server.py#L350-L353)은 직접 연결을 관리하지 않고, 자신의 Pool에 작업을 위임하는 함수였습니다.

```python
def checkout(
    self, handler: Optional[_MongoClientErrorHandler] = None
) -> ContextManager[Connection]:
    return self.pool.checkout(handler)
```

ddtrace는 이 함수가 반환하는 Context Manager를 감싸 pymongo.checkout Span을 생성하고 있었습니다.
PyMongo 4.18에서는 Server.checkout()이 제거되고, 다음과 같이 Pool에 직접 접근하도록 변경되었습니다.

```
PyMongo 4.18
_ClientCheckout.__enter__
└─ Server.pool.checkout  # 새로운 계측
   └─ _PoolCheckout.__enter__
```

4.18의 [`MongoClient._checkout()`](https://github.com/mongodb/mongo-python-driver/blob/4.18.0/pymongo/synchronous/mongo_client.py#L1824-L1825)은 `_ClientCheckout` 객체를 반환합니다.
이 객체의 Context에 진입하면 기존에 고정된 연결이 있는지 확인하고, 새 Checkout이 필요하면 server.pool.checkout()을 호출합니다.
Pool.checkout() 역시 Context Manager인 _PoolCheckout을 반환하며, 실제 연결 확보는 해당 객체의 enter()에서 이루어집니다.

기존에 Server.checkout()은 완전히 사라졌으므로 새로운 계측 대상이 필요했습니다.
기존 Server.checkout()도 Pool에 작업을 위임하기만 했기 때문에, 실제 연결 확보를 담당하는 Pool.checkout()을 계측하는 것이 가장 자연스럽다고 생각했고, 이 함수를 새로운 계측 대상 함수로 수정하였습니다.

그리고 테스트를 실행했는데, 와장창 실패하더군요.
모든 테스트들에서 예상 Span 개수보다 실제 Span 개수가 많은 문제가 발생했습니다.

사용자가 사용하는 것 이외에, 누군가가 또 `Pool.checkout()` 을 사용하고 있는 걸까요?
그리고 곧 이 함수를 사용하는 곳이 애플리케이션의 작업만이 아니라는 점을 알 수 있었습니다.
PyMongo는 [SDAM(Server Discovery and Monitoring)](https://github.com/mongodb/specifications/blob/master/source/server-discovery-and-monitoring/server-discovery-and-monitoring.md)을 위해 서버 상태를 주기적으로 확인하는데, 이 모니터링도 Pool.checkout()을 통해 연결을 확보합니다.
기존에는 애플리케이션 경로에서 호출되는 Server.checkout()을 계측했기 때문에 이 문제가 드러나지 않았지만, `Pool.checkout()`을 그대로 계측하면 SDAM의 Heartbeat 같은 백그라운드 작업도 pymongo.checkout Span으로 기록됩니다.

SDAM 모니터링은 사용자가 실행한 작업이 아닙니다.
이를 Span으로 남기면 사용자의 요청과 관련 없는 Span이 주기적으로 생성되므로, 계측에서 제외하는 것이 옳다고 판단했습니다.
다행히도 SDAM에 사용되는 Pool은 `is_sdam=True` 라는 속성을 가지고 있었고, 해당 Pool에서 호출된 경우에는 원본 함수를 그대로 실행하도록 했습니다.

```python
def trace_async_pool_checkout(
    func: FunctionType, args: tuple[Any, ...], kwargs: dict[str, Any]
) -> AsyncContextManager[Any]:
    """Wrapper for AsyncPool.checkout to trace socket checkout."""
    instance = get_argument_value(args, kwargs, 0, "self")

    cm: AsyncContextManager[Any] = func(*args, **kwargs)

    # SDAM pools serve background topology monitoring, so their checkouts are not application operations.
    if getattr(instance, "is_sdam", False):
        return cm

    return _trace_async_checkout_context_manager(cm, instance)
```

그리고 비동기 구현에서 한가지 더 수정해야 할 부분이 있었습니다.
PyMongo 4.17의 `AsyncServer.checkout()`은 await로 호출해야 하는 함수였고, 기존 Wrapper도 이를 await한 뒤 반환된 Async Context Manager를 감싸는 구조였습니다.

```python
    # Call the original async function which returns an async context manager
    cm = await func(*args, **kwargs)

    return _trace_async_checkout_context_manager(cm, instance)
```

반면 4.18의 `AsyncPool.checkout()`은 await 없이 호출하면 Async Context Manager를 바로 반환하는 일반 함수로 바꼈더군요... (이런 부분은  Release Note로 나타나지 않아서 알아채기 힘든 부분 중 하나인 것 같습니다)

기존 Wrapper를 그대로 사용하면 await 대상이 아닌 값을 await하게 되므로, 4.18용 Wrapper를 별도로 만들어 await 없이 호출하고 반환된 Context Manager를 감싸도록 했습니다.
이렇게 하면 Context Manager의 진입과 종료 시점에 맞춰 Span이 생성되고 종료되는 기존 동작을 유지할 수 있습니다.

![](../assets/2026-11-07-ddtrace-contrib-pymongo/checkout-result.png)

### 4-3. General Commands

General Commands는 데이터베이스나 컬렉션에 대한 일반적인 명령을 실행하는 경로입니다.

```
Database or collection operation
└─ Connection.command # 계측
   └─ pymongo.cmd span
```

PyMongo 4.18에서도 Connection.command()는 그대로 유지되고 있었습니다.
컬렉션 관리 작업처럼 커서를 사용하지 않는 명령이 이 함수를 거치므로 계측 경계도 달라질 필요가 없었고, 이 부분은 수정하지 않았습니다.

### 4-4. Bulk Writes

마지막은 Bulk Writes입니다. PyMongo 4.17에서 Bulk Write의 호출 구조는 다음과 같습니다.

```
_Bulk.write_command
└─ Connection.write_command # 계측
   └─ pymongo.cmd span
```

PyMongo 4.18에서는 `Connection.write_command()`가 제거되었습니다.
대신 Collection 단위 Bulk Write인 [`_Bulk.write_command()`](https://github.com/mongodb/mongo-python-driver/blob/4.18.0/pymongo/synchronous/bulk.py#L234-L253)와 Client 단위 Bulk Write인 [`_ClientBulk.write_command()`](https://github.com/mongodb/mongo-python-driver/blob/4.18.0/pymongo/synchronous/client_bulk.py#L226-L252)가 공통 함수인 [`run_bulk_write_command()`](https://github.com/mongodb/mongo-python-driver/blob/main/pymongo/synchronous/command_runner.py#L249-L290)를 사용하도록 변경되었습니다.

```
_Bulk.write_command / _ClientBulk.write_command
└─ run_bulk_write_command # 계측
   └─ Send the encoded batch and process its response
      └─ pymongo.cmd span
```

Connection.write_command()는 Bulk Write의 인코딩된 배치를 전송하고 응답을 처리하는 함수였습니다.
`run_bulk_write_command()`가 이 역할을 이어받았으므로, 기존 계측 경계와 가장 가까운 이 함수를 새로운 계측 대상으로 선택했습니다.
또한 Collection 단위와 Client 단위 Bulk Write가 모두 이 함수를 거치기 때문에, 한 곳만 감싸도 두 경우를 함께 계측할 수 있었습니다!

![](../assets/2026-11-07-ddtrace-contrib-pymongo/bulk-write-result.png)

## 5. PR Review & Merge

오픈소스에 PR을 올릴 때는 언제나 긴장됩니다.
형편 없는 PR을 올려서 혼나지 않기 위해, 몇 번이고 추가로 리팩토링 할 부분은 없는지, 전체적인 수정 방향이 적절한지를 계속해서 고민했습니다.
그리고 리뷰어가 이 PR을 더 쉽게 이해할 수 있도록 최대한 자세하게 Desccription을 작성했습니다.
그리고 [PR](https://github.com/DataDog/dd-trace-py/pull/20316)을 생성했고, Review를 요청했습니다.

다행히도 전체적인 로직 면에서는 별다른 코멘트를 받지 않았고, 타입 힌트, 릴리즈 노트 내용 등의 개선 사항을 코멘트로 받았습니다.
그리고 처음에 Fix 타입으로 올렸었는데, 이 PR은 Feature 타입이 더 어울린다는 의견을 받아 Feature PR로 변경되었습니다.
코멘트 받은 부분들을 수정하고, 기쁘게도 10월 12일에 머지되었습니다.
이후 제 PR은 [dd-trace-py 4.17.0](https://github.com/DataDog/dd-trace-py/releases/tag/v4.17.0) 버전에 포함되었습니다.

## 6. Conclusion

오픈소스에 기여한다는 점은 언제나 설레는 일인 것 같습니다.
형편 없는 PR을 올렸을 때 혹시나 욕을 먹지는 않을까하는 걱정에 일반 프로젝트보다 다시 한 번 더 코드를 다듬어 고쳐보고, 이 PR이 맞는 방향성인지 수도 없이 고민해보게 됩니다.
덕분에 dd-trace-py 의 핵심 Integration 중 하나인 PyMongo Integration의 계측 코드를 직접 수정해볼 수 있는 기회를 가질 수 있었고, 그 과정에서 dd-trace-py의 Wrapper 형식의 계측과 PyMongo의 동작 방식에 대한 이해를 넓힐 수 있었습니다.

무엇보다도, dd-trace-py를 사용하는 사용자들의 불편을 제가 해소해줄 수 있다는 점이 가장 뿌듯했습니다.
이번 문제를 최초로 보고한 [#20119](https://github.com/DataDog/dd-trace-py/issues/20119) 이슈에서 이 문제 해결을 바라는 사람이 꽤 많은 것이 느껴졌고, 실제로 Issue, PR 등에서 제 PR이 언제 릴리즈 될 예정인지 물어보는 분도 많았습니다.

이 PR을 생성하기까지 문제를 이해하고 적절한 해결방법을 찾기 위해 꽤 많은 고민을 했었습니다.
Monkey Patching + Wrapper 로직이 워낙 복잡하다보니, 이를 제대로 이해하기 위해 코드를 따라가면서 종이에 함수의 관계들에 대해서도 여러 번 정리했었습니다. (낙서는 무시해주세요ㅎ)

![](../assets/2026-11-07-ddtrace-contrib-pymongo/flow-drawing.jpg)

제가 투자한 시간이 여러 사람들에게 도움이 되는 유용한 방향으로 사용되어서 기쁩니다.
앞으로도 기회가 있을 때마다 Open Source에 Contribution할 수 있도록 노력해야겠습니다.

긴 글 읽어주셔서 감사합니다.
모두 따뜻한 연말 보내세요.
