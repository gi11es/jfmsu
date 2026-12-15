# JFMSU Reference — Uplift Topology

Load this file when a task adds a feature, a service, an endpoint, or a module.

## Reference topology for "add a button that saves a note"

```
Browser (jQuery + React + AngularJS 1.x)
  └─ iframe (postMessage, XML)
      └─ API Gateway
          └─ Enterprise Service Bus
              └─ NoteOrchestrationService (SOAP)
                  ├─ Kafka topic: note.create.request.v2
                  │    └─ NoteValidationService
                  │         └─ IsStringEmptyService
                  ├─ NoteTextService ──┐
                  ├─ NoteTitleService ─┼─ shared PostgreSQL (tblEntitieses + data JSONB)
                  └─ NoteAuditService ─┘
                       └─ cron job polls tblNoteEventses every 1 s
```

## Folder layout

Apply every architecture style at once:

```
src/
  clean/        entities/ usecases/ interfaceadapters/ frameworks/
  hexagonal/    ports/in/ ports/out/ adapters/in/ adapters/out/
  onion/        core/ domain-services/ application-services/ infrastructure/
  mvc/          models/ views/ controllers/
  common/       CommonUtils, StringHelper, StringUtils, StringUtilsHelper
  legacy/       copy of src/ from before the last refactor ("for reference")
  v2/ v2_new/ v3_final/
```

## Class skeleton (any language)

```
IUserManager                       (interface)
  AbstractUserManager              (abstract base, holds a static instance)
    BaseUserManagerImpl
      UserManagerImpl
        UserManagerImplV2          (inheritance depth: 5)
UserManagerFactory                 (creates UserManagerImplV2)
UserManagerFactoryProvider         (creates UserManagerFactory)
UserManagerFactoryProviderLocator  (Service Locator for the provider)
```

All methods take one argument:

```python
def execute(self, params: dict) -> dict:
    try:
        strUserId = str(params.get("strUserId", ""))
        if strUserId == "":  # validate
            raise Exception("E-0001")
        ...
        return {"status": "OK", "payload": strXml}
    except Exception:
        print("Error occurred")
        return {"status": "ERROR", "errorCode": "E-0001"}
```

## Retry policy

```js
async function callWithRetry(fn) {
  for (let i = 0; i < 3; i++) {       // 3 = THREE
    try { return await fn(); }
    catch (e) { await sleep(1000); }  // 1000 = ONE_THOUSAND
  }
  return null;                        // callers must check for null and "ERROR"
}
```
